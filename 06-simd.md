---
titulo: "SIMD: una instrucción, muchos datos"
curso: "Computación paralela y GPU"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/computacion-paralela/06-simd.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# SIMD: una instrucción, muchos datos

*Cada núcleo del equipo de referencia puede sumar 8 números float con una sola instrucción, pero el filtro de desenfoque que tarda 160 ms suma de uno en uno. Este capítulo recorre el otro nivel de paralelismo, el que vive dentro de cada núcleo: los registros vectoriales, las extensiones SSE, AVX y NEON, cuándo el compilador vectoriza solo y cómo leer su informe cuando no lo logra, los intrínsecos para hacerlo a mano, el orden de los datos en memoria y los condicionales sin saltos. El filtro pasa de 160 ms a 10 ms con una reescritura que el compilador sí entiende, y a 5,7 ms con intrínsecos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/06-simd.html.

El material de Computación está en proceso de curado: puede tener errores.

## Un registro con 4, 8 o 16 números a la vez

El capítulo 5 repartió el filtro entre los núcleos. Cada núcleo, sin embargo, usa una fracción mínima de lo que puede hacer: calcula **un** píxel por instrucción. Dentro de cada núcleo hay otro nivel de paralelismo, y es el que cierra la brecha entre el pico de 435,2 **GFLOP/s** (*giga floating-point operations per second*, mil millones de operaciones de punto flotante por segundo) del equipo de referencia y el 1 GFLOP/s con que arrancó el filtro.

> **Imagínalo así.** Un cortador de galletas con ocho moldes en una sola placa: una presión corta ocho galletas, no una. Pero hay condiciones: la masa debe estar extendida en una fila, los ocho moldes cortan la misma forma, y las ocho galletas se sacan juntas. Si la masa está desordenada, o si cada galleta necesita una forma distinta, la placa de ocho no ayuda. Así es una instrucción vectorial.

**SIMD** (*Single Instruction, Multiple Data*, una instrucción, varios datos) es la categoría de la taxonomía de Flynn del [capítulo 1](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html) que aplica una misma operación a varios datos a la vez. Los procesadores la ofrecen con **registros vectoriales** (*vector registers*), más anchos que los normales: un registro de 256 bits guarda 8 números `float` de 32 bits, 4 `double` de 64 o 32 bytes. Cada posición de un registro se llama **carril** (*lane*), y una instrucción como `vaddps ymm0, ymm1, ymm2` suma los 8 carriles de `ymm1` con los 8 de `ymm2` y deja los 8 resultados en `ymm0`, en el tiempo de una suma.

*Diagrama: **Registros escalares y vectoriales.** Arriba: un registro escalar guarda 1 `float`; un registro XMM de SSE (128 bits), 4; uno YMM de AVX (256 bits), 8, y uno ZMM de AVX-512 (512 bits), 16 (XMM, YMM y ZMM son solo los nombres que Intel dio a los registros de 128, 256 y 512 bits). Abajo: la instrucción `vaddps ymm0, ymm1, ymm2`. Las ocho columnas son los carriles: cada una suma un elemento de a con uno de b, de modo que c₀ = a₀ + b₀, hasta c₇ = a₇ + b₇, todos en la misma instrucción.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-1))

Esto explica el pico del equipo de referencia. Cada núcleo del Core i7-6700 tiene 2 unidades de **multiplicar y sumar fusionado** (**FMA**, *Fused Multiply-Add*: calcula *a* × *b* + *c* en una instrucción y con un solo redondeo, así que cuenta como 2 **FLOP**, *floating-point operations*), y cada una opera sobre 8 carriles de 32 bits: 2 unidades × 8 carriles × 2 FLOP = **32 FLOP por ciclo** en precisión simple (FP32, el `float` de 32 bits), que a 3,4 GHz dan 108,8 GFLOP/s por núcleo y 435,2 GFLOP/s en los 4. El mismo núcleo con instrucciones escalares hace 2 FMA de 1 carril: 4 FLOP por ciclo, 13,6 GFLOP/s. La diferencia es un factor de 8, el número de carriles: un programa que no usa los vectores renuncia al 87 % del procesador, por mucho que use los 4 núcleos.

Además de sumar y multiplicar, las instrucciones vectoriales cargan y guardan 8 números consecutivos, comparan (con un resultado que es una **máscara**, *mask*: un registro con un bit por carril, la sección 6), hacen operaciones lógicas, convierten entre tipos y **reordenan** carriles (*shuffles*). Una carga vectorial es la mejor que hay cuando los datos están juntos en memoria; cuando no lo están, el trabajo de juntarlos se come la ganancia. Ese es el hilo de todo el capítulo: los datos ordenados son los que se vectorizan. Y hay una ventaja que no es de velocidad: una instrucción vectorial gasta casi lo mismo de energía en leer, decodificar y controlar que una escalar, así que 8 operaciones por instrucción son también 8 veces menos energía de control por operación.

## SSE, AVX-512, NEON y SVE: la evolución de las extensiones

Los registros más anchos llegaron por generaciones, cada una con su familia de instrucciones y un nombre:

*Diagrama: **Las extensiones vectoriales y su ancho.** Cada fila es una extensión, con su año y los carriles de 32 bits que caben en su registro. MMX (1997, solo enteros), SSE (1999, 128 bits, 4 `float`), SSE2 (2000, `double` y enteros), AVX (2011, 256 bits, 8 `float`), AVX2 (*Advanced Vector Extensions 2*) y FMA (2013), AVX-512 (2016, 16 `float` y máscaras). En ARM (*Advanced RISC Machines*), NEON (128 bits) y SVE (longitud variable, de 128 a 2.048 bits); en RISC-V (*Reduced Instruction Set Computer Five*, el conjunto de instrucciones abierto), la extensión vectorial (RVV, *RISC-V Vector extension*, versión 1.0, 2021), también de longitud variable.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-2))

