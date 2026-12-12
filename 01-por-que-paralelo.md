---
titulo: "Por qué todo se volvió paralelo"
curso: "Computación paralela y GPU"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué todo se volvió paralelo

*Hasta 2005, un programa lento se arreglaba esperando al procesador del año siguiente. Después, los procesadores dejaron de subir de frecuencia y empezaron a sumar núcleos, vectores anchos y aceleradores, y esa ganancia ya no llega sola: hay que escribir el programa para recibirla. Este capítulo cuenta por qué ocurrió, nombra los tipos de paralelismo y presenta los dos programas que el curso acelera capítulo a capítulo, el filtro de desenfoque y la multiplicación de matrices, con la medición de su versión de un hilo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html.

El material de Computación está en proceso de curado: puede tener errores.

## La ley de Moore sigue, la escala de Dennard terminó: el muro de potencia de 2005

> **Imagínalo así.** Una autopista de un solo carril. Durante años, la manera de llevar más gente más rápido fue subir el límite de velocidad: cada generación de autos corría más. Un día los autos más veloces gastaban tanto combustible y se calentaban tanto que ya no era seguro ir más rápido. Desde entonces se agregan carriles. Pero un carril nuevo no acorta el viaje de un solo auto: solo ayuda si hay muchos autos viajando a la vez. Los programas son los autos, y casi todos fueron escritos para un solo carril.

En 1965, Gordon Moore observó que el número de componentes por circuito integrado se duplicaba cada año; en 1975 corrigió el ritmo a una duplicación cada dos años. La **ley de Moore** (*Moore's law*) ha seguido valiendo, con retoques, durante más de cincuenta años. La gráfica de abajo, con los datos recopilados por Karl Rupp, lo muestra: de unos 2.300 transistores en 1971 a decenas de miles de millones en 2021. Un ajuste de los puntos da una duplicación cada 1,9 años hasta 2005 y cada 2,0 años después. Moore no se rompió.

Lo que sí se rompió está en las otras líneas. Hasta 2005 la **frecuencia** (*clock rate*), los ciclos por segundo, crecía cerca del 33 % al año, y con ella el rendimiento de un solo hilo, cerca del 45 % al año. Después la frecuencia se quedó plana en unos pocos GHz y el rendimiento por hilo pasó a crecer cerca del 12 % al año. Lo que creció en su lugar fue el número de núcleos: de uno o dos hasta 2004 a más de doscientos en los procesadores de servidor de 2021.

*Diagrama: **Cincuenta años de procesadores.** Cada punto es un procesador comercial, de 1971 a 2021, en escala logarítmica: cada línea horizontal vale diez veces la anterior. Los transistores (morado, en miles) suben sin pausa. El rendimiento de un solo hilo (azul) y la frecuencia (naranja, en MHz) suben hasta 2005 y después se aplanan; la potencia (rosa, en vatios) sube más despacio. Los núcleos lógicos (verde) casi no existen hasta 2005 y después despegan. Las rectas son un ajuste de los puntos antes y después de 2005, y a la derecha se anota el crecimiento anual de cada una. Datos de Karl Rupp, con licencia CC BY 4.0.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-1))

El curso de Arquitectura del computador cuenta el porqué en su [capítulo 14](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html), y aquí basta un resumen. Según la **escala de Dennard** (*Dennard scaling*, 1974), al achicar un transistor por un factor $k$ y bajarle el voltaje por el mismo factor, conmuta $k$ veces más rápido y gasta $1/k^2$ de la potencia: la potencia por milímetro cuadrado no cambia, y cada generación daba más transistores y más frecuencia con el mismo calor. Hacia 2005 el voltaje dejó de bajar, porque un transistor con el umbral demasiado bajo no se apaga del todo y pierde corriente. Sin bajar el voltaje, la potencia dinámica, $P = \alpha\,C\,V^2 f$, crece con la frecuencia, y para subir la frecuencia hay que subir el voltaje: en la práctica la potencia crece como el cubo de la frecuencia. Un chip tiene hoy más transistores de los que puede encender a la vez sin pasar su presupuesto de vatios.

