---
titulo: "Una multiplicación de matrices, optimizada paso a paso"
curso: "Computación paralela y GPU"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Una multiplicación de matrices, optimizada paso a paso

*Una multiplicación de matrices de 1.024 × 1.024 hace 2,15 GFLOP (miles de millones de operaciones de punto flotante). En un núcleo de la CPU (*Central Processing Unit*, unidad central de procesamiento), escrita como en el libro, tarda 1,9 segundos; con la biblioteca, 12 milisegundos; en una GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico), mucho menos. Este capítulo sube la escalera de la GPU con las cifras publicadas por Simon Boehm: la versión ingenua de un hilo por elemento rinde el 1,3 % de cuBLAS (la biblioteca de álgebra lineal de NVIDIA) y, con cuatro ideas (acceso coalescido, bloques en memoria compartida, bloques en registros y cargas vectorizadas, más el ajuste fino), llega al 94 % de cuBLAS; los núcleos tensoriales son un camino aparte que cambia el techo. Cada peldaño es una forma de mover los datos hacia arriba por la jerarquía de memoria y reutilizarlos cerca de la aritmética.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué la multiplicación de matrices es la operación que mueve la inteligencia artificial

> **Imagínalo así.** En una fábrica de coches casi toda la planta es una misma máquina que se repite: una prensa que estampa piezas. Si se mejora esa prensa un 10 %, toda la fábrica produce un 10 % más; si se mejora la pintura, que es una fracción pequeña, casi no se nota. En la inteligencia artificial (IA), esa prensa es la multiplicación de matrices.

La **multiplicación de matrices** (*matrix multiplication*, a veces *GEMM*, de *General Matrix Multiply*) calcula $C = A \cdot B$: cada elemento de $C$ es el producto punto de una fila de $A$ con una columna de $B$. Para matrices cuadradas de $n \times n$ son $n^2$ resultados con $n$ multiplicaciones y $n$ sumas cada uno: **2n³ operaciones de punto flotante** (*floating-point operations*, FLOP). En el curso, con $n = 1.024$ son 2.147.483.648 FLOP (2,15 GFLOP, *giga floating-point operations*, miles de millones de FLOP) sobre tres matrices que ocupan 12 MiB.

Es la operación más importante de la computación actual porque es lo que hace un modelo de IA casi todo el tiempo. Una capa lineal de una red neuronal, que multiplica las activaciones de un lote por una matriz de pesos, **es** una multiplicación de matrices; la atención de un transformador multiplica la matriz de consultas por la de claves y el resultado por la de valores; una convolución se reescribe como una multiplicación de matrices con la técnica *im2col*. Una regla común de los análisis de escala dice que el paso hacia adelante de un modelo de $N$ parámetros cuesta unas $2N$ FLOP por token, casi todas en multiplicaciones de matrices; un modelo de 7.000 millones de parámetros gasta unos 14 GFLOP por token.

*Diagrama: **Dónde está la multiplicación de matrices en un modelo.** Dos filas de la forma «A · B = C», con sus tamaños y su costo. Una capa lineal: activaciones de 512 × 4.096 por pesos de 4.096 × 4.096 dan 512 × 4.096, con 2 · 512 · 4.096 · 4.096 = 17,18 GFLOP. Los puntajes de atención de una cabeza: consultas de 512 × 64 por claves traspuestas de 64 × 512, con 33,6 MFLOP (millones de FLOP). Abajo, la regla de que el paso hacia adelante de un modelo de N parámetros cuesta unas 2N FLOP por token (14 GFLOP con 7.000 millones) y la intensidad ideal de una multiplicación cuadrada, n/6 FLOP por byte.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-1))

Tiene además una propiedad que la hace ideal para una GPU (*Graphics Processing Unit*): su **intensidad aritmética** (capítulo 3) crece con el tamaño. Si cada matriz se lee o se escribe una sola vez, la multiplicación hace $2n^3$ operaciones sobre $3n^2 \cdot 4$ bytes: $n/6$ FLOP por byte, 170,7 con $n = 1.024$. Eso queda muy a la derecha del punto de quiebre del *roofline* de la T4 (25,3 FLOP/B): en teoría, la multiplicación es un problema de **cómputo**, no de memoria. La dificultad es que esa intensidad solo se alcanza si los datos se **reutilizan**, y el resto de este capítulo trata de cómo.

La escala de partida son las cifras del curso. En un núcleo del equipo de referencia, la versión `ijk` del capítulo 3 rinde 1,1 GFLOP/s (1,93 s) y la `ikj`, 21,9 GFLOP/s (0,098 s): 20 veces más solo por el orden de los bucles. La biblioteca de NumPy, con OpenBLAS y los 8 hilos, llega a 183 GFLOP/s (11,8 ms). Entre la versión de libro y la biblioteca hay unas 165 veces. En la T4, el pico de 8,1 TFLOP/s (billones de FLOP por segundo) haría esa multiplicación en 0,27 ms. Hay un escalón por cada idea.

