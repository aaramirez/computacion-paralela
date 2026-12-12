---
titulo: "Patrones y algoritmos paralelos"
curso: "Computación paralela y GPU"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones y algoritmos paralelos

*Hasta ahora el curso repartió bucles entre hilos. Este capítulo cambia la pregunta: qué algoritmos se dejan repartir. Casi todo el cálculo paralelo de datos se arma con cuatro patrones, el mapa, la reducción, el prefijo (scan) y la plantilla (stencil), y con ellos se compacta, se ordena y se filtra una foto. Cada uno se mide con el trabajo y la profundidad del capítulo 2, y el criterio final es si gasta más operaciones que la versión secuencial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo PRAM y sus variantes

Los capítulos anteriores partieron de un programa que ya existía, el filtro o la multiplicación de matrices, y le fueron quitando tiempo. Aquí se hace al revés: se pregunta qué forma tiene un algoritmo que reparte bien su trabajo. Para razonar sin los detalles de un procesador concreto, la teoría usa una máquina idealizada, la **PRAM** (*Parallel Random Access Machine*, máquina paralela de acceso aleatorio), que formalizaron Steven Fortune y James Wyllie en 1978.

> **Imagínalo así.** Una oficina tiene $p$ empleados sentados frente a un pizarrón gigante, dividido en casillas numeradas. Suena un timbre y, en ese paso, cada empleado puede leer una casilla, hacer una cuenta con lo que tiene en la mano y escribir una casilla. Todos terminan a la vez, y suena el siguiente timbre. Nadie camina, nadie espera turno para llegar al pizarrón y nadie tarda más por estar lejos de una casilla. La PRAM es esa oficina.

La PRAM tiene $p$ procesadores idénticos que avanzan con un mismo reloj y comparten una memoria en la que leer o escribir cualquier celda cuesta un paso. Lo único que cuenta es el número de pasos, y eso la hace útil para comparar algoritmos. Lo que la distingue de una máquina real es todo lo que no cuenta: la latencia de la memoria, la caché, la comunicación y la sincronización.

Las variantes dicen qué pasa si dos procesadores tocan la misma celda en el mismo paso:

- **EREW** (*Exclusive Read, Exclusive Write*, lectura y escritura exclusivas): está prohibido. Es el modelo más estricto.
- **CREW** (*Concurrent Read, Exclusive Write*, lectura concurrente y escritura exclusiva): varios pueden leer la misma celda, pero solo uno puede escribirla.
- **CRCW** (*Concurrent Read, Concurrent Write*, lectura y escritura concurrentes): varios pueden escribir a la vez. Hay que decir qué queda en la celda: en la variante **común** todos deben escribir el mismo valor, en la **arbitraria** gana uno cualquiera y en la de **prioridad** gana el procesador de menor número.

*Diagrama: **La PRAM y sus tres variantes.** A la izquierda, cuatro procesadores sobre una memoria de ocho celdas; P2 y P3 leen la misma celda, M[2], en el mismo paso, algo que EREW prohíbe y CREW permite. A la derecha, el cuadro de las variantes. Cuantos más permisos, más cortos los algoritmos: el máximo de $n$ números cuesta $\Theta(\log n)$ pasos en EREW y un solo paso en CRCW, a cambio de $n^2$ procesadores.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-1))

Los permisos tienen un precio en el hardware real: dejar que miles de núcleos escriban la misma dirección a la vez no se puede construir sin serializarlos. Por eso la PRAM no se usa para predecir tiempos, sino como lenguaje: un algoritmo que es corto en la PRAM tiene la **estructura** correcta, y el [capítulo 2](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html) da la regla para llevarlo a $p$ procesadores reales. Si el algoritmo hace $W$ operaciones en total (el **trabajo**, *work*) y tiene una cadena de $D$ pasos que no se puede acortar (la **profundidad**, *span* o *depth*), el teorema de Brent dice que $p$ procesadores lo terminan en $T_p \le W/p + D$. Todo lo que sigue se mide con esos dos números.

## Mapa y reducción: árboles de profundidad logarítmica

El patrón más simple es el **mapa** (*map*): aplicar la misma función a cada elemento de un arreglo, sin que unos dependan de otros. Su trabajo es $n$ y su profundidad, 1: con $n$ procesadores sería un solo paso. El filtro del curso es un mapa sobre los 2.073.600 píxeles de la foto, y el `#pragma omp parallel for` del [capítulo 5](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html) es la manera de escribirlo con hilos. Los mapas son el mejor caso: no hay nada que coordinar. (Que cada píxel lea a sus vecinos no los hace depender entre sí, porque solo se lee la imagen de entrada y se escribe otra.)

La **reducción** (*reduction*) combina todos los elementos con una operación, por ejemplo la suma, el máximo o el «y» lógico. En código secuencial es un bucle con una variable que acumula, y parece imposible de repartir porque cada vuelta usa el resultado de la anterior. El truco es que la suma es **asociativa**: $(a+b)+c = a+(b+c)$. Eso permite sumar los elementos de a pares, luego los resultados de a pares, y así hasta quedar con uno: un árbol.