Esa es la **pared de potencia** (*power wall*). David Patterson la suma a otras dos para explicar el cambio de rumbo: la **pared de la memoria** (*memory wall*), porque la memoria principal mejoró mucho menos que el procesador, y la **pared del paralelismo de instrucciones** (*ILP wall*, de *Instruction-Level Parallelism*), porque encontrar más instrucciones independientes dentro de un solo hilo da rendimientos cada vez menores, como se ve en el [capítulo 10 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html). En 2004 Intel canceló los sucesores de su Pentium 4, que apuntaban a frecuencias mayores, y giró hacia los núcleos múltiples. En 2005 el programador Herb Sutter resumió la consecuencia en un artículo cuyo título se hizo famoso: «El almuerzo gratis se acabó» (*The Free Lunch Is Over*). Hasta entonces, un programa secuencial se aceleraba solo por comprar un procesador nuevo. Desde entonces, el programa tiene que cambiar.

> **Laboratorio interactivo: Cincuenta años de procesadores en una gráfica: transistores, frecuencia, potencia y núcleos, y el año en que la frecuencia se aplana**
>
> Los puntos son los de la figura. Mueve el año de corte y mira cómo cambia la tendencia de cada serie antes y después: con 2005, la frecuencia pasa de crecer cerca del 33 % anual a quedarse plana, mientras los transistores siguen duplicándose cada dos años. Apaga series para mirar una sola, y cambia a la escala lineal con cada serie contra su máximo para ver la forma de cada curva.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-lab-1

## De un núcleo rápido a muchos núcleos, vectores anchos y aceleradores

Si ya no se puede subir la frecuencia, los transistores de más se gastan de otra manera. Hay tres, y se apilan unas sobre otras en el mismo chip:

- **Más núcleos** (*multicore*). Un **núcleo** (*core*) es un procesador completo con su propia unidad de control y sus unidades de cálculo. Los primeros procesadores con dos núcleos en un solo chip llegaron en 2001 (el POWER4 de IBM) y a los equipos de escritorio en 2005. Con la **multihilo simultánea** (*Simultaneous Multithreading*, SMT; Intel la llama *Hyper-Threading*), cada núcleo presenta dos hilos al sistema operativo, que comparten sus unidades de cálculo: el [capítulo 10 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html) explica cómo.
- **Vectores más anchos** (*wide vectors*). Una instrucción **SIMD** (*Single Instruction, Multiple Data*, una instrucción, muchos datos) opera sobre un registro que guarda varios números a la vez. Las extensiones **SSE** (*Streaming SIMD Extensions*, 1999) trabajan con 128 bits, **AVX** (*Advanced Vector Extensions*, 2011) con 256 y **AVX-512** (2016) con 512; en los procesadores ARM (*Advanced RISC Machines*, la arquitectura de casi todos los teléfonos), la extensión vectorial **NEON** trabaja con 128. Un registro de 256 bits guarda 8 números `float` de 32 bits.
- **Aceleradores** (*accelerators*). Chips especializados que renuncian a ser generales: el más extendido es la **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico), con miles de unidades de cálculo sencillas, y le sigue una familia de procesadores de inteligencia artificial. El [capítulo 14 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html) los ubica dentro del presupuesto de energía; la parte 3 de este curso los programa.

Las tres cosas multiplican su efecto. El equipo de referencia del curso es un Intel Core i7-6700 (Skylake, 2015): 4 núcleos con SMT (8 hilos), 3,4 GHz de base y AVX2 (*AVX version 2*, la segunda generación de AVX), con **FMA** (*Fused Multiply-Add*, multiplicar y sumar en una sola operación). Cada núcleo tiene 2 unidades FMA de 256 bits. Cada FMA cuenta como 2 operaciones de punto flotante, o **FLOP** (*floating-point operations*), y un registro de 256 bits tiene 8 carriles (*lanes*) de 32 bits:

$$
4 \text{ núcleos} \times 2 \text{ unidades} \times 8 \text{ carriles} \times 2 \text{ FLOP} \times 3{,}4 \text{ GHz} = 435{,}2 \text{ GFLOP/s}
$$

Los **GFLOP/s** son miles de millones de operaciones de punto flotante por segundo, aquí en **FP32** (*float*, punto flotante de 32 bits). Esa es la cifra pico del chip, el techo que nadie rebasa. Un solo núcleo sin usar los vectores llegaría como mucho a 13,6 GFLOP/s (1 × 2 × 1 × 2 × 3,4). Los vectores multiplican por 8 y los núcleos por 4: el chip puede hacer 32 veces más que un núcleo escalar.

