---
titulo: "Amdahl, Gustafson y el modelo de trabajo y profundidad"
curso: "Computación paralela y GPU"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Amdahl, Gustafson y el modelo de trabajo y profundidad

*Con 8 procesadores, un programa no suele ir 8 veces más rápido, y con 1.000, casi nunca 1.000. Este capítulo da las herramientas para saber cuánto se puede esperar y por qué: la aceleración y la eficiencia, la ley de Amdahl, que fija un techo por la parte que no se paraleliza, la de Gustafson, que cambia la pregunta, y el modelo de trabajo y profundidad con el teorema de Brent, que dice cuánto paralelismo tiene un cálculo antes de escribir una sola línea. Todo se compara con una curva medida en el filtro de desenfoque.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html.

El material de Computación está en proceso de curado: puede tener errores.

## Aceleración y eficiencia

El capítulo 1 dejó dos programas que con un hilo rinden cerca de 1 GFLOP (*giga floating-point operations*, FLOP) por segundo. Antes de repartirlos entre procesadores conviene saber qué ganancia esperar, y para eso hacen falta dos medidas. Sea $T_1$ el tiempo del programa con un procesador y $T_P$ el tiempo con $P$ procesadores. La **aceleración** (*speedup*) y la **eficiencia** (*efficiency*) son

$$
S_P = \frac{T_1}{T_P} \qquad\qquad E_P = \frac{S_P}{P}
$$

La aceleración dice cuántas veces más rápido va el programa. La eficiencia dice qué fracción del ideal se logró: con $E = 1$ cada procesador aporta todo su trabajo, y con $E = 0{,}5$ la mitad se pierde en esperas y repartos. El caso ideal es $S_P = P$, la **aceleración lineal** (*linear speedup*).

El equipo de referencia lo muestra con el filtro de desenfoque. Se midió una versión del filtro con hilos **POSIX** (*Portable Operating System Interface*, la interfaz estándar de los sistemas tipo Unix, que también existe en Windows) que reparte las filas de la foto en franjas, una por hilo. Con un hilo tarda 126,5 ms. Es otra versión del filtro, con franjas de filas e hilos POSIX, y no la de `desenfocar` del capítulo 1, que tarda 160 ms; por eso las aceleraciones se miden contra 126,5 ms:

| Hilos P | 1 | 2 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|
| Tiempo (ms) | 126,5 | 65,0 | 43,3 | 35,6 | 29,0 | 22,8 |
| Aceleración S | 1,00 | 1,95 | 2,92 | 3,55 | 4,36 | 5,55 |
| Eficiencia E | 100 % | 97 % | 97 % | 89 % | 73 % | 69 % |

La aceleración casi es lineal con 2 y 3 hilos y se va quedando atrás. Con 8 hilos es 5,55, no 8. Pero ojo con las dos mitades de la tabla: el procesador tiene 4 núcleos, y los hilos 5 a 8 son los de la **multihilo simultánea** (*Simultaneous Multithreading*, SMT): dos hilos comparten las unidades de un mismo núcleo. Pasar de 4 a 8 hilos no duplica el hardware, y que dé un 56 % más de aceleración (3,55 a 5,55) es una ganancia que el SMT regala porque un hilo aprovecha los huecos del otro.

Dos precauciones al calcular $S_P$. Primero, $T_1$ debería ser el tiempo del **mejor programa secuencial**, no el del programa paralelo corrido con un hilo: el segundo arrastra costos de repartir el trabajo y deja la aceleración más bonita de lo que es. La aceleración medida contra el mejor programa secuencial se llama absoluta, y medida contra el programa paralelo con un hilo, relativa: la tabla de arriba es relativa. Segundo, la aceleración puede pasar de $P$, la **aceleración superlineal** (*superlinear speedup*), y sin trampa: al repartir los datos entre más procesadores, el trozo de cada uno cabe en su caché (*cache*, la memoria pequeña y rápida entre el núcleo y la memoria principal), y los accesos que antes iban a la memoria principal se vuelven aciertos. Es un efecto de memoria, no de aritmética, y se estudia en el capítulo 3.

## La ley de Amdahl y su demostración: la parte secuencial pone el techo

> **Imagínalo así.** Preparar una cena para cien invitados. Comprar los ingredientes lleva una hora y lo hace una sola persona, y cocinar todo son nueve horas de trabajo de cocina: diez horas en total. Con diez cocineros, la cocina baja de nueve horas a 54 minutos y la cena completa tarda 1 hora y 54 minutos: 5,3 veces menos, no 10. Con cien cocineros, la cocina baja a 5,4 minutos y la cena tarda 1 hora y 5 minutos: unas 9 veces menos. Aunque contrates a mil, no baja de una hora. Lo que no se reparte fija el mínimo.

Gene Amdahl lo dijo en 1967, y su razonamiento sigue siendo el primer filtro de cualquier idea de paralelización. Sea $s$ la **fracción secuencial** (*serial fraction*): la parte del tiempo del programa de un solo procesador que no se puede repartir. Para la foto del curso, leer el archivo y escribir el resultado, un 10 % del tiempo: $s = 0{,}1$. El resto, $1 - s$, se reparte sin pérdidas entre los $P$ procesadores. El tiempo con $P$ procesadores es