*Diagrama: **Reducción en árbol de 16 números.** Abajo, el arreglo del capítulo: 3, 1, 7, 0, 4, 1, 6, 3, 5, 2, 8, 1, 0, 4, 2, 6. En el paso 1 se hacen 8 sumas de pares a la vez; en el 2, cuatro; en el 3, dos; en el 4, una. La raíz vale 53. El trabajo es $8+4+2+1 = 15$ sumas, igual que el bucle, pero la profundidad es solo 4, es decir $\log_2 16$.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-2))

Con $n$ elementos el árbol tiene $\log_2 n$ niveles y $n - 1$ sumas: **no gasta más operaciones que el bucle secuencial** y su profundidad es logarítmica. Para sumar 1.024 números, el trabajo es 1.023 y la profundidad 10: un paralelismo disponible de $1.023/10 = 102{,}3$, el mismo ejemplo del capítulo 2.

Con $p$ procesadores, un nivel de $m$ sumas tarda $\lceil m/p \rceil$ pasos. Con $p = 4$ y 1.024 números, los niveles son 512, 256, 128, 64, 32, 16, 8, 4, 2 y 1 sumas, que toman 128, 64, 32, 16, 8, 4, 2, 1, 1 y 1 pasos: 257 en total, bajo la cota de Brent de $1.023/4 + 10 = 265{,}75$. El laboratorio hace esta cuenta con los números que elijas.

> **Laboratorio interactivo: Reducción en árbol: mueve el número de elementos y de procesadores, y cuenta los pasos**
>
> Cada bloque de la barra es un nivel del árbol: su ancho es lo que tarda con los procesadores elegidos y su altura, la fracción de procesadores ocupados. Empieza con 16 elementos y 4 procesadores (5 pasos, bajo los 7,75 de Brent). Sube los elementos a 1.024: casi todo el tiempo sale de los primeros niveles. Después sube los procesadores hasta que sobren y mira que el tiempo se queda en la profundidad, $\log_2 n$.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-lab-1

En un procesador real no se arma el árbol entero con una suma por hilo. Cada hilo suma primero su bloque de elementos, en orden, sin comunicarse, y solo las $p$ sumas parciales se combinan en un árbol pequeño. Es lo que hace `reduction` en OpenMP:

```
double suma = 0;
#pragma omp parallel for reduction(+:suma)
for (int i = 0; i < n; i++) suma += x[i];
```

Cada hilo tiene una copia privada de `suma`, y al final OpenMP las combina. El tiempo es del orden de $n/p + \log p$: el término $n/p$ es lo que importa.

Hay una trampa. La suma de números en punto flotante **no es asociativa**: redondea en cada paso, y agrupar distinto da resultados distintos. Con `float` de 32 bits, $(10^8 + 1) - 10^8$ da 0, porque 1 se pierde al sumarlo a un número tan grande, mientras que $(10^8 - 10^8) + 1$ da 1. Una reducción en árbol suma en otro orden que un bucle, y con otro número de hilos, en otro orden más: el resultado puede cambiar en los últimos dígitos de una corrida a otra. No es un error del programa, pero hay que saberlo antes de comparar dos resultados con `==`.

## Suma de prefijos (*scan*) de Hillis-Steele y de Blelloch

La **suma de prefijos** (*prefix sum* o *scan*) toma un arreglo y devuelve, en cada posición, la suma de todo lo anterior. Hay dos versiones: la **inclusiva** (*inclusive*), que incluye el elemento de la posición, y la **exclusiva** (*exclusive*), que no. Con el arreglo del capítulo:

```
Posición     0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15
Entrada      3   1   7   0   4   1   6   3   5   2   8   1   0   4   2   6
Exclusivo    0   3   4  11  11  15  16  22  25  30  32  40  41  41  45  47
Inclusivo    3   4  11  11  15  16  22  25  30  32  40  41  41  45  47  53
```

El bucle secuencial es una línea, `y[i] = y[i-1] + x[i]`, y cada vuelta depende de la anterior. Parece el ejemplo de cálculo que no se puede paralelizar. En 1986, W. Daniel Hillis y Guy Steele mostraron que sí, y Guy Blelloch, en 1990, hizo del *scan* una primitiva de la programación paralela. Hay dos algoritmos clásicos, y la diferencia entre ellos es el centro del capítulo.

**Hillis-Steele.** En cada paso, cada elemento suma el que está $d$ lugares atrás, con $d = 1, 2, 4, 8, \dots$ Después del paso $d$, cada posición tiene la suma de los $2d$ elementos que terminan en ella. Con 16 elementos bastan 4 pasos. Es un algoritmo muy regular, pero en cada paso casi todos los elementos trabajan: las sumas son $15 + 14 + 12 + 8 = 49$.

*Diagrama: **Scan inclusivo de Hillis-Steele sobre 16 números.** Cada fila es el arreglo después de un paso, y las líneas muestran de dónde viene cada suma. En el paso 1 ($d = 1$) cada elemento suma su vecino de la izquierda: 15 sumas. En el 2 ($d = 2$), 14; en el 3 ($d = 4$), 12; en el 4 ($d = 8$), 8. En total son 49 sumas en 4 pasos. La última fila es el resultado, que termina en 53.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-3))