*Diagrama: **Cuánto trae cada nivel de paralelismo en el equipo de referencia.** Barras horizontales en escala logarítmica, en GFLOP/s con FP32. Las moradas son picos teóricos: un núcleo sin SIMD (13,6), un núcleo con AVX2 y FMA (108,8) y los 4 núcleos (435,2). Las rosas son mediciones del curso: el filtro con un hilo (1,05), la multiplicación de matrices de libro (1,1) y NumPy (la biblioteca de cálculo numérico de Python) con OpenBLAS (una biblioteca abierta de álgebra lineal, *Basic Linear Algebra Subprograms*, BLAS) y 8 hilos (183). Debajo, la cuenta del pico. El programa de un hilo del curso usa el 0,24 % del pico del chip.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-2))

Fíjate en el otro extremo de la figura. Los dos programas del curso, escritos de la manera natural y con un solo hilo, rinden alrededor de 1 GFLOP/s: unas 400 veces menos que el pico. Una biblioteca de multiplicación de matrices bien escrita (NumPy con OpenBLAS) llega a 183 GFLOP/s con el mismo hardware. Esa distancia es lo que recorre el curso. No es un problema de los transistores, que sobran; es un problema de software, y casi siempre de memoria más que de aritmética.

### Práctica (en la terminal): Mira cuántos núcleos y qué vectores tiene tu procesador

Vas a consultar, sin cambiar nada, cuántos núcleos tiene tu procesador, cuántos hilos presenta al sistema operativo y qué extensiones vectoriales soporta. En Windows, la lista de extensiones la lee un paquete pequeño de Python (`py-cpuinfo`); necesitas Python 3.

```
# Windows (PowerShell)
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
python -m venv $HOME\cpu
$HOME\cpu\Scripts\python -m pip install py-cpuinfo
$HOME\cpu\Scripts\python -c "import cpuinfo; print(sorted(f for f in cpuinfo.get_cpu_info()['flags'] if f.startswith(('avx','fma','sse4'))))"

# macOS
# En un Mac con Intel:
sysctl -n machdep.cpu.brand_string
sysctl hw.physicalcpu hw.logicalcpu
sysctl -a | grep machdep.cpu.features
# En un Mac con Apple Silicon:
sysctl hw.physicalcpu hw.logicalcpu hw.perflevel0.physicalcpu hw.perflevel1.physicalcpu
sysctl hw.optional.neon

# Linux
lscpu
grep -o -w -E 'sse4_2|avx|avx2|fma|avx512f|asimd|sve' /proc/cpuinfo | sort -u
```

1. Anota los núcleos físicos y los lógicos. Si los lógicos son el doble de los físicos, el procesador tiene SMT.
2. Anota las extensiones vectoriales: `avx2` y `fma` en Intel y AMD, `asimd` (que es NEON) en ARM de Linux, `hw.optional.neon` en Apple Silicon.
3. Calcula tu pico con la fórmula de la sección: núcleos físicos × unidades FMA × carriles × 2 × GHz. Las unidades FMA por núcleo dependen del modelo (el equipo de referencia tiene 2).

**Qué observar:** en el equipo de referencia, un Core i7-6700, salen 4 núcleos físicos y 8 lógicos, y las extensiones `avx`, `avx2`, `fma`, `sse4_1` y `sse4_2`, sin `avx512f`: con 8 carriles de 32 bits el pico es 435,2 GFLOP/s. En un Mac con Apple Silicon verás núcleos de dos tipos (`perflevel0` son los de alto rendimiento, `perflevel1` los de bajo consumo) y NEON en lugar de AVX. El número exacto de tu equipo depende del modelo, pero casi con seguridad tiene más de un núcleo, vectores y, quizás, una GPU: tu computador ya es una máquina paralela.

## Concurrencia frente a paralelismo

Las dos palabras se confunden y no significan lo mismo. La **concurrencia** (*concurrency*) es una propiedad de la estructura de un programa: tiene varias tareas en curso al mismo tiempo, que pueden avanzar de manera intercalada. El **paralelismo** (*parallelism*) es una propiedad de la ejecución: varias cosas ocurren en el mismo instante, en unidades de cálculo distintas. Rob Pike lo resumió en una charla de 2012: la concurrencia es lidiar con muchas cosas a la vez; el paralelismo es hacer muchas cosas a la vez.