Para los peldaños de la GPU, que Boehm programa en CUDA (*Compute Unified Device Architecture*), usamos como referencia **cifras publicadas**, no inventadas: las de Simon Boehm en su artículo [«How to Optimize a CUDA Matmul Kernel for cuBLAS-like Performance»](https://siboehm.com/articles/22/CUDA-MMM), que multiplica matrices de 4092 × 4092 en FP32 (punto flotante de 32 bits) y compara cada versión con cuBLAS. Son medidas de ese autor en su propia GPU (en el artículo, cada paso dice que se midió en una RTX A6000, una tarjeta gráfica profesional de NVIDIA; la A100 aparece solo en una comparación del autotuning y en una gráfica por tamaños, que no usamos), no de la T4. Se dirá siempre así, y no se comparan con las cifras del modelo de la T4. Lo que sí es comparable entre GPU es **la forma de la escalera**. Ojo con la numeración: los «pasos 1 a 5» de este texto son una versión resumida y no coinciden con los números de *kernel* de Boehm que usan los diagramas 4 y 5 y la tabla (el paso 4 de aquí reúne sus *kernels* 4 y 5; el paso 5 reúne el 6, el 9 y el 10; sus 7 y 8 no los usamos).

## Paso 1: un hilo por elemento y cuánto rinde

> **Imagínalo así.** Cada empleado de una oficina recibe una casilla de una hoja de cálculo enorme. Para llenarla, va al archivo, saca la fila completa de una hoja y la columna completa de otra, las multiplica y suma, y las devuelve. Mil empleados hacen lo mismo con las mismas hojas, sin avisarse ni ayudarse: cada uno recorre el archivo entero por su cuenta.

La versión más natural es la del filtro: un hilo por elemento de $C$. Cada hilo recorre una fila de $A$ y una columna de $B$ de largo $n$ y acumula el producto:

```
__global__ void matmul_ingenuo(int n, const float *A, const float *B, float *C) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;      // fila de C: hilos vecinos, filas vecinas
    int j = blockIdx.y * blockDim.y + threadIdx.y;      // columna de C
    if (i >= n || j >= n) return;
    float acc = 0.0f;
    for (int k = 0; k < n; k++)
        acc += A[i * n + k] * B[k * n + j];              // dos lecturas globales por cada multiplicación-suma
    C[i * n + j] = acc;
}
// lanzamiento: bloques de 32 x 32 hilos, una malla de (n/32) x (n/32) bloques
```

Cada multiplicación-suma (FMA, *fused multiply-add*, que cuenta 2 FLOP) necesita dos lecturas de 4 bytes de memoria global. Contadas sin ayuda de las cachés son **8 bytes por FMA**: una intensidad de 0,25 FLOP/B, muy a la izquierda del quiebre. En el peor caso, con $n = 1.024$ el *kernel* mueve 8,6 GB (a 320 GB/s serían 27 ms, unos 80 GFLOP/s de techo). Boehm calcula el mismo peor caso, 548 GB, para su matriz de 4092.

Es peor de lo que parece, por cómo se reparten los hilos. Aquí, `threadIdx.x` (hilos vecinos del *warp*, el grupo de 32 hilos que avanzan juntos) recorre las **filas** `i`. Entonces, en cada vuelta del bucle, los 32 hilos de un *warp* leen `A[i * n + k]` con $i$ consecutivo: direcciones separadas por $n$ elementos, 32 sectores distintos para 128 bytes útiles (el acceso disperso del capítulo anterior). Y leen `B[k * n + j]` con el mismo $j$ para todos: la misma dirección, que se sirve por difusión. En sectores, son unos **33 bytes por FMA**: 32 de $A$ y uno de $B$.

El resultado medido por Boehm: **309,0 GFLOP/s, el 1,3 % de cuBLAS**. Para su matriz de 4092 son unos 443 ms. Es un buen punto de partida: ya es una versión paralela correcta, con miles de hilos, y aun así desperdicia el 98,7 % de lo que la GPU puede dar.

## Paso 2: acceso coalescido

La corrección es la más barata de toda la escalera: **intercambiar los índices**, de modo que los hilos vecinos recorran las columnas.

```
    int j = blockIdx.x * blockDim.x + threadIdx.x;      // columna de C: hilos vecinos, columnas vecinas
    int i = blockIdx.y * blockDim.y + threadIdx.y;      // fila de C
```

Nada más cambia: el cuerpo del bucle es idéntico. Pero ahora los 32 hilos de un *warp* tienen la misma fila `i` y columnas consecutivas: leen `A[i * n + k]` con la misma dirección (difusión, un solo sector) y `B[k * n + j]` con $j$ consecutivo (128 bytes seguidos, 4 sectores, coalescido). Las escrituras de `C[i * n + j]` también salen juntas. En sectores, el costo baja de 33 a unos **5 bytes por FMA**: 1 de $A$ y 4 de $B$.

*Diagrama: **Paso 1 frente a paso 2.** Dos paneles, cada uno con las matrices A, B y C de 8 × 8 casillas (se dibujan 8 de los 32 hilos de un *warp*). En el paso 1, `x` elige la fila: el *warp* ocupa una columna de C, lee una columna de A (un sector por hilo, con salto de n) y un solo elemento de B por difusión; unos 33 bytes por FMA. En el paso 2, `x` elige la columna: el *warp* ocupa una fila de C, lee un solo elemento de A por difusión y una fila de B (sectores seguidos); unos 5 bytes por FMA.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-2))

El modelo predice una mejora de $33 / 5 = 6,6$ veces. Boehm midió **1.986,5 GFLOP/s, el 8,5 % de cuBLAS**: 6,4 veces la versión ingenua. La coincidencia es la mejor justificación del modelo de sectores del capítulo 9: una modificación de dos líneas, sin tocar la aritmética, produce el mayor salto de la escalera. También es una advertencia: antes de pensar en algoritmos hay que mirar **cómo se reparten los hilos entre las direcciones**.

## Paso 3: bloques en memoria compartida

> **Imagínalo así.** Un equipo de 32 cocineros prepara 1.024 platos que usan las mismas verduras. En vez de que cada uno vaya a la despensa por cada ingrediente, el equipo trae una bandeja de verduras a la mesa central, todos cocinan con lo que hay en la bandeja, y solo cuando se acaba traen la siguiente. La despensa se visita una vez por bandeja y no una vez por plato.

Después del paso 2, cada hilo sigue leyendo de la memoria global $2n$ números, y los hilos vecinos leen casi los mismos: dos hilos de una misma fila de $C$ usan la misma fila de $A$; dos de una misma columna usan la misma columna de $B$. La idea del *tiling* del capítulo 3 se aplica aquí con un instrumento nuevo, la **memoria compartida**: el bloque de 32 × 32 hilos carga un **bloque** (*tile*) de 32 × 32 números de $A$ y otro de $B$ a la memoria compartida y los usa antes de pasar al siguiente.