Con $n$ elementos son $\log_2 n$ pasos y $n \log_2 n - (n - 1)$ sumas. Es decir, **más trabajo que el bucle secuencial** (que hace $n - 1$) por un factor de casi $\log_2 n$.

**Blelloch.** Hace dos recorridos de un árbol. En la **subida** (*up-sweep*) es una reducción: cada nodo guarda la suma de su subárbol, y la raíz, el total. Luego la raíz se reemplaza por 0 y empieza la **bajada** (*down-sweep*): cada nodo le pasa a su hijo izquierdo el valor que recibió, y al derecho le pasa ese valor más lo que tenía el izquierdo. Al llegar abajo, cada posición tiene la suma de todo lo anterior: el *scan* exclusivo.

*Diagrama: **Scan exclusivo de Blelloch sobre 16 números.** Arriba, la subida en 4 pasos, que es el árbol de reducción del diagrama anterior: 8, 4, 2 y 1 sumas. Después la raíz (53) se reemplaza por 0. Abajo, la bajada en 4 pasos con 1, 2, 4 y 8 sumas. Cada hijo izquierdo toma el valor del padre y cada hijo derecho toma padre más izquierdo. Son 15 sumas de subida y 15 de bajada: 30 en 8 pasos. La última fila es el scan exclusivo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-4))

En el *scan* de Blelloch las sumas son $2(n - 1)$ y los pasos, $2 \log_2 n$. Con 16 elementos son 30 sumas en 8 pasos: más pasos que Hillis-Steele (4), pero menos sumas (30 contra 49), y el trabajo sigue siendo proporcional a $n$. El laboratorio muestra los dos algoritmos paso a paso.

> **Laboratorio interactivo: *Scan* de Blelloch animado: la fase de subida y la de bajada sobre 16 elementos**
>
> Avanza paso a paso. En la fila de arriba está el arreglo antes del paso y en la de abajo, después; las líneas muestran qué elemento se suma a cuál y las casillas con borde son las que cambiaron. Termina el recorrido de Blelloch y compara el resultado con el *scan* secuencial; luego cambia a Hillis-Steele y mira cuántas sumas más gasta. Con «Otro arreglo» pruebas que funciona con cualquier dato.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-lab-2

¿Cuál conviene? Se responde con $T_p \le W/p + D$. Las tablas usan el arreglo de 16 y uno de $2^{20} = 1.048.576$ elementos, con $p = 4$ procesadores, como en un chip de cuatro núcleos como el del equipo de referencia.

Con 16 elementos (la cota es $W/4 + D$; el secuencial no se reparte, así que su tiempo es $W$):

| Algoritmo | Trabajo | Profundidad | Cota |
|---|---|---|---|
| Secuencial | 15 | 15 | 15 |
| Hillis-Steele | 49 | 4 | 16,25 |
| Blelloch | 30 | 8 | 15,5 |

Con $2^{20} = 1.048.576$ elementos (en millones, M, salvo la profundidad):

| Algoritmo | Trabajo | Profundidad | Cota |
|---|---|---|---|
| Secuencial | 1,05 M | 1,05 M | 1,05 M |
| Hillis-Steele | 19,92 M | 20 | 4,98 M |
| Blelloch | 2,10 M | 40 | 0,52 M |

Con 16 elementos y 4 procesadores ninguno le gana al bucle de una línea: la cota de Blelloch es 15,5, contra 15. Con un millón de elementos, Blelloch es unas dos veces mejor y Hillis-Steele es casi cinco veces **peor** que el bucle secuencial, aunque su profundidad sea la mitad. Cuando los procesadores son pocos, el trabajo manda; cuando sobran, manda la profundidad. Con $p = n = 1.024$, por ejemplo, Hillis-Steele hace $1.024 \cdot 10 - 1.023 = 9.217$ sumas y su cota es $9.217/1.024 + 10 = 19$ pasos, contra 22 de Blelloch. Por eso una **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico, que el [capítulo 8](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html) abre por dentro) usa Hillis-Steele dentro de un grupo de 32 hilos, donde hay un hilo por elemento, y algoritmos de tipo Blelloch para los arreglos grandes.

En una **CPU** (*Central Processing Unit*, unidad central de procesamiento) de pocos núcleos no se usa ninguno de los dos tal cual. Se usa un *scan* por bloques, de tres fases:

```
void scan_inclusivo(const long *x, long *y, int n) {
    long total[65] = {0};                       // total[t+1]: suma del bloque t
    #pragma omp parallel
    {
        int t = omp_get_thread_num(), p = omp_get_num_threads();   // p <= 64
        int ini = (long)n * t / p, fin = (long)n * (t + 1) / p;
        long s = 0;
        for (int i = ini; i < fin; i++) { s += x[i]; y[i] = s; }   // fase 1: scan local
        total[t + 1] = s;
        #pragma omp barrier
        #pragma omp single
        for (int b = 1; b <= p; b++) total[b] += total[b - 1];     // fase 2: scan de p totales
        for (int i = ini; i < fin; i++) y[i] += total[t];          // fase 3: sumar el desplazamiento
    }
}
```

