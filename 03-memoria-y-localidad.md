---
titulo: "La jerarquía de memoria y el modelo *roofline*"
curso: "Computación paralela y GPU"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La jerarquía de memoria y el modelo *roofline*

*Una multiplicación de matrices de 1024 × 1024 tarda 1,9 segundos escrita como en el libro y 0,098 segundos con los mismos tres bucles en otro orden: 20 veces menos, con un solo hilo y sin cambiar ni una operación. Este capítulo explica por qué. Casi todo programa espera a la memoria, y el modelo *roofline* convierte esa espera en un dibujo: cuántas operaciones hace el programa por cada byte que mueve, y qué techo lo limita. Antes de repartir el trabajo entre núcleos hay que mover menos memoria.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html.

El material de Computación está en proceso de curado: puede tener errores.

## Latencia y ancho de banda de cada nivel: registros, cachés, RAM (cómo funciona la caché está en Arquitectura del computador)

El capítulo anterior terminó con el límite de Amdahl: lo que no se paraleliza decide el techo. Hay otro techo, más antiguo y casi siempre más bajo, que no depende de cuántos núcleos haya: la **memoria** principal, la RAM (*random-access memory*, memoria de acceso aleatorio). El filtro del curso, en un hilo, hace 1,05 GFLOP/s (miles de millones de operaciones de punto flotante por segundo, *floating-point operations per second*) en un procesador capaz de 435. No le faltan núcleos; le falta tener los datos cerca cuando los necesita.

Aquí se usa la jerarquía de memoria como una herramienta de programador. Cómo está construida (líneas, vías, políticas de reemplazo, las tres C de los fallos) ya está contado en [Jerarquía de memoria](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) y en [La caché por dentro](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html), y no se repite. De allí hacen falta tres ideas: la caché guarda **líneas** de 64 bytes, no datos sueltos; cada nivel es más grande y más lento que el anterior; y lo que no está en un nivel se busca en el siguiente.

> **Imagínalo así.** Un cocinero trabaja en una cocina con cuatro lugares donde puede tener los ingredientes. En la **mano** cabe un solo ingrediente y no cuesta nada usarlo. En la **tabla de cortar** caben unos pocos y llegar a ellos toma un segundo. En el **refrigerador** de la cocina caben muchos y hay que dar unos pasos. En el **almacén**, a dos cuadras, cabe todo, pero cada viaje toma minutos, y para no hacer un viaje por cada zanahoria se trae una caja entera. Un cocinero rápido no es el que corta más rápido: es el que casi nunca va al almacén.

En el equipo de referencia (el Core i7-6700 del curso) la escalera tiene estas medidas. Las latencias vienen de las mediciones publicadas para ese procesador, a 4 GHz; los anchos de banda, del programa `03-niveles.c` del curso, que lee un arreglo de cada tamaño con un bucle escalar (sin vectores) y un solo hilo, así que no son el máximo de cada nivel:

| Nivel | Tamaño | Latencia de un acceso | Lectura escalar secuencial, un hilo |
|---|---|---|---|
| Registros | 16 vectores de 32 B | 1 ciclo (≈ 0,25 ns) | (el cálculo mismo) |
| Caché L1 de datos | 32 KiB por núcleo | 1 ns | ≈ 31 GB/s |
| Caché L2 | 256 KiB por núcleo | 3 ns | ≈ 29 GB/s |
| Caché L3 | 8 MiB compartida | 10,5 ns | ≈ 19 GB/s |
| Memoria RAM (DDR4-2133, dos canales) | 16 GiB | 61,5 ns | ≈ 17 GB/s (pico del chip: 34,1 GB/s) |

*Diagrama: **La escalera de memoria del equipo de referencia.** Cada fila es un nivel; la barra, su latencia en escala logarítmica (de 0,25 ns a 61,5 ns), y a la derecha el ancho de banda de lectura secuencial escalar medido con un hilo. Entre la L1 y la RAM hay un factor de 60 en latencia y de menos de 2 en ancho de banda de un solo hilo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-1))

Dos magnitudes distintas se esconden en la tabla, y conviene no confundirlas. La **latencia** (*latency*) es cuánto tarda en llegar el primer dato de un pedido; el **ancho de banda** (*bandwidth*) es cuántos bytes por segundo llegan una vez que el flujo está corriendo. Son como una tubería: la latencia es el tiempo que tarda la primera gota desde la llave hasta el vaso, y el ancho de banda son los litros por segundo cuando el agua ya corre.