```
#define T 32
__global__ void matmul_bloques(int n, const float *A, const float *B, float *C) {
    __shared__ float As[T][T], Bs[T][T];                // 2 x 32 x 32 x 4 B = 8 KiB por bloque
    int tx = threadIdx.x, ty = threadIdx.y;
    int fila = blockIdx.y * T + ty, col = blockIdx.x * T + tx;
    float acc = 0.0f;
    for (int t = 0; t < n; t += T) {                     // n / 32 vueltas
        As[ty][tx] = A[fila * n + t + tx];               // cada hilo sube un elemento de cada bloque
        Bs[ty][tx] = B[(t + ty) * n + col];
        __syncthreads();                                 // todos subieron el suyo
        for (int k = 0; k < T; k++)
            acc += As[ty][k] * Bs[k][tx];                // 32 multiplicaciones-sumas desde la memoria compartida
        __syncthreads();                                 // nadie sobrescribe antes de que todos terminen
    }
    C[fila * n + col] = acc;
}
```

*Diagrama: **Una vuelta de la multiplicación por bloques.** Tres participantes: la memoria global, la memoria compartida y los 1.024 hilos de un bloque. ① Cada hilo trae un elemento de A y uno de B a la memoria compartida: 2.048 lecturas globales coalescidas. ② `__syncthreads()`: todos terminaron de cargar. ③ Cada hilo lee 32 + 32 números de la memoria compartida y hace 32 multiplicaciones-sumas. ④ Otra barrera: nadie sobrescribe lo que otros aún usan. ⑤ Se repite con el siguiente par de bloques, n/32 vueltas en total. ⑥ Al final, cada hilo escribe su resultado en C. A la derecha, el conteo: 2 lecturas globales por hilo y vuelta, y 64 compartidas.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-3))

La cuenta es la del capítulo 3: cada número que sube a la memoria compartida se usa **32 veces**, así que el tráfico a la memoria global baja 32 veces: de $2n$ lecturas por resultado a $2n/32$. Con $n = 1.024$ son 268 MB en vez de 8,6 GB. En el modelo, la intensidad pasa a $b/4 = 8$ FLOP/B para un bloque de $b$ y un techo de $320 \cdot 8 = 2.560$ GFLOP/s en la T4.

El laboratorio siguiente deja mover el tamaño del bloque y ver qué se gana y qué se paga: un bloque más grande reutiliza más, pero usa más memoria compartida y más hilos por bloque.

> **Laboratorio interactivo: Bloques en memoria compartida: mueve el tamaño del bloque y mira la reutilización de datos y la ocupación**
>
> Empieza con b = 32: ocho FLOP por byte, 8 KiB de memoria compartida y una ocupación del 100 %. Baja a b = 16 y a b = 8: el tráfico de memoria global sube 2 y 4 veces. Elige b = 4 y mira cómo la ocupación cae al 25 % y la mitad de los carriles de cada *warp* quedan ociosos. Elige b = 64: el bloque tiene 4.096 hilos y no se puede lanzar. Mueve la vuelta del bucle para ver qué bloques de $A$ y $B$ entran en la memoria compartida. La fila «Contado en tu navegador» hace de verdad una multiplicación de 128 × 128 por bloques y cuenta sus lecturas globales.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-lab-2

El resultado medido sorprende por lo pequeño: **2.980,3 GFLOP/s, el 12,8 % de cuBLAS**, solo 1,5 veces el paso 2. Boehm lo explica en dos frases: el paso anterior ya tenía buenas tasas de acierto de la caché L1 (la reutilización ya estaba, a medias, en la caché, y el *tiling* la hizo explícita) y ahora los *warps* se detienen esperando a la memoria compartida. Es el segundo cuello de botella: cada FMA necesita **dos lecturas** de memoria compartida (`As[ty][k]` y `Bs[k][tx]`) para hacer 2 FLOP. Un SM (*streaming multiprocessor*, multiprocesador de flujo) de la T4 hace 64 FMA por ciclo, pero su memoria compartida (32 bancos) entrega 32 palabras por ciclo; cada instrucción de un *warp*, aun la difundida, ocupa un ciclo de la memoria compartida: dos lecturas por cada 32 FMA son 16 FMA por ciclo, el 25 % del pico, por mucho que la memoria global ya no estorbe. La aritmética está esperando a la memoria **más cercana**.

## Paso 4: varios resultados por hilo y bloques en registros

> **Imagínalo así.** Un cocinero que toma un ingrediente de la mesa para preparar un solo plato pasa más tiempo yendo a la mesa que cocinando. Uno que toma ocho ingredientes de una lista y ocho de otra, y con ellos prepara las 64 combinaciones posibles, los tiene en las manos todo el tiempo: ya no viaja a la mesa. Las manos del cocinero son los registros.

La solución al cuello de botella es que **cada hilo calcule más de un resultado**. Un hilo que calcula un bloque de $8 \times 8$ de $C$ lee, en cada paso $k$, 8 números de una columna de $A$ y 8 de una fila de $B$ de la memoria compartida y los guarda en **registros** (la memoria más rápida, privada de cada hilo). Con esos 16 números hace el **producto exterior**: 64 multiplicaciones-sumas, todas entre registros. Son 16 lecturas de memoria compartida por 64 FMA: **0,25 lecturas por FMA** en vez de 2.

*Diagrama: **Bloques en registros.** A la izquierda, un bloque de 128 × 128 de C repartido entre 256 hilos en una rejilla de 16 × 16; cada hilo calcula un bloque de 8 × 8 resultados. En el centro, lo que hace un hilo en un paso k: lee `ra[8]` de A y `rb[8]` de B a registros y acumula `acc[8][8] += ra[m] · rb[q]`, 64 multiplicaciones-sumas. A la derecha, las lecturas de memoria compartida por operación: 2 con un resultado por hilo, 9/8 = 1,125 con 8 resultados en una columna (kernel 4 de Boehm) y 16/64 = 0,25 con 8 × 8 (kernel 5).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-4))