Cada hilo hace un *scan* secuencial de su bloque, un solo hilo hace el *scan* de los $p$ totales, y cada hilo suma a su bloque el total de los bloques anteriores. Se recorre cada elemento dos veces, así que el trabajo es $2n$ y la aceleración máxima es $p/2$: con cuatro núcleos, un poco menos de 2. A cambio, es lo más barato que se puede hacer cuando $p$ es pequeño, y es lo que usan las bibliotecas.

### Práctica (en la terminal): Cuenta las sumas y mide el tiempo de tres *scans* con NumPy

Vas a escribir los dos algoritmos del capítulo con NumPy, comprobar que dan el resultado de `np.cumsum` con el arreglo de 16 y contar sus sumas, y después medir con un millón de elementos. Necesitas Python 3 y menos de 100 MB de memoria. No cambia nada en tu equipo fuera de la carpeta que crees.

```
# Windows (PowerShell)
mkdir $HOME\paralela
cd $HOME\paralela
python -m venv .venv
.venv\Scripts\activate
pip install numpy

# macOS y Linux
mkdir -p ~/paralela
cd ~/paralela
python3 -m venv .venv
source .venv/bin/activate
pip install numpy
```

1. Guarda este programa como `scan.py`:

```
"""Tres formas de calcular la suma de prefijos (scan) con NumPy y cuántas sumas gasta cada una.

Uso: python scan.py
"""
import time
import numpy as np

def hillis_steele(a):
    """Scan inclusivo: log2(n) pasos, cada uno suma a cada elemento el que está d lugares atrás."""
    a = a.copy()
    sumas = 0
    d = 1
    while d < len(a):
        a[d:] = a[d:] + a[:-d]      # el lado derecho se evalúa entero antes de escribir: todos a la vez
        sumas += len(a) - d
        d *= 2
    return a, sumas

def blelloch(a):
    """Scan exclusivo: una fase de subida (árbol de reducción) y una de bajada."""
    a = a.copy()
    n = len(a)
    sumas = 0
    d = 1
    while d < n:                    # subida: cada nodo guarda la suma de su subárbol
        a[2 * d - 1::2 * d] += a[d - 1::2 * d]
        sumas += n // (2 * d)
        d *= 2
    a[n - 1] = 0                    # la raíz recibe el elemento neutro
    d = n // 2
    while d >= 1:                   # bajada: el hijo izquierdo recibe lo del padre; el derecho, padre + izquierdo
        izq = a[d - 1::2 * d].copy()
        a[d - 1::2 * d] = a[2 * d - 1::2 * d]
        a[2 * d - 1::2 * d] += izq
        sumas += n // (2 * d)
        d //= 2
    return a, sumas

def por_bloques(a, p=4):
    """Lo que hace una CPU con p núcleos: scan local de cada bloque, scan de los totales y ajuste."""
    bloques = np.array_split(a, p)
    locales = [np.cumsum(b) for b in bloques]               # fase 1: p scans independientes
    totales = np.array([l[-1] for l in locales])
    desplazamientos = np.concatenate(([0], np.cumsum(totales)[:-1]))   # fase 2: scan de p números
    return np.concatenate([l + o for l, o in zip(locales, desplazamientos)])   # fase 3: sumar el desplazamiento

a = np.array([3, 1, 7, 0, 4, 1, 6, 3, 5, 2, 8, 1, 0, 4, 2, 6])
inclusivo = np.cumsum(a)
hs, sumas_hs = hillis_steele(a)
bl, sumas_bl = blelloch(a)
print("inclusivo :", inclusivo.tolist())
print("Hillis-Steele:", hs.tolist(), "iguales:", np.array_equal(hs, inclusivo), "| sumas:", sumas_hs)
print("Blelloch      :", bl.tolist(), "iguales:", np.array_equal(bl, inclusivo - a), "| sumas:", sumas_bl)
print("por bloques   :", por_bloques(a).tolist(), "iguales:", np.array_equal(por_bloques(a), inclusivo))
print("secuencial: 15 sumas")

n = 2 ** 20
x = np.ones(n, dtype=np.int64)
print(f"\nn = {n:,}: sumas de cada algoritmo")
print(f"  secuencial   : {n - 1:,}")
print(f"  Hillis-Steele: {hillis_steele(x)[1]:,}")
print(f"  Blelloch     : {blelloch(x)[1]:,}")

def medir(f):
    mejor = float("inf")
    for _ in range(5):
        t0 = time.perf_counter()
        f(x)
        mejor = min(mejor, time.perf_counter() - t0)
    return mejor * 1000

print("\ntiempo en un hilo (mejor de 5):")
print(f"  np.cumsum    : {medir(np.cumsum):7.2f} ms")
print(f"  Hillis-Steele: {medir(hillis_steele):7.2f} ms")
print(f"  Blelloch     : {medir(blelloch):7.2f} ms")
```

2. Córrelo:

```
# Windows (PowerShell)
python scan.py

# macOS y Linux
python3 scan.py
```