Los dos se unen en la **ley de Little** (*Little's law*): para mantener un flujo de $B$ bytes por segundo con una latencia $L$, hay que tener siempre en vuelo $B \times L$ bytes. Para exprimir los 34,1 GB/s de la RAM con 61,5 ns de latencia:

$$
34{,}1\ \text{GB/s} \times 61{,}5\ \text{ns} \approx 2.100\ \text{B} \approx 33\ \text{líneas de 64 B pedidas a la vez}
$$

Un solo núcleo no puede tener tantos pedidos pendientes (tiene del orden de diez a veinte búferes para fallos pendientes), y por eso mide 17 GB/s en la tabla y no 34. Medido en la otra dirección: 17 GB/s × 61,5 ns son unas 16 líneas en vuelo. Por eso repartir el trabajo entre núcleos sube el ancho de banda total, y la latencia, que no se puede acortar, se *esconde* con paralelismo: tener muchos pedidos en vuelo a la vez es lo que hacen los precargadores, la ejecución fuera de orden, los hilos SMT (*simultaneous multithreading*, dos hilos por núcleo) y, a lo grande, la GPU (*graphics processing unit*, unidad de procesamiento gráfico) del capítulo 8.

Para medir la latencia sin que el procesador se adelante se usa una lista circular en orden aleatorio: cada dato dice cuál es el siguiente, así que no se puede pedir el próximo hasta que llegue el actual.

```
for (size_t i = 0; i < pasos; i++)
    p = lista[p];          /* cada acceso depende del anterior */
```

Con la lista de 16 KiB cada paso cuesta 1,4 ns (medido; la latencia publicada es 1 ns), que es la L1; con 256 MiB, unos 109 ns, que es la RAM más la traducción de direcciones de una lista aleatoria (la latencia de 61,5 ns de la tabla es la publicada, sin ese costo). La conclusión práctica es una sola: **un acceso a la RAM cuesta más de cien veces lo que una suma**, y el hardware se las arregla para que casi nunca se note, siempre que el programa colabore.

## Localidad temporal y espacial; recorrer una matriz por filas o por columnas

La colaboración del programa tiene nombre: **localidad** (*locality*). Hay dos clases, y las dos las aprovecha la caché sin que se lo pidan.

La **localidad temporal** (*temporal locality*) es usar de nuevo un dato que se usó hace poco: el dato sigue en la caché. La **localidad espacial** (*spatial locality*) es usar un dato vecino de uno que se usó hace poco: llegó en la misma línea. Una caché de líneas de 64 bytes trae 16 `float` por cada fallo; si el programa usa los 16, pagó una latencia por 16 datos.

> **Imagínalo así.** Una biblioteca presta los libros en cajas de 16. Si vas por un libro de historia y la caja trae otros 15 de historia, y los necesitas, hiciste un viaje por 16. Si necesitas uno solo de cada caja, hiciste 16 viajes por 16 libros y tiraste a la basura el 94 % de lo que cargaste. La localidad espacial es pedir libros que estén en la misma caja; la temporal, no devolverlos mientras sigas con el tema.

El ejemplo más claro es recorrer una matriz. En C las matrices se guardan **por filas** (*row-major*): `A[i*n + j]` y `A[i*n + j + 1]` son vecinos en memoria. Sumar todos los elementos puede hacerse en dos órdenes:

```
for (int i = 0; i < n; i++)          /* por filas: el bucle interno recorre j */
    for (int j = 0; j < n; j++)
        suma += m[i*n + j];

for (int j = 0; j < n; j++)          /* por columnas: el bucle interno recorre i */
    for (int i = 0; i < n; i++)
        suma += m[i*n + j];
```

Hacen exactamente las mismas 16,7 millones de sumas con una matriz de 4096 × 4096 `float` (64 MiB). Medido en el equipo de referencia, la primera tarda **21,5 ms** y la segunda **196,6 ms**: 9,1 veces más.

*Diagrama: **Filas contra columnas.** Una cuadrícula de `float` con la línea de caché de 64 bytes marcada cada 16 elementos. Arriba, por filas: el primer acceso trae una línea y los 15 siguientes aciertan. Abajo, por columnas: cada acceso cae en otra fila, es decir, en otra línea, y de cada línea de 64 bytes se usan 4. Debajo, la medición: 21,5 ms frente a 196,6 ms.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-2))

¿Por qué 9,1 veces y no 16? Porque el hardware ayuda a ambos recorridos (el precargador (*prefetcher*) de la caché detecta saltos regulares y pide líneas por adelantado), y porque el procesador esconde parte de la latencia. Pero hay un detalle peor, propio de las matrices cuyo ancho es una potencia de dos: las filas están separadas 4096 × 4 = 16 KiB, así que todos los elementos de una columna caen en **el mismo conjunto** de la L1 (que tiene 64 conjuntos de 8 vías), y solo pueden vivir 8 líneas a la vez: es el fallo de conflicto de las tres C. Agregar 16 `float` de relleno al final de cada fila baja el recorrido por columnas de 176 a 127 ms en otra corrida; el resto es la línea desperdiciada.

El mismo efecto es el que separa las dos primeras versiones de la multiplicación de matrices. En `matmul_ijk` el bucle interno recorre `k`: `A[i][k]` avanza por la fila (bien) y `B[k][j]` salta `n` `float` en cada paso (mal: recorre una columna). En `matmul_ikj` se intercambian los dos bucles de adentro y el bucle interno recorre `j`: `B[k][j]` y `C[i][j]` avanzan por filas, y `A[i][k]` es constante y se queda en un registro.

```
/* ijk: la versión de libro */                   /* ikj: mismo cálculo, otro orden */
for (i...) for (j...) {                          for (i...) for (k...) {
    suma = 0;                                        a = A[i*n + k];
    for (k...)                                       for (j...)
        suma += A[i*n+k] * B[k*n+j];                     C[i*n+j] += a * B[k*n+j];
    C[i*n+j] = suma; }                           }
```

Contando fallos de caché por cada vuelta del bucle interno, con líneas de 16 `float`:

| Orden | `A` | `B` | `C` | Fallos por vuelta |
|---|---|---|---|---|
| `ijk` | 1/16 (fila) | 1 (columna) | 0 (registro) | ≈ 1,06 |
| `ikj` | 0 (registro) | 1/16 (fila) | 1/16 (fila) | 0,125 |
| `jki` | 1 (columna) | 0 (registro) | 1 (columna) | 2 |

Con n = 1024 y un hilo, `ijk` rinde **1,1 GFLOP/s (1,93 s)** e `ikj` **21,9 GFLOP/s (0,098 s)**: veinte veces más rápida solo por el orden de los bucles. Si además se le prohíbe al compilador vectorizar (`-fno-vectorize`), `ikj` baja a 4,1 GFLOP/s: de ese factor de 20, unas 3,7 veces son del orden y 5,3 de las instrucciones vectoriales (capítulo 6). Y el compilador no suele cambiar el orden solo: con `float`, reordenar las sumas cambia los redondeos, y por omisión no se arriesga.

## Bloques (*tiling*): reordenar el cálculo para que quepa en la caché

El orden `ikj` arregló la localidad espacial, pero deja un problema de localidad temporal. Para calcular una fila de `C`, recorre **toda** `B` (4 MiB con n = 1024); para la fila siguiente, la recorre otra vez. Si `B` no cabe en la caché, cada pasada la trae de nuevo desde abajo: la caché no sirve para reutilizar, solo para amortiguar.

La solución se llama **bloques** o **teselas** (*tiling*, *blocking*): partir el cálculo en trozos de $b \times b$ y terminar todo lo que se pueda hacer con un trozo antes de pasar al siguiente. Es la misma idea de quien estudia con una mesa pequeña: no pone los tres libros completos, trabaja un capítulo de cada uno hasta terminarlo y solo entonces cambia. La mesa es la caché: importa cuántas veces se usa lo que se trajo antes de devolverlo.

Para la multiplicación, cada matriz se parte en bloques y se calcula un bloque de `C` a la vez, sumando los productos de los bloques de `A` y `B` que le corresponden:

```
for (int ii = 0; ii < n; ii += b)            /* bloque de filas de C y A    */
  for (int kk = 0; kk < n; kk += b)          /* bloque de la dimensión común */
    for (int jj = 0; jj < n; jj += b)        /* bloque de columnas de C y B  */
      for (int i = ii; i < ii + b; i++)      /* las tres teselas de b × b */
        for (int k = kk; k < kk + b; k++) {
            float a = A[i*n + k];
            for (int j = jj; j < jj + b; j++)
                C[i*n + j] += a * B[k*n + j];
        }
```

Los tres bucles de afuera eligen tres bloques de $b \times b$ (uno de `A`, uno de `B`, uno de `C`); los tres de adentro son la multiplicación `ikj` de siempre, pero sobre ellos. Si los tres caben en la caché, durante los $b^3$ productos del bloque no hay un solo fallo, salvo el primero de cada línea.

*Diagrama: **Una multiplicación por bloques.** Tres matrices divididas en teselas. En rojo, el bloque de C que se está calculando y que se queda en la caché; en verde, el bloque de A de la franja de filas; en azul, el bloque de B de la franja de columnas. Al avanzar `kk` cambian los bloques de A y B y el de C acumula. Debajo, el tamaño: con b = 64, cada bloque son 16 KiB y los tres, 48 KiB.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-3))

La regla para elegir $b$ es que los tres bloques quepan en el nivel de caché que se quiere aprovechar: $3 \times b^2 \times 4\ \text{B} \le M$, es decir, $b \le \sqrt{M/12}$. Para la L1 de 32 KiB, $b \le 52$; para la L2 de 256 KiB, $b \le 147$. En el equipo de referencia:

| Bloque `b` | Tres bloques | Cabe en | Usos de cada dato traído |
|---|---|---|---|
| 16 | 3 KiB | L1 | 16 |
| 32 | 12 KiB | L1 | 32 |
| 64 | 48 KiB | L2 (no en L1) | 64 |
| 128 | 192 KiB | L2 | 128 |

El tráfico hacia el nivel de abajo baja de $n^3$ `float` (lo que mueve `ikj` al releer `B` en cada fila de `A`) a $2n^3/b$ más $n^2$ de `C`. Con b = 64 es 32 veces menos. Que no se pueda hacer mucho mejor lo demostraron Hong y Kung en 1981: cualquier forma de multiplicar matrices con una memoria rápida de $M$ palabras mueve al menos del orden de $n^3/\sqrt{M}$ palabras, y los bloques lo alcanzan. Los bloques no son un truco: son lo mejor posible, salvo constantes.

El mismo recurso sirve en cualquier cálculo con reutilización: la transposición, el filtro del curso (tiras de filas con sus vecinas, el *halo*) o un recorrido de grafos. Y si no se quiere elegir $b$, la recursión lo hace sola: un algoritmo que parte la matriz por la mitad hasta que cabe, sin conocer el tamaño de la caché, se llama **independiente de la caché** (*cache-oblivious*), y se relaciona con [Divide y vencerás](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html), de Algoritmos.