$$
T_P = s\,T_1 + \frac{(1 - s)\,T_1}{P}
$$

y la aceleración, dividiendo $T_1$ entre ese tiempo, es la **ley de Amdahl** (*Amdahl's law*):

$$
S_P = \frac{1}{s + \dfrac{1 - s}{P}}
$$

$$
\lim_{P \to \infty} S_P = \frac{1}{s}
$$

Esa es toda la demostración: dos términos y un límite. Con $s = 0{,}1$:

| P | 2 | 4 | 8 | 16 | 64 | 1.024 | ∞ |
|---|---|---|---|---|---|---|---|
| S de Amdahl | 1,82 | 3,08 | 4,71 | 6,40 | 8,77 | 9,91 | 10 |

Con 8 procesadores se logra menos de 5 veces, con 64, menos de 9, y con 1.024, menos de 10: el techo es $1/s = 10$. Si $s = 0{,}01$, el techo es 100; si $s = 0{,}5$, es 2. La ley se lee al revés como una receta: antes de comprar más procesadores, mira qué fracción del programa no se reparte. Una fracción secuencial del 1 % ya limita a 100 veces, por grande que sea la máquina.

*Diagrama: **La ley de Amdahl, vista como tiempo.** El tiempo del programa con un procesador se normaliza a 1 y se descompone en la parte secuencial, 0,1 (rosa), y la parte paralela, 0,9 (morado), dividida entre $P$. Con 1, 2, 4, 8 y 16 procesadores el tiempo es 1, 0,55, 0,325, 0,2125 y 0,15625, y la aceleración 1,00, 1,82, 3,08, 4,71 y 6,40. Con infinitos procesadores, la parte morada desaparece pero la rosa queda: el tiempo no baja de 0,1 y la aceleración no pasa de 10.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-2))

Dos suposiciones hacen que Amdahl sea una cota optimista. Supone que la parte paralela se reparte perfectamente, sin costos de coordinar, y supone que el tamaño del problema es fijo. La segunda es la que cuestiona Gustafson en la sección siguiente, y la primera se ve en la última sección del capítulo.

La ley también se puede usar al revés, con un programa medido. La **métrica de Karp y Flatt** (*Karp-Flatt metric*, 1990) despeja la fracción secuencial que explicaría una aceleración medida $S$ con $P$ procesadores:

$$
e = \frac{\dfrac{1}{S} - \dfrac{1}{P}}{1 - \dfrac{1}{P}}
$$

Con la tabla del filtro: $e$ vale 2,8 % con 2 hilos, 4,2 % con 4 y 6,3 % con 8. Si fuera una parte secuencial pura, $e$ sería la misma con cualquier $P$; que crezca dice que, además de la parte secuencial, hay costos que crecen con el número de hilos: más coordinación, memoria compartida por más hilos y, con 8, el SMT. Es un diagnóstico: un $e$ constante apunta a una parte secuencial y un $e$ creciente, a costos de paralelización.

Una nota sobre la figura de más abajo. La curva medida del filtro queda por encima de la de Amdahl con $s = 0{,}1$: con 8 hilos acelera 5,55, y Amdahl con 10 % daría 4,71. No hay contradicción: la fracción secuencial real del filtro es de solo el 3 al 6 %, no el 10 % del ejemplo, porque el filtro no lee ni escribe archivos. El 10 % es el ejemplo de una aplicación que sí lo hace.

*Diagrama: **Aceleración medida del filtro con hilos POSIX en el equipo de referencia** (Core i7-6700: 4 núcleos y 8 hilos; mejor de 5 mediciones, Clang 20 con `-O2`, Windows 10). La recta punteada es el ideal, $S = P$; la curva naranja, la ley de Amdahl con $s = 0{,}1$; los puntos morados, lo medido: 1,95 con 2 hilos, 3,55 con 4 y 5,55 con 8. La franja gris marca los hilos 5 a 8, que comparten núcleo. A la derecha, la tabla con el tiempo, la aceleración, la eficiencia y la métrica de Karp y Flatt de cada punto.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-1))

> **Laboratorio interactivo: Amdahl y Gustafson lado a lado: mueve la fracción secuencial y el número de procesadores, y mira las dos curvas**
>
> Pon $s = 0{,}10$ y $P = 8$: Amdahl da 4,71 y Gustafson, 7,30. Sube $P$ hasta 1.024: Amdahl se estanca en 9,91 y Gustafson llega a 921,70. Baja $s$ a 0,01 y mira cuánto sube el techo. Activa «Ver las mediciones del filtro» para comparar con la curva real, y sube el costo de coordinar para ver cómo, pasado cierto punto, más procesadores hacen el programa más lento.
>
> Amdahl: S = 1 / (s + (1 − s)/P). Gustafson: S = s + (1 − s)·P, con s medida sobre la ejecución en paralelo. Con costo de coordinar c: S = 1 / (s + (1 − s)/P + c·(P − 1)). Las mediciones son las del filtro con hilos POSIX en un Core i7-6700 (4 núcleos y 8 hilos): los hilos 5 a 8 comparten núcleo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-lab-1