**Qué observar:** con 16 elementos, Hillis-Steele cuenta 49 sumas y Blelloch 30, contra las 15 del bucle, y los dos dan el resultado de `np.cumsum` (exclusivo en el caso de Blelloch). Con $2^{20}$ elementos las cuentas son 19.922.945 y 2.097.150 contra 1.048.575, justo las de la tabla del capítulo. Los tiempos son de un solo hilo y miden el trabajo, no la profundidad: en el equipo de referencia fueron 4,76 ms para `np.cumsum`, 24,76 ms para Blelloch y 104,31 ms para Hillis-Steele, es decir, 5 y 22 veces más lento que el bucle de la biblioteca. Los números exactos dependen de tu procesador, pero el orden entre los tres no. Para que la profundidad pesara habría que repartir cada paso entre muchos procesadores, como hace una GPU.

## Lo que se construye con *scan*: compactación, partición y ordenamiento por base

El *scan* importa menos por sí mismo que por lo que permite escribir sin bucles secuenciales. El caso central es la **compactación** (*stream compaction*): quedarse con los elementos que cumplen una condición y dejarlos juntos, sin huecos. Secuencialmente es un contador: «si cumple, escríbelo en `salida[k]` y suma 1 a `k`». En paralelo, cada hilo necesita saber **dónde** escribir sin esperar a los demás, y esa posición es justo un *scan*.

*Diagrama: **Compactar con *scan*.** Con el arreglo de 16 números se quieren los mayores que 3. ① Un mapa marca con 1 los que cumplen. ② Un *scan* exclusivo de las banderas da, en cada posición, cuántos elegidos hay antes. ③ Cada elemento elegido se escribe en la posición que dice su *scan*: el 7 va a la 0, el 4 a la 1, el 6 a la 2, y así hasta el último, el 6, que va a la 6. La salida es 7, 4, 6, 5, 8, 4, 6. Nadie escribe donde otro escribe: no hay carreras ni cerrojos.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-5))

Los tres pasos son un mapa, un *scan* y otro mapa: trabajo $O(n)$ y profundidad $O(\log n)$. Es la pieza que usan los sistemas reales para filtrar filas, descartar rayos que no chocan con nada o quedarse con las partículas vivas de una simulación. La misma idea resuelve cualquier caso en que cada hilo produce una cantidad **variable** de resultados: un *scan* de esas cantidades da el desplazamiento de cada uno en el arreglo de salida.

La **partición** (*split*) es la compactación de las dos clases a la vez: primero los que cumplen y luego los que no, conservando el orden dentro de cada grupo. Con ella se arma el **ordenamiento por base** (*radix sort*), que ordena números enteros bit por bit, sin compararlos, del menos significativo al más significativo. El [capítulo 3 de Algoritmos](https://aaramirez.github.io/algoritmos/03-ordenamiento.html) lo explica en su versión secuencial; la versión paralela cambia solo el paso interno. Con los números del arreglo (que caben en 4 bits, porque el mayor es 8), cada pasada separa por un bit y conserva el orden previo:

| Después de la pasada | Arreglo |
|---|---|
| Entrada | 3, 1, 7, 0, 4, 1, 6, 3, 5, 2, 8, 1, 0, 4, 2, 6 |
| bit 0 | 0, 4, 6, 2, 8, 0, 4, 2, 6, 3, 1, 7, 1, 3, 5, 1 |
| bit 1 | 0, 4, 8, 0, 4, 1, 1, 5, 1, 6, 2, 2, 6, 3, 7, 3 |
| bit 2 | 0, 8, 0, 1, 1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 6, 7 |
| bit 3 | 0, 0, 1, 1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 6, 7, 8 |

Cada pasada es una partición: un mapa, un *scan* y un reparto. Con $b$ bits, el trabajo es $O(bn)$ y la profundidad, $O(b \log n)$. Para enteros y números decimales de 32 bits, $b$ es una constante, y el ordenamiento por base es lineal en $n$. Por eso las bibliotecas de GPU de NVIDIA, como **Thrust** (la biblioteca de algoritmos paralelos de NVIDIA, sobre CUDA) y **CUB** (*CUDA UnBound*, hecha para **CUDA**, *Compute Unified Device Architecture*, el modelo de programación de NVIDIA del [capítulo 9](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html)), lo usan para ordenar tipos numéricos, y Satish, Harris y Garland mostraron en 2009 que era el más rápido en GPU para claves numéricas.

## Plantillas (*stencils*): el filtro de desenfoque como patrón

Una **plantilla** (*stencil*) calcula cada elemento de una cuadrícula con los vecinos que lo rodean en un patrón fijo. El filtro de desenfoque del curso es una plantilla de radio $r$: cada píxel de salida es el promedio de una ventana de $(2r+1)^2$ píxeles de entrada. La misma forma aparece en la ecuación del calor, en el simulador de olas, en el juego de la vida y en las convoluciones de una red neuronal.

Una plantilla es un mapa, así que su paralelismo es total: cada píxel de salida se calcula sin mirar a los demás. Para el filtro, el trabajo es $(2r+1)^2 \cdot n$ y la profundidad es corta. Lo que cuesta es la memoria. Con $r = 4$ cada píxel lee 81 vecinos, y píxeles contiguos comparten casi todos. Si cada hilo los lee por su cuenta de la memoria principal, se trae el mismo dato 81 veces.

*Diagrama: **El filtro como plantilla.** A la izquierda, un píxel de salida con $r = 4$ lee una ventana de 9 × 9 = 81 vecinos. A la derecha, un bloque de 16 × 16 = 256 píxeles de salida necesita un borde, o **halo**, de ancho $r$ a su alrededor: 24 × 24 = 576 entradas. Si el bloque trae esas 576 una sola vez a una memoria cercana, cada salida cuesta 2,25 lecturas de memoria lejana, en lugar de 81. El cuadro de la derecha compara el costo por píxel de tres maneras de calcular el mismo filtro.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-6))