> **Laboratorio interactivo: Simulador de caché: recorre una matriz en distintos órdenes y mira aciertos, fallos y tiempo**
>
> Elige «Multiplicar matrices» con n = 128: la `ijk` falla en la L1 el 50,6 % de los accesos; la `ikj`, el 2,1 %; los bloques de 32, el 0,2 %. Pasa a la caché reducida y mira cómo se separan los tiempos. Después cambia a «Sumar una matriz» y compara filas con columnas, y a la transposición para ver el efecto de los bloques con una matriz de 256 × 256.
>
> Cada acceso del programa (un `float` de 4 bytes) se busca en una L1, una L2 y una L3 de líneas de 64 bytes con reemplazo LRU, y se le cobra la latencia del nivel donde acierta: 0,3 ns la L1 (una vez solapada con el cálculo), 3 ns la L2, 10,5 ns la L3 y 61,5 ns la RAM. El tiempo es una cota pesimista porque no modela los precargadores ni los fallos solapados. El bloque `b` solo cuenta en la transposición y la multiplicación por bloques.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-lab-1

## Intensidad aritmética: operaciones por byte movido

Hasta aquí se contó el desempeño en tiempo. Falta una medida que diga **cuánta memoria necesita un algoritmo por cada operación**, independiente de la máquina. Es la **intensidad aritmética** (*arithmetic intensity*): operaciones de punto flotante (FLOP) por byte movido entre la memoria y el procesador.

$$
I = \frac{\text{FLOP}}{\text{bytes movidos}}
$$

> **Imagínalo así.** Dos cocinas con el mismo almacén lejano. En la ensalada, cada ingrediente que se trae se corta una vez y se sirve: se pasa más tiempo en el camino que en la tabla. En un guiso de seis horas, con la misma bolsa se trabaja toda la tarde: lo que cuenta es la hornilla. La intensidad es cuánto se cocina por cada viaje.

Se calcula sobre el caso ideal: cada dato necesario se trae una vez y cada resultado se escribe una vez, con una caché que no se equivoca.

- **El filtro.** Por cada píxel, ideal: 4 B leídos y 4 B escritos, 8 B en total, y $(2r+1)^2$ FLOP. Con el radio por omisión (r = 4, ventana de 81 píxeles) son 81 FLOP por 8 B: **10,125 FLOP/B**. Crece con el radio porque la misma foto se usa para más cuentas: r = 1, 1,125; r = 2, 3,125; r = 8, 36,125.
- **La multiplicación de matrices.** $2n^3$ FLOP sobre tres matrices de $n^2$ `float` (12 $n^2$ bytes, si se leen `A` y `B` y se escribe `C` una vez): $I = 2n^3/(12n^2) = n/6$. Con n = 1024, **170,7 FLOP/B**. Crece con $n$: cada dato de `A` participa en $n$ productos.
- **Una suma de vectores** `y[i] += a * x[i]`: 2 FLOP por 12 B (leer `x`, leer `y`, escribir `y`): 0,167 FLOP/B. Nunca habrá un tamaño ni un orden que la haga limitada por cómputo.

*Diagrama: **Intensidad aritmética, en escala logarítmica.** Una barra por caso, desde la `ijk` efectiva (0,03 FLOP/B) hasta la multiplicación ideal (170,7). La línea punteada es el quiebre del equipo de referencia: 12,75 FLOP/B. El filtro con r = 4 está a la izquierda, por muy poco; con r = 8, a la derecha.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-4))

La intensidad es una propiedad del **algoritmo y de cómo se ejecuta**. Aquí hay dos valores por programa. La intensidad *ideal* es la de arriba. La *efectiva* es la que sale de contar lo que de verdad viaja. En `matmul_ijk`, cada acceso a `B[k][j]` trae una línea de 64 B para usar 4: el tráfico es 16 veces lo ideal, y por cada 2 FLOP viajan unos 64 B, es decir, 0,031 FLOP/B. Se comporta como un programa de intensidad bajísima aunque el algoritmo sea de 170,7 FLOP/B. Los bloques y el cambio de orden no cambian el algoritmo: acercan la intensidad efectiva a la ideal.

También depende de *cuál* nivel se mira: un programa puede ser de intensidad alta frente a la RAM (los bloques caben en la L3) y baja frente a la L1. El modelo que sigue usa una sola, la del nivel que sea el cuello de botella.

## El modelo *roofline*: el techo de cómputo y el de memoria

Un procesador tiene dos límites de velocidad independientes. Puede hacer a lo sumo $P$ operaciones por segundo (el **pico de cómputo**, *peak performance*), y puede mover a lo sumo $BW$ bytes por segundo desde la memoria (el **ancho de banda**). Un programa con intensidad $I$ no puede ir más rápido que ninguno de los dos:

$$
\text{rendimiento alcanzable} \le \min\left(P,\ I \times BW\right)
$$

Esa es la idea del **modelo *roofline*** (*roofline model*, «modelo del techo»), de Samuel Williams, Andrew Waterman y David Patterson (2009). Dibujado en una gráfica con la intensidad en el eje horizontal y los GFLOP/s en el vertical, ambos en escala logarítmica, el límite tiene forma de techo de una casa: una **pendiente** (la memoria, a la izquierda) que sube hasta un **punto de quiebre** (*ridge point*) y luego un **techo plano** (el cómputo, a la derecha).

El punto de quiebre es $P / BW$, el *balance* de la máquina. En el equipo de referencia:

- Pico del chip en punto flotante de 32 bits (FP32, *single precision*, precisión simple): 4 núcleos × 108,8 GFLOP/s = **435,2 GFLOP/s** (a 3,4 GHz: 2 unidades FMA, *fused multiply-add*, multiplicación y suma fusionadas, de 256 bits por núcleo: 32 FLOP por ciclo).
- Ancho de banda de la RAM: DDR4-2133 de dos canales, **34,1 GB/s**.
- Quiebre: 435,2 / 34,1 = **12,75 FLOP/B**. Un programa necesita 12,75 operaciones por byte, o unas 51 por cada `float` traído, para que el cuello de botella sea la aritmética y no la memoria.

*Diagrama: **El *roofline* del equipo de referencia con los puntos medidos.** Escalas logarítmicas. La pendiente es la memoria (34,1 GB/s). Los tres techos de cómputo son el chip entero con AVX2 (435,2), un núcleo con AVX2 (108,8) y un núcleo sin vectores (13,6). La línea punteada oscura es lo que sostiene un solo núcleo de la RAM (16,6 GB/s). Los círculos son las mediciones del capítulo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-5))

Se pueden poner techos intermedios, uno por cada cosa que el programa no aprovecha: sin SIMD (*single instruction, multiple data*, una instrucción sobre varios datos; 13,6 por núcleo en vez de 108,8), con un solo núcleo (la mitad de la pendiente de memoria: 16,6 GB/s medidos para un núcleo). Esa es la forma en que el modelo da una dirección: se mira de qué techo cuelga el punto y se ataca ese.