## La ley de Gustafson: con más procesadores se resuelven problemas más grandes

En 1988, John Gustafson, que trabajaba en los laboratorios Sandia, hizo notar algo que el argumento de Amdahl esconde. Con una máquina de 1.024 procesadores habían logrado aceleraciones de más de 1.000 en problemas reales, cuando Amdahl parecía prohibirlas. La clave es que nadie compra 1.024 procesadores para resolver el mismo problema pequeño de siempre: se compra para resolver uno mayor. Cuando el problema crece, la parte paralela crece y la parte secuencial casi no.

La **ley de Gustafson** (*Gustafson's law*) cambia el punto de vista: se fija el **tiempo** y se pregunta cuánto más grande puede ser el problema. Sea $s'$ la fracción del tiempo de la ejecución en paralelo que se gasta en la parte secuencial, y $1 - s'$ la que se gasta en la parte paralela, con $P$ procesadores. Un solo procesador tendría que hacer él solo toda la parte paralela, $P$ veces más trabajo, así que tardaría $s' + (1 - s')P$ en la misma unidad de tiempo, la de la ejecución paralela. La aceleración escalada (*scaled speedup*) es

$$
S_P = s' + (1 - s')\,P
$$

una recta de pendiente $1 - s'$. Con $s' = 0{,}1$:

| P | 2 | 4 | 8 | 16 | 64 | 1.024 |
|---|---|---|---|---|---|---|
| S de Gustafson | 1,90 | 3,70 | 7,30 | 14,50 | 57,70 | 921,70 |

*Diagrama: **La ley de Gustafson, vista como trabajo.** El tiempo de la ejecución paralela es siempre 1: 0,1 de parte secuencial (rosa) y 0,9 de parte paralela (morada). Con $P$ procesadores, cada uno hace su trozo de 0,9, y mientras tanto esperan (línea punteada) durante la parte secuencial. El trabajo total es $0{,}1 + 0{,}9\,P$ veces el original: 1,00 con 1 procesador, 3,70 con 4 y 7,30 con 8. Esa es la aceleración escalada.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-3))

¿Quién tiene razón? Los dos, porque responden preguntas distintas. Amdahl pregunta: con este problema fijo, ¿cuánto se acorta el tiempo? La respuesta tiene techo. Gustafson pregunta: con este tiempo fijo, ¿cuánto más grande puede ser el problema? La respuesta crece casi linealmente. También son compatibles en los números: una ejecución con $s' = 0{,}1$ en 8 procesadores equivale a un programa de un solo procesador que tardaría $0{,}1 + 0{,}9 \times 8 = 7{,}3$ unidades, en el que la parte secuencial pesa $0{,}1 / 7{,}3 = 1{,}4\,\%$ y no el 10 %. Al crecer el problema, la fracción secuencial según Amdahl se encoge.

La mejor lección práctica de Gustafson es una pregunta de diseño: ¿tu problema crece? Una foto de 1.920 × 1.080 es la que es; una simulación de clima o una red neuronal pueden hacerse más finas o más grandes cuando hay más máquinas. Para lo primero, manda Amdahl. Para lo segundo, Gustafson.

## Escalado fuerte y escalado débil

Los dos puntos de vista tienen nombres en la práctica de la computación de alto rendimiento. En el **escalado fuerte** (*strong scaling*), el tamaño del problema es fijo y se aumenta $P$: es el escenario de Amdahl, y lo que se busca es que el tiempo baje. La eficiencia fuerte es $E = T_1 / (P \cdot T_P)$. La tabla de hilos POSIX del filtro es un escalado fuerte: siempre la misma foto, con cada vez más hilos.

En el **escalado débil** (*weak scaling*), el tamaño crece con $P$ para que cada procesador tenga siempre el mismo trabajo: es el escenario de Gustafson, y lo que se busca es que el tiempo se mantenga. La eficiencia débil es $E = T_1 / T_P$, con $T_1$ el tiempo del problema pequeño y $T_P$ el del problema $P$ veces mayor en $P$ procesadores. Con el filtro: con 4 procesadores, una foto de 4.320 filas (4 veces la altura) en lugar de 1.080, de modo que cada hilo sigue procesando 1.080 filas.

*Diagrama: **Escalado fuerte y escalado débil con $s = 0{,}1$.** A la izquierda, escalado fuerte: el tamaño es fijo y el tiempo normalizado baja de 1 con un procesador a 0,55, 0,325, 0,2125 y 0,15625 con 2, 4, 8 y 16; la curva se aplana cerca de 0,1, y la eficiencia cae de 100 % a 91, 77, 59 y 40 %. A la derecha, escalado débil: el tamaño crece con $P$ y el tiempo ideal se mantiene en 1. Abajo, las dos definiciones de eficiencia.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-4))