> **Imagínalo así.** Una persona que cocina una sopa y una ensalada. Pone la sopa a hervir y, mientras hierve, corta la ensalada: dos tareas en curso y una sola persona, así que hay concurrencia sin paralelismo. Si llegan dos cocineros y cada uno prepara un plato, hay paralelismo. Y la espera de la sopa se puede aprovechar con uno o con dos cocineros: aprovechar las esperas es concurrencia; acortar el tiempo total con más manos es paralelismo.

*Diagrama: **Dos tareas, tres formas de ejecutarlas.** Tres líneas de tiempo. A: concurrencia sin paralelismo, un núcleo alterna las tareas A y B a ráfagas, y ambas avanzan pero nunca a la vez. B: paralelismo, dos núcleos ejecutan A y B en el mismo instante y todo termina en la mitad del tiempo. C: concurrencia que esconde una espera, mientras A espera la respuesta del disco el único núcleo ejecuta B en el hueco.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-3))

Un sistema operativo con un solo núcleo ya es concurrente: alterna decenas de procesos en rodajas de milisegundos (el [capítulo 5 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/05-planificacion.html) cuenta cómo). Un servidor web que atiende mil conexiones con un solo hilo, que atiende a la que esté lista, es concurrente y no es paralelo. Y la relación también va al revés: un solo hilo secuencial que usa instrucciones AVX2 hace paralelismo, 8 sumas por instrucción, sin tener ninguna tarea concurrente.

Para ir más rápido en un cálculo hace falta paralelismo: la concurrencia sola no acorta nada, porque el trabajo total lo hace la misma unidad de cálculo. La concurrencia sí es lo que permite que haya paralelismo, y trae sus problemas: dos hilos que escriben la misma variable sin cuidado producen resultados que cambian de una ejecución a otra, las **carreras de datos** (*data races*). Qué es un hilo está en el [capítulo 4 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html), y los cerrojos y las carreras, en el [capítulo 6](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html). El curso apunta a programas que escalan, y por eso prefiere formas de paralelismo en las que las carreras no aparecen: cada hilo escribe en su propio trozo de la salida.

## La taxonomía de Flynn: SISD, SIMD, MISD y MIMD

En 1966, Michael Flynn clasificó las máquinas por cuántos flujos de instrucciones y de datos procesan a la vez. La **taxonomía de Flynn** (*Flynn's taxonomy*) es una tabla de dos por dos, y sigue siendo la clasificación más usada.

- **SISD** (*Single Instruction, Single Data*): una instrucción sobre un dato. Es el procesador secuencial clásico, o un hilo compilado sin vectores.
- **SIMD** (*Single Instruction, Multiple Data*): una instrucción sobre muchos datos. Las instrucciones AVX2 de un núcleo son SIMD. En la GPU, un grupo de 32 hilos ejecuta una instrucción a la vez sobre 32 datos, un modelo que NVIDIA llama **SIMT** (*Single Instruction, Multiple Threads*, una instrucción, muchos hilos; el capítulo 8 lo detalla).
- **MISD** (*Multiple Instruction, Single Data*): varias instrucciones sobre el mismo dato. Casi no existe como diseño; se cita como ejemplo el cálculo redundante de sistemas críticos, en que varias unidades procesan la misma entrada y votan el resultado.
- **MIMD** (*Multiple Instruction, Multiple Data*): cada unidad con su propio programa y sus propios datos. Los 4 núcleos del chip con hilos distintos, o un clúster de máquinas, son MIMD.

*Diagrama: **La taxonomía de Flynn.** Una tabla de dos por dos. Las filas son los flujos de instrucciones (uno o varios) y las columnas, los flujos de datos (uno o varios). SISD, arriba a la izquierda, es un núcleo escalar. SIMD, arriba a la derecha, es una instrucción AVX2 que suma 8 números o un grupo de 32 hilos de una GPU. MISD, abajo a la izquierda, casi no existe. MIMD, abajo a la derecha, son varios núcleos o varias máquinas. Cada celda trae un dibujo de sus flujos.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-4))

La mayoría de los programas paralelos usa un estilo dentro de MIMD llamado **SPMD** (*Single Program, Multiple Data*): todos los hilos o procesos ejecutan el mismo programa, cada uno sobre su parte de los datos, y cada uno toma sus propios caminos. OpenMP (*Open Multi-Processing*, extensión de C para repartir un bucle entre hilos) y **MPI** (*Message Passing Interface*) funcionan así. La taxonomía es una brújula y no una clasificación exacta: una GPU es SIMD por dentro y MIMD por fuera, y un núcleo moderno hace SIMD, ejecución fuera de orden y SMT al mismo tiempo. Pero ordena el curso. La parte 2 cubre los dos niveles que comparten memoria en un chip: SIMD (capítulo 6) y MIMD con hilos y OpenMP (capítulo 5). La parte 3, la GPU. La parte 4, el MIMD de memoria distribuida con MPI.