El *kernel* completo tiene unos parámetros que conviene nombrar: el bloque de $C$ es de $BM \times BN = 128 \times 128$, el avance en $k$ de $BK = 8$, y cada hilo calcula $TM \times TN = 8 \times 8$. Con 256 hilos por bloque:

```
#define BM 128
#define BN 128
#define BK 8
#define TM 8
#define TN 8
__global__ void matmul_registros(int n, const float *A, const float *B, float *C) {
    __shared__ float As[BK * BM];                       // A transpuesta: As[k * BM + i]
    __shared__ float Bs[BK * BN];
    int tid = threadIdx.x;                              // 256 hilos, un bloque unidimensional
    int tc = tid % (BN / TN), tr = tid / (BN / TN);     // lugar del hilo en la rejilla de 16 x 16
    A += blockIdx.y * BM * n;  B += blockIdx.x * BN;  C += blockIdx.y * BM * n + blockIdx.x * BN;
    float acc[TM][TN] = {0};
    float ra[TM], rb[TN];
    for (int k0 = 0; k0 < n; k0 += BK) {
        for (int s = tid; s < BM * BK; s += 256) As[(s % BK) * BM + s / BK] = A[(s / BK) * n + k0 + s % BK];
        for (int s = tid; s < BK * BN; s += 256) Bs[s] = B[(k0 + s / BN) * n + s % BN];
        __syncthreads();
        for (int k = 0; k < BK; k++) {
            for (int m = 0; m < TM; m++) ra[m] = As[k * BM + tr * TM + m];   // 8 lecturas compartidas
            for (int q = 0; q < TN; q++) rb[q] = Bs[k * BN + tc * TN + q];   // 8 lecturas compartidas
            for (int m = 0; m < TM; m++)
                for (int q = 0; q < TN; q++) acc[m][q] += ra[m] * rb[q];     // 64 multiplicaciones-sumas
        }
        __syncthreads();
    }
    for (int m = 0; m < TM; m++)
        for (int q = 0; q < TN; q++) C[(tr * TM + m) * n + tc * TN + q] = acc[m][q];
}
```

Es una versión simplificada de la de Boehm (sin vectorizar y exige que $n$ sea múltiplo de 128). El precio es de registros: cada hilo guarda 64 acumuladores y 16 valores, más de 80 de los 255 registros que permite un hilo, y esos registros se restan de los 65.536 de cada SM: cuantos más registros usa cada hilo, menos hilos caben a la vez (menor **ocupación**), y menos latencia queda escondida. Es una compensación, no un regalo: se gana reutilización y se pierde paralelismo; el capítulo 8 explicó por qué todavía conviene.

Los resultados de Boehm: con 8 resultados por hilo en una columna, 1D, **8.474,7 GFLOP/s (36,5 % de cuBLAS)**, 2,8 veces el paso 3; con el bloque de 8 × 8 en 2D, **15.971,7 GFLOP/s (68,7 %)**, otras 1,9 veces. De 12,8 % a 68,7 % con una sola idea, aplicada dos veces. En el modelo de la T4, desde este punto la memoria global ya no es el límite: con 128 × 128 la intensidad es de 32 FLOP/B, pasado el quiebre de 25,3.

## Paso 5: vectorizar las cargas y usar los núcleos tensoriales

Queda trabajo fino. **Vectorizar las cargas** significa leer de la memoria con instrucciones de 128 bits en lugar de 32: en CUDA, con el tipo `float4`, un solo hilo trae 4 números consecutivos en una instrucción (la dirección debe ser múltiplo de 16 bytes). Es el equivalente en GPU del SIMD (*single instruction, multiple data*, una instrucción sobre varios datos) del capítulo 6: menos instrucciones para mover los mismos bytes. Se aplica a las cargas de la memoria global y, si $A$ se guarda transpuesta en la compartida como en el *kernel* de arriba, también a las de la compartida.

```
float4 v = reinterpret_cast<const float4 *>(&B[(k0 + s / BN) * n + s % BN])[0];   // 4 floats en una carga de 128 bits
```

Boehm midió con ello **18.237,3 GFLOP/s (78,4 %)**: un 14 % más. Todavía vienen dos peldaños de su escalera: el **ajuste automático** (*autotuning*), que prueba tamaños de $BM$, $BN$, $BK$, $TM$ y $TN$ y se queda con los mejores para cada GPU (**19.721,0 GFLOP/s, 84,8 %**), y el ***warptiling***, que añade un nivel más a la jerarquía: cada *warp* calcula su propio bloque dentro del bloque de hilos (**21.779,3 GFLOP/s, 93,7 %**). Cada nivel de bloques (bloque, *warp*, hilo) coincide con un nivel de la memoria (global, compartida, registros).

Todo lo anterior usa los núcleos **CUDA**, los que hacen un FMA de 32 bits por ciclo. Desde Volta (2017) las GPU de NVIDIA tienen además **núcleos tensoriales** (*tensor cores*), unidades que multiplican de un golpe bloques pequeños de matrices: en una instrucción, un *warp* completo calcula $D = A \cdot B + C$ sobre bloques de 16 × 16 con entradas de 16 bits (FP16, *half precision*, media precisión) y acumulación en 32. La T4 tiene 320 y rinde 65 TFLOP/s en FP16, **ocho veces** los 8,1 TFLOP/s de los núcleos CUDA en FP32. Se programan con la API (*Application Programming Interface*, interfaz de programación) de *warp* de matrices (`nvcuda::wmma`) o, mejor, a través de bibliotecas.