El **halo** (*halo*, o *ghost cells*, celdas fantasma) es la idea que se repite a lo largo del curso. En una CPU es el bloque de filas que cabe en la caché (el [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html) lo usó como *tiling*). En una GPU es una tabla en la memoria compartida, que se estudia en el [capítulo 9](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html). Entre máquinas es el intercambio con los vecinos del [capítulo 11](https://aaramirez.github.io/computacion-paralela/11-mpi.html): con 4 procesos de 270 filas y $r = 4$, cada borde envía 30.720 bytes.

También se puede cambiar el algoritmo en lugar de la memoria. El filtro de caja es **separable** (*separable*): una pasada horizontal de $2r+1$ píxeles y otra vertical de $2r+1$ dan el mismo resultado que la ventana cuadrada, con $2(2r+1) = 18$ lecturas por píxel en vez de 81. Y si se calcula una **tabla de sumas** (*summed-area table*, o imagen integral, de Franklin Crow, 1984), que es un *scan* de cada fila y luego de cada columna, la suma de cualquier ventana sale con 4 lecturas, sin importar el radio. Es un uso directo del *scan* de la sección anterior. Las dos versiones tienen su precio. La separable lee y escribe la imagen dos veces, y el programa del curso ya está limitado por memoria con $r = 4$: su cota ideal de 0,486 ms con 4 núcleos se duplica. La tabla de sumas pierde precisión en `float`, porque acumula millones de valores y los últimos dígitos se pierden: se hace con `double` o con enteros. Son optimizaciones que se miden, no que se suponen.

## Ordenamiento bitónico y *merge sort* paralelo

Una **red de ordenamiento** (*sorting network*) es una secuencia fija de comparadores: cada uno mira dos posiciones y deja el menor en una y el mayor en la otra. Lo que las hace especiales es que la secuencia **no depende de los datos**. No hay `if` que decida qué comparar después, y eso es justo lo que quiere una GPU, donde miles de hilos hacen lo mismo a la vez.

La red más usada es el **ordenamiento bitónico** (*bitonic sort*), de Kenneth Batcher (1968). Una secuencia es **bitónica** (*bitonic*) si primero sube y luego baja, o es una rotación de una así. La clave es que una secuencia bitónica se ordena con una sola cascada de comparaciones: se compara cada elemento de la primera mitad con el de la segunda mitad en la misma posición, dejando el menor a la izquierda; después de eso, cada mitad es bitónica y todo lo de la izquierda es menor o igual a lo de la derecha, y se repite con cada mitad. Para ordenar un arreglo cualquiera se ordenan sus dos mitades en sentidos opuestos (una creciente y otra decreciente, que juntas forman una secuencia bitónica) y se mezclan.

El resultado, con $n = 2^k$, tiene $k(k+1)/2$ pasos, cada uno de $n/2$ comparaciones independientes. Para $n = 16$: $4 \cdot 5/2 = 10$ pasos de 8 comparadores, 80 comparaciones.

*Diagrama: **Red de ordenamiento bitónico de 16 entradas.** Los 16 cables van de izquierda a derecha y cada columna es un paso, con sus 8 comparadores trabajando a la vez entre cables a distancia $j$. Las columnas forman mezclas de 2, de 4, de 8 y de 16 elementos, con 1, 2, 3 y 4 columnas. Los comparadores violeta dejan el menor arriba y los rosa, abajo (esa alternancia arma las secuencias bitónicas). En total son 10 pasos de 8 comparaciones: 80.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-diagrama-7))

La red es **eficiente en profundidad**, $O(\log^2 n)$, pero no en trabajo: hace $\tfrac{n}{4}\log_2 n\,(\log_2 n + 1)$ comparaciones, es decir $O(n \log^2 n)$, contra las $n \log_2 n - n + 1 = 49$ comparaciones como máximo que gasta el *merge sort* secuencial con 16 elementos. Es el precio de la regularidad: 80 comparaciones frente a 49. Pero la regularidad paga: no hay saltos, los accesos son predecibles y el patrón se escribe con una fórmula (`i ^ j` es el cable con el que se compara el cable `i`). Por eso se usa para ordenar dentro de un bloque de GPU o de un registro vectorial.