## Paralelismo de datos y de tareas

Hay dos maneras de repartir el trabajo, y conviene reconocerlas porque escalan distinto.

En el **paralelismo de datos** (*data parallelism*), el mismo código se aplica a partes distintas de los datos. El filtro de desenfoque es el ejemplo perfecto: la foto de 1.080 filas se parte en 4 franjas de 270, y cada hilo ejecuta la misma función sobre su franja. Con más procesadores se pueden hacer franjas más finas: con 8 hilos, 135 filas cada uno; con 1.080 hilos, una fila cada uno. El paralelismo disponible crece con el tamaño del problema. Por eso casi todo el cálculo numérico, desde las matrices hasta las redes neuronales, se reparte por datos.

En el **paralelismo de tareas** (*task parallelism*), el código es distinto en cada unidad, y cada una hace una parte diferente del trabajo. Un ejemplo es la línea de montaje con tres etapas: leer la foto siguiente, desenfocar la actual y guardar la anterior, a la vez. Su límite es el número de etapas: con 3 etapas, un cuarto procesador no ayuda, y el tiempo lo manda la más lenta. Sirve para entrada y salida, para cadenas de etapas y para problemas con partes muy distintas.

*Diagrama: **Paralelismo de datos frente a paralelismo de tareas.** A la izquierda, la foto de 1.920 × 1.080 píxeles se parte en 4 franjas de 270 filas y cuatro hilos ejecutan el mismo código, desenfocar, cada uno sobre su franja. A la derecha, tres etapas distintas, leer, desenfocar y guardar, trabajan a la vez sobre fotos distintas, f1 a f4, como una línea de montaje. Debajo, qué escala con qué.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-5))

Hay también paralelismos en otros niveles, que se acumulan: el **paralelismo a nivel de bit** (los 32 bits de una suma se calculan a la vez), el de instrucciones (el procesador ejecuta varias instrucciones independientes por ciclo), el de datos con SIMD dentro de un núcleo y el de datos y de tareas entre núcleos y entre máquinas. La **granularidad** (*granularity*) mide cuánto trabajo hay en cada pieza que se reparte: una fila de píxeles es de grano medio; un solo píxel, de grano muy fino. El capítulo 2 muestra por qué un grano demasiado fino cuesta más de lo que ahorra.

## Los dos programas del curso: el filtro de desenfoque y la multiplicación de matrices, en su versión de un hilo

Dos programas recorren todo el curso. Empiezan aquí, en un solo hilo y escritos como lo haría cualquiera, y los capítulos siguientes los aceleran con localidad, con hilos, con SIMD, en la GPU y en varias máquinas. Cada vez se mide el tiempo y se lo ubica contra el techo teórico.

**El filtro.** Un filtro de caja (*box blur*) de radio $r$: cada píxel de salida es el promedio de los $(2r+1)^2$ píxeles vecinos de la entrada. Se aplica a **la foto del curso**, una imagen gris sintética de 1.920 × 1.080 píxeles, con un `float` (4 bytes) por píxel: 2.073.600 píxeles y 7,91 MiB. No hay archivo de foto: el programa la genera, un tablero de casillas de 64 píxeles más un degradado horizontal, y los laboratorios la dibujan igual. En los bordes se repite el píxel del borde. El radio por omisión es 4, una ventana de 9 × 9 = 81 píxeles. Se cuentan $(2r+1)^2$ FLOP por píxel, las sumas más la multiplicación por la escala, y con $r = 4$ son 167,96 MFLOP (millones de FLOP) por foto.

```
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
```