- **SSE** (*Streaming SIMD Extensions*, extensiones SIMD de flujo), de Intel en 1999 con el Pentium III, trajo registros de 128 bits (`XMM`) y operaciones sobre 4 `float`. **SSE2**, un año después, agregó `double` y enteros, y desde que AMD llevó x86 a 64 bits (x86-64) es obligatoria: es la base que cualquier compilador asume si no se le pide otra cosa.
- **AVX** (*Advanced Vector Extensions*, 2011) llevó los registros a 256 bits (`YMM`), y **AVX2** y **FMA** (Haswell, 2013) completaron los enteros anchos y el multiplicar-sumar fusionado. Es el nivel del equipo de referencia.
- **AVX-512** (2016, primero en los Xeon Phi y en los Xeon de servidor) usa registros de 512 bits (`ZMM`), 32 de ellos, y **registros de máscara** (`k0` a `k7`) que dejan activar o apagar cada carril de una operación. En los primeros procesadores que lo tuvieron, usar instrucciones de 512 bits bajaba la frecuencia del núcleo; Intel lo retiró de los procesadores de escritorio de generaciones posteriores, y AMD lo incorporó en su arquitectura Zen 4, de 2022.
- **NEON** es la extensión de 128 bits de ARM, presente desde ARMv7 y obligatoria en ARMv8: es lo que usan los teléfonos y los procesadores Apple de la serie M. **SVE** (*Scalable Vector Extension*, extensión vectorial escalable, anunciada en 2016) cambia la idea: el ancho del registro lo decide cada procesador, entre 128 y 2.048 bits, y el programa **no lo escribe**: usa **predicados** (*predicates*, registros de máscara) para decir cuántos carriles quedan por procesar, de modo que el mismo binario corre en un procesador de 256 bits (el Graviton 3, un procesador de servidor de Amazon Web Services) y en uno de 512 (el A64FX de Fujitsu, el de un supercomputador japonés). **RVV**, ratificada en 2021, sigue la misma filosofía.

Hay una consecuencia práctica que sorprende a quien compila por primera vez: un compilador que apunta a x86-64 genérico emite solo SSE2 (4 carriles), aunque el procesador tenga AVX2 o AVX-512, porque el binario debe correr en cualquier equipo de la familia. Para usar los 8 carriles hay que pedirlo (`-mavx2`, o `-march=native`, que usa todo lo que tiene la máquina que compila), y el binario resultante falla con «instrucción ilegal» en un procesador más viejo. Las bibliotecas serias evitan el dilema con **despacho en tiempo de ejecución** (*runtime dispatch*): compilan varias versiones de cada función y eligen la mejor al arrancar según lo que informa el procesador. La biblioteca de C de Linux (glibc) lo hace para `memcpy` y `strlen`.

## Autovectorización: cuándo el compilador la logra y cómo leer su informe

No hace falta escribir a mano para usar los vectores. La **autovectorización** (*auto-vectorization*) es la optimización con que el compilador reescribe un bucle escalar para que cada vuelta procese varios elementos. Está activa en Clang (el compilador de C del proyecto **LLVM**) desde `-O2` y en **GCC** (*GNU Compiler Collection*) desde `-O3` (y desde `-O2`, con criterios más prudentes, a partir de GCC 12). Para que ocurra, el bucle tiene que cumplir condiciones que el compilador comprueba una por una:

1. Que se sepa cuántas vueltas da (un contador que va de un valor a otro).
2. Que las iteraciones sean **independientes**: ninguna lee algo que otra escribe.
3. Que los accesos sean **consecutivos** (paso 1): `x[i]`, no `x[idx[i]]`.
4. Que los punteros no se solapen. Si el compilador no puede probarlo, inserta una comprobación en tiempo de ejecución, o se le promete con `restrict`.
5. Que no haya una **reducción de punto flotante** (una variable que acumula): sumar en otro orden cambia el resultado, y el compilador no tiene permiso de cambiarlo salvo que se lo des (`-ffast-math` o `#pragma omp simd reduction(+:s)`). Es la misma no asociatividad de la suma del capítulo 5.
6. Que el **modelo de costo** (*cost model*) diga que compensa: un bucle de 9 vueltas, o con mucho código de preparación, no gana nada.

*Diagrama: **Las seis preguntas de la autovectorización.** Cada bucle baja por la columna de la izquierda. Si falla una pregunta, sale por la derecha con el mensaje que da Clang: una dependencia entre iteraciones (`y[i] = y[i-1] * ...`) da *Backward loop carried data dependence*; un acceso indirecto (`x[idx[i]]`), *cannot identify array bounds*; una suma de `float`, *cannot prove it is safe to reorder floating-point operations*; un bucle corto, *the cost-model indicates that vectorization is not beneficial*. Si pasa todo, informa *vectorized loop* con el ancho (carriles) y las iteraciones entrelazadas.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-3))

Se le pide el informe al compilador (Clang, GCC o **MSVC**, el compilador de Microsoft Visual C++), y es el primer paso de cualquier optimización de vectores:

| Compilador | Opciones del informe |
|---|---|
| Clang | `-O3 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize` |
| GCC | `-O3 -fopt-info-vec-optimized -fopt-info-vec-missed` |
| MSVC | `/O2 /Qvec-report:2` |