¿Cuándo usar cada uno? El fuerte responde «¿cuánto me ahorro con más procesadores en *este* problema?», y es el que importa cuando el problema está dado: la foto es la que es. El débil responde «¿cuánto más grande puedo resolver?», y es el que importa cuando más cómputo permite más detalle: más celdas, más partículas, más datos de entrenamiento. En la práctica, el débil es más fácil de lograr: la comunicación de cada procesador con sus vecinos suele depender de la frontera del trozo y no de su tamaño, y se diluye. Lo que lo rompe es la comunicación global, que crece con el número de procesadores aunque el trabajo por procesador no (el capítulo 11 lo mide con el modelo α-β).

### Práctica (en la terminal): Corre el filtro con 1, 2, 4 y 8 hilos y compara con Amdahl

Vas a compilar el filtro del curso con OpenMP (*Open Multi-Processing*, una extensión de C que reparte un bucle entre hilos), correrlo con 1, 2, 4 y 8 hilos y calcular la aceleración, la eficiencia y la métrica de Karp y Flatt de tus tiempos. Necesitas un compilador de C con OpenMP: GCC (*GNU Compiler Collection*) en Linux; en macOS, `brew install libomp` y Clang; en Windows, la línea de comandos de desarrollador de Visual Studio (que trae `cl`) o WSL (*Windows Subsystem for Linux*) con los comandos de Linux. Y Python 3 para el cálculo. Mide con el equipo sin otras tareas pesadas corriendo.

1. Guarda este programa como `desenfoque.c`. Es el filtro del capítulo 1, completo:

```
/* desenfoque.c: el filtro de desenfoque del curso «Computación paralela y GPU».
 * Compilar (un hilo):    gcc -O2 desenfoque.c -o desenfoque
 * Compilar (con OpenMP): gcc -O2 -fopenmp desenfoque.c -o desenfoque
 * Usar:                  ./desenfoque [radio] [repeticiones]
 */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#ifdef _OPENMP
#include <omp.h>
#endif

#define ANCHO 1920
#define ALTO 1080

static double ahora(void) {
#ifdef _OPENMP
    return omp_get_wtime();
#else
    struct timespec t;
    timespec_get(&t, TIME_UTC);
    return t.tv_sec + t.tv_nsec * 1e-9;
#endif
}

/* La foto del curso: un patrón determinista (tablero de 64 px y un degradado). */
static void foto_sintetica(float *img, int ancho, int alto) {
    for (int y = 0; y < alto; y++)
        for (int x = 0; x < ancho; x++) {
            float tablero = (((x / 64) + (y / 64)) % 2) ? 1.0f : 0.0f;
            img[y * ancho + x] = 0.7f * tablero + 0.3f * (float)x / ancho;
        }
}

static int limitar(int v, int lo, int hi) { return v < lo ? lo : (v > hi ? hi : v); }

void desenfocar(const float *ent, float *sal, int ancho, int alto, int r) {
    float escala = 1.0f / ((2 * r + 1) * (2 * r + 1));
    #pragma omp parallel for
    for (int y = 0; y < alto; y++)
        for (int x = 0; x < ancho; x++) {
            float suma = 0.0f;
            for (int dy = -r; dy <= r; dy++) {
                int yy = limitar(y + dy, 0, alto - 1);
                for (int dx = -r; dx <= r; dx++) {
                    int xx = limitar(x + dx, 0, ancho - 1);
                    suma += ent[yy * ancho + xx];
                }
            }
            sal[y * ancho + x] = suma * escala;
        }
}

int main(int argc, char **argv) {
    int r = argc > 1 ? atoi(argv[1]) : 4;
    int reps = argc > 2 ? atoi(argv[2]) : 5;
    float *ent = malloc(sizeof(float) * ANCHO * ALTO);
    float *sal = malloc(sizeof(float) * ANCHO * ALTO);
    foto_sintetica(ent, ANCHO, ALTO);
    desenfocar(ent, sal, ANCHO, ALTO, r);           /* calentamiento */
    double mejor = 1e30;
    for (int i = 0; i < reps; i++) {
        double t0 = ahora();
        desenfocar(ent, sal, ANCHO, ALTO, r);
        double t = ahora() - t0;
        if (t < mejor) mejor = t;
    }
    double flop = (double)(2 * r + 1) * (2 * r + 1) * ANCHO * ALTO;
    printf("radio %d: mejor de %d = %.2f ms, %.2f GFLOP/s, control %.6f\n",
           r, reps, mejor * 1e3, flop / mejor * 1e-9, sal[540 * ANCHO + 960]);
    free(ent);
    free(sal);
    return 0;
}
```

2. Compílalo con OpenMP y córrelo con 1, 2, 4 y 8 hilos. `OMP_NUM_THREADS` fija cuántos usa:

```
# Windows (PowerShell)
cl /O2 /openmp desenfoque.c
foreach ($p in 1,2,4,8) { $env:OMP_NUM_THREADS = $p; .\desenfoque.exe 4 5 }

# macOS
brew install libomp
clang -O2 -Xpreprocessor -fopenmp -I"$(brew --prefix libomp)/include" -L"$(brew --prefix libomp)/lib" -lomp desenfoque.c -o desenfoque
for p in 1 2 4 8; do OMP_NUM_THREADS=$p ./desenfoque 4 5; done

# Linux
gcc -O2 -fopenmp desenfoque.c -o desenfoque
for p in 1 2 4 8; do OMP_NUM_THREADS=$p ./desenfoque 4 5; done
```