La línea `#pragma omp parallel for` es una instrucción para el compilador (OpenMP, capítulo 5): si se compila sin `-fopenmp`, se ignora, y el programa corre en un solo hilo. En esa forma, con Clang 20 (un compilador de C de código abierto) y `-O2` en el equipo de referencia, el filtro tarda 19,3 ms con $r = 1$, **160 ms con $r = 4$** (1,05 GFLOP/s) y 642 ms con $r = 8$. Cada vez que el radio crece, el tiempo sigue a la ventana: $(2r+1)^2$ es 9, 81 y 289, y el tiempo, 19, 160 y 642 ms, casi en la misma proporción. Cada píxel se lee 81 veces, pero el *roofline* del capítulo 3 (el modelo del «techo de una casa», que dibuja el límite de cómputo y el de memoria) dice que con los 4 núcleos y la memoria sin desperdicio la foto podría tardar 0,49 ms: el programa de un hilo está a unas 300 veces de su techo. Una parte de esa distancia es que el compilador no vectoriza el bucle: sin `-ffast-math` no puede reordenar la suma de `float` en `suma`, y el índice que sale de `limitar` no avanza de uno en uno; es materia del capítulo 6.

**La multiplicación de matrices.** $C = A \cdot B$ con matrices cuadradas de $n \times n$ `float` guardadas por filas: el elemento $A_{ik}$ está en `A[i*n + k]`. El tamaño por omisión es $n = 1.024$: la operación hace $2n^3 = 2.147.483.648$ FLOP (2,15 GFLOP) y las tres matrices ocupan 12 MiB. Es la operación que más se calcula en el mundo, porque es el corazón de la inteligencia artificial (capítulo 10).

```
/* Versión de libro: el bucle interno recorre B por columnas (saltos de n floats). */
void matmul_ijk(int n, const float *A, const float *B, float *C) {
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            float suma = 0.0f;
            for (int k = 0; k < n; k++)
                suma += A[i * n + k] * B[k * n + j];
            C[i * n + j] = suma;
        }
}
```

Es la versión que sale de la definición: cada elemento de $C$ es el producto de una fila de $A$ por una columna de $B$ (la del álgebra lineal). Con $n = 1.024$ tarda **1,93 s** (1,1 GFLOP/s, el 0,3 % del pico del chip). El bucle interno recorre `B[k*n + j]`, y al subir $k$ salta $n \times 4 = 4.096$ bytes: cada lectura trae a la caché una línea de 64 bytes para usar 4. En el capítulo 3 se verá que cambiar el orden de dos bucles, sin tocar la aritmética, la hace unas 20 veces más rápida, y NumPy llega a 183 GFLOP/s: unas 165 veces la versión de libro.

*Diagrama: **Los dos programas del curso.** A la izquierda, el filtro: una ventana de 9 × 9 píxeles (radio 4) alrededor de cada píxel de la foto de 1.920 × 1.080, con 81 sumas por píxel y 167,96 MFLOP en total; un hilo tarda 160 ms. A la derecha, la multiplicación de matrices con $n = 1.024$: la fila $i$ de $A$ y la columna $j$ de $B$ dan el elemento $C[i][j]$. Debajo, la memoria: `A[i*n + k]` avanza de 4 en 4 bytes, mientras `B[k*n + j]` salta 4.096 bytes en cada paso. La versión `ijk` tarda 1,93 s.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-6))

> **Laboratorio interactivo: El filtro en un solo hilo: cambia el radio del desenfoque y el tamaño de la foto y mira crecer el tiempo**
>
> El laboratorio corre el mismo filtro, en JavaScript y con un solo hilo, sobre la foto sintética del curso. Elige el tamaño y el radio y pulsa «Medir»: el punto rosa es el tiempo de tu navegador y la curva morada, el del equipo de referencia en C. Mide los 8 radios y mira que el tiempo sigue a la ventana de $(2r+1)^2$ píxeles. La línea verde es el techo del equipo de referencia con 4 núcleos.
>
> El tiempo de tu navegador depende de tu equipo, de su carga y de si está en modo ahorro: mide de nuevo y verás variación. La referencia es un Core i7-6700 con Clang 20 -O2, mejor de 5. El techo supone que cada píxel se lee y se escribe una vez (8 bytes) a 34,1 GB/s o que los 4 núcleos llegan a su pico de 435,2 GFLOP/s, lo que sea más lento. Con la foto completa y r = 8, JavaScript puede tardar varios segundos y la página se queda quieta mientras mide.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-lab-2

## Medir bien: tiempo de pared, repeticiones, calentamiento y variación

Todo el curso se apoya en mediciones, y una medición descuidada engaña. Cuatro hábitos bastan para que las cifras del curso, y las tuyas, sean confiables.