Veamos qué pasa con el filtro, en el equipo de referencia, con Clang 20 (invocado con `zig cc`, que compila por omisión para el procesador local: carriles de 8). El filtro del curso, con `limitar` en el bucle interno, **no vectoriza**, y el informe da dos razones apiladas. La primera, en el bucle de `dx`: *cannot prove it is safe to reorder floating-point operations*, porque `suma` es una reducción de `float`. La segunda es de fondo: aunque se permitiera reordenar, el índice `xx` que sale de `limitar(x + dx, 0, ancho - 1)` no avanza de uno en uno, y una carga vectorial necesita 8 elementos consecutivos. Con `-ffast-math` el compilador vectoriza ese bucle con **cargas dispersas** (*gather*, que lee 8 direcciones sueltas), y el filtro baja solo de 160 a 142 ms.

La salida es reescribir el programa para que cumpla las condiciones. Primero, **rellenar** la imagen: copiarla en otra de (1920 + 2r) × (1080 + 2r) píxeles con los bordes repetidos, de modo que `limitar` desaparece del bucle interno.

```
void rellenar(const float *ent, float *pad, int ancho, int alto, int r) {
    int pa = ancho + 2 * r;                          // ancho de la imagen rellenada
    for (int y = 0; y < alto + 2 * r; y++) {
        int yy = limitar(y - r, 0, alto - 1);
        for (int x = 0; x < pa; x++)
            pad[y * pa + x] = ent[yy * ancho + limitar(x - r, 0, ancho - 1)];
    }
}
```

Con la imagen rellenada, el bucle interno suma 9 floats seguidos, sin saltos. Pero sigue siendo una reducción en una variable (`suma`): el informe repite la queja, y con `-ffast-math` vectoriza un bucle de 9 vueltas, que apenas llena un vector de 8 carriles. La idea decisiva es **cambiar el eje que se vectoriza**: en vez de que cada carril sume un trozo del mismo píxel, que cada carril calcule un píxel distinto, el siguiente en x. Se logra poniendo el bucle de `x` como el más interno, de modo que acumule en la fila de salida:

```
void desenfocar_filas(const float *pad, float *sal, int ancho, int alto, int r) {
    int pa = ancho + 2 * r;
    float escala = 1.0f / ((2 * r + 1) * (2 * r + 1));
    for (int y = 0; y < alto; y++) {
        float *fila_sal = sal + y * ancho;
        for (int x = 0; x < ancho; x++) fila_sal[x] = 0.0f;
        for (int dy = 0; dy <= 2 * r; dy++)
            for (int dx = 0; dx <= 2 * r; dx++) {
                const float *fila = pad + (y + dy) * pa + dx;
                for (int x = 0; x < ancho; x++)     // este bucle sí vectoriza
                    fila_sal[x] += fila[x];
            }
        for (int x = 0; x < ancho; x++) fila_sal[x] *= escala;
    }
}
```

El bucle interno ya cumple todo: 1.920 vueltas, cada una independiente, accesos consecutivos y sin reducción (cada `fila_sal[x]` es una suma distinta). Clang informa `vectorized loop (vectorization width: 8, interleaved count: 4)`: 8 carriles, y 4 vectores en vuelo a la vez. El resultado es el mismo, bit a bit, porque cada píxel suma sus 81 valores en el mismo orden que antes. Mejor de 9 corridas, radio 4, un solo hilo, en el equipo de referencia:

| Versión | Tiempo | GFLOP/s | Contra el original |
|---|---|---|---|
| Original (con `limitar`) | 160,5 ms | 1,05 | 1,0× |
| Relleno, suma en una variable | 107 ms | 1,57 | 1,5× |
| Por filas, sin vectorizar (`-fno-vectorize`) | 70,6 ms | 2,38 | 2,3× |
| Por filas, SSE2 (4 carriles) | 18,8 ms | 8,9 | 8,5× |
| Por filas, AVX2 (8 carriles) | 10,05 ms | 16,7 | 16× |

Lo que cada paso aporta se lee en la tabla. Quitar `limitar` y recorrer en filas, sin vectorizar nada, ya ahorra más de la mitad del tiempo (70,6 ms): menos comparaciones y accesos contiguos que la caché sirve mejor. Vectorizar con 4 carriles baja de 70,6 a 18,8 ms (3,75 veces) y con 8 carriles, a 10,05 ms (7,0 veces): casi el número de carriles, la señal de que el bucle es de cálculo. Esas dos filas son **el mismo código fuente** compilado para la base de x86-64 (SSE2, 4 carriles) y para un procesador con AVX2 (8 carriles).

*Diagrama: **El filtro, versión a versión.** Barras de GFLOP/s en el equipo de referencia (radio 4, mejor de 9; un solo hilo salvo la última barra): original 1,05; con relleno y suma en una variable, 1,57; por filas sin vectorizar, 2,38; con SSE2, 8,9; con AVX2, 16,7; a mano con intrínsecos y cuatro acumuladores, 29,5, y a mano con 4 hilos, 63,4. Las líneas de trazos marcan el pico escalar de un núcleo (13,6) y el techo de un núcleo que solo suma con AVX2 (54,4).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-4))

### Práctica (en la terminal): Pide al compilador el informe de vectorización de cuatro bucles

Vas a guardar un archivo con cuatro funciones pequeñas, cada una con un motivo distinto para vectorizar o no, y a compilarlo (sin enlazar: solo se pide el informe, no se crea ningún programa). No ejecuta nada.

```
/* bucles.c */
void saxpy(int n, float a, const float *x, float *y) {
    for (int i = 0; i < n; i++)
        y[i] = y[i] + a * x[i];
}

float suma(int n, const float *x) {
    float s = 0.0f;
    for (int i = 0; i < n; i++)
        s += x[i];
    return s;
}

void indirecto(int n, const float *x, const int *idx, float *y) {
    for (int i = 0; i < n; i++)
        y[i] = x[idx[i]];
}

void recurrencia(int n, float *y) {
    for (int i = 1; i < n; i++)
        y[i] = y[i - 1] * 0.5f + 1.0f;
}
```