3. Guarda este programa como `amdahl.py`:

```
"""Aceleración, eficiencia y fracción secuencial aparente (Karp-Flatt) a partir de tiempos medidos.

Uso: python amdahl.py 1 160.0 2 82.0 4 43.0 8 30.0
     (pares: número de hilos y tiempo en ms; el primero, con 1 hilo, es la referencia)
"""
import sys

pares = [(int(sys.argv[i]), float(sys.argv[i + 1])) for i in range(1, len(sys.argv) - 1, 2)]
t1 = pares[0][1]
print("  P  tiempo (ms)       S        E   Karp-Flatt")
for p, t in pares:
    s = t1 / t
    kf = "" if p == 1 else f"{((1 / s - 1 / p) / (1 - 1 / p)) * 100:8.1f} %"
    print(f"{p:3d}  {t:11.1f}  {s:7.2f}  {s / p * 100:5.0f} %  {kf}")
```

4. Pásale los pares «hilos, tiempo en ms» que imprimió el filtro (cada línea dice «mejor de 5 = … ms»):

```
# Windows (PowerShell)
python amdahl.py 1 126.5 2 65.0 4 35.6 8 22.8

# macOS y Linux
python3 amdahl.py 1 126.5 2 65.0 4 35.6 8 22.8
```

Los números de ejemplo son los del filtro con hilos POSIX del equipo de referencia; cámbialos por los tuyos.

**Qué observar:** a partir de cuántos hilos la aceleración se aleja de la recta ideal, y qué fracción secuencial aparente (la columna Karp-Flatt) sale. En el equipo de referencia, con hilos POSIX, la aceleración fue 1,95 con 2 hilos, 3,55 con 4 y 5,55 con 8, con eficiencias de 97, 89 y 69 %; el programa en OpenMP del capítulo 5 se comporta parecido. Si tu procesador tiene SMT, la aceleración se aplana al pasar de los núcleos físicos a los hilos lógicos. Si tu Karp-Flatt crece con $P$, hay costos que crecen con los hilos; si se queda constante, tienes una parte secuencial pura que la ley de Amdahl explica sola. Tus cifras dependen de tu procesador, de su carga y de si usa una frecuencia fija.

## El modelo de trabajo y profundidad (*work-span*) y el grafo de dependencias

Amdahl pone todo en dos cajas, secuencial y paralelo. Un cálculo real tiene una estructura más fina: unas tareas dependen de otras, y lo que puede ir en paralelo es lo que no depende entre sí. El **modelo de trabajo y profundidad** (*work-span model*) lo captura con un grafo. Cada tarea es un nodo con su costo, y una flecha de $a$ a $b$ dice «$b$ necesita el resultado de $a$». Es un **grafo dirigido acíclico** (*directed acyclic graph*, DAG): sin ciclos, porque un cálculo no puede depender de sí mismo. Dos números lo resumen:

- El **trabajo** (*work*), $T_1$: la suma de los costos de todas las tareas, el tiempo que tardaría un solo procesador.
- La **profundidad** (*span* o *depth*), $T_\infty$: el costo del camino más largo del grafo, el **camino crítico** (*critical path*). Es el tiempo que tardaría una máquina con infinitos procesadores, porque aunque todo lo demás se reparta, esa cadena de dependencias va una tarea tras otra.

El cociente $T_1 / T_\infty$ es el **paralelismo** (*parallelism*) del cálculo: el número promedio de tareas que se pueden ejecutar a la vez. Fija dos leyes para cualquier ejecución con $P$ procesadores: $T_P \ge T_1 / P$, la ley del trabajo, porque los $P$ procesadores no hacen más que $P$ unidades por paso, y $T_P \ge T_\infty$, la ley de la profundidad, porque ningún reparto acorta la cadena crítica. De ahí, $S_P = T_1 / T_P \le \min(P,\; T_1 / T_\infty)$.

El ejemplo clásico es sumar $n$ números. Uno tras otro, con una variable acumuladora, hay $n - 1$ sumas encadenadas: con $n = 16$, trabajo 15, profundidad 15, paralelismo 1. En árbol, se suman los números por pares, luego los resultados por pares, y así: trabajo 15 (los mismos 15 nodos), profundidad 4 (las 4 capas del árbol), paralelismo $15 / 4 = 3{,}75$. La suma es la misma y el grafo es otro: la forma de escribir el cálculo decide cuánto paralelismo tiene.

*Diagrama: **El grafo de dependencias de una suma de 16 números.** A la izquierda, en árbol: 8 sumas de pares en el nivel 1, 4 en el nivel 2, 2 en el nivel 3 y 1 en el nivel 4. Trabajo 15, profundidad 4, paralelismo 3,75. A la derecha, la misma suma uno tras otro: 15 sumas encadenadas, con trabajo 15, profundidad 15 y paralelismo 1. El trabajo es el número de nodos y la profundidad, el largo del camino más largo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-5))