- **Mide tiempo de pared** (*wall-clock time*): el que pasa en un reloj de pared entre el principio y el final. No uses el tiempo de CPU (*central processing unit*, el procesador; `clock()` en C), que suma el tiempo de todos los hilos: un programa con 4 hilos que acaba en 1 s de pared puede reportar 4 s de CPU y parecer más lento. En el curso, `omp_get_wtime()` o `timespec_get` hacen de reloj de pared.
- **Calienta antes de medir** (*warm-up*). La primera ejecución es la más lenta: las cachés están frías, las páginas de memoria todavía no se han tocado y el procesador puede estar en un estado de bajo consumo con una frecuencia menor. Se ejecuta una vez sin medir.
- **Repite y quédate con el mejor.** El sistema operativo, otros procesos y la frecuencia variable del chip meten ruido, casi siempre hacia arriba. El **mejor de varias** ejecuciones responde a «¿qué puede hacer este código?»; la **mediana** responde a «¿qué hace normalmente?». Los programas del curso reportan el mejor de 5, y lo dicen. En una medición hecha con otras tareas pesadas corriendo en el equipo de referencia, el filtro con $r = 4$ salió en unos 187 ms en lugar de 160: el ruido pudo costar más de un 15 %.
- **Reporta la variación y comprueba el resultado.** Si las ejecuciones difieren mucho entre sí, la cifra no dice nada; y un programa que imprime un valor de salida confirma que la versión rápida sigue calculando lo mismo, y evita que el compilador elimine un cálculo cuyo resultado nunca se usa.

*Diagrama: **Cómo se mide en el curso.** Cinco pasos de arriba abajo. ① Preparar los datos fuera del reloj, con `foto_sintetica`. ② Calentar con una ejecución que no se mide. ③ Repetir 5 veces: leer el reloj, ejecutar, leer el reloj y guardar el mejor. ④ Informar el mejor de 5, y la mediana si hace falta. ⑤ Comprobar el resultado con un valor de control. A la derecha, la razón de cada paso.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html#01-diagrama-7))

El `main` del filtro tiene exactamente esa forma:

```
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
printf("radio %d: mejor de %d = %.2f ms, %.2f GFLOP/s\n",
       r, reps, mejor * 1e3, flop / mejor * 1e-9);
```

Dos cuidados más. Primero, compila siempre con optimización (`-O2`) y di qué bandera usaste: sin ella el mismo código puede ser varias veces más lento y la comparación no vale. Segundo, convierte el tiempo en una tasa (GFLOP/s) y compárala con el pico: un tiempo en milisegundos no dice si el programa va bien o mal; «1,05 de 435,2 GFLOP/s» sí. Es la idea que usa el modelo *roofline* desde el capítulo 3. Para el rigor de reportar mediciones en artículos, el trabajo de Hoefler y Belli sobre cómo comparar sistemas paralelos es una lectura recomendada.

> **En la práctica.** **Tu teléfono ya lo hace.** Un teléfono actual tiene un procesador de 6 a 8 núcleos, en dos o tres tamaños (unos de alto rendimiento y otros de bajo consumo, el esquema que el [capítulo 14 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html) llama *big.LITTLE*), una GPU y un acelerador de inteligencia artificial, todo en un solo chip y alimentado por una batería. Los sistemas operativos reparten las aplicaciones entre esos núcleos; las bibliotecas de imágenes, de video y de aprendizaje automático usan los vectores y la GPU por ti. Cuando un programa ordinario se siente lento en un equipo moderno, casi siempre es porque usa un solo núcleo y un solo carril de los vectores, como el filtro de un hilo de este capítulo.

## La idea clave

El **rendimiento ya no llega solo**: desde 2005 la frecuencia no sube, porque la potencia crece como el cubo de la frecuencia, y los transistores que siguen duplicándose cada dos años se gastan en **más núcleos, vectores más anchos y aceleradores**. Para aprovecharlos hay que escribir el programa para que use el ancho del hardware. Hay **concurrencia** (varias tareas en curso) y **paralelismo** (varias cosas en el mismo instante); la taxonomía de Flynn los ordena en **SISD, SIMD, MISD y MIMD**, y el paralelismo se reparte por **datos** o por **tareas**. En el equipo de referencia, el pico de 435,2 GFLOP/s es 32 veces el de un núcleo escalar, y los dos programas del curso, el filtro de 160 ms y la multiplicación `ijk` de 1,93 s, rinden alrededor de 1 GFLOP/s con un hilo. Medir bien, con tiempo de pared, calentamiento y el mejor de varias repeticiones, es lo que permite ver cuánto se acorta esa distancia en cada capítulo.

## Pruébate