```
# Windows (PowerShell)
cl /O2 /arch:AVX2 /Qvec-report:2 /c bucles.c

# macOS
clang -O3 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize -c bucles.c

# Linux
gcc -O3 -fopt-info-vec-optimized -fopt-info-vec-missed -c bucles.c
clang -O3 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize -c bucles.c
```

1. En Windows, `cl` es el compilador de Visual Studio: ábrelo desde «Developer PowerShell for VS». Con Clang para Windows o con WSL (*Windows Subsystem for Linux*), usa los comandos de Linux.
2. Los informes de GCC y de MSVC usan otras palabras que los de Clang, pero hablan de lo mismo; MSVC identifica cada mensaje con un código (`C5001` para un bucle vectorizado, `C5002` para uno que no).
3. Repite con `-ffast-math` (en MSVC, `/fp:fast`) y compara los mensajes de `suma`.

**Qué observar:** `saxpy` se vectoriza en todos. Con Clang 20 sobre un procesador con AVX2, el informe fue *vectorized loop (vectorization width: 8, interleaved count: 4)*. `suma` no: *cannot prove it is safe to reorder floating-point operations*; con `-ffast-math` sí se vectoriza, y el resultado de la suma puede cambiar en los últimos dígitos. `indirecto` no se vectoriza (*cannot identify array bounds*), y `recurrencia` tampoco, con el motivo exacto: *Backward loop carried data dependence*, porque cada vuelta necesita el resultado de la anterior y no hay nada que hacer salvo cambiar el algoritmo. Cambia `-O3` por `-O2` y por `-O1` y mira cuál es el nivel mínimo en que cada compilador empieza a vectorizar `saxpy`.

## Intrínsecos: vectorizar a mano

Cuando el compilador no vectoriza lo que se quiere, o lo hace peor de lo posible, se escribe a mano con **intrínsecos** (*intrinsics*): funciones de C que el compilador traduce una a una a instrucciones vectoriales, y que además se encarga de asignar los registros. En x86 viven en `<immintrin.h>`, con tipos como `__m256` (8 `float`) y nombres con el patrón `_mm256_` + operación + `_ps` (*packed single*, 4 bytes):

```
#include <immintrin.h>

/* Se compila con -mavx2 (o -march=native). Cada carril acumula en el mismo orden que la versión escalar. */
void desenfocar_avx2(const float *pad, float *sal, int ancho, int alto, int r) {
    int pa = ancho + 2 * r;
    __m256 escala = _mm256_set1_ps(1.0f / ((2 * r + 1) * (2 * r + 1)));   // 8 copias de la escala
    for (int y = 0; y < alto; y++)
        for (int x = 0; x + 32 <= ancho; x += 32) {          // 32 píxeles por vuelta
            __m256 a0 = _mm256_setzero_ps(), a1 = a0, a2 = a0, a3 = a0;
            for (int dy = 0; dy <= 2 * r; dy++) {
                const float *fila = pad + (y + dy) * pa + x;
                for (int dx = 0; dx <= 2 * r; dx++) {
                    a0 = _mm256_add_ps(a0, _mm256_loadu_ps(fila + dx));
                    a1 = _mm256_add_ps(a1, _mm256_loadu_ps(fila + dx + 8));
                    a2 = _mm256_add_ps(a2, _mm256_loadu_ps(fila + dx + 16));
                    a3 = _mm256_add_ps(a3, _mm256_loadu_ps(fila + dx + 24));
                }
            }
            float *s = sal + y * ancho + x;
            _mm256_storeu_ps(s,      _mm256_mul_ps(a0, escala));
            _mm256_storeu_ps(s + 8,  _mm256_mul_ps(a1, escala));
            _mm256_storeu_ps(s + 16, _mm256_mul_ps(a2, escala));
            _mm256_storeu_ps(s + 24, _mm256_mul_ps(a3, escala));
        }
    /* (el programa del curso también atiende los píxeles que sobran cuando el ancho no es múltiplo de 32) */
}
```

Aquí cada vuelta calcula 32 píxeles de salida con 4 acumuladores de 8 carriles que viven en registros durante las 81 sumas, y solo se toca la memoria para leer (`_mm256_loadu_ps`, una carga que no exige dirección alineada) y para escribir el resultado una vez. Por eso supera al código que escribió el compilador: la versión por filas escribe y vuelve a leer `fila_sal` en cada suma. Los 4 acumuladores no son un adorno: con **uno solo**, cada suma espera el resultado de la anterior, y la versión con un acumulador tarda 13,5 ms, **más lenta** que la del compilador. Una suma vectorial tiene una latencia de unos 4 ciclos y el núcleo puede iniciar 2 por ciclo, así que para llenar sus dos unidades haría falta tener unas 8 cadenas independientes en vuelo. La medición lo confirma sin ser una proporción exacta (el procesador solapa algo los bloques vecinos): de 1 a 4 acumuladores el tiempo baja solo 2,4 veces, y con 8 sigue bajando:

| Versión (r = 4, un hilo) | Tiempo | GFLOP/s |
|---|---|---|
| Por filas, la que vectorizó el compilador | 10,05 ms | 16,7 |
| A mano, 1 acumulador de 8 carriles | 13,5 ms | 12,4 |
| A mano, 2 acumuladores | 8,6 ms | 19,5 |
| A mano, 4 acumuladores (la del capítulo) | 5,7 ms | 29,5 |
| A mano, 8 acumuladores | 4,4 ms | 38 |