Con $n$ números el árbol tiene trabajo $n - 1$ y profundidad $\lceil \log_2 n \rceil$: para $n = 1.024$, trabajo 1.023, profundidad 10 y paralelismo 102,3. Un cálculo con 1.023 tareas y solo 10 pasos de dependencia puede usar, en teoría, más de 100 procesadores. La profundidad de un algoritmo recursivo sale de las mismas recurrencias que el [capítulo 2 de Algoritmos](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html) usa para el tiempo, planteadas con el camino más largo.

Amdahl es un caso particular: una parte secuencial de costo $sT_1$ está en el camino crítico, así que $T_\infty \ge s T_1$ y el paralelismo es como mucho $1/s$. El modelo trabajo-profundidad dice algo más: aunque la parte «paralela» sea del 90 %, si está partida en solo 10 tareas iguales, el paralelismo está limitado por esas 10 piezas. Es el caso del filtro partido en 10 franjas: con lectura y escritura de costo 5 y 10 franjas de costo 9, el trabajo es 100, la profundidad $5 + 9 + 5 = 19$ y el paralelismo 5,26, mucho menos que el 10 de Amdahl con $s = 0{,}1$.

> **Laboratorio interactivo: Grafo de dependencias: dibuja un cálculo, el laboratorio mide el trabajo y la profundidad, y simula su ejecución con P procesadores**
>
> Elige un cálculo o escribe el tuyo, una tarea por línea («nombre costo: dependencias»). El laboratorio dibuja el grafo, resalta el camino crítico y calcula el trabajo, la profundidad y el paralelismo. Mueve $P$ y mira el diagrama de Gantt de la ejecución simulada. Prueba el filtro con 10 franjas y $P$ de 1 a 10 (con 4 procesadores, 37; con 8, 28), y la suma de 16 en árbol frente a la cadena.
>
> Trabajo T₁ = suma de los costos; profundidad T∞ = costo del camino más largo; paralelismo = T₁ / T∞. La ejecución simulada es voraz: ningún procesador queda ocioso si hay una tarea lista, y entre varias se elige la de más trabajo por delante. Brent: T_P ≤ T₁/P + T∞, y T_P ≥ máx(T₁/P, T∞).
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-lab-2

## El teorema de Brent y el paralelismo disponible

El trabajo y la profundidad dan cotas, pero ¿cuánto tarda de verdad una ejecución con $P$ procesadores? Depende de quién reparte las tareas, el **planificador** (*scheduler*). El resultado básico es sobre uno sencillo: el **planificador voraz** (*greedy scheduler*), que nunca deja un procesador ocioso mientras haya una tarea lista. El **teorema de Brent** (*Brent's theorem*, 1974; Graham ya había probado una forma equivalente en 1966) dice que cualquier ejecución voraz cumple

$$
\max\!\left(\frac{T_1}{P},\; T_\infty\right) \;\le\; T_P \;\le\; \frac{T_1}{P} + T_\infty
$$

La cota inferior es la ley del trabajo y la de la profundidad. La superior se demuestra contando los pasos de una ejecución con tareas de costo 1. Un **paso completo** es uno en que los $P$ procesadores están ocupados: no puede haber más de $T_1 / P$, porque cada uno hace $P$ unidades de trabajo. En un **paso incompleto** queda un procesador ocioso, y un planificador voraz solo lo deja así si ya se está ejecutando todo lo que estaba listo; entonces, ese paso acorta en uno la parte que falta del camino crítico, y no puede haber más de $T_\infty$. La suma de las dos cuentas es la cota.

Como $\max(a, b) \ge (a + b)/2$, la cota superior está a lo más al doble de la inferior: **cualquier planificador voraz está a un factor 2 del óptimo**. Y de ahí sale la consecuencia práctica. Si el paralelismo $T_1 / T_\infty$ es mucho mayor que $P$ (lo que la literatura llama *parallel slackness*, holgura de paralelismo), entonces $T_\infty$ es despreciable frente a $T_1 / P$ y $T_P \approx T_1 / P$: aceleración casi lineal. Si $P$ supera al paralelismo, sobran procesadores y manda $T_\infty$.

*Diagrama: **El teorema de Brent con la suma de 16 números en 4 procesadores.** Arriba, la ejecución voraz paso a paso: en el paso 1 se hacen las sumas s1 a s4; en el 2, s5 a s8; en el 3, t1 a t4; en el 4, solo u1 y u2 (dos procesadores ociosos, porque las sumas de arriba aún no tienen sus datos) y en el 5 solo v1. Dura 5 pasos. Abajo, las tres cantidades: cota inferior $\max(15/4, 4) = 4$, ejecución voraz 5 y cota de Brent $15/4 + 4 = 7{,}75$. Con la suma de 1.024 números y 4 procesadores: 255,75, 257 y 265,75.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-6))