### Pruébate

- **¿Qué dejó de crecer y qué siguió creciendo hacia 2005?**
  Respuesta: La frecuencia y el rendimiento de un solo hilo dejaron de crecer al ritmo anterior (la frecuencia se aplanó). Los transistores siguieron duplicándose cada dos años aproximadamente, y el número de núcleos pasó de 1 o 2 a decenas y cientos.
- **Calcula el pico FP32 de un chip de 8 núcleos con AVX2 (2 unidades FMA de 256 bits por núcleo) a 3 GHz.**
  Respuesta: 8 núcleos × 2 unidades × 8 carriles × 2 FLOP × 3 GHz = 768 GFLOP/s.
- **Un programa lanza dos hilos en un computador de un solo núcleo. ¿Es concurrente? ¿Es paralelo?**
  Respuesta: Es concurrente, porque tiene dos tareas en curso que el sistema operativo alterna; no es paralelo, porque en cada instante solo se ejecuta una.
- **Clasifica según Flynn: una instrucción `vaddps` de AVX2, cuatro hilos de OpenMP en cuatro núcleos y un bucle compilado sin vectores en un hilo.**
  Respuesta: La instrucción `vaddps` es SIMD; los cuatro hilos son MIMD (en el estilo SPMD); el bucle sin vectores es SISD.
- **¿Cuántas operaciones hace el filtro por píxel y en total con $r = 4$? ¿Y con $r = 8$?**
  Respuesta: Con $r = 4$ la ventana es de 9 × 9 = 81 píxeles y son 81 × 2.073.600 = 167,96 MFLOP; con $r = 8$ es de 17 × 17 = 289 y son 599,27 MFLOP.
- **Un programa se mide 5 veces y da 150, 120, 118, 119 y 121 ms. ¿Qué reportas y por qué?**
  Respuesta: El mejor de 5, 118 ms (la mediana, 120 ms, también sirve si se dice). La primera medición, 150 ms, probablemente incluye el calentamiento, y por eso conviene descartarla o hacer una ejecución previa sin medir.
- **¿Por qué `clock()` puede hacer que un programa de 4 hilos parezca más lento de lo que es?**
  Respuesta: Porque `clock()` mide tiempo de CPU, que suma el de todos los hilos: 4 hilos de 1 s cada uno dan 4 s de CPU aunque el reloj de pared marque 1 s.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ley de Koomey y qué dice de la eficiencia energética del cálculo a lo largo del tiempo?
   Pista: busca «Koomey's law computations per kilowatt-hour».
2. ¿Por qué dos hilos de Python no ejecutan cálculo de Python en paralelo en CPython, y cómo se evita?
   Pista: busca «Global Interpreter Lock» y «multiprocessing».
3. ¿Por qué algunos procesadores bajan su frecuencia cuando ejecutan instrucciones AVX-512?
   Pista: busca «AVX-512 frequency throttling license».
4. ¿Qué es la ley de Wirth y cómo se relaciona con el almuerzo gratis que se acabó?
   Pista: busca «Wirth's law software getting slower».
5. ¿Qué es el paralelismo a nivel de hilo especulativo y por qué los procesadores no lo usan de manera general?
   Pista: busca «thread-level speculation».

## Para saber más

### Para saber más

- [The Free Lunch Is Over](http://www.gotw.ca/publications/concurrency-ddj.htm) · el artículo de Herb Sutter de 2005 que anunció que el software tendría que volverse concurrente, en inglés
- [Datos de microprocesadores, el blog de Karl Rupp](https://www.karlrupp.net/2018/02/42-years-of-microprocessor-trend-data/) · Karl Rupp explica los datos de la figura y cómo los reunió, en inglés
- [microprocessor-trend-data](https://github.com/karlrupp/microprocessor-trend-data) · los datos crudos de Rupp, con licencia CC BY 4.0
- [Concurrency is not parallelism](https://go.dev/blog/waza-talk) · la charla de Rob Pike sobre la diferencia, en inglés
- [Taxonomía de Flynn](https://en.wikipedia.org/wiki/Flynn%27s_taxonomy) · las cuatro clases y sus variantes, con referencias al artículo original, en inglés
- [Scientific Benchmarking of Parallel Computing Systems](https://htor.inf.ethz.ch/publications/img/hoefler-scientific-benchmarking.pdf) · Hoefler y Belli sobre cómo medir y reportar el rendimiento paralelo, en inglés