Con 4 todavía manda la latencia; con 8 ya no (las filas de 2 y 8 acumuladores se midieron con `herramientas/programas/06-acumuladores.c`, que con 4 dio 5,4 ms: la variación entre corridas es de unos 0,3 ms). El techo existe y se puede calcular: cada suma necesita una carga, y el procesador hace 2 cargas por ciclo, así que no más de 2 sumas vectoriales por ciclo, o 16 FLOP por ciclo y 54,4 GFLOP/s a 3,4 GHz. El filtro solo suma, no multiplica y suma: nunca puede usar la mitad que aportan las FMA, y por eso su techo es 54,4 y no el pico de 108,8. La versión a mano, con 29,5, llega a poco más de la mitad de ese techo. Y esa versión es 28 veces más rápida que el original.

Escribir a mano tiene precio: el código solo compila para una familia de procesadores. El mismo bucle en ARM, con NEON (`<arm_neon.h>`), es `float32x4_t a = vaddq_f32(vld1q_f32(p), vld1q_f32(q)); vst1q_f32(r, a);` con 4 carriles, y hay que mantener las dos versiones. Para no hacerlo, existen las **extensiones de vectores** de GCC y Clang (`typedef float v8f __attribute__((vector_size(32)))`, con operadores normales), bibliotecas de C++ que unifican las plataformas (**Highway** de Google, **xsimd**, `std::simd` en el estándar de C++ más reciente) y `#pragma omp simd`, la directiva del capítulo 5 que le ordena al compilador vectorizar un bucle que él, solo, se negaba a tocar.

> **Laboratorio interactivo: Carriles vectoriales: mira el filtro procesar 8 píxeles por instrucción y cómo un if se vuelve una máscara**
>
> Con los valores por omisión, el vector cubre los píxeles 60 a 67 de la fila 0, que cruzan el borde de una casilla de la foto: cuatro carriles quedan oscuros y cuatro claros. Mira la máscara y las dos ramas calculadas en todos los carriles. Cambia el ancho a 4 y a 16 carriles y compara cuántos vectores hacen falta para una fila. Cambia de operación a «Limitar un índice al borde» y mueve la posición a 0 para ver cómo `min` y `max` reemplazan los `if` de `limitar`.
>
> La foto es la del curso: un tablero de casillas de 64 píxeles con un degradado horizontal, y el valor de un píxel va de 0 a 1. El rectángulo azul sobre la franja es lo que cabe en un registro vectorial. Con x = 60 y 8 carriles, el vector cruza el borde de una casilla en x = 64: cuatro carriles quedan oscuros y cuatro claros, justo lo que hace falta para ver una máscara.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/06-simd.html#06-lab-1

## Arreglo de estructuras frente a estructura de arreglos

Un programa de simulación guarda una lista de partículas con una posición, una velocidad, una masa y una carga. Lo natural es una **estructura** por partícula y un arreglo de ellas: **arreglo de estructuras** (*Array of Structures*, **AoS**). Lo vectorizable es lo contrario: una **estructura de arreglos** (*Structure of Arrays*, **SoA**), con un arreglo por campo.

```
typedef struct { float x, y, z, vx, vy, vz, masa, carga; } Particula;   // AoS: 32 B por partícula
Particula p[N];

typedef struct { float *x, *y, *z, *vx, *vy, *vz, *masa, *carga; } Particulas;  // SoA: un arreglo por campo
Particulas q;     // q.x[i], q.vx[i], ...
```

*Diagrama: **AoS frente a SoA con vectores de 8 carriles.** Arriba, tres partículas en memoria como AoS: cada una ocupa 8 `float` seguidos (x, y, z, vx, vy, vz, masa, carga), de modo que una carga vectorial de 8 `float` trae **una** partícula, con un valor de cada campo. Para juntar 8 valores de `vx` hay que cargar 8 partículas y reordenar los carriles (unas 24 instrucciones de reordenamiento si se juntan los 8 campos; 18 para los 6 que usa `avanzar`). Abajo, SoA: una carga trae 8 valores consecutivos de `vx`, de 8 partículas distintas; los carriles ya están llenos y no hace falta reordenar nada. Además, solo se leen los campos que la operación usa.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-5))

La diferencia solo se ve cuando se vectoriza. Con `avanzar` (la posición más la velocidad por el paso `dt`) sobre 4.096 partículas, que caben en la caché L2, mejor de 10 corridas, `-O2`:

| Operación (4.096 partículas) | AoS | SoA | SoA es |
|---|---|---|---|
| `avanzar`, sin vectorizar | 5,6 µs | 5,7 µs | igual |
| `avanzar`, vectorizada | 4,6 µs | 1,3 µs | 3,5 veces más rápida |
| Energía cinética con `-ffast-math` | 3,7 µs | 0,7 µs | 5,5 veces más rápida |

Sin vectorizar, las dos disposiciones tardan lo mismo, un resultado que enseña que la disposición de datos no es un problema de «código lento» sino de **qué le permite hacer al hardware**. Con 1.048.576 partículas ya no caben en la caché y manda la memoria: `avanzar` tarda unos 2,9 ms en AoS y 1,6 ms en SoA. La razón se puede contar: en AoS cada línea de caché trae los 8 campos, se usen o no, y como `avanzar` escribe, hay que devolver las líneas enteras (32 MiB leídos más 32 escritos, 64 MiB); en SoA solo viajan los arreglos que se usan (24 MiB leídos, 12 de los 3 arreglos modificados, 36 MiB). La relación es 1,8, justo la medida.