El filtro con r = 4 tiene intensidad 10,125, justo a la izquierda del quiebre (12,75): limitado por memoria, con cota de $10{,}125 \times 34{,}1 = 345$ GFLOP/s, es decir, 167,96 MFLOP en **0,486 ms** con los cuatro núcleos. Medido: **160 ms**, 1,05 GFLOP/s, un hilo. El punto está a unas **300 veces** de su techo. El *roofline* no dice cómo cerrar esa brecha, pero dice dónde está. Unas 32 veces están en los dos techos de abajo: 8 por los vectores y 4 por los núcleos ([capítulo 5](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html)). Pero el compilador no vectoriza este bucle: primero, la suma de `float` en `suma` no se puede reordenar sin `-ffast-math`; después, el índice que sale de `limitar` no avanza de uno en uno ([capítulo 6](https://aaramirez.github.io/computacion-paralela/06-simd.html)). Además, el bucle rinde unas 13 veces menos que el techo escalar de un núcleo, 13,6 GFLOP/s. Con r = 8, la cota sube a 1,377 ms (limitado por cómputo, intensidad 36,1), y el programa, en un hilo, a 642 ms.

La multiplicación de matrices ideal está lejos, a la derecha (170,7): limitada por cómputo si se reutilizan los datos. Medida: `ijk`, a 1,1 GFLOP/s, parece una intensidad de 0,03; `ikj` y los bloques suben hacia la derecha, y NumPy (la biblioteca de cálculo numérico de Python, que por dentro llama a OpenBLAS, una implementación de BLAS, *basic linear algebra subprograms*, las rutinas estándar de álgebra lineal: 183 GFLOP/s con 8 hilos y AVX2, el 42 % del pico) casi llega al techo. De la versión de libro a la biblioteca hay un factor de unas 165 veces.

> **Laboratorio interactivo: El *roofline* interactivo: ubica el filtro y la multiplicación de matrices, cambia el tamaño del bloque y mira moverse el punto**
>
> Con el filtro, mueve el radio de 1 a 8 y mira cruzar el quiebre: r = 4 queda en la zona de memoria y r = 8 en la de cómputo, y el punto medido se queda en 1 GFLOP/s. Con la multiplicación por bloques, cambia b de 8 a 1024 y mira cómo la intensidad pasa de 2,0 a 170,7 FLOP/B. Cambia el techo de cómputo a «1 núcleo» y mira dónde queda ahora el quiebre.
>
> El punto grande es el programa elegido en su intensidad aritmética ideal (leer y escribir cada dato una vez; con bloques, `n·b / (2·(2n + b))` FLOP/B respecto del nivel donde no caben los bloques). El punto vacío sobre la misma vertical es el rendimiento medido con un hilo en el equipo de referencia (Clang 20, `-O2`), cuando existe. Los puntos pequeños son las demás mediciones. La versión `ijk` se dibuja a 0,031 FLOP/B porque trae una línea de 64 bytes por cada 4 que usa.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-lab-2

## La multiplicación de matrices por bloques: primera aceleración sin un solo hilo nuevo

Las mediciones del equipo de referencia, leídas con el modelo, son todas con un solo hilo, Clang 20, `-O2`, mejor de cinco corridas:

| Versión (n = 1024) | GFLOP/s | Tiempo | Frente a `ijk` |
|---|---|---|---|
| `ijk` | 1,1 | 1,93 s | 1 × |
| `ikj` sin vectorizar | 4,1 | 0,52 s | 3,7 × |
| `ikj` | 21,9 | 0,098 s | 20 × |
| bloques, b = 32 | 14,3 | 0,150 s | 13 × |
| bloques, b = 64 | 17,6 | 0,122 s | 16 × |
| bloques, b = 128 | 17,2 | 0,125 s | 16 × |
| NumPy (OpenBLAS, 8 hilos) | 183 | 0,012 s | 166 × |

*Diagrama: **La multiplicación de matrices medida.** Barras horizontales de GFLOP/s en el equipo de referencia: arriba, con n = 1024; abajo, con n = 2048. Con 1024, `ikj` le gana a los bloques; con 2048, los bloques le ganan a `ikj`. NumPy usa 8 hilos y las demás, uno.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html#03-diagrama-6))

Hay una sorpresa, y es la lección honesta del capítulo: **con n = 1024 los bloques no le ganan a `ikj`**. 17,6 contra 21,9. Con n = 2048 sí: `ikj` baja a **7,8 GFLOP/s** y los bloques de 64 a **13,8**. El *roofline* lo explica.

- Con n = 1024, `B` ocupa 4 MiB, y la L3 es de 8 MiB. Las pasadas de `ikj` sobre `B` vienen de la L3, no de la RAM. A 21,9 GFLOP/s, con 0,5 FLOP/B de `B`, el núcleo consume 43,8 GB/s: supera la pendiente de la RAM (34,1), así que no puede venir solo de la RAM. En el dibujo, el punto de `ikj` queda **por encima** de la pendiente. La L3 ya hacía de bloque gigante. Que la tabla de arriba dé solo 19 GB/s para la L3 no contradice la cuenta: aquella es una lectura escalar de un hilo, y la L3 con vectores y precarga entrega más.
- Con n = 2048, `B` ocupa 16 MiB y no cabe en la L3. Las pasadas vienen de la RAM: 7,8 GFLOP/s a 0,5 FLOP/B son 15,6 GB/s, y es justo lo que un solo núcleo logra sacarle a la RAM (16,6 GB/s medidos). `ikj` está pegada al techo de memoria de un núcleo, y no puede ir más rápido.
- Los bloques de 64 mueven $n^3/32$ `float` en vez de $n^3$ y quedan limitados por la velocidad del propio bucle (13,8 a 17,6 GFLOP/s), no por la memoria. Por eso casi no cambian con $n$.
- Con n = 1024 los bloques *pierden* un poco por sus costos propios: bucles de $b$ vueltas y el bloque de `C` leído y escrito en cada paso de `kk`.

El *tiling* paga **cuando los datos no caben**. Y no cabe casi siempre: las matrices del aprendizaje profundo son mucho mayores que 2048 × 2048. Esta es la primera aceleración del curso sin un solo hilo nuevo: de la `ijk` a la `ikj` hay un factor 20, y es solo el orden de los bucles. Falta mucho: `ikj` rinde el 20 % de un núcleo y el 5 % del chip. Lo demás lo traen los capítulos siguientes: los 4 núcleos (capítulo 5), los vectores (capítulo 6) y los bloques pequeños en registros (capítulo 10, en la GPU). Las bibliotecas de BLAS como OpenBLAS o BLIS (otra implementación abierta) hacen todo eso a la vez: bloques para la L2 y la L3, y dentro, un núcleo de cálculo de unos pocos registros escrito a mano.

## Contadores de hardware y perfiladores

Todo lo anterior se razonó o se midió con un reloj. Los procesadores traen además **contadores de hardware** (*hardware performance counters*): registros que cuentan, sin costo, eventos como ciclos, instrucciones retiradas, aciertos y fallos de caché o predicciones de salto erradas. Son el odómetro del viaje: sirven para comprobar por qué un programa es lento y no solo cuánto.

Hay dos formas de usarlos. En el **conteo** (*counting*) se mira el total del programa: `perf stat` en Linux cuenta eventos y da razones como las instrucciones por ciclo (IPC, *instructions per cycle*) y la proporción de fallos. En el **muestreo** (*sampling*), el contador interrumpe cada cierto número de eventos y anota en qué línea ocurrió, y así se sabe qué bucle produce los fallos (`perf record` y `perf report` en Linux; Instruments en macOS; VTune y uProf en Windows).

### Práctica (en la terminal): Cuenta los fallos de caché de la multiplicación de matrices en sus tres órdenes

Vas a guardar un programa de C de unas 40 líneas con las tres versiones de la multiplicación y a contar los fallos de caché de cada una. Guárdalo como `matmul.c` y compílalo con GCC (*GNU Compiler Collection*) o Clang. Solo reserva memoria, hace cuentas y escribe una línea; no toca archivos (salvo la carpeta de resultados que crea VTune en Windows).

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

static double ahora(void) { struct timespec t; timespec_get(&t, TIME_UTC); return t.tv_sec + t.tv_nsec * 1e-9; }

void matmul_ijk(int n, const float *A, const float *B, float *C) {
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) {
        float s = 0; for (int k = 0; k < n; k++) s += A[i*n+k] * B[k*n+j]; C[i*n+j] = s; }
}
void matmul_ikj(int n, const float *A, const float *B, float *C) {
    memset(C, 0, sizeof(float) * n * n);
    for (int i = 0; i < n; i++) for (int k = 0; k < n; k++) {
        float a = A[i*n+k]; for (int j = 0; j < n; j++) C[i*n+j] += a * B[k*n+j]; }
}
void matmul_bloques(int n, int b, const float *A, const float *B, float *C) {
    memset(C, 0, sizeof(float) * n * n);
    for (int ii = 0; ii < n; ii += b) for (int kk = 0; kk < n; kk += b) for (int jj = 0; jj < n; jj += b)
        for (int i = ii; i < ii + b; i++) for (int k = kk; k < kk + b; k++) {
            float a = A[i*n+k]; for (int j = jj; j < jj + b; j++) C[i*n+j] += a * B[k*n+j]; }
}
int main(int argc, char **argv) {
    const char *v = argc > 1 ? argv[1] : "ikj";
    int n = argc > 2 ? atoi(argv[2]) : 1024, b = argc > 3 ? atoi(argv[3]) : 64;
    float *A = malloc(sizeof(float) * n * n), *B = malloc(sizeof(float) * n * n), *C = malloc(sizeof(float) * n * n);
    for (int i = 0; i < n * n; i++) { A[i] = (float)(i % 7) - 3; B[i] = (float)(i % 5) - 2; }
    double t0 = ahora();
    if (!strcmp(v, "ijk")) matmul_ijk(n, A, B, C); else if (!strcmp(v, "bloques")) matmul_bloques(n, b, A, B, C); else matmul_ikj(n, A, B, C);
    double t = ahora() - t0;
    printf("%s n=%d: %.3f s, %.2f GFLOP/s\n", v, n, t, 2.0 * n * n * n / t * 1e-9);
    return 0;
}
```

```
# Windows (PowerShell, con GCC de MSYS2; con WSL usa los comandos de Linux)
gcc -O2 matmul.c -o matmul.exe
.\matmul.exe ijk 1024
.\matmul.exe ikj 1024
.\matmul.exe bloques 1024 64
vtune -collect memory-access -- .\matmul.exe ijk 1024

# macOS
clang -O2 matmul.c -o matmul
./matmul ijk 1024
./matmul ikj 1024
./matmul bloques 1024 64

# Linux
gcc -O2 matmul.c -o matmul
perf stat -e cache-misses,cache-references,instructions,cycles ./matmul ijk 1024
perf stat -e cache-misses,cache-references,instructions,cycles ./matmul ikj 1024
perf stat -e cache-misses,cache-references,instructions,cycles ./matmul bloques 1024 64
```

1. En Linux, `perf stat` imprime el recuento de cada evento y la razón de `cache-misses` sobre `cache-references`. En una máquina virtual o en WSL (*Windows Subsystem for Linux*, Linux dentro de Windows) los contadores suelen estar desactivados (`<not supported>`): usa `valgrind --tool=cachegrind ./matmul ijk 256`, que simula la caché (con n = 256, porque va decenas de veces más lento).
2. En macOS, Instruments (viene con Xcode), con la plantilla «CPU Counters» (contadores del procesador, *central processing unit*) o «Time Profiler». En procesadores Apple los eventos de caché están limitados: la medida principal es el tiempo.
3. En Windows, Intel VTune (gratuito, dentro de oneAPI) con `memory-access`, o AMD uProf (gratuito). Sin ninguno, comparar los tiempos de las tres versiones ya cuenta la historia.

**Qué observar:** que `ijk` produce muchos más fallos de caché que `ikj` y que los bloques, con el mismo número de operaciones, y que el tiempo baja junto con los fallos. Las cifras del curso (21,9 GFLOP/s para `ikj`, por ejemplo) son con Clang 20 y `-O2`; con GCC pueden variar. Compara la razón `cache-misses / cache-references` y las instrucciones por ciclo (IPC): la versión con más fallos hace menos instrucciones por ciclo porque pasa los ciclos esperando. Prueba 2048 solo con `ikj` y `bloques` (`ijk` tarda muchísimo): en el equipo de referencia los bloques ganan.

Un perfilador también da la intensidad aritmética de un programa real: se cuentan las operaciones de punto flotante y los bytes que cruzan la RAM, se divide, y el punto aparece sobre el *roofline*. Intel Advisor (gratuito) dibuja esa gráfica sola para un programa de CPU, y Nsight Compute lo hace para un *kernel* de GPU (capítulo 9).

> **En la práctica.** **Dónde vive la idea.** Casi todo el cálculo numérico serio es *tiling* por dentro. Las bibliotecas de álgebra lineal densa (OpenBLAS, BLIS, MKL (*math kernel library*, de Intel) y cuBLAS, la versión de NVIDIA para GPU) parten la multiplicación en bloques para la L2 y la L3 y usan un micro-*kernel* en registros; NumPy y PyTorch las llaman. Compiladores como GCC (`-floop-block`) y LLVM (Polly) intentan hacer el *tiling* solos en bucles simples, con éxito parcial. Halide, un lenguaje para procesar imágenes, separa lo que se calcula de cómo se recorre (el *schedule*) para probar tamaños de bloque sin reescribir el filtro. El modelo *roofline* es hoy el dibujo estándar en los perfiladores de CPU (Intel Advisor) y de GPU (Nsight Compute) y en los informes de rendimiento de los superordenadores.

## La idea clave

La memoria impone un techo antes que los núcleos. Cada nivel de la jerarquía es más grande y más lento: un acceso a la RAM cuesta más de cien veces lo que una suma, y la **localidad temporal y espacial** hace que casi nunca se note. Recorrer una matriz por filas en vez de por columnas, o multiplicar con el orden `ikj` en vez de `ijk`, ahorra hasta 20 veces con los mismos datos y las mismas operaciones. Los **bloques** reordenan el cálculo para reutilizar cada dato $b$ veces mientras está en la caché, y pagan cuando los datos no caben (n = 2048 sí, n = 1024 casi no). La **intensidad aritmética** ($\text{FLOP}/\text{byte}$) dice cuánto cómputo hay por cada byte que viaja, y el **roofline** dice que el rendimiento alcanzable es $\min(P,\ I \times BW)$: en el equipo de referencia, 12,75 FLOP/B separan lo limitado por memoria de lo limitado por cómputo. El filtro (10,1) está en la zona de memoria; la multiplicación ideal (170,7), en la de cómputo.

## Pruébate

### Pruébate

- **Un `float` mide 4 bytes y la línea de caché 64. Si un programa recorre un arreglo de `float` en orden, ¿qué fracción de los accesos falla en la L1 como máximo, y qué fracción si salta de 16 en 16 elementos?**
  Respuesta: En orden, un fallo por cada 16 accesos (6,25 %): los otros 15 aciertan en la misma línea. Saltando de 16 en 16, cada acceso cae en otra línea: falla el 100 %.
- **El filtro con r = 2 tiene ventana de 25 píxeles. ¿Cuál es su intensidad aritmética ideal y en qué lado del quiebre de 12,75 está?**
  Respuesta: 25 FLOP por 8 B: 3,125 FLOP/B. Está a la izquierda del quiebre: limitado por memoria, con cota de 3,125 × 34,1 ≈ 106,6 GFLOP/s.
- **Con b = 32, ¿cuántos bytes ocupan los tres bloques de `float` de una multiplicación por bloques y en qué nivel de la caché del equipo de referencia caben?**
  Respuesta: 3 × 32 × 32 × 4 B = 12 KiB: caben en la L1 de 32 KiB.
- **¿Por qué con n = 1024 los bloques no le ganan a `ikj` y con n = 2048 sí?**
  Respuesta: Con 1024, `B` ocupa 4 MiB y cabe en la L3 de 8 MiB: `ikj` ya relee `B` desde una caché y el tráfico no es el cuello de botella. Con 2048, `B` ocupa 16 MiB, no cabe, y `ikj` queda limitada por el ancho de banda de la RAM de un núcleo (7,8 GFLOP/s a 0,5 FLOP/B son unos 15,6 GB/s), mientras los bloques mueven 32 veces menos datos.
- **Un programa tiene 4 FLOP/B en el equipo de referencia. ¿Cuál es el máximo que puede rendir según el modelo y cuántas veces debería subir su intensidad para llegar al techo de cómputo?**
  Respuesta: Máximo: 4 × 34,1 = 136,4 GFLOP/s (el 31 % del pico de 435,2). Debe subir a 12,75 FLOP/B: unas 3,2 veces.
- **¿Por qué el punto de `ikj` con n = 1024 queda por encima de la pendiente de memoria del *roofline*?**
  Respuesta: Porque la pendiente supone que los datos vienen de la RAM, y en ese caso vienen de las cachés: 21,9 GFLOP/s a 0,5 FLOP/B son 43,8 GB/s, más que los 34,1 GB/s del pico de la RAM.
- **Con bloques de 64, ¿cuántas veces menos datos mueve la multiplicación hacia el nivel de abajo que `ikj`, y qué dice la cota de Hong y Kung (1981) sobre mejorarlo?**
  Respuesta: 32 veces menos ($n^3/32$ frente a $n^3$ `float`). Hong y Kung probaron que ninguna forma de multiplicar mueve menos que del orden de $n^3/\sqrt{M}$: los bloques ya la alcanzan, salvo constantes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué mide el programa STREAM y por qué sus cifras se usan como el ancho de banda de referencia del techo de memoria?
   Pista: busca «STREAM benchmark McCalpin sustainable memory bandwidth».
2. ¿Qué es el empaquetado (*packing*) de bloques en BLIS y GotoBLAS, y por qué copia los bloques a un arreglo contiguo antes de multiplicarlos?
   Pista: busca «Goto van de Geijn anatomy of high-performance matrix multiplication packing».
3. ¿Qué son los precargadores de hardware y de software (`__builtin_prefetch`), y cuándo ayudan o estorban?
   Pista: busca «hardware prefetcher stride detection software prefetch».
4. ¿Qué muestra Intel Advisor en su gráfica *roofline* y cómo se lee el punto de un bucle respecto de los techos de cada nivel de caché?
   Pista: busca «Intel Advisor roofline chart cache-aware Ilic».
5. ¿Qué es la TLB (*translation lookaside buffer*, la caché de traducciones de direcciones) y por qué las páginas grandes (*huge pages*) aceleran los recorridos de matrices enormes?
   Pista: busca «TLB miss huge pages large array stride».

## Para saber más

### Para saber más

- [Williams, Waterman y Patterson, «Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures» (informe de Berkeley, 2008)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2008/EECS-2008-134.pdf) · el origen del modelo (se publicó en Communications of the ACM en 2009), en inglés
- [Ulrich Drepper, «What Every Programmer Should Know About Memory»](https://akkadia.org/drepper/cpumemory.pdf) · la guía clásica de cachés, localidad y rendimiento, en inglés
- [perf-stat(1), página del manual de Linux](https://man7.org/linux/man-pages/man1/perf-stat.1.html) · los eventos y las opciones de perf stat, en inglés
- [Wikipedia, «Roofline model»](https://en.wikipedia.org/wiki/Roofline_model) · un resumen del modelo y de las herramientas que lo dibujan, en inglés
- [Documentación de Valgrind: Cachegrind](https://valgrind.org/docs/manual/cg-manual.html) · el simulador de caché que funciona sin contadores de hardware, en inglés