Con la suma de 1.024 números y 4 procesadores, la cota de Brent es $1.023/4 + 10 = 265{,}75$ pasos, y la ejecución voraz tarda 257: una aceleración de $1.023 / 257 = 3{,}98$ sobre un máximo de 4. Con 16 procesadores, Brent garantiza un tiempo de a lo más $1.023/16 + 10 = 73{,}94$ pasos, una aceleración de al menos 13,8. Con 1.024 procesadores, de a lo más 11,0 pasos y una aceleración de al menos 93: el paralelismo de 102,3 ya es el límite. El planificador de verdad no es el voraz de los libros, pero sí se le acerca. El **robo de trabajo** (*work stealing*) del capítulo 5 logra, en promedio, un tiempo de $T_1 / P + O(T_\infty)$ con muy poca coordinación.

## Costos que las leyes no ven: crear hilos, sincronizar, comunicar y desbalancear la carga

Amdahl, Gustafson y Brent suponen que repartir es gratis. No lo es, y la distancia entre la aceleración que predicen y la que se mide sale de estos costos:

- **Crear y despertar hilos.** Lanzar un hilo cuesta tiempo. En el equipo de referencia, crear y unir un hilo POSIX vacío tardó unos 140 µs (134 a 147 en cinco series, con la biblioteca de hilos de MinGW, *Minimalist GNU for Windows*, en Windows 10; en Linux suele ser menos). Lo mide el programa `02-crear-hilos.c` de la carpeta `herramientas/programas` del curso. Si el trabajo total es de 1 ms, repartirlo en 8 hilos creados uno tras otro cuesta más en crearlos que en calcular. Por eso OpenMP mantiene un grupo de hilos ya creados y los reutiliza (capítulo 5), y por eso repartir un trabajo de pocos microsegundos entre hilos casi nunca conviene: la **granularidad** de las tareas tiene que ser grande frente al costo de repartirlas.
- **Sincronizar.** Las **barreras** (*barriers*), donde todos esperan al último, y los cerrojos (*locks*) serializan una parte del trabajo. Esa parte entra a la cuenta como secuencial, y crece con el número de hilos que compiten (los cerrojos están en el [capítulo 6 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)).
- **Comunicar.** Los datos tienen que viajar: entre cachés de los núcleos (la coherencia, capítulo 4), de la memoria principal al procesador (el ancho de banda de 34,1 GB/s se reparte entre todos los núcleos y se satura, capítulo 3) o entre máquinas (capítulo 11). En cuanto un programa calcula más rápido de lo que la memoria entrega, los hilos de más no ayudan, y el filtro con $r = 1$, con apenas 1,125 FLOP por byte movido, es el que primero chocaría con ese techo.
- **Desbalancear la carga** (*load imbalance*). El tiempo de un reparto es el del **más lento**. Con el filtro partido en 10 franjas iguales de costo 9 (más 5 de lectura y 5 de escritura), en 4 procesadores hacen falta 3 rondas, la última con solo 2 procesadores ocupados: el tiempo es 5 + 27 + 5 = 37, y no los 32,5 de un reparto perfecto, y la aceleración es 2,70 en lugar de los 3,08 de Amdahl. Con 8 procesadores son 2 rondas: 28 en lugar de 21,25, y 3,57 en lugar de 4,71. Los capítulos 5 y 7 repasan cómo repartir mejor, con planificación dinámica y robo de trabajo.

*Diagrama: **Un *fork-join* (bifurcar y unir) con cuatro hilos y lo que cuesta además del trabajo útil.** Diagrama de secuencia de arriba abajo, con el hilo principal y tres hilos más. ① El hilo principal lee la foto: parte secuencial. ② Crea los hilos, que no empiezan al mismo tiempo. ③ Cada hilo trabaja en su franja, pero el hilo 2 tiene más trabajo. ④ Los demás esperan en la barrera al más lento: desbalance. ⑤ Se combinan los resultados, lo que cuesta sincronizar y comunicar. ⑥ El hilo principal escribe la foto: otra parte secuencial. A la derecha, el nombre de cada fase; solo la franja es trabajo útil.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html#02-diagrama-7))

Todo esto se puede meter en la fórmula de Amdahl con un término más. Si coordinar cuesta una fracción $c$ del tiempo por cada procesador extra, la aceleración es

$$
S_P = \frac{1}{s + \dfrac{1 - s}{P} + c\,(P - 1)}
$$

El tercer término crece con $P$, y la aceleración sube, llega a un máximo y **baja**: más procesadores hacen el programa más lento. Con $s = 0{,}1$ y $c = 0{,}5\,\%$, el máximo está alrededor de $P = 13$, y el laboratorio de Amdahl y Gustafson te deja ver cómo cambia con $c$. Es lo que se mide en la vida real cuando un programa con pocos datos se corre con demasiados hilos. Las leyes dan el techo; los costos, la distancia al techo; y el resto del curso (la jerarquía de memoria, la coherencia, el reparto y la GPU, *Graphics Processing Unit*) se ocupa de acercarse a él.

## La idea clave