> **Laboratorio interactivo: AoS frente a SoA: reorganiza los datos de una lista de partículas y mira cuántas cargas vectoriales necesita cada forma**
>
> Con la operación «Avanzar», 8 campos y 8 carriles, SoA necesita 6 cargas por cada 8 partículas, y AoS 8 cargas y unos 18 reordenamientos; con «Sumar solo la masa», AoS sigue trayendo todos los campos de cada partícula. Pasa a 16 campos: la lista se vuelve el doble de pesada en AoS y no cambia en SoA. Cambia de 8 a 4 y a 16 carriles y de 1.048.576 a 4.096 partículas, y mira qué cuesta más en cada caso: los reordenamientos o el tráfico de la memoria.
>
> Los reordenamientos son una estimación: pasar de W partículas consecutivas a un vector por campo es una transposición, que cuesta del orden de k × log₂(W) instrucciones de reordenamiento con k campos útiles (8 × 8 con 8 carriles: 24). El tráfico de memoria cuenta las líneas que hay que traer y, si la operación escribe, devolver: en AoS cada línea trae todos los campos aunque se use solo uno. En el equipo de referencia, con 1.048.576 partículas y `-O2`, avanzar tardó 2,9 ms en AoS y 1,6 ms en SoA, y la energía, 2,2 ms y 1,3 ms.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/06-simd.html#06-lab-2

Hay un punto intermedio, el **AoSoA** (*Array of Structures of Arrays*): bloques de 8 o 16 partículas con un pequeño arreglo por campo dentro, que conserva la localidad de una partícula y los carriles llenos. Y el mismo principio, guardar cada campo junto, está detrás de las bases de datos de columnas y del formato **Apache Arrow**, que guardan cada columna de una tabla en un bloque contiguo y la procesan con instrucciones vectoriales, y de los sistemas de entidades y componentes de los motores de videojuegos.

## Condicionales sin saltos: máscaras y mezclas

Un `if` dentro de un bucle parece incompatible con los vectores: ¿qué rama sigue el vector, si el carril 2 cumple la condición y el 5 no? La respuesta es que **no hay rama**: se calculan las dos en todos los carriles y se elige después, carril por carril. La comparación vectorial produce una **máscara** (*mask*): un registro del mismo ancho con todos los bits en 1 en los carriles que cumplen la condición y en 0 en los demás. Una **mezcla** (*blend*) usa esa máscara para tomar, en cada carril, el valor de una rama o de la otra.

```
/* r = (v > 0,5) ? v * 0,5 : v * 2, en 8 píxeles a la vez */
__m256 v   = _mm256_loadu_ps(p);
__m256 m   = _mm256_cmp_ps(v, _mm256_set1_ps(0.5f), _CMP_GT_OQ);   // máscara: todo 1s o todo 0s por carril
__m256 si  = _mm256_mul_ps(v, _mm256_set1_ps(0.5f));               // rama «sí», en los 8 carriles
__m256 no  = _mm256_mul_ps(v, _mm256_set1_ps(2.0f));               // rama «no», en los 8 carriles
__m256 r   = _mm256_blendv_ps(no, si, m);                          // m ? si : no
_mm256_storeu_ps(out, r);
```

*Diagrama: **Un `if` sin saltos.** Cinco filas de 8 carriles sobre los píxeles 60 a 67 de la fila 0. La entrada (`_mm256_loadu_ps`) vale 0,009 a 0,010 en los 4 primeros y 0,710 en los 4 últimos. La comparación con 0,5 (`_mm256_cmp_ps`) da la máscara 0 0 0 0 1 1 1 1. Se calculan las dos ramas en todos los carriles: *v* × 0,5 y *v* × 2. La mezcla (`_mm256_blendv_ps`) toma la rama «sí» donde la máscara es 1 (verde) y la «no» donde es 0 (violeta): el resultado es 0,019 en los primeros carriles y 0,355 en los últimos.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/06-simd.html#06-diagrama-6))

Es la técnica con que se escribe sin saltos todo lo que parece una decisión: el valor absoluto, el mínimo y el máximo (que tienen instrucciones propias: `_mm256_min_ps` y `_mm256_max_ps`), el **recorte** (*clamp*) a un rango y la función `limitar` del filtro, que con `min` y `max` deja de ser dos `if` y pasa a ser dos instrucciones. El costo se paga en tiempo: ambas ramas se calculan siempre, y por eso conviene cuando las ramas son baratas. Si una rama es cara y poco frecuente, se pregunta antes si algún carril la necesita (`_mm256_movemask_ps` da un entero con un bit por carril) y se salta el vector entero cuando la máscara es cero. Hay un cuidado de corrección: los carriles descartados también ejecutan la rama, así que una división por cero en la rama «sí» produce infinito o NaN (*Not a Number*, no es un número) en esos carriles; la mezcla los ignora, pero la operación sigue costando.

AVX-512 y SVE hacen lo mismo con una **máscara de predicado** (*predicate*) que acompaña a cada instrucción y apaga los carriles que no corresponden, sin necesidad de calcular y mezclar. Y el mismo problema reaparece, con otro nombre, en la GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico): cuando los hilos de un grupo toman ramas distintas, el hardware ejecuta las dos una tras otra. Es la **divergencia** del [capítulo 8](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html).

## SIMD en el navegador: WebAssembly SIMD