```
#include <mma.h>
using namespace nvcuda;
// Un warp calcula un bloque de 16 x 16 de C; A y B son half (FP16), el acumulador es float
wmma::fragment<wmma::matrix_a, 16, 16, 16, half, wmma::row_major> fa;
wmma::fragment<wmma::matrix_b, 16, 16, 16, half, wmma::row_major> fb;
wmma::fragment<wmma::accumulator, 16, 16, 16, float> fc;
wmma::fill_fragment(fc, 0.0f);
for (int k = 0; k < n; k += 16) {
    wmma::load_matrix_sync(fa, A + fila * n + k, n);
    wmma::load_matrix_sync(fb, B + k * n + col, n);
    wmma::mma_sync(fc, fa, fb, fc);                    // 16 x 16 x 16 multiplicaciones-sumas en una instrucción
}
wmma::store_matrix_sync(C + fila * n + col, fc, n, wmma::mem_row_major);
```

Los tensoriales cambian de nuevo el panorama del *roofline*: el techo de cómputo sube a 65.000 GFLOP/s, y el quiebre se corre a $65.000 / 320 \approx 203$ FLOP/B. Con FP16, un bloque de 128 × 128 tiene una intensidad de 64 FLOP/B (los datos son la mitad de grandes), muy por debajo del nuevo quiebre: **la memoria vuelve a ser el límite**. Por eso las bibliotecas usan bloques mayores y más niveles de reutilización. El precio es la precisión: se entrena y se infiere con formatos de 16 bits o menos (FP16; BF16, *bfloat16*, de 16 bits con el rango de FP32; y, en GPU más recientes, TF32, *TensorFloat-32*, y FP8, de 8 bits), un tema del capítulo 12.

## Comparar con cuBLAS y con el *roofline*: cuánto queda

El último peldaño es la **biblioteca**: `cuBLAS`, de NVIDIA, que contiene *kernels* escritos y ajustados por ingenieros para cada arquitectura y cada tamaño. En la medición de Boehm rinde **23.249,6 GFLOP/s**, y es la referencia del 100 %.

*Diagrama: **La escalera de Boehm.** Nueve barras con los GFLOP/s publicados para matrices de 4092 × 4092 en FP32, y entre paréntesis el porcentaje de cuBLAS: kernel 1 ingenuo, 309,0 (1,3 %); 2 coalescido, 1.986,5 (8,5 %); 3 memoria compartida, 2.980,3 (12,8 %); 4 registros 1D, 8.474,7 (36,5 %); 5 registros 2D, 15.971,7 (68,7 %); 6 cargas vectorizadas, 18.237,3 (78,4 %); 9 *autotuning*, 19.721,0 (84,8 %); 10 *warptiling*, 21.779,3 (93,7 %); y cuBLAS, 23.249,6 (100 %). Son cifras de Simon Boehm en su GPU, no de la T4.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-5))

El panorama de la escalera es clarísimo. De la primera versión a cuBLAS hay un factor de 75 (23.249,6 / 309,0). Casi 70 de los 100 puntos (de 1,3 % a 68,7 %) se ganan con tres ideas de memoria: coalescer, compartir y reusar en registros. Lo que sigue (vectorizar, ajustar, *warptiling*) son los últimos 30 puntos, a un costo creciente de ingeniería. Boehm no usa núcleos tensoriales en su escalera, y cuBLAS solo los usa en modos de precisión reducida.

Para ubicarlo en el *roofline* hay que ir al tráfico de memoria. El artículo mide que cuBLAS carga unos 500 MB de la memoria global en total (para 4092 × 4092 el mínimo son 268 MB, según el artículo, de modo que cuBLAS mueve menos de dos veces el mínimo) y alcanza unos 245 FLOP/B. El modelo de la T4 de este capítulo cuenta lo mismo para $n = 1.024$ y para cada paso, en bytes de memoria global por FMA y en el tiempo que la memoria necesita.

*Diagrama: **El tiempo de la memoria global en cada paso (modelo de la T4, n = 1.024, escala logarítmica).** Siete barras con el tiempo que 320 GB/s necesitan para mover los datos de cada versión, y una línea vertical en 0,265 ms, lo que tarda el cálculo al pico FP32. Ingenuo: 33 B por FMA, 35,4 GB, 110,7 ms. Coalescido: 5 B por FMA, 5,4 GB, 16,8 ms. Memoria compartida con bloque de 32: 0,25 B por FMA, 268 MB, 0,84 ms. Registros 1D con bloque de 64 × 64: 0,125 B, 134 MB, 0,42 ms. Registros 2D con bloque de 128 × 128: 0,0625 B, 67 MB, 0,21 ms. Con núcleos tensoriales en FP16 y el mismo bloque: 0,03125 B, 34 MB, 0,105 ms. El ideal, cada matriz una vez: 12,6 MB, 0,039 ms. Desde el registro 2D, la memoria es más rápida que el cálculo FP32.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-diagrama-6))

El gráfico dice qué pasa en cada peldaño: los primeros bajan el tiempo de memoria de 110 ms a menos de 1 ms, y con el bloque de 128 × 128 la memoria ya no es el cuello (0,21 ms frente a los 0,265 del cálculo); a partir de ahí, lo que importa es **no perder los ciclos de la aritmética**: cargas vectorizadas, buena planificación, ocupación. Con núcleos tensoriales el cómputo cae a 0,033 ms y la memoria vuelve a ser el límite. Los números del modelo son cotas; los de Boehm, mediciones de otra GPU: lo que se compara es el orden y la razón de cada salto, no los valores absolutos.