La **aceleración** $S_P = T_1 / T_P$ y la **eficiencia** $E_P = S_P / P$ miden cuánto se gana. La **ley de Amdahl** da un techo $1/s$ para un problema fijo: con $s = 0{,}1$, 4,71 con 8 procesadores y 10 como límite. La **ley de Gustafson** pregunta otra cosa, cuánto más grande puede ser el problema, y da $s' + (1 - s')P$: 7,30 con 8. Son el **escalado fuerte** y el **débil**. El **modelo de trabajo y profundidad** mide un cálculo por su trabajo $T_1$ y su camino crítico $T_\infty$; el **teorema de Brent** garantiza $T_P \le T_1/P + T_\infty$ para un planificador voraz, y el paralelismo $T_1/T_\infty$ dice cuántos procesadores se pueden usar bien: 102,3 en una suma de 1.024 números. Lo que no se paraleliza decide el techo y la profundidad decide cuánto paralelismo existe; crear hilos, sincronizar, comunicar y desbalancear la carga explican la distancia entre el techo y lo que se mide.

## Pruébate

### Pruébate

- **Un programa tarda 160 ms con 1 hilo y 50 ms con 4. ¿Cuáles son su aceleración y su eficiencia?**
  Respuesta: $S = 160/50 = 3{,}2$ y $E = 3{,}2/4 = 80\,\%$.
- **Según Amdahl, ¿cuál es el máximo de aceleración si el 20 % del programa es secuencial? ¿Y con 4 procesadores?**
  Respuesta: El techo es $1/0{,}2 = 5$. Con 4 procesadores: $1/(0{,}2 + 0{,}8/4) = 2{,}5$.
- **Según Gustafson, ¿qué aceleración escalada da $s' = 0{,}05$ con 16 procesadores?**
  Respuesta: $0{,}05 + 0{,}95 \times 16 = 15{,}25$.
- **Con 8 hilos mides una aceleración de 5. ¿Qué fracción secuencial aparente da la métrica de Karp y Flatt?**
  Respuesta: $e = (1/5 - 1/8)/(1 - 1/8) = 0{,}075/0{,}875 \approx 8{,}6\,\%$.
- **Para sumar 64 números en árbol, ¿cuáles son el trabajo, la profundidad y el paralelismo? ¿Y la cota de Brent con 8 procesadores?**
  Respuesta: Trabajo 63, profundidad 6, paralelismo $63/6 = 10{,}5$. Brent: $63/8 + 6 = 13{,}875$ pasos como máximo.
- **¿Por qué no se puede esperar más de 4 de aceleración con 4 procesadores en un cálculo con $T_1 = 100$ y $T_\infty = 50$?**
  Respuesta: Porque tampoco se puede pasar de $T_1/T_\infty = 2$: la profundidad, 50, acota $T_P \ge 50$ y la aceleración, a $100/50 = 2$ con cualquier número de procesadores.
- **¿Qué diferencia hay entre escalado fuerte y débil, y cuál mide la tabla del filtro con hilos POSIX?**
  Respuesta: En el fuerte el problema es fijo y se aumenta $P$; en el débil el problema crece con $P$. La tabla del filtro es escalado fuerte: la misma foto con 1 a 8 hilos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el artículo de Hill y Marty de 2008, «Amdahl's Law in the Multicore Era», sobre mezclar núcleos grandes y pequeños en un chip?
   Pista: busca «Hill Marty Amdahl multicore era asymmetric».
2. ¿Qué es la función de isoeficiencia (*isoefficiency*) y para qué sirve al estudiar la escalabilidad de un algoritmo?
   Pista: busca «Grama Gupta Kumar isoefficiency function».
3. ¿Por qué decidir el orden óptimo de ejecución de un DAG en $P$ procesadores es un problema computacionalmente difícil, mientras que el planificador voraz es tan simple?
   Pista: busca «multiprocessor scheduling complexity Graham list scheduling».
4. ¿Cómo mide una herramienta como Cilkview el trabajo y la profundidad de un programa real, sin dibujar el grafo?
   Pista: busca «Cilkview scalability analyzer work span».
5. ¿Qué plantean Woo y Lee en su extensión de la ley de Amdahl a la energía?
   Pista: busca «Extending Amdahl's Law for Energy-Efficient Computing in the Many-Core Era».

## Para saber más

### Para saber más

- [Ley de Amdahl](https://en.wikipedia.org/wiki/Amdahl%27s_law) · la fórmula, sus suposiciones y sus extensiones, con referencias al artículo de 1967, en inglés
- [Reevaluating Amdahl's Law](http://johngustafson.net/pubs/pub13/amdahl.htm) · el artículo original de Gustafson, publicado por su autor, en inglés
- [Ley de Gustafson](https://en.wikipedia.org/wiki/Gustafson%27s_law) · la fórmula y su relación con la de Amdahl, en inglés
- [Métrica de Karp y Flatt](https://en.wikipedia.org/wiki/Karp%E2%80%93Flatt_metric) · cómo estimar la fracción secuencial a partir de tiempos medidos, en inglés
- [Análisis de algoritmos paralelos](https://en.wikipedia.org/wiki/Analysis_of_parallel_algorithms) · trabajo, profundidad y el teorema de Brent, en inglés
- [Performance Engineering of Software Systems (MIT 6.172)](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/) · un curso abierto con clases sobre el análisis de algoritmos multihilo, en inglés