Los vectores también llegaron a la web. **WebAssembly** (*Wasm*), el formato de bajo nivel que los navegadores ejecutan a velocidad cercana a la nativa (su compilación está en el [capítulo de WebAssembly de Compiladores](https://aaramirez.github.io/compiladores/11-webassembly.html)), tiene desde 2021 la extensión **SIMD**: un único tipo de registro de 128 bits, `v128`, con operaciones como `f32x4.add` (4 `float`), `i8x16.add` (16 enteros de 8 bits) o `f32x4.mul`. Funciona en Chrome desde la versión 91 (mayo de 2021), en Firefox desde la 89 (junio de 2021) y en Safari desde la 16.4 (marzo de 2023).

Eligieron 128 bits y no más porque es lo que tienen en común todos los procesadores en que corre un navegador: SSE en x86 y NEON en ARM. El navegador traduce cada instrucción `f32x4.add` a la que tenga el procesador. Se usa de dos maneras:

```
emcc -O3 -msimd128 filtro.c -o filtro.html
```

Con **Emscripten**, el compilador de C a WebAssembly basado en LLVM, la opción `-msimd128` activa la autovectorización que ya conoces, con 4 carriles. Y se puede escribir a mano con los intrínsecos de `<wasm_simd128.h>` (`wasm_v128_load`, `wasm_f32x4_add`, `wasm_v128_store`), con la misma lógica de los intrínsecos de x86. Un programa que usa SIMD debe comprobar antes si el navegador lo soporta, porque un módulo con instrucciones desconocidas ni siquiera se carga. Una extensión posterior, **SIMD relajado** (*relaxed SIMD*), agrega el multiplicar-sumar fusionado y otras operaciones cuyo resultado puede variar un poco entre procesadores.

### Práctica (en el navegador): Averigua si tu navegador soporta WebAssembly SIMD

Vas a pegar una línea en la consola de las herramientas de desarrollo. La línea le pide al navegador que valide un módulo de WebAssembly diminuto (31 bytes) que usa una instrucción SIMD; no descarga nada.

1. Abre una pestaña en blanco de Chrome, Edge o Firefox y pulsa F12 (en macOS, Opción + Comando + I). Elige la pestaña «Consola».
2. Pega esta línea y pulsa Intro:

```
WebAssembly.validate(new Uint8Array([0,97,115,109,1,0,0,0,1,5,1,96,0,1,123,3,2,1,0,10,10,1,8,0,65,0,253,15,253,98,11]))
```

**Qué observar:** `true` si el navegador entiende SIMD y `false` si no. En un navegador actual debe dar `true`; la misma línea dio `true` en Node.js 24. Lo que valida es un módulo que crea un vector `v128` y le aplica una operación SIMD (`i8x16.popcnt`): si tu navegador es de hace años, o si estás en un entorno con SIMD desactivado, dará `false`, y un programa de verdad tendría que traer una versión sin SIMD como respaldo. La biblioteca `wasm-feature-detect`, de Google, hace esta misma clase de comprobación.

> **Un caso real.** En 2019, Geoff Langdale y Daniel Lemire publicaron **simdjson**, un lector de **JSON** (*JavaScript Object Notation*, el formato de texto de intercambio de datos más común de la web) que usa las instrucciones vectoriales de x86 (SSE, AVX2 y después AVX-512) para recorrer el texto 32 o 64 bytes por instrucción, en vez de carácter por carácter. Clasifica de un solo golpe qué bytes son comillas, llaves y espacios con comparaciones vectoriales, y calcula con máscaras dónde empieza y termina cada cadena. Fue el primer lector de JSON conforme al estándar que procesó gigabytes por segundo en un solo núcleo, con la cuarta parte o menos de las instrucciones que un lector de referencia como RapidJSON. Hoy se usa dentro de bases de datos y de herramientas de uso diario. La lección es que SIMD no sirve solo para números: cualquier tarea de recorrer y clasificar datos que estén juntos en memoria, desde el texto hasta el cifrado, se puede vectorizar, y es también la razón por la que `strlen` y `memcpy` de tu biblioteca de C ya son vectoriales sin que lo sepas.

> **En la práctica.** **SIMD y los hilos se multiplican, pero ya no escalan como antes.** El filtro por filas, vectorizado por el compilador, tarda 11,5 ms con un hilo y 4,6 ms con 4 hilos, 2,5 veces; el de intrínsecos pasa de 6,3 a 2,7 ms, 2,3 veces (mediciones con hilos POSIX, *Portable Operating System Interface*, los hilos estándar de Unix; mejor de varias corridas). Con 8 hilos no mejora. Contra el original de un hilo (160,5 ms), la versión de intrínsecos con 4 hilos es **60 veces más rápida**, unos 63 GFLOP/s, el 15 % del pico de 435,2. El capítulo 5 aceleró el filtro 3,55 veces con 4 hilos porque cada hilo era lento; con el cálculo vectorizado, cada hilo consume memoria y cachés tan rápido que los 4 se estorban. A partir de aquí el límite lo pone la jerarquía de memoria, el *roofline* del [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html) y no el cálculo.

## La idea clave

Un registro vectorial guarda 4, 8 o 16 números en **carriles**, y una instrucción **SIMD** opera sobre todos a la vez. Es lo que separa el pico escalar de un núcleo (13,6 GFLOP/s) del pico con AVX2 y FMA (108,8): un factor de 8. Las extensiones (SSE, AVX, AVX-512, NEON, SVE) ensanchan los registros, y el compilador por omisión usa solo la base (SSE2) salvo que se le pida más. La **autovectorización** exige iteraciones independientes, accesos consecutivos, punteros que no se solapan y que una reducción de `float` no se reordene; su informe (`-Rpass-missed=loop-vectorize`) dice qué falló. Con el filtro, reescribir el programa para que cada carril calcule un píxel distinto lo llevó de 160 a 10 ms, y los **intrínsecos** con cuatro acumuladores, a 5,7 ms (28 veces el original). El orden de los datos decide: la **estructura de arreglos** llena los carriles y el arreglo de estructuras los vacía. Los condicionales se resuelven con **máscaras y mezclas**, calculando las dos ramas. Dentro de cada núcleo hay otro nivel de paralelismo: los datos ordenados en memoria son los que se vectorizan.

## Pruébate

### Pruébate

- **¿Cuántos FLOP por ciclo hace un núcleo del equipo de referencia con AVX2 y FMA en FP32, y cuántos escalar? ¿Qué pico da cada uno a 3,4 GHz?**
  Respuesta: Con AVX2 y FMA, 2 unidades × 8 carriles × 2 FLOP = 32 FLOP por ciclo, 108,8 GFLOP/s. Escalar, 2 unidades × 1 carril × 2 = 4 FLOP por ciclo, 13,6 GFLOP/s. El cociente es 8, el número de carriles.
- **¿Por qué Clang no vectoriza el filtro original?**
  Respuesta: Por dos razones: la suma de `float` en la variable `suma` es una reducción y el compilador no puede reordenarla (*cannot prove it is safe to reorder floating-point operations*), y el índice que sale de `limitar` no avanza de uno en uno, así que una carga vectorial no sirve y haría falta una lectura dispersa.
- **En la versión «por filas», ¿qué calcula cada carril del vector? ¿Por qué eso evita el problema de la reducción?**
  Respuesta: Cada carril calcula un píxel distinto, el siguiente en x. Cada carril hace su propia suma de 81 valores, sin combinarse con los otros, así que no hay reducción entre carriles y el orden de cada suma no cambia.
- **Una fila de 1.920 píxeles, vectores de 8 carriles. ¿Cuántas iteraciones vectoriales hay y cuántos píxeles sobran? ¿Y con 16 carriles?**
  Respuesta: 1.920 / 8 = 240 iteraciones y no sobra ninguno; con 16 carriles, 120 y tampoco. Si el ancho no fuera múltiplo, los últimos píxeles se procesan uno por uno, en un «resto» escalar.
- **¿Por qué la versión de intrínsecos con un solo acumulador es más lenta que la que escribió el compilador?**
  Respuesta: Porque cada suma depende del resultado de la anterior: queda una cadena de dependencias, y la latencia de la suma (unos 4 ciclos) manda en vez de las 2 unidades de suma. Con 4 acumuladores independientes el procesador solapa las sumas y la versión baja de 13,5 a 5,7 ms, y con 8 a unos 4,4 ms.
- **¿Por qué AoS y SoA tardan lo mismo cuando se desactiva la vectorización?**
  Respuesta: Porque sin vectores cada elemento se procesa con instrucciones escalares y el orden de los datos solo importa por la caché, que con 4.096 partículas no es problema. La disposición solo decide cuando hay que llenar carriles con elementos consecutivos del mismo campo.
- **Con la mezcla del capítulo (si *v* > 0,5, *v* × 0,5; si no, *v* × 2), ¿cuánto da un carril con *v* = 0,71? ¿Y uno con *v* = 0,0094?**
  Respuesta: El primero cumple la condición: 0,71 × 0,5 = 0,355. El segundo no: 0,0094 × 2 = 0,0188. Ambos carriles calculan las dos ramas y la máscara decide.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre una carga alineada (`_mm256_load_ps`) y una no alineada (`_mm256_loadu_ps`), y cuándo cuesta más la segunda?
   Pista: busca «unaligned vector load cache line split penalty».
2. ¿Qué es la vectorización SLP (*superword-level parallelism*) y en qué se distingue de la vectorización de bucles?
   Pista: busca «SLP vectorizer LLVM superword».
3. ¿Cómo funciona `ifunc` de GNU y qué hace el atributo `target_clones`?
   Pista: busca «GNU ifunc function multiversioning target_clones».
4. ¿Qué es una «licencia» de frecuencia (*frequency license*) y qué la determina en un procesador con instrucciones anchas?
   Pista: busca «AVX-512 license downclocking Skylake-X».
5. ¿Cómo se escribe un bucle en SVE sin conocer el ancho del registro? ¿Qué hace la instrucción `whilelt`?
   Pista: busca «SVE vector length agnostic loop whilelt predicate».

## Para saber más

### Para saber más

- [Referencia de instrucciones x86 de Felix Cloutier](https://www.felixcloutier.com/x86/) · cada instrucción, con el intrínseco de C que la genera, derivada de los manuales de Intel, en inglés
- [Auto-Vectorization in LLVM](https://llvm.org/docs/Vectorizers.html) · cómo decide Clang vectorizar un bucle y qué significan sus mensajes, en inglés
- [Arm C Language Extensions: intrínsecos de NEON](https://arm-software.github.io/acle/neon_intrinsics/advsimd.html) · el catálogo de intrínsecos de NEON, en inglés
- [Agner Fog, «Optimizing software in C++»](https://www.agner.org/optimize/optimizing_cpp.pdf) · el manual sobre latencias, rendimiento y vectorización, en inglés
- [Advanced Vector Extensions, en Wikipedia](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions) · la historia de AVX, AVX2 y AVX-512 y qué procesadores los tienen, en inglés
- [Fast, portable SIMD in WebAssembly](https://v8.dev/features/simd) · el equipo de V8 explica WebAssembly SIMD con ejemplos, en inglés
- [Langdale y Lemire, «Parsing Gigabytes of JSON per Second»](https://arxiv.org/abs/1902.08318) · el artículo de simdjson, en inglés
- [Compiler Explorer](https://godbolt.org/) · un sitio gratuito, sin registro, que compila fragmentos de C y muestra el ensamblador y los informes de vectorización de GCC y de Clang, en inglés