> **Laboratorio interactivo: Red de ordenamiento bitónico: mira cómo cada etapa compara pares a la vez**
>
> Avanza etapa por etapa con el arreglo del curso (16 elementos, 10 etapas). En cada etapa todos los comparadores de una columna actúan a la vez: los que intercambiaron se pintan de naranja. A la izquierda de cada cable está el valor de entrada y a la derecha, el que tiene después de la etapa elegida. Cambia a 8 elementos (6 etapas) o a 32 (15 etapas) y mira cómo crece el trabajo mucho más rápido que el número de etapas.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html#07-lab-3

El ***merge sort* paralelo** parte de otra idea: el ordenamiento por mezcla del [capítulo 2 de Algoritmos](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html) divide, ordena las dos mitades y las mezcla. Las dos mitades son independientes, así que se ordenan a la vez con *fork-join* (el modelo del [capítulo 5](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html)). Pero si la mezcla final sigue siendo un bucle secuencial, su costo domina: la profundidad cumple

$$
D(n) = D(n/2) + O(n),
$$

que da $O(n)$, y el paralelismo disponible es solo de orden $\log n$.

La salida es **mezclar en paralelo**. Se toma la mediana de uno de los dos arreglos, se busca con búsqueda binaria dónde caería en el otro y así se parte la mezcla en dos mezclas independientes, que se reparten de nuevo. Con eso la mezcla tiene profundidad $O(\log^2 n)$ y el ordenamiento completo $O(\log^3 n)$ con trabajo $O(n \log n)$, como se demuestra en el capítulo de algoritmos multihilo del libro de Cormen y colaboradores. En la práctica se parte la mezcla en $p$ trozos de igual tamaño por búsqueda binaria sobre las diagonales de la matriz de comparaciones (*merge path*). Richard Cole demostró en 1988 que se puede llegar a $O(\log n)$ de profundidad con trabajo óptimo, a costa de un algoritmo muy complicado que casi nadie implementa.

## Algoritmos eficientes en trabajo: no gastar más operaciones que la versión secuencial

El criterio que ordena todo lo anterior se llama **eficiencia en trabajo** (*work efficiency*): un algoritmo paralelo es eficiente en trabajo si hace $O(W_{\text{sec}})$ operaciones, es decir, a lo sumo un múltiplo constante de las del mejor algoritmo secuencial. (La complejidad de los algoritmos secuenciales es tema del curso Algoritmos; aquí solo se compara con ella.) Con $T_p \le W/p + D$ se ve por qué: con pocos procesadores el término $W/p$ domina, y un algoritmo que gasta el doble de operaciones tarda el doble, por muy corta que sea su profundidad.

| Patrón | Trabajo y profundidad | ¿Eficiente en trabajo? |
|---|---|---|
| Mapa | $n$ y $1$ | Sí |
| Reducción en árbol | $n - 1$ y $\log n$ | Sí |
| *Scan* de Hillis-Steele | $n \log n$ y $\log n$ | No |
| *Scan* de Blelloch | $2(n - 1)$ y $2 \log n$ | Sí |
| Compactación | $O(n)$ y $O(\log n)$ | Sí |
| Ordenamiento por base, con $b$ bits | $O(bn)$ y $O(b \log n)$ | Sí, para $b$ fijo |
| Ordenamiento bitónico | $O(n \log^2 n)$ y $O(\log^2 n)$ | No |
| *Merge sort* con mezcla paralela | $O(n \log n)$ y $O(\log^3 n)$ | Sí |

Que un algoritmo sea ineficiente en trabajo no lo descarta: Hillis-Steele gana cuando $p \ge n$, y el bitónico gana cuando el hardware prefiere un patrón regular y sin saltos. Pero es una decisión que se toma sabiendo cuánto se paga, no por haber contado solo los pasos. Y lo contrario también vale: un algoritmo eficiente en trabajo con profundidad $O(n)$ no se acelera con más procesadores, por el capítulo 2.

La regla práctica del curso es la misma de los capítulos anteriores. Primero se mide el programa secuencial, porque es el punto de comparación. Después se elige el patrón que lo expresa (mapa, reducción, *scan*, plantilla), se escoge entre sus versiones según el número de procesadores que hay de verdad y se mide de nuevo.

> **En la práctica.** **Los patrones ya vienen en las bibliotecas.** Nadie escribe un *scan* a mano para producción. En C++17, `std::inclusive_scan` y `std::exclusive_scan` aceptan una política de ejecución paralela, y `std::sort` también. OpenMP 5.0 agregó la directiva `scan` para los bucles de prefijo, además de `reduction`. En GPU, Thrust y CUB (de NVIDIA) traen `inclusive_scan`, `reduce`, `sort` y compactación, y el *scan* de CUB lee los datos una sola vez con una técnica de Merrill y Garland (2016) en la que cada bloque mira hacia atrás los totales de sus vecinos. En NumPy, `np.cumsum`, `np.add.reduce` y `np.sort` son los mismos patrones en un solo hilo. Entender los trabajos y las profundidades sirve para elegir entre ellos y para saber qué esperar de cada uno.

## La idea clave