> **Laboratorio interactivo: La escalera de optimizaciones: activa cada peldaño y mira el tiempo, los GFLOP/s y el punto en el *roofline***
>
> Mueve el control «Peldaños activados» de 1 a 9. A la izquierda crecen las barras de GFLOP/s publicados por Boehm; a la derecha, cada peldaño aparece en el *roofline* de la T4 según los bytes de memoria global por FMA del modelo, y la lectura compara con el paso anterior. Con 9 aparece el punto T de los núcleos tensoriales. Debajo, el botón «Medir tres versiones en este navegador» mide los tres primeros peldaños (ingenuo, coalescido y bloques de 16 × 16) con WebGPU en tu GPU; si tu navegador no tiene WebGPU, mide en JavaScript las tres versiones de la CPU (*Central Processing Unit*, unidad central de procesamiento) del capítulo 3 (`ijk`, `ikj` y bloques) y lo dice.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html#10-lab-1

### Práctica (en el navegador): Corre las versiones del capítulo en Colab y perfila la mejor con Nsight Compute

Vas a medir tres *kernels* y cuBLAS sobre matrices de 1.024 × 1.024 en una GPU T4 gratuita de Google Colab, que pide una cuenta de Google. Los datos son sintéticos y el programa no lee nada tuyo.

1. En [colab.research.google.com](https://colab.research.google.com) crea un cuaderno y elige **Entorno de ejecución, Cambiar tipo de entorno, GPU T4**. En una celda pega el programa, cuya primera línea lo guarda como `matmul.cu`:

```
%%writefile matmul.cu
#include <cstdio>
#include <cstdlib>
#include <cmath>
#include <cuda_runtime.h>
#include <cublas_v2.h>
#define T 32

__global__ void matmul_ingenuo(int n, const float *A, const float *B, float *C) {
    int i = blockIdx.x * blockDim.x + threadIdx.x, j = blockIdx.y * blockDim.y + threadIdx.y;
    if (i >= n || j >= n) return;
    float acc = 0.0f;
    for (int k = 0; k < n; k++) acc += A[i * n + k] * B[k * n + j];
    C[i * n + j] = acc;
}
__global__ void matmul_coalescido(int n, const float *A, const float *B, float *C) {
    int j = blockIdx.x * blockDim.x + threadIdx.x, i = blockIdx.y * blockDim.y + threadIdx.y;
    if (i >= n || j >= n) return;
    float acc = 0.0f;
    for (int k = 0; k < n; k++) acc += A[i * n + k] * B[k * n + j];
    C[i * n + j] = acc;
}
__global__ void matmul_bloques(int n, const float *A, const float *B, float *C) {
    __shared__ float As[T][T], Bs[T][T];
    int tx = threadIdx.x, ty = threadIdx.y, fila = blockIdx.y * T + ty, col = blockIdx.x * T + tx;
    float acc = 0.0f;
    for (int t = 0; t < n; t += T) {
        As[ty][tx] = A[fila * n + t + tx];
        Bs[ty][tx] = B[(t + ty) * n + col];
        __syncthreads();
        for (int k = 0; k < T; k++) acc += As[ty][k] * Bs[k][tx];
        __syncthreads();
    }
    C[fila * n + col] = acc;
}

static float diferencia(const float *dC, const float *ref, int n) {
    float *h = (float *)malloc(sizeof(float) * n * n);
    cudaMemcpy(h, dC, sizeof(float) * n * n, cudaMemcpyDeviceToHost);
    float m = 0.0f;
    for (int i = 0; i < n * n; i++) m = fmaxf(m, fabsf(h[i] - ref[i]));
    free(h);
    return m;
}

#define REPS 5
#define MEDIR(NOMBRE, ...) do {                                                   \
        cudaMemset(dC, 0, bytes); __VA_ARGS__; cudaDeviceSynchronize();           \
        cudaEventRecord(e0);                                                      \
        for (int r = 0; r < REPS; r++) { __VA_ARGS__; }                           \
        cudaEventRecord(e1); cudaEventSynchronize(e1);                            \
        float ms; cudaEventElapsedTime(&ms, e0, e1); ms /= REPS;                  \
        printf("%-12s %9.3f ms %9.1f GFLOP/s  diferencia con cuBLAS: %g\n",       \
               NOMBRE, ms, 2.0 * n * n * n / ms * 1e-6, diferencia(dC, ref, n)); \
    } while (0)

int main(int argc, char **argv) {
    int n = argc > 1 ? atoi(argv[1]) : 1024;           // debe ser múltiplo de 32
    size_t bytes = (size_t)n * n * sizeof(float);
    float *hA = (float *)malloc(bytes), *hB = (float *)malloc(bytes), *ref = (float *)malloc(bytes);
    for (int i = 0; i < n * n; i++) { hA[i] = (float)(i % 7) - 3.0f; hB[i] = (float)(i % 5) - 2.0f; }
    float *dA, *dB, *dC;
    cudaMalloc(&dA, bytes); cudaMalloc(&dB, bytes); cudaMalloc(&dC, bytes);
    cudaMemcpy(dA, hA, bytes, cudaMemcpyHostToDevice);
    cudaMemcpy(dB, hB, bytes, cudaMemcpyHostToDevice);
    cudaEvent_t e0, e1; cudaEventCreate(&e0); cudaEventCreate(&e1);
    dim3 bloque(32, 32), malla((n + 31) / 32, (n + 31) / 32);

    cublasHandle_t h; cublasCreate(&h);
    const float uno = 1.0f, cero = 0.0f;
    cublasSgemm(h, CUBLAS_OP_N, CUBLAS_OP_N, n, n, n, &uno, dB, n, dA, n, &cero, dC, n);  // cuBLAS es por columnas: C = A·B por filas es Bt·At
    cudaMemcpy(ref, dC, bytes, cudaMemcpyDeviceToHost);

    MEDIR("ingenuo", matmul_ingenuo<<<malla, bloque>>>(n, dA, dB, dC));
    MEDIR("coalescido", matmul_coalescido<<<malla, bloque>>>(n, dA, dB, dC));
    MEDIR("bloques", matmul_bloques<<<malla, bloque>>>(n, dA, dB, dC));
    MEDIR("cuBLAS", cublasSgemm(h, CUBLAS_OP_N, CUBLAS_OP_N, n, n, n, &uno, dB, n, dA, n, &cero, dC, n));
    return 0;
}
```

2. En otra celda compila y corre. `-lcublas` enlaza la biblioteca:

```
!nvcc -O2 -arch=sm_75 matmul.cu -o matmul -lcublas
!./matmul 1024
```

3. Para perfilar el *kernel* de bloques con **Nsight Compute** (`ncu`, viene con el kit de CUDA), en otra celda ejecuta lo siguiente. Si Colab responde `ERR_NVGPUCTRPERM`, no permite leer los contadores de hardware en ese entorno: es una restricción de Colab, no un error tuyo, y para este paso necesitas una GPU NVIDIA propia, o te quedas con los tiempos del paso 2.

```
!ncu --kernel-name matmul_bloques --launch-count 1 --section SpeedOfLight ./matmul 1024
```

4. En el mismo cuaderno compara con PyTorch, que ya viene instalado y llama a cuBLAS por debajo:

```
import time, torch
n = 1024
a = torch.rand(n, n, device="cuda")
b = torch.rand(n, n, device="cuda")
a @ b
torch.cuda.synchronize()
t0 = time.perf_counter()
for _ in range(20):
    a @ b
torch.cuda.synchronize()
t = (time.perf_counter() - t0) / 20
print(f"{t * 1000:.3f} ms, {2 * n**3 / t / 1e9:.0f} GFLOP/s")
```

**Qué observar:** el orden de las cuatro filas del paso 2 es el de la escalera: ingenuo, coalescido, bloques y cuBLAS, de más lento a más rápido, y la diferencia con cuBLAS de cada fila debe ser 0 (los datos son enteros pequeños, y las sumas exactas). Los saltos serán de la misma forma que los de Boehm, aunque no los mismos valores, porque la GPU y el tamaño son otros. Compara el GFLOP/s de cuBLAS con el pico de 8,1 TFLOP/s de la T4 para ver qué fracción alcanza. En Nsight Compute, la sección *Speed Of Light* da el porcentaje que el *kernel* usa del cómputo y de la memoria: si el de memoria es el más alto, está limitado por memoria, y el perfilador lo dice; con bloques de 32, el modelo del capítulo predice que lo está (techo de 2.560 GFLOP/s, por debajo del pico). `torch.cuda.synchronize()` hace que el reloj espere a la GPU, como el `cudaEventSynchronize` del programa.

### Práctica (en la terminal): Mide cuántos GFLOP/s da la biblioteca en tu propia CPU

Esta práctica corre en cualquier equipo y no necesita GPU: pone en cifras lo que hay entre la versión de libro y la biblioteca. Necesitas Python 3. Solo multiplica dos matrices aleatorias.

```
# Windows (PowerShell)
mkdir $HOME\matmul
cd $HOME\matmul
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install numpy

# macOS y Linux
mkdir -p ~/matmul
cd ~/matmul
python3 -m venv .venv
source .venv/bin/activate
pip install numpy
```

1. Guarda este programa como `gflops.py`:

```
import time
import numpy as np

n = 1024
a = np.random.rand(n, n).astype(np.float32)
b = np.random.rand(n, n).astype(np.float32)
a @ b  # calentamiento: la primera llamada arranca los hilos de la biblioteca

mejor = min(
    (lambda t0: (a @ b, time.perf_counter() - t0)[1])(time.perf_counter())
    for _ in range(10)
)
gflops = 2 * n**3 / mejor / 1e9
print(f"n={n}: {mejor * 1000:.1f} ms, {gflops:.0f} GFLOP/s")
```

2. Córrelo, y luego cambia `n = 1024` por 256 y por 2048 y vuelve a correrlo:

```
# Windows (PowerShell)
python gflops.py

# macOS y Linux
python3 gflops.py
```

**Qué observar:** en el equipo de referencia (un Core i7-6700, con 8 hilos y AVX2, *Advanced Vector Extensions 2*, extensiones vectoriales avanzadas), NumPy dio 183 GFLOP/s (42 % del pico de 435) con n = 1024 en la medición del curso; otras corridas dieron valores muy distintos (de unos 100 a 310) según la carga y el calentamiento; la versión `ijk` de un hilo del capítulo 3 daba 1,1. Con n = 256 la cifra es menor, porque el trabajo no alcanza para ocupar todos los hilos y la biblioteca no puede reutilizar tanto; con 2048 se aproxima al máximo de tu procesador. Esa es la misma idea de la escalera: una biblioteca ajustada a la jerarquía de memoria de tu equipo llega a una fracción grande del pico, y cualquier versión escrita sin pensar en ella no.

> **Un caso real.** **Un equipo que entrena modelos y descubre que su GPU espera.** Un equipo de investigación de la región entrena un modelo de lenguaje pequeño con su propio código en PyTorch, en una GPU de las que se alquilan por horas. El perfilador muestra que la utilización de la GPU es alta, pero el rendimiento es una fracción de lo que dice la hoja de datos. Al mirar los *kernels*, la mayor parte del tiempo está en multiplicaciones de matrices de tamaños que no son múltiplo de 8: los *kernels* de núcleos tensoriales no se activan, y cuBLAS usa una versión más lenta. Rellenan las dimensiones hasta un múltiplo de 8 y pasan el entrenamiento a precisión mixta (FP16 con acumulación en FP32), y el tiempo por paso baja de forma notable sin cambiar el modelo. La lección es la del capítulo: el rendimiento de una GPU no está en la hoja de datos sino en cómo encajan los tamaños y los formatos con los bloques de los *kernels* de la biblioteca.

## La idea clave

La multiplicación de matrices hace $2n^3$ operaciones sobre $3n^2$ datos, una intensidad de $n/6$ FLOP por byte que crece con el tamaño: es un problema de cómputo **si** los datos se reutilizan, y casi todo el esfuerzo es lograrlo. La escalera de Boehm lo muestra en cifras publicadas: la versión ingenua rinde el 1,3 % de cuBLAS; el **acceso coalescido** (intercambiar dos índices) lo lleva al 8,5 %; los **bloques en memoria compartida**, al 12,8 %; los **bloques en registros**, que reutilizan cada dato 8 veces desde el lugar más cercano, al 68,7 %; y las cargas vectorizadas, el ajuste y el *warptiling*, al 93,7 %. Los **núcleos tensoriales** multiplican por 8 el techo de cómputo a cambio de precisión y devuelven la memoria al primer plano. En todos los peldaños el principio es el mismo: subir los datos por la jerarquía de memoria y reutilizarlos lo más cerca posible de la aritmética.

## Pruébate

### Pruébate

- **¿Cuántos FLOP tiene la multiplicación de 1.024 × 1.024 y cuánto tarda a 8,1 TFLOP/s de pico?**
  Respuesta: 2 · 1.024³ = 2.147.483.648 FLOP, unos 2,15 GFLOP; al pico de 8,1 TFLOP/s serían 0,265 ms. Con 309 GFLOP/s, el ritmo de la versión ingenua de Boehm en su GPU, tardaría unos 6,9 ms.
- **En el paso 1, ¿cuántos bytes lee cada multiplicación-suma sin contar cachés y qué intensidad resulta? ¿Qué techo da eso a 320 GB/s?**
  Respuesta: Dos lecturas de 4 B: 8 B por FMA, que hace 2 FLOP: 0,25 FLOP/B. A 320 GB/s el techo es 320 · 0,25 = 80 GFLOP/s.
- **¿Por qué intercambiar `x` e `y` en el paso 2 acelera 6 veces, si el cuerpo del bucle no cambia?**
  Respuesta: Porque cambia qué direcciones piden juntos los hilos de un *warp*: en el paso 1, la lectura de $A$ toca 32 sectores (uno por hilo); en el paso 2, la de $A$ es una difusión de 1 sector y la de $B$, 4 sectores seguidos. El modelo da 33 B frente a 5 B por FMA, 6,6 veces; Boehm midió 6,4.
- **Con bloques de $b \times b$ en memoria compartida, ¿cuánto baja el tráfico global y cuál es la intensidad con $b = 32$?**
  Respuesta: Baja $b$ veces: cada dato subido se usa $b$ veces. La intensidad es $b/4 = 8$ FLOP/B, con un techo de 2.560 GFLOP/s en la T4, menos que su pico de 8.100.
- **¿Por qué el bloque de 8 × 8 resultados por hilo necesita menos lecturas de memoria compartida por operación que el de un resultado?**
  Respuesta: Con 1 resultado, cada FMA necesita 2 lecturas. Con 8 × 8, un hilo lee 8 + 8 = 16 números y hace 64 FMA con ellos: 16/64 = 0,25 lecturas por FMA, ocho veces menos.
- **Con núcleos tensoriales de la T4 (65 TFLOP/s), ¿por qué la memoria vuelve a ser el límite con un bloque de 128 × 128?**
  Respuesta: El quiebre sube a 65.000/320 ≈ 203 FLOP/B, y con FP16 y un bloque de 128 × 128 la intensidad es de 64 FLOP/B: está a la izquierda del quiebre. Hacen falta bloques mayores o más niveles de reutilización.
- **¿Cuántas veces más rápido que el ingenuo es cuBLAS en las cifras de Boehm? ¿Y el *warptiling*?**
  Respuesta: cuBLAS: 23.249,6 / 309,0 ≈ 75 veces. *Warptiling*: 21.779,3 / 309,0 ≈ 70 veces, el 93,7 % de cuBLAS.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son CUTLASS y los *kernels* de «bloques jerárquicos» de NVIDIA, y cómo organizan los niveles bloque, *warp* e instrucción?
   Pista: busca «CUTLASS GEMM hierarchy threadblock warp tile».
2. ¿Qué son TF32, BF16 y FP8, y en qué se diferencian de FP16 en rango y precisión?
   Pista: busca «TF32 BF16 FP8 tensor cores precision range».
3. ¿Qué es el algoritmo de Strassen, que multiplica matrices con menos de $n^3$ multiplicaciones, y por qué las bibliotecas de GPU casi no lo usan?
4. ¿Qué es *split-K* y cuándo conviene repartir la suma sobre $k$ entre varios bloques?
   Pista: busca «split-K GEMM small M N large K».
5. ¿Qué es la fusión de *kernels* (*kernel fusion*) y por qué una multiplicación seguida de una activación se hace mejor en un solo *kernel*?

## Para saber más

### Para saber más

- [How to Optimize a CUDA Matmul Kernel for cuBLAS-like Performance](https://siboehm.com/articles/22/CUDA-MMM) · el artículo de Simon Boehm cuyas cifras usa este capítulo, con el código de cada kernel, en inglés
- [CUTLASS](https://github.com/NVIDIA/cutlass) · las plantillas de C++ de NVIDIA con las que se escriben kernels de multiplicación de matrices con núcleos tensoriales, en inglés
- [Programming Tensor Cores in CUDA 9](https://developer.nvidia.com/blog/programming-tensor-cores-cuda-9/) · el blog de NVIDIA sobre la API wmma, en inglés
- [cuBLAS](https://docs.nvidia.com/cuda/cublas/index.html) · la documentación de la biblioteca, incluida cublasSgemm, en inglés
- [Nsight Compute](https://docs.nvidia.com/nsight-compute/NsightComputeCli/index.html) · el manual del perfilador de línea de comandos ncu, en inglés
- [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) · Kaplan y otros (2020), donde aparece el costo de unas 2N FLOP por token en el paso hacia adelante, en inglés
- [NVIDIA T4](https://www.nvidia.com/en-us/data-center/tesla-t4/) · la ficha pública de la GPU de referencia, en inglés