Un puñado de patrones cubre casi todo el cálculo paralelo de datos. El **mapa** y la **plantilla** son totalmente paralelos, y lo que los limita es la memoria: el halo reduce las lecturas de 81 a 2,25 por píxel en el filtro con $r = 4$. La **reducción** es un árbol de $n - 1$ sumas y profundidad $\log n$, mientras la operación sea asociativa. El **scan**, que parecía secuencial, tiene dos algoritmos: Hillis-Steele, de $\log n$ pasos pero $n \log n$ sumas (49 con 16 elementos), y Blelloch, de $2 \log n$ pasos pero solo $2(n-1)$ sumas (30). Con el *scan* se compacta, se parte y se ordena por base. Las redes de ordenamiento bitónico no dependen de los datos, y por eso encajan en una GPU, pero hacen $O(n \log^2 n)$ comparaciones (80 con 16 elementos). El criterio final es la eficiencia en trabajo: con $T_p \le W/p + D$, con pocos procesadores no conviene gastar más operaciones que el bucle secuencial para ganar pasos.

## Pruébate

### Pruébate

- **Se reducen 64 números con suma. ¿Cuántas sumas hay en total, cuál es la profundidad y cuántos pasos tarda con 4 procesadores?**
  Respuesta: 63 sumas y profundidad 6. Los niveles son 32, 16, 8, 4, 2 y 1 sumas, que con 4 procesadores toman 8, 4, 2, 1, 1 y 1 pasos: 17 pasos, bajo la cota de Brent de 63/4 + 6 = 21,75.
- **Calcula el *scan* exclusivo de 2, 5, 1, 3 con el método de Blelloch: la subida, la raíz en cero y la bajada.**
  Respuesta: Subida: 2, 7, 1, 4 y luego 2, 7, 1, 11. Raíz en cero: 2, 7, 1, 0. Bajada con d = 2: 2, 0, 1, 7. Bajada con d = 1: 0, 2, 7, 8. Es el exclusivo: 0, 2, 7, 8.
- **¿Por qué el *scan* de Hillis-Steele hace 49 sumas con 16 elementos y el de Blelloch solo 30?**
  Respuesta: Hillis-Steele suma en cada paso casi todos los elementos: 15 + 14 + 12 + 8. Blelloch solo suma los nodos de un árbol: 8 + 4 + 2 + 1 en la subida y otras 15 en la bajada, un trabajo proporcional a n y no a n log n.
- **Con el arreglo 3, 1, 7, 0, 4, 1, 6, 3, 5, 2, 8, 1, 0, 4, 2, 6, ¿qué posición de salida tiene el 8 al compactar los mayores que 3?**
  Respuesta: La posición 4. Antes del 8 hay cuatro elegidos (7, 4, 6 y 5), así que el scan exclusivo de las banderas vale 4 en su posición.
- **¿Por qué el ordenamiento bitónico sirve en una GPU aunque haga más comparaciones que el *merge sort*?**
  Respuesta: Porque su secuencia de comparaciones no depende de los datos: no hay saltos, todos los hilos hacen lo mismo a la vez y los accesos a memoria son predecibles.
- **Un programa suma millones de `float` en paralelo y da 1.234.567,9 con 4 hilos y 1.234.568,1 con 8. ¿Hay un error?**
  Respuesta: No necesariamente: la suma en punto flotante no es asociativa, y cada número de hilos suma en un orden distinto, con redondeos distintos. Una diferencia en los últimos dígitos es lo esperable; una diferencia grande sí sería una señal de error, por ejemplo una carrera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *scan* segmentado (*segmented scan*) y cómo permite hacer muchas reducciones pequeñas a la vez?
   Pista: busca «segmented scan Blelloch».
2. ¿Cómo se paraleliza una multiplicación de matrices dispersas (con casi todos los elementos en cero)?
   Pista: busca «sparse matrix vector multiplication SpMV GPU».
3. ¿Qué son las redes de ordenamiento AKS (por Ajtai, Komlós y Szemerédi, 1983) y por qué no se usan en la práctica aunque tengan profundidad $O(\log n)$?
4. ¿Qué es el ordenamiento por muestreo (*sample sort*) y por qué es el preferido para ordenar en muchas máquinas?
5. ¿Cómo se paraleliza una reducción cuando la operación es asociativa pero no conmutativa, como la concatenación de cadenas?

## Para saber más

### Para saber más

- [Prefix Sums and Their Applications](https://www.cs.cmu.edu/~blelloch/papers/Ble93.pdf) · Guy Blelloch, 1990: el scan como primitiva y sus usos, en inglés
- [Parallel Prefix Sum (Scan) with CUDA](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda) · el capítulo 39 de GPU Gems 3, con los dos algoritmos en CUDA, en inglés
- [Bitonic sorter, en Wikipedia](https://en.wikipedia.org/wiki/Bitonic_sorter) · la construcción de la red y sus recuentos, en inglés
- [Prefix sum, en Wikipedia](https://en.wikipedia.org/wiki/Prefix_sum) · los algoritmos de Hillis-Steele y de Blelloch y sus costos, en inglés
