# Computación paralela y GPU

> Cómo se reparte un cálculo entre muchos núcleos, vectores y miles de hilos de una GPU: las leyes de Amdahl y Gustafson, la localidad, los modelos de memoria, OpenMP, SIMD, CUDA y WebGPU, MPI y el paralelismo con que se entrenan los modelos de IA.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/computacion-paralela/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Por qué y cuánto

Por qué el hardware se volvió paralelo, cuánto se puede ganar y por qué la memoria manda.

### 01. Por qué todo se volvió paralelo

El fin de la escala de Dennard, el muro de potencia, la taxonomía de Flynn y los dos programas del curso.

- La ley de Moore sigue, la escala de Dennard terminó: el muro de potencia de 2005
- De un núcleo rápido a muchos núcleos, vectores anchos y aceleradores
- Concurrencia frente a paralelismo
- La taxonomía de Flynn: SISD, SIMD, MISD y MIMD
- Paralelismo de datos y de tareas
- Los dos programas del curso: el filtro de desenfoque y la multiplicación de matrices, en su versión de un hilo
- Medir bien: tiempo de pared, repeticiones, calentamiento y variación

**Laboratorios**

- Cincuenta años de procesadores en una gráfica: transistores, frecuencia, potencia y núcleos, y el año en que la frecuencia se aplana
- El filtro en un solo hilo: cambia el radio del desenfoque y el tamaño de la foto y mira crecer el tiempo

**Prácticas**

- Mira cuántos núcleos y qué vectores tiene tu procesador: `lscpu` en Linux, `sysctl -a | grep machdep.cpu` en macOS con Intel o `sysctl hw` en Apple Silicon, `Get-CimInstance Win32_Processor` en PowerShell. Qué observar: núcleos físicos frente a lógicos y las extensiones vectoriales (AVX, NEON)

**La idea clave:** El rendimiento ya no llega solo: hay que escribir el programa para que use el ancho del hardware.

### 02. Amdahl, Gustafson y el modelo de trabajo y profundidad

Cuánto acelera un programa: aceleración, eficiencia, escalado fuerte y débil, y el teorema de Brent.

- Aceleración y eficiencia
- La ley de Amdahl y su demostración: la parte secuencial pone el techo
- La ley de Gustafson: con más procesadores se resuelven problemas más grandes
- Escalado fuerte y escalado débil
- El modelo de trabajo y profundidad (*work-span*) y el grafo de dependencias
- El teorema de Brent y el paralelismo disponible
- Costos que las leyes no ven: crear hilos, sincronizar, comunicar y desbalancear la carga

**Laboratorios**

- Amdahl y Gustafson lado a lado: mueve la fracción secuencial y el número de procesadores, y mira las dos curvas
- Grafo de dependencias: dibuja un cálculo, el laboratorio mide el trabajo y la profundidad, y simula su ejecución con P procesadores

**Prácticas**

- Corre el mismo programa con 1, 2, 4 y 8 hilos (un ejemplo con OpenMP o con `multiprocessing` de Python) y anota los tiempos. Qué observar: a partir de cuántos hilos la aceleración se aleja de la recta ideal y qué fracción secuencial explica tu curva según Amdahl

**La idea clave:** La parte que no se paraleliza decide el techo; la profundidad del cálculo decide cuánto paralelismo existe.

### 03. La jerarquía de memoria y el modelo *roofline*

Localidad, bloques, intensidad aritmética y el modelo *roofline*: por qué casi todo programa espera a la memoria.

- Latencia y ancho de banda de cada nivel: registros, cachés, RAM (cómo funciona la caché está en Arquitectura del computador)
- Localidad temporal y espacial; recorrer una matriz por filas o por columnas
- Bloques (*tiling*): reordenar el cálculo para que quepa en la caché
- Intensidad aritmética: operaciones por byte movido
- El modelo *roofline*: el techo de cómputo y el de memoria
- La multiplicación de matrices por bloques: primera aceleración sin un solo hilo nuevo
- Contadores de hardware y perfiladores

**Laboratorios**

- Simulador de caché: recorre una matriz en distintos órdenes y mira aciertos, fallos y tiempo
- El *roofline* interactivo: ubica el filtro y la multiplicación de matrices, cambia el tamaño del bloque y mira moverse el punto

**Prácticas**

- Mide los fallos de caché de un programa: `perf stat -e cache-misses,cache-references` en Linux, Instruments en macOS, Intel VTune o AMD uProf (gratuitos) en Windows. Qué observar: cómo bajan los fallos al cambiar el orden de los bucles de la multiplicación de matrices

**La idea clave:** Antes de agregar procesadores, se mueve menos memoria: la localidad es la primera optimización.

## Parte 2 · Memoria compartida en la CPU

Muchos núcleos sobre la misma memoria: cómo se ven sus escrituras, cómo se reparten los bucles y cómo se aprovechan los vectores.

### 04. Coherencia de cachés y modelos de memoria

MESI, la consistencia secuencial de Lamport, TSO, modelos relajados, barreras, atómicos y la falsa compartición.

- Varias cachés y un mismo dato: el problema de la coherencia
- El protocolo MESI y el tráfico entre núcleos
- Consistencia secuencial (Lamport, 1979) y por qué el hardware no la da
- TSO en x86, el modelo relajado de ARM y los ejemplos clásicos (*store buffering*, *message passing*)
- Barreras de memoria y el modelo de memoria de C++ y de Java: *acquire*, *release* y *seq_cst*
- Operaciones atómicas y estructuras sin cerrojos; el problema ABA
- Falsa compartición: dos variables, una línea de caché (los cerrojos y semáforos están en Sistemas operativos)

**Laboratorios**

- MESI paso a paso: cuatro núcleos leen y escriben una línea y mira cambiar los estados y los mensajes
- Explorador de modelos de memoria: corre el ejemplo de *store buffering* con consistencia secuencial, TSO y ARM y cuenta los resultados posibles
- Falsa compartición: separa dos contadores por un relleno de 0 a 64 bytes y mira cambiar el tiempo

**Prácticas**

- Compila un programa con dos hilos que incrementan contadores vecinos, y luego con los contadores separados por 64 bytes (C o C++ con `-O2`). Qué observar: la diferencia de tiempo solo por la distancia en memoria

**La idea clave:** Lo que un núcleo escribe no lo ven los demás en el mismo orden, a menos que se pida con atómicos y barreras.

### 05. Hilos y OpenMP: bifurcar y unir

El modelo *fork-join*, los bucles paralelos, la planificación de iteraciones, las reducciones, las tareas y el robo de trabajo.

- El modelo *fork-join*
- OpenMP: `parallel`, `for` y las variables compartidas y privadas
- Planificación de iteraciones: estática, dinámica y guiada, y el desbalance de carga
- Reducciones sin carreras
- Tareas y recursión paralela
- El robo de trabajo (*work stealing*) de Cilk y su garantía de tiempo
- Otras bibliotecas del mismo modelo: TBB, Rayon en Rust y los *streams* paralelos de Java
- El filtro de desenfoque con OpenMP

**Laboratorios**

- Reparto de iteraciones: elige la planificación y mira en un diagrama de Gantt qué hace cada hilo cuando el costo de las iteraciones es desigual
- Robo de trabajo animado: cuatro colas de tareas y un hilo ocioso que roba del extremo opuesto

**Prácticas**

- Compila el filtro con y sin `-fopenmp` en GCC o Clang (en Windows, con MSVC `/openmp` o con WSL) y cambia `OMP_NUM_THREADS`. Qué observar: la aceleración real frente a la que predecía Amdahl en el capítulo 2

**La idea clave:** Divide, ejecuta en paralelo y une: *fork-join* con robo de trabajo es la forma por defecto de usar muchos núcleos.

### 06. SIMD: una instrucción, muchos datos

Registros vectoriales, SSE, AVX y NEON, autovectorización, intrínsecos y la organización de los datos.

- Un registro con 4, 8 o 16 números a la vez
- SSE, AVX-512, NEON y SVE: la evolución de las extensiones
- Autovectorización: cuándo el compilador la logra y cómo leer su informe
- Intrínsecos: vectorizar a mano
- Arreglo de estructuras frente a estructura de arreglos
- Condicionales sin saltos: máscaras y mezclas
- SIMD en el navegador: WebAssembly SIMD

**Laboratorios**

- Carriles vectoriales: mira el filtro procesar 8 píxeles por instrucción y cómo un `if` se vuelve una máscara
- AoS frente a SoA: reorganiza los datos de una lista de partículas y mira cuántas cargas vectoriales necesita cada forma

**Prácticas**

- Pide al compilador su informe de vectorización: `-O3 -fopt-info-vec` en GCC, `-Rpass=loop-vectorize` en Clang, `/Qvec-report:2` en MSVC. Qué observar: qué bucles vectorizó y la razón que da en los que no

**La idea clave:** Dentro de cada núcleo hay otro nivel de paralelismo: los datos ordenados en memoria son los que se vectorizan.

### 07. Patrones y algoritmos paralelos

Mapa, reducción, prefijo (*scan*), plantilla (*stencil*) y ordenamiento paralelo, con su trabajo y su profundidad.

- El modelo PRAM y sus variantes
- Mapa y reducción: árboles de profundidad logarítmica
- Suma de prefijos (*scan*) de Hillis-Steele y de Blelloch
- Lo que se construye con *scan*: compactación, partición y ordenamiento por base
- Plantillas (*stencils*): el filtro de desenfoque como patrón
- Ordenamiento bitónico y *merge sort* paralelo
- Algoritmos eficientes en trabajo: no gastar más operaciones que la versión secuencial (la complejidad de los algoritmos secuenciales está en Algoritmos)

**Laboratorios**

- Reducción en árbol: mueve el número de elementos y de procesadores, y cuenta los pasos
- *Scan* de Blelloch animado: la fase de subida y la de bajada sobre 16 elementos
- Red de ordenamiento bitónico: mira cómo cada etapa compara pares a la vez

**La idea clave:** Un puñado de patrones (mapa, reducción, *scan* y *stencil*) cubre casi todo el cálculo paralelo de datos.

## Parte 3 · La GPU

Un procesador hecho para miles de hilos: cómo está construido, cómo se programa y hasta dónde se puede llevar una multiplicación de matrices.

### 08. La GPU por dentro

Multiprocesadores, *warps* y SIMT, divergencia, ocupación y la jerarquía de memoria de la GPU.

- De los gráficos al cálculo general: la historia de la GPGPU
- CPU para latencia, GPU para rendimiento: dónde se gasta el silicio
- Multiprocesadores (SM), *warps* de 32 hilos y el modelo SIMT
- Divergencia: cuando un `if` parte el *warp*
- Esconder la latencia con muchos hilos: la ocupación
- Memoria global, compartida, registros y constante
- Núcleos tensoriales y formatos de baja precisión

**Laboratorios**

- Un SM simulado: lanza bloques, mira cómo se reparten los *warps* y cómo se esconde la espera a memoria
- Divergencia: escribe la condición de un `if` y mira qué carriles del *warp* trabajan en cada rama

**Prácticas**

- Mira la GPU que tienes: `nvidia-smi` si es NVIDIA, `system_profiler SPDisplaysDataType` en macOS, `dxdiag` en Windows, y abre `webgpureport.org` en el navegador. Qué observar: los límites de WebGPU de tu equipo (tamaño de grupo de trabajo, memoria compartida) que usarán los laboratorios

**La idea clave:** La GPU esconde la latencia con paralelismo masivo en vez de con cachés grandes: necesita miles de hilos ocupados.

### 09. Programar la GPU: CUDA y WebGPU

*Kernels*, la malla de bloques e hilos, memoria compartida, acceso coalescido y *compute shaders* en WGSL.

- El modelo de programación: anfitrión, dispositivo y *kernel*
- Malla, bloques e hilos: cómo cada hilo sabe qué dato le toca
- Copiar datos a la GPU: el costo que se olvida
- Acceso coalescido a la memoria global
- Memoria compartida, conflictos de banco y sincronización con `__syncthreads`
- WebGPU y WGSL: los mismos conceptos en el navegador
- Otros caminos: OpenCL, HIP, SYCL, Metal y Triton
- El filtro de desenfoque en la GPU

**Laboratorios**

- Editor de WGSL en vivo: escribe el *kernel* del filtro, cambia el tamaño del grupo de trabajo y mira la imagen y el tiempo
- Coalescencia: elige el patrón de acceso de los hilos y mira cuántas transacciones de memoria genera

**Prácticas**

- Corre el filtro de WebGPU del curso en tu navegador y luego un ejemplo de CUDA en un cuaderno gratuito con GPU (Google Colab). Qué observar: la parte del tiempo total que se va en copiar los datos frente a la del cálculo

**La idea clave:** En la GPU, cada hilo calcula un elemento; el trabajo del programador es que los accesos a memoria vayan juntos.

### 10. Una multiplicación de matrices, optimizada paso a paso

De la versión ingenua al 80 % del pico de la GPU: bloques en memoria compartida, bloques por registro y núcleos tensoriales.

- Por qué la multiplicación de matrices es la operación que mueve la IA
- Paso 1: un hilo por elemento y cuánto rinde
- Paso 2: acceso coalescido
- Paso 3: bloques en memoria compartida
- Paso 4: varios resultados por hilo y bloques en registros
- Paso 5: vectorizar las cargas y usar los núcleos tensoriales
- Comparar con cuBLAS y con el *roofline*: cuánto queda

**Laboratorios**

- La escalera de optimizaciones: activa cada paso y mira el tiempo, los GFLOP/s y el punto en el *roofline*
- Bloques en memoria compartida: mueve el tamaño del bloque y mira la reutilización de datos y la ocupación

**Prácticas**

- Corre las versiones del capítulo en Colab y perfila la mejor con Nsight Compute. Qué observar: si el *kernel* está limitado por memoria o por cómputo y qué recomienda el perfilador

**La idea clave:** Optimizar es subir los datos por la jerarquía de memoria y reutilizarlos lo más cerca posible de la aritmética.

## Parte 4 · Muchas máquinas

Cuando una máquina no alcanza: memoria distribuida, paso de mensajes y cómo se reparte el entrenamiento de un modelo entre miles de GPU.

### 11. Memoria distribuida y MPI

Paso de mensajes, operaciones colectivas, el *allreduce* en anillo y el modelo de costo de la comunicación.

- Sin memoria compartida: cada proceso con sus datos
- MPI: rangos, `send` y `recv`, bloqueante y no bloqueante
- Colectivas: difusión, dispersión, recolección y reducción
- El *allreduce* en anillo y en árbol, y su costo
- El modelo α-β: latencia más tamaño entre ancho de banda
- Descomposición de dominio y celdas fantasma: el filtro en varias máquinas
- BSP y el modelo LogP (las fallas, el consenso y la replicación están en Sistemas distribuidos)

**Laboratorios**

- *Allreduce* en anillo animado: mueve el número de nodos y el tamaño del mensaje, y compara con el árbol
- Descomposición de la imagen: parte la foto entre 4 procesos y mira qué bordes se intercambian en cada paso

**Prácticas**

- Instala Open MPI (o MS-MPI en Windows) y corre un *allreduce* con `mpirun -np 4` en tu propio equipo. Qué observar: cómo cambia el tiempo al duplicar el tamaño del mensaje y al duplicar los procesos

**La idea clave:** En memoria distribuida el costo es la comunicación: se calcula mucho y se habla poco.

### 12. Paralelismo en el entrenamiento de modelos de IA

Paralelismo de datos, de tensores y de *pipeline*, ZeRO y FSDP, precisión mixta y la comunicación entre GPU.

- Por qué un modelo grande no cabe en una GPU: pesos, gradientes, optimizador y activaciones (el entrenamiento en sí está en Aprendizaje profundo)
- Paralelismo de datos y el *allreduce* de gradientes
- Paralelismo de tensores: partir una multiplicación de matrices entre GPU
- Paralelismo de *pipeline* y las burbujas
- ZeRO y FSDP: repartir el estado del optimizador
- Precisión mixta, recálculo de activaciones y *FlashAttention*
- La red entre GPU: NVLink, InfiniBand y NCCL
- Paralelismo 3D: cómo se combinan en un clúster real

**Laboratorios**

- Calculadora de memoria: elige el tamaño del modelo, la precisión y la estrategia, y mira cuántas GPU hacen falta
- Burbujas del *pipeline*: mueve el número de etapas y de microlotes y mira el tiempo ocioso de cada GPU

**La idea clave:** Entrenar a escala es repartir pesos, datos y estado del optimizador para que ninguna GPU espere a otra.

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

---

# Coherencia de cachés y modelos de memoria

*Dos hilos, dos variables, y un programa que no puede terminar con las dos lecturas en cero... y termina así unas siete veces de cada millón. Cuando varios núcleos comparten memoria, cada uno tiene copias en su caché y escribe en un búfer antes de llegar a la memoria. Este capítulo cuenta cómo el hardware mantiene las copias de acuerdo (la coherencia, con el protocolo MESI), qué orden ven los núcleos en las escrituras de los demás (la consistencia, con los modelos de x86 y de ARM), qué piden los lenguajes (atómicos y barreras) y el error de rendimiento más sutil de la programación paralela: la falsa compartición.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Varias cachés y un mismo dato: el problema de la coherencia

El capítulo anterior trabajó con una caché y un hilo. Con varios núcleos, cada uno tiene su L1 y su L2 propias, y el mismo dato puede estar copiado en varias a la vez. Mientras todos solo lean, no pasa nada: las copias son iguales. El problema aparece al escribir.

> **Imagínalo así.** Cuatro personas preparan un presupuesto y cada una tiene su fotocopia del mismo documento. Una corrige una cifra en su copia. Las otras tres siguen leyendo la cifra vieja, sin saberlo, y toman decisiones con ella. Para que funcione hay que fijar una regla: antes de corregir una cifra, quien corrige avisa a los demás de que tiren su copia. Así, quien quiera leer la cifra tendrá que pedir la nueva.

En una computadora la fotocopia es una **línea de caché** (*cache line*, 64 bytes) y la regla es el **protocolo de coherencia** (*cache coherence protocol*). Sin él, un núcleo puede escribir `x = 1` en su caché mientras otro, con `x = 0` en la suya, sigue usando el valor viejo, y ninguno ve un error.

*Diagrama: **Dos cachés, un dato.** A la izquierda, sin coherencia: el núcleo 0 escribe `x = 1` en su caché y el núcleo 1 lee `x` y sigue viendo 0. A la derecha, con coherencia: antes de escribir, el núcleo 0 avisa por el bus que invalida la copia de los demás, y el núcleo 1, al leer, falla y recibe el valor nuevo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-1))

La **coherencia** (*coherence*) exige, para **cada dirección de memoria** por separado, dos cosas: una escritura acaba siendo vista por todos, y todos ven las escrituras a esa dirección **en el mismo orden**. Se resuelve manteniendo un invariante simple: en cada momento, una línea tiene **muchos lectores o un solo escritor** (*single-writer, multiple-readers*). Hay dos maneras de aplicarlo:

- **Espionaje** (*snooping*): todas las cachés escuchan un medio compartido (el bus, o el anillo del chip) y reaccionan a lo que piden las otras. Es simple y rápido, pero cada pedido llega a todos, y no escala a muchos núcleos.
- **Directorio** (*directory*): una tabla lleva, para cada línea, qué cachés la tienen, y los mensajes van solo a esas. Es lo que usan los chips de decenas de núcleos y los servidores de varios sockets.

Y hay dos políticas para dejar a los demás al día al escribir. **Invalidar** (*write-invalidate*) tira las copias de los demás; **actualizar** (*write-update*) les manda el valor nuevo. Casi todos los procesadores invalidan: una escritura repetida del mismo núcleo no cuesta nada tras la primera.

Conviene fijar desde ahora la diferencia con la que sigue el capítulo. La coherencia habla de **una** dirección: todos están de acuerdo en la historia de `x`. No dice nada del orden entre escrituras a **direcciones distintas**: si un núcleo escribe `dato` y luego `listo`, ¿en qué orden los ve otro? Eso es la **consistencia** (*consistency*), y es lo que hace difícil la programación con memoria compartida.

## El protocolo MESI y el tráfico entre núcleos

El protocolo más conocido es **MESI**, propuesto por Papamarcos y Patel en 1984. Cada línea, en cada caché, está en uno de cuatro estados:

| Estado | Nombre | Qué significa |
|---|---|---|
| **M** | Modificada (*Modified*) | Solo esta caché tiene la línea y es distinta de la memoria: es la única copia buena. |
| **E** | Exclusiva (*Exclusive*) | Solo esta caché la tiene y es igual a la memoria. |
| **S** | Compartida (*Shared*) | Puede estar en varias cachés, todas iguales a la memoria. |
| **I** | Inválida (*Invalid*) | Esta caché no tiene una copia útil. |

Los mensajes del bus son pocos: **`BusRd`** (pido la línea para leer), **`BusRdX`** (la pido para escribir, y que todos invaliden la suya), **`BusUpgr`** (ya la tengo en S: solo quiero que los demás invaliden) y el **volcado** (*flush*) con el que el dueño de una línea modificada la entrega y la escribe en la memoria. Seguir una línea por cuatro núcleos (N0 a N3) muestra el protocolo entero:

*Diagrama: **MESI paso a paso.** Siete filas, una por evento, con el mensaje que viaja por el bus y el estado de la línea en cada núcleo y el valor de `x` en la memoria. ① N0 lee: BusRd, la memoria responde y queda en E. ② N0 escribe: pasa de E a M sin mensaje. ③ N1 lee: N0 vuelca el dato y los dos quedan en S. ④ N2 lee y queda en S. ⑤ N1 escribe: BusUpgr; N0 y N2 pasan a I y N1 a M. ⑥ N3 escribe: BusRdX; N1 vuelca y pasa a I. ⑦ N0 lee: N3 vuelca y los dos quedan en S.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-2))

Lo que importa de ese recorrido es **qué cuesta cada paso**. El paso ② es gratis: la línea era exclusiva y nadie tiene que enterarse. Los pasos ⑤ y ⑥ no: cada escritura de un núcleo distinto manda un mensaje por el bus y mueve la línea de una caché a otra, y esa transferencia entre cachés cuesta del orden de decenas de nanosegundos, mucho más que un acierto en la L1. Una línea que dos núcleos escriben por turnos hace «ping-pong» entre ellos. Esa misma lógica, ordenada, es una tabla de transiciones. Un evento «remoto» es un mensaje que otro núcleo puso en el bus y que esta caché escucha (espionaje, *snooping*). Se lee por fila: desde S, escribir cuesta un `BusUpgr`; desde E, nada.

| Estado | Lectura local | Escritura local | Lectura remota | Escritura remota |
|---|---|---|---|---|
| **M** | acierta, sigue en M | acierta, sigue en M | pasa a S y vuelca el dato | pasa a I y vuelca el dato |
| **E** | acierta, sigue en E | pasa a M, sin mensaje | pasa a S | pasa a I |
| **S** | acierta, sigue en S | pasa a M con `BusUpgr` | sigue en S | pasa a I |
| **I** | falla: `BusRd`, pasa a E (a S si otro la tiene) | falla: `BusRdX`, pasa a M | nada | nada |

> **Laboratorio interactivo: MESI paso a paso: cuatro núcleos leen y escriben una línea y mira cambiar los estados y los mensajes**
>
> Pulsa «Siguiente paso del capítulo» siete veces y compara con la figura. Después reinicia y prueba: N0 escribe tres veces seguidas (solo la primera genera un mensaje); N0 y N1 escriben por turnos diez veces (cada escritura invalida la copia del otro); los cuatro leen y uno escribe (mira cuántas invalidaciones).
>
> Una sola línea de 64 bytes con la variable `x`. Cada núcleo tiene su copia en un estado MESI: M (modificada), E (exclusiva), S (compartida) o I (inválida). «Lee» y «Escribe» generan los mensajes del bus que el capítulo describe: `BusRd` (pedir para leer), `BusRdX` (pedir para escribir) y `BusUpgr` (invalidar las otras copias teniendo la línea en S). El botón del escenario repite, un paso a la vez, el ejemplo de la figura del capítulo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-lab-1

Hay variantes. **MESIF** (Intel) agrega un estado F (*Forward*, reenviar) para que una sola de las cachés con la línea compartida responda a los pedidos; **MOESI** (AMD) agrega O (*Owned*), que permite a una caché con la línea modificada compartirla con otras sin escribirla antes en la memoria. En lugar de un bus, los procesadores de muchos núcleos usan un anillo o una malla, y para no mandar cada pedido a todos, filtros de espionaje o directorios; pero el contrato visible al programa es el de MESI. El tráfico que produce aparece, en la clasificación de fallos de [La caché por dentro](https://aaramirez.github.io/arquitectura-del-computador/12-la-cache.html), como el **fallo de coherencia**: la línea estaba, había lugar, y otro núcleo la invalidó. Ninguna caché mayor lo evita; solo compartir menos.

## Consistencia secuencial (Lamport, 1979) y por qué el hardware no la da

La coherencia deja abierta la pregunta de los órdenes entre direcciones distintas. En 1979, Leslie Lamport formuló la respuesta más natural, la **consistencia secuencial** (*sequential consistency*, SC): un multiprocesador es secuencialmente consistente si el resultado de cualquier ejecución es el mismo que si las operaciones de todos los procesadores se hubieran ejecutado en **algún orden secuencial**, y las operaciones de cada procesador aparecen en ese orden en el orden de su programa.

> **Imagínalo así.** Cada jugador tiene su mazo de cartas ya ordenado. Se barajan los mazos de modo que las cartas de un mismo jugador no cambien de orden entre sí, pero se intercalan como sea con las de los demás. Cada intercalación posible es una ejecución posible. Lo que SC prohíbe es que un jugador vea las cartas de otro en un orden distinto del que ese jugador las puso.

Con el ejemplo del *store buffering* (SB: `x = y = 0`; hilo 1: `x = 1; r1 = y`; hilo 2: `y = 1; r2 = x`) hay cuatro operaciones y seis intercalaciones que respetan el orden de cada hilo:

| Orden de ejecución | `r1` | `r2` |
|---|---|---|
| `x=1`, `r1=y`, `y=1`, `r2=x` | 0 | 1 |
| `x=1`, `y=1`, `r1=y`, `r2=x` | 1 | 1 |
| `x=1`, `y=1`, `r2=x`, `r1=y` | 1 | 1 |
| `y=1`, `x=1`, `r1=y`, `r2=x` | 1 | 1 |
| `y=1`, `x=1`, `r2=x`, `r1=y` | 1 | 1 |
| `y=1`, `r2=x`, `x=1`, `r1=y` | 1 | 0 |

Con SC los resultados posibles son **(0, 1), (1, 0) y (1, 1)**, y (0, 0) es imposible: para que `r1` sea 0, la lectura de `y` debe ir antes que la escritura `y = 1`, y como `y = 1` va antes de la lectura de `x`, esta también va después de `x = 1`, así que `r2` sale 1. Contar los resultados de un programa es lo que hace el laboratorio de este capítulo.

SC es el modelo que usa, sin saberlo, quien razona sobre un programa concurrente pensando «primero ejecuta esto, luego aquello». El [capítulo de Sistemas operativos sobre cerrojos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html) la supuso al presentar el algoritmo de Peterson, y también explicó por qué falla en un procesador real. La razón es que **el hardware no la da**, por rendimiento:

- Un **búfer de escritura** (*store buffer*) guarda las escrituras del núcleo en una cola privada y las manda a la caché cuando puede. Mientras tanto, el núcleo sigue con las instrucciones siguientes, incluidas lecturas. Sin el búfer, cada escritura pararía el núcleo hasta tener la línea en exclusiva, que son decenas o cientos de ciclos.
- La **ejecución fuera de orden** (*out-of-order execution*, vista en [Paralelismo de instrucciones](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html)) adelanta lecturas que no dependen de las anteriores.
- Las cachés y el interconector entregan los mensajes en tiempos distintos.
- Los **compiladores** reordenan, eliminan y fusionan accesos a memoria cuando creen que nadie los ve. Para un solo hilo, tienen razón.

Esto se llama **modelo de memoria** (*memory model*): el contrato que dice qué órdenes de lecturas y escrituras pueden observar los hilos. Cada arquitectura tiene el suyo, y se puede describir por cuáles de los cuatro pares (lectura → lectura, lectura → escritura, escritura → escritura, escritura → lectura) permite reordenar.

## TSO en x86, el modelo relajado de ARM y los ejemplos clásicos (*store buffering*, *message passing*)

Los procesadores x86 de Intel y AMD implementan **TSO** (*Total Store Order*, orden total de escrituras), formalizado por Sewell y otros en 2010. Es casi SC, con una excepción: **una lectura puede adelantarse a una escritura anterior a otra dirección**, que es lo que permite el búfer de escritura. Todo lo demás se mantiene: las lecturas no se reordenan entre sí, las escrituras tampoco, y todos los núcleos ven las escrituras de un núcleo en el orden en que las hizo.

El resultado es que el *store buffering* sí puede dar (0, 0) en x86. La figura muestra cómo:

*Diagrama: **Store buffering paso a paso.** Tres participantes: hilo 1 con su búfer, la memoria y el hilo 2 con el suyo. ① Cada hilo ejecuta su escritura (`x = 1`, `y = 1`) y esta se queda en su búfer. ② Cada hilo lee la variable del otro desde la memoria, donde todavía vale 0: `r1 = 0` y `r2 = 0`. ③ Los búferes se vacían, tarde: x e y pasan a 1. El resultado (0, 0) no corresponde a ninguna intercalación secuencial.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-3))

No es solo teoría. El programa `04-store-buffering.c` del curso corre dos hilos que repiten el experimento 2.000.000 de veces, sincronizados con una barrera entre rondas. En el equipo de referencia (un x86 con TSO) salió, en una corrida:

| Variante | (0, 0) | (0, 1) | (1, 0) | (1, 1) |
|---|---|---|---|---|
| Sin barrera | **13** | 1.003.828 | 995.458 | 701 |
| Con `mfence` entre la escritura y la lectura | **0** | 1.002.601 | 996.710 | 689 |

Trece de dos millones es poco (la ventana es de unos pocos ciclos), pero basta para romper Peterson, para que un cerrojo hecho a mano falle un martes de producción, y para demostrar que el reordenamiento existe. La instrucción `mfence` (barrera completa) vacía el búfer de escritura antes de seguir, y con ella (0, 0) desaparece.

**ARM** (*Advanced RISC Machines*) y **RISC-V** (*reduced instruction set computer, versión 5*, un conjunto de instrucciones abierto) tienen modelos **relajados** (*weak* o *relaxed*): permiten reordenar los cuatro pares, mientras no haya dependencias de datos entre las instrucciones ni barreras. El segundo ejemplo clásico, *message passing* (MP), muestra la diferencia. Un hilo publica un dato y levanta una bandera; el otro espera la bandera y lee el dato:

```
/* productor */                    /* consumidor */
dato = 42;                         while (listo == 0) ;
listo = 1;                         usar(dato);          /* ¿garantiza dato == 42? */
```

En TSO sí: las escrituras salen en orden, y las lecturas se hacen en orden, así que ver `listo = 1` implica ver `dato = 42`. En ARM, sin barreras, **no**: las dos escrituras pueden hacerse visibles al revés, o el consumidor puede adelantar la lectura de `dato` a la de `listo`, y ver `listo = 1` con `dato = 0`.

*Diagrama: **Tres modelos de memoria.** Las columnas son la consistencia secuencial, TSO (x86) y el modelo relajado (ARM, RISC-V). Las filas, los cuatro reordenamientos posibles y los resultados de los dos ejemplos clásicos: store buffering (SB) y message passing (MP). En verde, lo que el modelo prohíbe; en rojo, lo que permite. Debajo, la medición en el equipo de referencia.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-4))

> **Laboratorio interactivo: Explorador de modelos de memoria: corre el ejemplo de *store buffering* con consistencia secuencial, TSO y ARM y cuenta los resultados posibles**
>
> Con SB y consistencia secuencial el explorador cuenta 6 ejecuciones y tres resultados; con TSO, 24 ejecuciones, y aparece (0, 0). Cambia a «SB con barrera»: (0, 0) desaparece en los tres modelos. Pasa a MP: aparece «listo = 1 pero dato = 0» solo con el modelo relajado, y se va con release y acquire.
>
> El explorador genera *todas* las ejecuciones posibles: ordenes globales de las instrucciones que respetan, dentro de cada hilo, solo los órdenes que el modelo obliga a mantener. Consistencia secuencial: todos. TSO: todos salvo que una lectura puede adelantarse a una escritura anterior a otra dirección (el búfer de escritura). Relajado: solo se mantienen los órdenes entre accesos a la misma dirección, las barreras, y lo que imponen un *acquire* (lo posterior no sube) y un *release* (lo anterior no baja). Cada ejecución cuenta una vez; en un procesador real unas son mucho más raras que otras (en el i7-6700, (0, 0) apareció 13 veces en 2.000.000 de rondas).
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-lab-2

Hay que aclarar un error común: «mi programa corre en x86, así que MP funciona». El **compilador** también reordena, y lo hace con cualquier procesador de destino. Un `listo` sin marcar puede quedar en un registro y el bucle de espera nunca ver el cambio. Los modelos de memoria son contratos entre el programador, el compilador y el hardware, y los lenguajes tienen que decir cuál ofrecen.

## Barreras de memoria y el modelo de memoria de C++ y de Java: *acquire*, *release* y *seq_cst*

Una **barrera de memoria** (*memory fence*, *barrier*) es una instrucción que prohíbe reordenar los accesos de un lado con los del otro. La más fuerte, la barrera completa, es `mfence` en x86, `dmb ish` en ARM y `fence rw,rw` en RISC-V. Son caras (decenas de ciclos: hay que vaciar el búfer de escritura) y no se ponen a mano en casi ningún programa: se piden con los **atómicos** del lenguaje, y el compilador elige la instrucción correcta para cada procesador.

C11 y C++11 (y Rust, con las mismas ideas) definen un **modelo de memoria** para eso, y lo hicieron a partir del trabajo de Boehm y Adve (2008). Cada operación atómica lleva un **orden de memoria** (*memory order*):

- **`relaxed`**: la operación es atómica y nada más. No ordena nada respecto de las otras. Para un contador de estadísticas.
- **`release`** (en una escritura): todo lo que este hilo hizo **antes** se hace visible antes que esta escritura. Nada de lo anterior «baja» más allá de ella.
- **`acquire`** (en una lectura): todo lo que este hilo haga **después** ocurre después de esta lectura. Nada de lo posterior «sube» antes de ella.
- **`seq_cst`** (*sequentially consistent*): como `acq_rel`, y además hay **un solo orden total** de todas las operaciones `seq_cst` que todos los hilos ven igual. Es el valor por omisión de `std::atomic`.

Cuando una lectura `acquire` lee el valor que escribió una escritura `release`, se dice que la escritura **sincroniza con** (*synchronizes-with*) la lectura, y todo lo que ocurrió antes de la escritura es visible después de la lectura. Con eso, *message passing* queda correcto:

```
#include <stdatomic.h>
int dato;
atomic_int listo = 0;

/* productor */
dato = 42;
atomic_store_explicit(&listo, 1, memory_order_release);

/* consumidor */
while (atomic_load_explicit(&listo, memory_order_acquire) == 0) ;
usar(dato);                     /* garantizado: dato == 42 */
```

*Diagrama: **Release y acquire.** Dos columnas: el productor escribe `dato = 42` y publica con un `store_release`; el consumidor lee con `load_acquire` y, si ve 1, usa `dato`. Cada operación es un muro en un sentido: lo anterior al release no baja, lo posterior al acquire no sube. Una flecha de «sincroniza con» une las dos. Debajo, cuánto cuesta en x86 y en ARM.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-5))

El costo es el interesante. En **x86**, un `store` con `release` y un `load` con `acquire` son instrucciones `mov` normales: TSO ya ordena escrituras con escrituras y lecturas con lecturas, así que lo único que hay que impedir es que el *compilador* reordene. En **ARMv8** son instrucciones propias (`stlr`, `ldar`). Pero `release/acquire` **no alcanza para store buffering**: hace falta `seq_cst`, que en x86 se compila con un `xchg` o un `mov` más `mfence`, y ahí el costo sí aparece. Por eso se usa `seq_cst` por omisión (es el más fácil de razonar) y se baja a `acquire/release` en el código caliente cuando se sabe por qué.

Java llegó a lo mismo por otro camino. Su modelo (JSR-133, *Java Specification Request* 133, 2004, de Manson, Pugh y Adve) dice que las lecturas y escrituras de un campo `volatile` se ordenan como `seq_cst` (con un orden total), que `synchronized` y los cerrojos de `java.util.concurrent` establecen relaciones de *happens-before* al soltar y adquirir, y que, desde Java 9, `VarHandle` ofrece `getAcquire` y `setRelease` para el control fino. Detrás de ambos está un resultado de Adve y Hill (1990): un programa **sin carreras de datos** (*data-race-free*) se comporta como si el modelo fuera secuencialmente consistente. Una **carrera de datos** (*data race*) es un par de accesos a la misma variable por hilos distintos, al menos uno de escritura, sin orden de sincronización entre ellos; en C y C++ es comportamiento indefinido. El contrato es: usa cerrojos o atómicos en todo lo compartido, y el lenguaje te da SC; sal de ahí por tu cuenta. Los cerrojos, por dentro, son justo un `acquire` al tomarlos y un `release` al soltarlos: por eso protegen los datos que contienen (la construcción de un cerrojo está en [Condiciones de carrera y cerrojos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), y los semáforos y monitores en el [capítulo siguiente de ese curso](https://aaramirez.github.io/sistemas-operativos/07-semaforos-y-monitores.html)).

## Operaciones atómicas y estructuras sin cerrojos; el problema ABA

Una **operación atómica** (*atomic operation*) lee y escribe una dirección como un solo paso indivisible. Las que traen los lenguajes son pocas: `load`, `store`, `exchange` (leer y poner), `fetch_add` y las de bit (`fetch_or`, `fetch_and`) y **comparar e intercambiar** (*compare-and-swap*, CAS: «si vale lo que espero, ponle esto; si no, dime lo que vale»). En x86 se compilan con el prefijo `lock` (`lock xadd`, `lock cmpxchg`); en ARM y RISC-V, con una pareja de lectura reservada y escritura condicionada (`ldxr`/`stxr`, `lr`/`sc`) o instrucciones atómicas directas. Para contar sin perder incrementos, sin cerrojo:

```
atomic_long contador;
atomic_fetch_add_explicit(&contador, 1, memory_order_relaxed);   /* un solo paso indivisible */
```

El contador atómico resuelve la carrera del [capítulo de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html), pero **no hace gratis la contención**. Si todos los hilos le suman al mismo contador, la línea que lo contiene debe pasar de una caché a otra en cada incremento, con MESI: cada `fetch_add` necesita la línea en exclusiva. Con el programa `04-atomicos.c`, cada hilo suma 10 millones de veces:

| Hilos | Un atómico compartido | Un contador por hilo (suma al final) |
|---|---|---|
| 1 | 59 ms | 15 ms |
| 2 | 177 ms | 15 ms |
| 4 | 442 ms | 16 ms |

Con cuatro hilos el contador compartido tarda **unas 28 veces** más que contar cada uno en lo suyo y sumar al final, aunque no tiene cerrojos ni bloquea a nadie. Es otra forma del límite de Amdahl: un dato compartido y escrito por todos es una parte secuencial. La lección práctica se repetirá en OpenMP (*Open Multi-Processing*, extensión de C para repartir un bucle entre hilos) y en la GPU (*graphics processing unit*, unidad de procesamiento gráfico): **cuenta en local y combina al final** (una *reducción*, capítulo 5).

Una estructura **sin cerrojos** (*lock-free*) garantiza que algún hilo siempre avanza, aunque otros se detengan. Se construye con CAS. Herlihy demostró en 1991 que CAS es **universal**: con ella se puede implementar cualquier objeto compartido sin esperas. El ejemplo clásico es la pila de Treiber (1986): el tope es un puntero atómico, y apilar es repetir «apunta el nodo nuevo al tope viejo; intenta con CAS cambiar el tope».

```
void apilar(Nodo *n) {
    Nodo *tope;
    do {
        tope = atomic_load(&cabeza);
        n->siguiente = tope;
    } while (!atomic_compare_exchange_weak(&cabeza, &tope, n));    /* si cambió, reintenta */
}
Nodo *desapilar(void) {
    Nodo *tope, *sig;
    do {
        tope = atomic_load(&cabeza);
        if (tope == NULL) return NULL;
        sig = tope->siguiente;
    } while (!atomic_compare_exchange_weak(&cabeza, &tope, sig));  /* ¿y si tope fue reciclado? */
    return tope;
}
```

`desapilar` esconde el problema **ABA**, llamado así por los valores que ve la memoria: A, luego B, luego A otra vez. El hilo 1 lee `tope = A` y `sig = B` y es interrumpido. El hilo 2 desapila A, desapila B, y vuelve a apilar A (el mismo nodo, reciclado; ahora `A.siguiente` es otra cosa o nada). El hilo 1 retoma, y su CAS compara el tope con A: **es igual**, así que tiene éxito y pone `B` como tope... pero B ya fue desapilado y quizá liberado. La pila apunta a basura. El CAS compara valores, no historias.

*Diagrama: **El problema ABA paso a paso.** Tres participantes de izquierda a derecha: el hilo 1, la pila compartida y el hilo 2; el tiempo corre hacia abajo. ① El hilo 1 lee el tope A y su siguiente B, y se interrumpe. ② El hilo 2 desapila A y B; B se libera. ③ El hilo 2 apila A otra vez. ④ El hilo 1 retoma y su CAS (compara e intercambia) espera A: el tope es A, tiene éxito y deja B, ya liberado, como tope. A la derecha, la fase de cada paso; abajo, el resultado.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-6))

Las defensas son de tres clases: un **contador de versión** junto al puntero (se compara el par, con un CAS de ancho doble: `cmpxchg16b` en x86-64), los **punteros de peligro** (*hazard pointers*, Michael 2004), en que cada hilo anuncia qué nodo está usando para que nadie lo libere ni lo recicle, y la **reclamación por épocas** (*epoch-based reclamation*, EBR) y **RCU** (*read-copy-update*, el mecanismo de Linux), en que se libera un nodo solo cuando ningún lector puede tenerlo. En lenguajes con recolector de basura, como Java, el ABA de las referencias casi no existe: un nodo no se recicla mientras alguien lo apunte. La conclusión es práctica: escribir estructuras sin cerrojos es difícil y se hace con bibliotecas probadas (`java.util.concurrent`, `crossbeam` en Rust, Folly o Boost.Lockfree en C++), no a mano.

## Falsa compartición: dos variables, una línea de caché (los cerrojos y semáforos están en Sistemas operativos)

El último caso junta todo lo anterior. La coherencia opera por **líneas de 64 bytes**, no por variables. Si dos variables independientes viven en la misma línea, y dos núcleos escriben cada uno la suya, el protocolo las trata como un solo dato: cada escritura invalida la línea en el otro núcleo, y la línea viaja de ida y vuelta aunque **nunca se comparta un valor**. Se llama **falsa compartición** (*false sharing*).

> **Imagínalo así.** Dos amigos escriben en la misma hoja de papel, cada uno en su mitad. Aunque no escriban en el mismo renglón, solo uno puede tener la hoja en la mano. Cada vez que uno escribe una palabra, el otro tiene que esperar a que se la pasen, escribir la suya y devolverla. La hoja es la línea de caché: se paga por la hoja entera aunque se use una esquina.

El ejemplo típico es un arreglo de contadores, uno por hilo:

```
long cuenta[4];                       /* 4 × 8 B = 32 B: ¡caben en una sola línea! */
/* cada hilo t hace: */  for (...) cuenta[t]++;
```

Los cuatro contadores son independientes (cada hilo toca el suyo), el programa es correcto y **no hay carrera de datos**, pero los cuatro caen en la misma línea, y el rendimiento se parece al de un solo contador compartido. La medición con el programa `04-falsa-comparticion.c`, con hilos POSIX (*Portable Operating System Interface*, la interfaz estándar de hilos de Unix), cien millones de incrementos por hilo y el contador de `long` de cada hilo separado del anterior por un relleno de 0 a 64 bytes, en el equipo de referencia:

| Hilos | Contadores juntos (0 B) | Relleno 56 B | Relleno 64 B |
|---|---|---|---|
| 1 | 153 ms | (no aplica) | (no aplica) |
| 2 | 214 ms | 166 ms | 159 ms |
| 4 | 372 ms | 158 ms | 160 ms |

*Diagrama: **Falsa compartición, medida.** Arriba, dos contadores de 8 bytes en la misma línea de 64 bytes (a la izquierda) y en líneas distintas (a la derecha). Abajo, los tiempos del equipo de referencia: con dos hilos, juntos tardan 214 ms contra 166 ms; con cuatro, 372 ms contra 158 ms. Hacer 4 veces más trabajo en 4 hilos tarda lo mismo que uno solo, **solo si cada hilo escribe en su propia línea**.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-diagrama-7))

Con cuatro hilos y 56 bytes de relleno, el tiempo es el de un hilo solo (158 ms contra 153): la escalabilidad es perfecta. Con los contadores juntos tarda 372 ms, **2,4 veces más**, para el mismo trabajo: la aceleración real es 1,65 en vez de 3,9. El efecto con solo dos hilos es más modesto (1,3 veces), y depende del programa: este bucle está limitado por el reenvío de la escritura a la lectura siguiente, y con instrucciones atómicas o con más hilos las diferencias son mucho mayores. Con 56 bytes de relleno ya basta, porque el segundo contador cae en el byte 64, que es la línea siguiente.

> **Laboratorio interactivo: Falsa compartición: separa dos contadores por un relleno de 0 a 64 bytes y mira cambiar el tiempo**
>
> Con 2 hilos, mueve el relleno de 0 a 48: los dos contadores siguen en la misma línea y el tiempo no baja (214 a 238 ms). En 56 los separa y el tiempo cae a 166 ms. Pasa a 4 hilos y mira cómo, con rellenos intermedios, solo algunos contadores comparten línea.
>
> Un navegador no puede medir falsa compartición de verdad (no controla en qué núcleo corre cada hilo), así que este laboratorio dibuja la *geometría* y muestra los tiempos que el programa del capítulo midió en el equipo de referencia (Core i7-6700, hilos POSIX, cien millones de incrementos por hilo, el mejor de 20 corridas). Los contadores son `long` de 8 bytes; el contador del hilo `k` empieza en `k × (8 + relleno)`, con la región alineada a 64 bytes. Los tiempos dependen del equipo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html#04-lab-3

La solución es **separar** lo que escriben núcleos distintos, de varias maneras. Alinear y rellenar: `struct { _Alignas(64) long v; } cuenta[4];` en C11, `alignas(64)` o `std::hardware_destructive_interference_size` (C++17) en C++, `@Contended` en Java (con eso se escribe `LongAdder`, la versión del contador compartido que reparte las sumas en celdas separadas), `____cacheline_aligned_in_smp` en el núcleo de Linux. Mejor aún, **no escribir en memoria compartida en el bucle caliente**: acumular en una variable local (un registro) y escribir el total una sola vez al final. Es la forma que tiene la cláusula `reduction` de OpenMP (capítulo 5).

Para encontrar la falsa compartición en un programa que ya existe, en Linux la herramienta es `perf c2c` (*cache-to-cache*): registra qué líneas se disputan entre núcleos y qué direcciones y hilos las tocan. El síntoma sin herramienta es siempre el mismo: la aceleración con más hilos es mucho peor que la del cálculo, aunque no haya cerrojos ni carreras.

### Práctica (en la terminal): Mide la falsa compartición: dos hilos que incrementan contadores vecinos y luego separados

Vas a guardar un programa de C de unas 50 líneas que lanza hilos POSIX que incrementan cada uno su propio contador, y a correrlo con los contadores juntos y separados por 56 y 64 bytes. Guárdalo como `falsa.c`. Solo hace cuentas en memoria y escribe tiempos.

```
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define VUELTAS 100000000L

static double ahora(void) { struct timespec t; timespec_get(&t, TIME_UTC); return t.tv_sec + t.tv_nsec * 1e-9; }

static char region[1024] __attribute__((aligned(64)));
static int hilos = 2;

static void *cuenta(void *arg) {
    volatile long *c = (volatile long *)arg;
    for (long i = 0; i < VUELTAS; i++) (*c)++;
    return NULL;
}

static double correr(int relleno) {
    pthread_t h[8];
    double t0 = ahora();
    for (int k = 0; k < hilos; k++) {
        volatile long *c = (volatile long *)(region + k * (8 + relleno));
        *c = 0;
        pthread_create(&h[k], NULL, cuenta, (void *)c);
    }
    for (int k = 0; k < hilos; k++) pthread_join(h[k], NULL);
    return ahora() - t0;
}

int main(int argc, char **argv) {
    if (argc > 1) hilos = atoi(argv[1]);
    int n = argc > 2 ? argc - 2 : 1;
    for (int k = 0; k < n; k++) {
        int r = argc > 2 ? atoi(argv[k + 2]) : 0;
        double mejor = 1e30;
        for (int rep = 0; rep < 5; rep++) { double t = correr(r); if (t < mejor) mejor = t; }
        printf("%d hilos, relleno %2d B: %7.1f ms\n", hilos, r, mejor * 1e3);
    }
    return 0;
}
```

```
# Windows (PowerShell, con GCC de MSYS2; con WSL usa los comandos de Linux)
gcc -O2 falsa.c -o falsa.exe -pthread
.\falsa.exe 4 0 56 64

# macOS
clang -O2 falsa.c -o falsa
./falsa 4 0 56 64

# Linux
gcc -O2 falsa.c -o falsa -pthread
./falsa 4 0 56 64
```

1. El primer número es la cantidad de hilos (hasta 8) y los siguientes son los rellenos en bytes entre un contador y el siguiente: el programa imprime una línea por relleno.
2. Usa un número de hilos menor o igual al de núcleos físicos de tu procesador; con más, los hilos comparten núcleo (SMT, *simultaneous multithreading*, dos hilos por núcleo) y el efecto se mezcla con otros.
3. Corre varias veces y quédate con el menor tiempo: otros programas en el equipo agregan ruido.

**Qué observar:** que con relleno 0 el programa es notablemente más lento que con 56 o 64 bytes, aunque hace exactamente las mismas cuentas, sin cerrojos y sin compartir ningún dato. En el equipo de referencia, con 4 hilos: 372 ms juntos y 158 ms separados. El tamaño del efecto depende del procesador; la distancia mínima útil, de la línea de caché (64 bytes en casi todos los procesadores actuales; 128 en los Apple M1 y siguientes, así que ahí prueba también 120 y 128).

> **En la práctica.** **Dónde aparece.** El *kernel* de Linux marca con `____cacheline_aligned_in_smp` las estructuras que escriben núcleos distintos (CPU, *central processing unit*, el procesador). En Java, `LongAdder` y las clases de `java.util.concurrent` reparten el contador en celdas separadas con `@Contended` para que las escrituras de hilos distintos no choquen. Las colas de alto rendimiento (el *Disruptor* de LMAX) rellenan sus índices para que el del productor y el del consumidor estén en líneas distintas. En C++, `std::hardware_destructive_interference_size` da el tamaño mínimo de separación. Y en cualquier revisión de código concurrente se mira dónde hay un `relaxed` o un acceso sin marcar que debería ser `acquire` o `release`.

## La idea clave

Cada núcleo tiene copias de la memoria en sus cachés. La **coherencia** (el protocolo **MESI** y sus variantes) hace que, para cada dirección, haya muchos lectores o un solo escritor y todos vean las escrituras en el mismo orden; lo paga el tráfico entre cachés. La **consistencia** dice qué orden ven los hilos entre direcciones distintas: la **secuencial** de Lamport es la natural, pero el hardware no la da por rendimiento; **x86** ofrece **TSO** (una lectura puede adelantarse a una escritura anterior: aparece (0, 0) en *store buffering*) y **ARM** y **RISC-V**, un modelo relajado (en *message passing* se puede ver la bandera sin el dato). Los lenguajes ofrecen **atómicos con órdenes de memoria** (`relaxed`, `acquire`, `release`, `seq_cst`), y los programas **sin carreras de datos** se comportan como secuencialmente consistentes. Un atómico compartido evita la carrera, pero no la contención; el **ABA** es el error clásico de las estructuras sin cerrojos; y la **falsa compartición**, dos variables independientes en una línea de 64 bytes, cuesta en el equipo de referencia 2,4 veces con 4 hilos solo por la distancia en memoria.

## Pruébate

### Pruébate

- **¿Qué invariante mantiene un protocolo de coherencia sobre una línea de caché?**
  Respuesta: En cada momento, una línea tiene muchos lectores o un solo escritor, y las escrituras a una misma dirección las ven todos los núcleos en el mismo orden.
- **En MESI, un núcleo tiene la línea en E y la escribe. ¿Qué mensajes manda y en qué estado queda? ¿Y si la tenía en S?**
  Respuesta: Desde E no manda ninguno: pasa a M en silencio, porque nadie más tiene copia. Desde S manda `BusUpgr` para que los demás la invaliden, y también queda en M.
- **Con *store buffering* (`x = y = 0`; hilo 1 `x = 1; r1 = y`; hilo 2 `y = 1; r2 = x`), ¿qué resultados permiten la consistencia secuencial y TSO?**
  Respuesta: SC permite (0, 1), (1, 0) y (1, 1). TSO agrega (0, 0), porque cada lectura puede adelantarse a la escritura anterior del mismo hilo, que espera en el búfer de escritura.
- **¿Por qué `release` en la escritura y `acquire` en la lectura bastan para *message passing* pero no para *store buffering*?**
  Respuesta: En MP basta que lo anterior a la escritura no baje y lo posterior a la lectura no suba: así ver la bandera implica ver el dato. En SB hay que impedir que una lectura se adelante a una escritura anterior **a otra dirección** y, además, que todos vean un mismo orden total: eso lo da `seq_cst` o una barrera completa.
- **Dos hilos incrementan `cuenta[0]` y `cuenta[1]` de un arreglo de `long`. El programa es correcto y no tiene carreras. ¿Por qué puede ir mucho más lento que con dos arreglos separados?**
  Respuesta: Los dos `long` (16 bytes) caen en la misma línea de 64 bytes, y cada escritura invalida la línea en el otro núcleo: es falsa compartición. Separarlos 64 bytes los pone en líneas distintas.
- **¿Qué agregan el estado F de MESIF (Intel) y el O de MOESI (AMD) a MESI?**
  Respuesta: F (*Forward*): de las cachés que comparten una línea, solo una responde a los pedidos. O (*Owned*): una caché con la línea modificada puede compartirla sin escribirla antes en la memoria.
- **En la pila de Treiber, ¿por qué el CAS de `desapilar` puede tener éxito y dejar la pila corrupta?**
  Respuesta: Porque compara solo el valor del puntero: si entre la lectura y el CAS otro hilo sacó A y B y volvió a apilar A, el tope vuelve a ser A y el CAS pasa, pero el `siguiente` que se había leído (B) ya no es válido. Es el problema ABA.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el modelo de memoria de ARMv8 y por qué se llama «multi-copy atomic»? ¿Qué cambió respecto de ARMv7?
   Pista: busca «ARMv8 multi-copy atomic memory model Pulte simplifying ARM concurrency».
2. ¿Qué es la memoria transaccional por hardware (Intel TSX, *Transactional Synchronization Extensions*) y qué hace con la coherencia de las cachés?
   Pista: busca «hardware transactional memory TSX cache coherence abort».
3. ¿Qué diferencia hay entre una estructura *lock-free* y una *wait-free*, y por qué casi siempre se usa la primera?
   Pista: busca «wait-free lock-free obstruction-free Herlihy progress guarantees».
4. ¿Qué es el modelo de memoria de Rust y en qué se parece al de C++? ¿Qué hace `std::sync::atomic::Ordering`?
   Pista: busca «Rust atomics and locks memory ordering Mara Bos».
5. ¿Qué es la herramienta de verificación `herd7` y los *litmus tests*? ¿Cómo se prueba un modelo de memoria?
   Pista: busca «herd7 litmus tests memory model diy».
6. ¿Cuándo es mejor la reclamación por épocas que los punteros de peligro, y qué pasa si un hilo se queda detenido dentro de una época?
   Pista: busca «epoch-based reclamation crossbeam hazard pointers comparison».

## Para saber más

### Para saber más

- [Russ Cox, «Hardware Memory Models»](https://research.swtch.com/hwmm) · los modelos de x86, ARM y POWER con ejemplos mínimos y claros, en inglés
- [Preshing on Programming, «Memory Reordering Caught in the Act»](https://preshing.com/20120515/memory-reordering-caught-in-the-act/) · el experimento de store buffering en un x86 real, en inglés
- [Sewell y otros, «x86-TSO: A Rigorous and Usable Programmer's Model for x86 Multiprocessors» (2010)](https://www.cl.cam.ac.uk/~pes20/weakmemory/cacm.pdf) · el modelo formal de TSO, en inglés
- [cppreference, std::memory_order](https://en.cppreference.com/w/cpp/atomic/memory_order) · la definición precisa de relaxed, acquire, release y seq_cst, en inglés
- [Lamport, «How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs» (1979)](https://lamport.azurewebsites.net/pubs/multi.pdf) · el artículo de la consistencia secuencial, en inglés

---

# Hilos y OpenMP: bifurcar y unir

*El filtro de desenfoque tarda unos 160 ms en un hilo, y casi todo ese tiempo se va en un bucle cuyas iteraciones no dependen unas de otras. Este capítulo lo reparte entre los núcleos con una sola línea, #pragma omp parallel for, y explica lo que hay debajo: el modelo bifurcar y unir, qué variables se comparten, cómo se reparten las iteraciones cuando unas cuestan más que otras, por qué una suma paralela necesita una reducción y cómo el robo de trabajo mantiene ocupados a todos los hilos. Al final mide la aceleración real, 3,55 con 4 hilos, y la compara con lo que predecía Amdahl.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo *fork-join*

Los capítulos anteriores midieron y explicaron. Este escribe código: usa los núcleos de la máquina. Un **hilo** (*thread*) es una línea de ejecución dentro de un proceso, con su propia pila y sus registros, pero compartiendo con los demás hilos la memoria del programa. Qué es un hilo por dentro, cómo lo crea el sistema operativo (`pthread_create` en Linux y macOS, `clone` en el núcleo de Linux) y cómo lo planifica está en el [capítulo de hilos de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html). Aquí importa otra pregunta: dado un programa con un bucle largo, ¿cómo se reparte entre hilos sin escribir a mano cada `pthread_create`?

> **Imagínalo así.** Un maestro de obra tiene que pintar un edificio de cuatro pisos. Trabaja solo mientras compra la pintura y prepara las paredes. Cuando llega el momento de pintar, llama a tres pintores más: cada uno toma un piso, y el maestro toma el cuarto. Ninguno pasa a la fase siguiente hasta que los cuatro terminaron, porque el yeso no se puede aplicar sobre pintura húmeda. Al final los pintores se van, y el maestro sigue solo con la entrega de llaves. Esa forma de trabajar, un hilo que se **bifurca** en varios y luego los **une**, es el modelo más usado en la programación de memoria compartida.

El modelo se llama **bifurcar y unir** (*fork-join*; Melvin Conway lo describió en 1963 para multiprocesadores, y no debe confundirse con la llamada `fork` de Unix, que copia un proceso). El programa empieza con un solo hilo, el **hilo maestro** (*master thread*). Al llegar a una **región paralela** (*parallel region*) hace el *fork*: aparece un **equipo** (*team*) de hilos, todos ejecutan la región, y al final hay una **barrera** (*barrier*), un punto donde cada hilo espera hasta que los demás llegaron. Después del *join* los hilos extra vuelven a dormir y solo el maestro sigue. Entre una región y la siguiente el programa vuelve a ser secuencial, y esa parte secuencial es exactamente la fracción *s* de la ley de Amdahl del [capítulo 2](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html).

*Diagrama: **El filtro con el modelo *fork-join*.** Cuatro hilos en columnas; el tiempo corre hacia abajo. El maestro lee la foto (parte secuencial). ① En `#pragma omp parallel for` hace el *fork* y despierta a los hilos 1 a 3. Cada hilo procesa 270 filas de las 1.080: filas 0 a 269, 270 a 539, 540 a 809 y 810 a 1079. ② Los que terminan antes esperan en la barrera implícita (los rectángulos de trazos son tiempo ocioso): el hilo 2 es el último. ③ Tras el *join* solo sigue el maestro, que escribe el resultado.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-1))

Crear un hilo del sistema operativo cuesta del orden de cien microsegundos en Windows (el capítulo 2 midió unos 140), menos en Linux: demasiado para hacerlo en cada región. Por eso los entornos de ejecución de OpenMP crean el equipo una sola vez y lo mantienen: los hilos esperan, girando un momento y después dormidos (lo controla `OMP_WAIT_POLICY`), hasta la siguiente región. Bifurcar y unir queda en el orden de microsegundos y pesa solo si la región es muy corta: es uno de los costos que las leyes del capítulo 2 no ven.

## OpenMP: `parallel`, `for` y las variables compartidas y privadas

**OpenMP** (*Open Multi-Processing*) es un estándar para programar memoria compartida en C, C++ y Fortran. Lo definió en 1997 un consorcio de fabricantes de procesadores y de compiladores, y hoy lo mantiene la *OpenMP Architecture Review Board*. Se escribe con **directivas** (*pragmas*): líneas que empiezan con `#pragma omp` y le piden al compilador que haga el trabajo de crear hilos y repartir iteraciones. Su virtud es que un compilador sin OpenMP **ignora** las directivas y produce un programa secuencial que da el mismo resultado: el mismo archivo sirve para las dos versiones.

La directiva básica es `parallel`: ejecuta el bloque siguiente en todos los hilos del equipo.

```
#include <omp.h>
#include <stdio.h>

int main(void) {
    printf("antes: un solo hilo\n");
    #pragma omp parallel
    {
        printf("hola desde el hilo %d de %d\n", omp_get_thread_num(), omp_get_num_threads());
    }
    printf("después: otra vez un solo hilo\n");
    return 0;
}
```

Con 4 hilos imprime cuatro líneas «hola», en un orden que cambia de una corrida a otra. La cantidad de hilos sale de la variable de entorno `OMP_NUM_THREADS` (por omisión, el número de hilos lógicos del equipo: 8 en el equipo de referencia) o de la cláusula `num_threads(4)`.

Repetir el mismo código en todos los hilos sirve de poco. Lo útil es repartir las iteraciones de un bucle, y para eso están `for` y su forma abreviada `parallel for`: cada hilo recibe un trozo del rango de iteraciones. Es lo que usa el filtro.

```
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

Para que el compilador acepte el bucle, debe tener forma **canónica**: una variable entera que va de un inicio a un fin con un paso fijo, sin `break` y con un número de iteraciones conocido al entrar. Y las iteraciones deben ser independientes: aquí, cada fila `y` escribe solo en su propia fila de `sal` y lee `ent`, que nadie modifica. Si una iteración necesitara el resultado de la anterior, la directiva produciría un programa incorrecto, y OpenMP no lo avisa: la responsabilidad es de quien escribe el `pragma`.

La segunda pregunta es de quién es cada variable. OpenMP distingue dos clases. Una variable **compartida** (*shared*) es una sola copia que ven todos los hilos; una **privada** (*private*), una copia por hilo. La regla por omisión es sencilla: las variables declaradas **antes** de la región son compartidas, y las declaradas **dentro** son privadas, igual que la variable del bucle paralelo.

*Diagrama: **Qué se comparte y qué es privado en el filtro.** Arriba, la zona compartida: las imágenes `ent` y `sal` (7,91 MiB cada una), `ancho`, `alto`, `r` y `escala`, que los hilos solo leen, salvo las filas de `sal` que cada uno escribe. Abajo, la pila privada de cada hilo, con su rango de filas `y` y sus variables `x`, `dy`, `dx` y `suma`. El recuadro rojo muestra el error típico: si `suma` se declarara fuera del bucle, estaría en la zona compartida y los cuatro hilos la pisarían.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-2))

Ese error merece verse en código, porque el programa compila, corre y da resultados erróneos sin avisar. Es una **condición de carrera** de datos (*data race*), la misma del [capítulo de sincronización de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html):

```
float suma;                        // declarada fuera: compartida
#pragma omp parallel for
for (int y = 0; y < alto; y++)
    for (int x = 0; x < ancho; x++) {
        suma = 0.0f;               // ¡todos los hilos escriben la misma variable!
        /* ... */
        sal[y * ancho + x] = suma * escala;
    }
```

La solución es declararla dentro, como en el programa original, o pedirla privada con `private(suma)`. Una buena costumbre es escribir `default(none)`, que obliga a declarar la clase de cada variable (`shared(...)`, `private(...)`, `firstprivate(...)`, esta última una copia privada que parte con el valor que tenía la variable original) y convierte un olvido en un error de compilación.

## Planificación de iteraciones: estática, dinámica y guiada, y el desbalance de carga

Falta decidir qué iteraciones hace cada hilo: es la **planificación** (*scheduling*), que controla la cláusula `schedule`, y importa cuando las iteraciones no cuestan lo mismo.

> **Imagínalo así.** Cuatro lavaplatos tienen que lavar 16 pilas de platos, y la pila número *i* tiene *i* platos: la primera, uno; la última, dieciséis. Si el jefe reparte las pilas por adelantado, de cuatro en cuatro, el primer lavaplatos termina con 10 platos lavados y el cuarto con 58: los otros tres esperan casi todo el tiempo. Si el jefe reparte las pilas de una en una, a quien se desocupe primero, todos terminan casi a la vez. Pero entonces cada pila exige un viaje hasta el jefe, y ese viaje también cuesta.

Las tres planificaciones de OpenMP son:

- **Estática** (*static*): las iteraciones se reparten antes de empezar, en bloques consecutivos del mismo tamaño (`schedule(static)`) o a razón de un trozo de *k* iteraciones por turno, en ronda (`schedule(static, k)`). No cuesta nada en tiempo de ejecución. Es la mejor si todas las iteraciones cuestan lo mismo, y además cada hilo toca siempre las mismas filas en bucles sucesivos, lo que ayuda a la caché (la localidad del [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html)).
- **Dinámica** (*dynamic*, `schedule(dynamic, k)`): hay una cola compartida de trozos de *k* iteraciones, y cada hilo que se desocupa toma el siguiente. Equilibra cualquier desigualdad, pero cada toma exige una operación atómica sobre un contador compartido, y con trozos de una iteración puede costar más que el trabajo mismo.
- **Guiada** (*guided*): como la dinámica, pero el tamaño del trozo empieza grande (las iteraciones que quedan divididas entre el número de hilos) y se achica hasta un mínimo. Toma pocos trozos al principio, cuando hay mucho trabajo, y trozos finos al final, cuando hay que afinar el equilibrio.

Con `schedule(runtime)` la política se lee de `OMP_SCHEDULE` al correr, sin recompilar. El ejemplo de las pilas de platos, con 16 iteraciones de costo 1 a 16 y 4 hilos, da estos resultados:

| Planificación | Termina en | Aceleración | Eficiencia |
|---|---|---|---|
| `static` | 58 | 2,34 | 58,6 % |
| `static, 1` | 40 | 3,40 | 85,0 % |
| `dynamic, 1` | 40 | 3,40 | 85,0 % |
| `dynamic, 4` | 58 | 2,34 | 58,6 % |
| `guided` | 39 | 3,49 | 87,2 % |
| Ideal (136 / 4) | 34 | 4,00 | 100 % |

*Diagrama: **La misma carga desigual con cuatro planificaciones.** Diagramas de Gantt de 4 hilos y 16 iteraciones, en que la iteración *i* cuesta *i* + 1 unidades (trabajo total 136). Cada fila es un hilo y cada bloque, una iteración, con su número. `static` deja al hilo 3 trabajando hasta el tiempo 58 mientras el hilo 0 acabó en 10. El reparto cíclico `static, 1` termina en 40, y `guided` en 39. `dynamic, 4` reparte trozos tan grandes que repite el resultado de `static`. La línea verde de trazos es el ideal, 34.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-3))

Dos cosas se ven en la tabla. La primera: el trabajo total es el mismo, pero el tiempo pasa de 58 a 39 unidades según cómo se reparta, y la causa es el **desbalance de carga** (*load imbalance*): el bucle termina cuando termina el hilo más lento, porque la barrera del final espera a todos. La segunda: el trozo importa tanto como la política. Con trozos de 4, la planificación dinámica no ayuda en nada. Y el costo de pedir cada trozo, que la tabla no incluye, la favorece a ella: el laboratorio lo agrega.

> **Laboratorio interactivo: Reparto de iteraciones: elige la planificación y mira en un diagrama de Gantt qué hace cada hilo cuando el costo de las iteraciones es desigual**
>
> Con los valores por omisión sale la tabla de arriba: prueba las cinco planificaciones y compara el tiempo con el ideal. Cambia el costo a «Uniforme» (como el filtro, donde todas las filas cuestan lo mismo): `static` gana, y `dynamic, 1` pierde en cuanto subes el costo de pedir un trozo a 1. Con «Una pesada», ningún reparto salva la barrera: una iteración sola tarda más que el ideal. Sube los hilos a 8 y mira cómo crece el tiempo ocioso.
>
> Cada bloque es una iteración, con su número y con el ancho de su costo. Las franjas rayadas de naranja son el tiempo que un hilo gasta pidiendo un trozo a la cola compartida (solo en `dynamic` y `guided`), y las de gris son la espera en la barrera del final del bucle. Los costos «al azar» usan una semilla fija: siempre salen iguales.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-lab-1

En el filtro, todas las filas cuestan lo mismo (cada píxel promedia 81 vecinos), así que `static` es la elección correcta y es la que usa OpenMP por omisión en casi todas las implementaciones. Cuando el costo depende de los datos (renderizar un fractal, recorrer un grafo, procesar mensajes de tamaño variable) se prueba `dynamic` con un trozo de decenas de iteraciones o `guided`.

## Reducciones sin carreras

Hay una operación que parece paralela y no lo es: acumular. Sumar los 2.073.600 píxeles de la foto para calcular su brillo medio es un bucle de una sola variable.

> **Imagínalo así.** Cuatro cajeros cuentan un montón de billetes. Si todos echan cada billete al mismo cajón y anotan el total en una sola hoja, se estorban, y dos pueden leer el mismo total antes de que el otro lo actualice. Lo que se hace en la práctica es que cada cajero cuente su montón en su propia bandeja, y al final se sumen las cuatro bandejas.

Si cada hilo ejecuta `total += ent[i]` sobre una variable compartida, es una carrera: dos hilos leen el mismo valor viejo y uno de los dos incrementos se pierde. Hay dos arreglos con costo: una región `critical`, que solo deja entrar a un hilo a la vez (un **cerrojo**, *lock*), y `atomic`, que hace la suma con una instrucción atómica del hardware. Ambos **serializan**: con 8 hilos peleando por una variable, cada suma espera a las otras, y la ley de Amdahl pasa la cuenta.

La solución de OpenMP es la **reducción** (*reduction*): cada hilo recibe una copia privada de la variable, inicializada con el elemento neutro de la operación (0 para la suma, 1 para el producto, menos infinito para el máximo), acumula en ella sin ninguna espera y, al terminar, las copias se combinan en la variable original.

```
float total = 0.0f;
#pragma omp parallel for reduction(+:total)
for (int i = 0; i < ANCHO * ALTO; i++)
    total += ent[i];
```

*Diagrama: **Una reducción de suma con 4 hilos.** Dieciséis números en cuatro grupos. ① Cada hilo suma sus cuatro en una copia privada: 11, 14, 16 y 12. ② Las copias se combinan en pares: 11 + 14 = 25 y 16 + 12 = 28. ③ La combinación final, 25 + 28 = 53, se escribe una sola vez en la variable compartida. Nadie toca una variable ajena hasta ese último paso, por eso no hay carrera. La combinación en árbol tiene profundidad logarítmica, la idea del [capítulo 7](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-4))

Los operadores admitidos son `+`, `*`, `&`, `|`, `^`, `&&`, `||`, `min` y `max`, y OpenMP permite definir los propios. Hay una trampa que los capítulos de rendimiento suelen pasar por alto: la suma de números de punto flotante **no es asociativa**, porque cada suma redondea. Cambiar el orden o el agrupamiento puede cambiar el resultado, y el orden depende del número de hilos. Con la foto del curso, sumando sus píxeles en `float` (cálculo hecho con NumPy; cada hilo suma una franja de píxeles seguidos y luego se suman los parciales):

| Cómo se suma | Resultado |
|---|---|
| Exacta (en aritmética exacta de los valores `float`) | 1.036.638,0009 |
| Un hilo, en orden | 1.036.637,06 |
| 2 hilos | 1.036.668,00 |
| 4 hilos | 1.036.639,94 |
| 8 hilos | 1.036.617,63 |
| Por parejas (como NumPy) | 1.036.638,00 |

Todos son «correctos» dentro del error de redondeo (del orden de 10⁻⁶ a 3 × 10⁻⁵ en términos relativos), pero no son iguales, y un programa que compara resultados bit a bit fallará al cambiar `OMP_NUM_THREADS`. Con planificación dinámica el orden puede cambiar incluso entre dos corridas con los mismos hilos. Es la misma razón por la que el compilador, en el capítulo 6, se niega a vectorizar una suma de `float` sin permiso.

Otra tentación: en vez de la cláusula, guardar un arreglo `parcial[omp_get_thread_num()]` con una casilla por hilo y sumarlas al final. Es correcto, pero las casillas de 4 bytes quedan juntas en la misma línea de caché de 64 bytes, y cada escritura de un hilo invalida la línea en los demás: la **falsa compartición** (*false sharing*) del [capítulo 4](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html), que puede dejar el programa más lento con 8 hilos que con 1. La cláusula `reduction` no tiene ese problema, porque la copia privada vive en la pila de cada hilo.

## Tareas y recursión paralela

Un bucle `for` sirve cuando se sabe de antemano cuántas iteraciones hay. Muchos problemas no tienen esa forma: recorrer un árbol, ordenar por mezcla, evaluar una expresión, explorar un juego. Su estructura es **recursiva**: un problema se parte en subproblemas del mismo tipo (el esquema de *divide y vencerás* del [capítulo de Algoritmos](https://aaramirez.github.io/algoritmos/02-divide-y-venceras.html)), y los subproblemas son independientes. OpenMP los expresa con **tareas** (*tasks*): una directiva `task` empaqueta el bloque siguiente como una unidad de trabajo que cualquier hilo del equipo puede ejecutar, y `taskwait` espera a que terminen las tareas hijas.

El ejemplo clásico, aunque un mal algoritmo, es la sucesión de Fibonacci, porque su árbol de llamadas muestra la idea sin ruido:

```
long fib_secuencial(int n) { return n < 2 ? n : fib_secuencial(n - 1) + fib_secuencial(n - 2); }

long fib(int n) {
    if (n < 25) return fib_secuencial(n);      // el umbral: por debajo, sin tareas
    long a, b;
    #pragma omp task shared(a)
    a = fib(n - 1);
    b = fib(n - 2);                            // el hilo actual hace la otra mitad
    #pragma omp taskwait
    return a + b;
}

/* en main: un hilo lanza la raíz y el equipo se reparte las tareas */
#pragma omp parallel
#pragma omp single
printf("%ld\n", fib(40));
```

Tres detalles sostienen el programa. `single` hace que solo un hilo cree la tarea raíz, mientras los demás esperan a recibir trabajo. `shared(a)` es necesario: una variable local que una tarea escribe se copia por omisión (`firstprivate`), y la tarea escribiría en su copia y no en la de quien la creó. Y el **umbral** (*cutoff*): crear una tarea cuesta del orden de un microsegundo (mídelo en tu equipo), y calcular `fib(5)` cuesta menos que eso. Sin umbral, el programa gasta su tiempo en administrar tareas diminutas y puede ir más lento que el secuencial. La regla es dejar de crear tareas cuando el trozo es pequeño, y el tamaño del trozo que conviene (la **granularidad**, *granularity*) es lo que hay que ajustar: demasiado fina y manda el costo de las tareas; demasiado gruesa y quedan hilos sin trabajo.

El grafo de tareas es el grafo de dependencias del capítulo 2. Su **trabajo** T₁ es el total de operaciones y su **profundidad** T∞ es el camino más largo; las tareas que crea `fib` forman un árbol de profundidad *n*, y su paralelismo (T₁/T∞) es enorme. OpenMP tiene más piezas para este estilo: `taskloop` convierte un bucle en tareas con el tamaño de trozo que se le diga, y la cláusula `depend` declara qué tareas necesitan los resultados de cuáles, para que el entorno de ejecución arme el grafo.

## El robo de trabajo (*work stealing*) de Cilk y su garantía de tiempo

Con tareas aparece una pregunta que con `schedule(static)` no existía: ¿quién ejecuta cada una? Hay dos soluciones ingenuas. Una única cola compartida, de donde todos sacan, se convierte en un cuello de botella: con muchos hilos, el cerrojo de la cola pasa a ser la sección secuencial. Repartir las tareas por adelantado no sirve, porque en un cálculo recursivo no se sabe cuánto cuesta cada una hasta ejecutarla.

La respuesta es el **robo de trabajo** (*work stealing*), puesto en práctica en el lenguaje **Cilk** del MIT, en los años noventa, y cuya garantía demostraron Robert Blumofe y Charles Leiserson. Cada hilo tiene su propia **cola doble** (*deque*, *double-ended queue*) de tareas pendientes y trabaja casi siempre sin hablar con nadie:

1. Cuando un hilo divide una tarea, **empuja** una de las mitades por **abajo** de su cola y sigue con la otra.
2. Cuando termina, **saca** de abajo la tarea más reciente: usa su cola como una pila.
3. Si su cola está vacía, el hilo se convierte en **ladrón** (*thief*): elige otro hilo al azar, la **víctima**, y le quita una tarea de **arriba** de su cola, la más antigua.

*Diagrama: **Un robo de trabajo.** Tres participantes: el hilo 0 (dueño), su cola doble y el hilo 3, ocioso. ① El hilo 0 divide la tarea [0,64): empuja [32,64) por abajo y sigue con [0,32). ② Divide [0,32): empuja [16,32) por abajo y sigue con [0,16). ③ El hilo 3 se queda sin trabajo y elige de víctima al hilo 0. ④ Roba de **arriba**: la tarea más antigua, [32,64), que es la más grande. ⑤ El hilo 0 sigue sacando de **abajo**, su tarea más reciente, [16,32). Dueño y ladrón usan extremos opuestos y casi nunca chocan.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-5))

El detalle de robar de arriba es la clave. Las tareas más antiguas están más cerca de la raíz del árbol, así que son las más grandes: una sola tarea robada trae trabajo para mucho rato, y por eso los robos son raros. Y el dueño, que usa su extremo como una pila, trabaja con las tareas pequeñas recién creadas, cuyos datos todavía están en su caché. Sin ladrones, el sistema se comporta como el programa secuencial; solo cuando un hilo no tiene qué hacer interviene el robo.

> **Laboratorio interactivo: Robo de trabajo animado: cuatro colas de tareas y un hilo ocioso que roba del extremo opuesto**
>
> Pulsa «Un paso» y mira cómo el hilo 0 divide la tarea y los demás, ociosos, empiezan a robar de arriba de su cola. Luego prueba con «Animar». Con umbral 4 casi todo el tiempo es trabajo; con umbral 1 (grano muy fino) aparecen muchas más divisiones, que cuestan, y con umbral 32 quedan hilos sin nada que robar. Sube los hilos a 8 y mira los intentos fallidos.
>
> La tarea es sumar N elementos, dividida en dos mitades hasta que cada trozo mide el umbral o menos. Dividir cuesta una unidad de tiempo y sumar una hoja cuesta una unidad por elemento. Al comienzo toda la tarea está en el hilo 0. Cuando un hilo se queda sin trabajo elige una víctima al azar (con semilla fija) y le quita la tarea del extremo de arriba de su cola, que es la más antigua y la más grande. El dueño siempre saca del extremo de abajo.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-lab-2

La garantía de tiempo es lo que distingue al robo de trabajo de una heurística. Para un cálculo bien estructurado (en Cilk, cada tarea espera solo a sus hijas), Blumofe y Leiserson demostraron (presentado en 1994 y publicado en 1999 en el *Journal of the ACM*, la revista de la *Association for Computing Machinery*) que el tiempo esperado en *P* procesadores es **T_P ≤ T₁/P + O(T∞)**: la cota de Brent del capítulo 2, que pide un planificador ideal con conocimiento global, hasta una constante, pero con colas distribuidas y sin cerrojo central. El número esperado de robos es O(P · T∞): cuanto menos profundo el cálculo, menos se roba. Y el espacio usado en *P* procesadores no pasa de *P* veces el del secuencial. Por eso el robo de trabajo es la elección de casi todos los entornos de ejecución modernos: el de LLVM (la infraestructura de compiladores detrás de Clang) para OpenMP, **TBB** (*Threading Building Blocks*, bloques de construcción de hilos) de Intel, Rayon de Rust, el `ForkJoinPool` de Java, el planificador de Go y el de .NET. Cilk mismo sigue como **OpenCilk**, un compilador basado en LLVM que ofrece `cilk_spawn`, `cilk_sync` y `cilk_for`.

## Otras bibliotecas del mismo modelo: TBB, Rayon en Rust y los *streams* paralelos de Java

OpenMP pide un compilador con soporte. Las bibliotecas ofrecen el mismo modelo como código normal del lenguaje. La reducción de la suma de la foto, en cuatro dialectos:

```
// OpenMP (C)
#pragma omp parallel for reduction(+:total)
for (int i = 0; i < n; i++) total += v[i];
```

```
// oneTBB (C++)
float total = tbb::parallel_reduce(tbb::blocked_range<size_t>(0, n), 0.0f,
    [&](const tbb::blocked_range<size_t>& r, float acc) {
        for (size_t i = r.begin(); i < r.end(); ++i) acc += v[i];
        return acc;
    },
    std::plus<float>());
```

```
// Rayon (Rust)
use rayon::prelude::*;
let total: f32 = v.par_iter().sum();
```

```
// Streams paralelos (Java)
double total = Arrays.stream(v).parallel().sum();
```

**oneTBB** es la versión actual de TBB, la biblioteca de C++ que Intel lanzó en 2006 y que hoy mantiene la fundación UXL (*Unified Acceleration Foundation*); ofrece `parallel_for`, `parallel_reduce`, tareas y flujos de datos, sobre un planificador de robo de trabajo. **Rayon** hace lo mismo para Rust: convierte `iter()` en `par_iter()` y el cálculo ya es paralelo. Su garantía es de otra clase: el sistema de propiedad de Rust rechaza en **tiempo de compilación** un cierre que modifique una variable compartida desde varios hilos, de modo que el error de la variable `suma` de la sección anterior no llega a compilar. Los **flujos paralelos** (*parallel streams*) de Java, desde la versión 8, usan el `ForkJoinPool` común, un grupo de hilos con robo de trabajo; su trampa más frecuente es una lambda que escribe en una lista compartida, que sí compila y sí falla.

El patrón es siempre el mismo: una descripción de qué se calcula (un bucle, un mapa, una reducción) separada de cómo se reparte, y un planificador de robo de trabajo debajo. Python es la excepción: su cerrojo global del intérprete (el **GIL**, *Global Interpreter Lock*) impide que dos hilos ejecuten código Python a la vez, por lo que `multiprocessing` usa procesos y NumPy hace el trabajo pesado en C, fuera del cerrojo. Python 3.13 trajo una compilación opcional sin GIL (*Python Enhancement Proposal* 703, o PEP 703).

> **Un caso real.** Cuando Mozilla reescribió el motor de estilos CSS de Firefox (el proyecto Stylo, publicado en Firefox 57, en 2017), el cálculo de los estilos de cada elemento de una página era un recorrido de árbol muy apropiado para el paralelismo, y un intento anterior en C++ había fracasado por las carreras de datos. En Rust, con Rayon, bastó con un recorrido paralelo con robo de trabajo, y el compilador garantizó que no hubiera carreras.

## El filtro de desenfoque con OpenMP

Con todo lo anterior, el filtro paralelo es el que ya está en el programa del curso: una línea, `#pragma omp parallel for`, sobre el bucle de filas. Cada hilo recibe un bloque de filas consecutivas (con `schedule(static)`, 270 filas por hilo con 4 hilos), lee la foto compartida y escribe solo sus filas de la salida.

El equipo de referencia no tiene OpenMP en el compilador con que se midió (Clang 20 con `zig cc`), así que las mediciones del curso usan **hilos POSIX** (*Portable Operating System Interface*, la interfaz estándar de Unix, con `pthreads`) con la misma estructura: franjas de filas, un hilo por franja y un `join` al final. Es el mismo reparto que hace `parallel for` con `schedule(static)`. Esa versión del filtro tarda 126,5 ms con un hilo (más rápido que los 160 ms del programa del capítulo 1: es otro código para el mismo filtro). Mejor de 5 corridas, radio 4, en el Core i7-6700:

| Hilos | Tiempo | Aceleración | Eficiencia | Fracción secuencial aparente |
|---|---|---|---|---|
| 1 | 126,5 ms | 1,00 | 100 % |  |
| 2 | 65,0 ms | 1,95 | 97 % | 2,8 % |
| 3 | 43,3 ms | 2,92 | 97 % |  |
| 4 | 35,6 ms | **3,55** | 89 % | 4,2 % |
| 6 | 29,0 ms | 4,36 | 73 % |  |
| 8 | 22,8 ms | **5,55** | 69 % | 6,3 % |

La **fracción secuencial aparente** es la métrica de Karp y Flatt: si se mide la aceleración *S* con *P* hilos, la fracción que Amdahl necesitaría para explicarla es (1/*S* − 1/*P*) / (1 − 1/*P*). Si fuera constante, la causa sería una parte secuencial de verdad; si crece con *P*, hay costos que crecen con el número de hilos.

*Diagrama: **La aceleración del filtro frente a la ley de Amdahl.** Eje horizontal: de 1 a 8 hilos. Línea verde de trazos: la aceleración ideal. Línea azul: la curva de Amdahl con la fracción secuencial *s* = 0,1 del capítulo 2 (leer y escribir la foto), que llega a 4,71 con 8 hilos. Puntos rosados: la medida real (1,95; 2,92; 3,55; 4,36; 5,55). Queda sobre la curva de Amdahl con *s* = 0,1 y bajo la recta ideal. La zona sombreada, de 5 a 8 hilos, es la de los hilos que comparten núcleo por **SMT** (*Simultaneous Multithreading*, multihilo simultáneo).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html#05-diagrama-6))

Hay cuatro lecturas. **Primera**: la medida (3,55 con 4 hilos) supera la predicción de Amdahl con *s* = 0,1 (3,08). No es una contradicción: aquel 0,1 era un ejemplo pesimista, y la parte realmente secuencial de este filtro (crear los hilos, dividir las filas) es mucho menor, del 3 al 6 %. **Segunda**: aun así no es 4, ni 4 × 97 %. La eficiencia baja de 97 % a 89 % entre 3 y 4 hilos porque el procesador puede bajar su frecuencia cuando todos los núcleos trabajan (el turbo de 4,0 GHz no siempre se mantiene), porque los 4 hilos comparten la caché L3 (*Level 3*, la última y la mayor) y el ancho de banda de la memoria, y porque el reparto estático deja esperar al hilo más lento en la barrera. **Tercera**: del hilo 5 al 8 la aceleración sigue subiendo, de 3,55 a 5,55, aunque el equipo solo tiene 4 núcleos. Son hilos de SMT, dos por núcleo, que se vio en el [capítulo 10 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html): comparten las unidades de ejecución, y ayudan porque, mientras un hilo espera una carga de memoria o una dependencia, el otro usa las unidades que quedan libres. No son núcleos extra: la eficiencia cae a 69 %. **Cuarta**: la fracción secuencial aparente crece de 2,8 % a 6,3 %, señal de costos que aumentan con los hilos y no de una parte secuencial fija.

Un aviso para lo que viene: este filtro escala bien porque cada hilo es **lento** (1 GFLOP/s, *giga floating-point operations per second*, mil millones de operaciones de punto flotante por segundo) y la memoria sobra. En el [capítulo 6](https://aaramirez.github.io/computacion-paralela/06-simd.html), el filtro vectorizado tarda unos 11 ms por hilo y con 4 hilos acelera solo 2,5 veces: cuando el cálculo se acelera, el límite pasa a las cachés y a la memoria, y manda el *roofline* del capítulo 3.

### Práctica (en la terminal): Compila el filtro con y sin OpenMP y cambia el número de hilos

Vas a guardar el programa del filtro como `desenfoque.c`, compilarlo una vez como secuencial y otra con OpenMP, y correrlo con 1, 2, 4 y 8 hilos. Solo calcula en memoria; no escribe ni lee archivos.

```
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
    printf("radio %d: mejor de %d = %.2f ms\n", r, reps, mejor * 1e3);
    free(ent);
    free(sal);
    return 0;
}
```

```
# Windows (PowerShell)
cl /O2 /openmp desenfoque.c /Fe:desenfoque.exe
$env:OMP_NUM_THREADS = "1"
.\desenfoque.exe 4
$env:OMP_NUM_THREADS = "2"
.\desenfoque.exe 4
$env:OMP_NUM_THREADS = "4"
.\desenfoque.exe 4
$env:OMP_NUM_THREADS = "8"
.\desenfoque.exe 4

# macOS
brew install libomp
clang -O2 -Xpreprocessor -fopenmp -I"$(brew --prefix libomp)/include" -L"$(brew --prefix libomp)/lib" -lomp desenfoque.c -o desenfoque
OMP_NUM_THREADS=1 ./desenfoque 4
OMP_NUM_THREADS=2 ./desenfoque 4
OMP_NUM_THREADS=4 ./desenfoque 4
OMP_NUM_THREADS=8 ./desenfoque 4

# Linux
gcc -O2 -fopenmp desenfoque.c -o desenfoque
OMP_NUM_THREADS=1 ./desenfoque 4
OMP_NUM_THREADS=2 ./desenfoque 4
OMP_NUM_THREADS=4 ./desenfoque 4
OMP_NUM_THREADS=8 ./desenfoque 4
```

1. En Windows, `cl` es el compilador de Visual Studio: ábrelo desde «Developer PowerShell for VS». Con MSYS2 (un entorno de herramientas de código abierto para Windows) o con WSL (*Windows Subsystem for Linux*), usa los comandos de Linux (`gcc -O2 -fopenmp desenfoque.c -o desenfoque`; GCC es la *GNU Compiler Collection*, el compilador que responde a `gcc`).
2. En macOS, el Clang de Apple no trae OpenMP: `brew install libomp` instala el entorno de ejecución (Homebrew es el gestor de paquetes más usado de macOS), o puedes usar el GCC de Homebrew con los comandos de Linux.
3. Para la versión secuencial, compila lo mismo sin `-fopenmp` (o sin `/openmp`): el compilador ignora el `pragma`.

**Qué observar:** el tiempo con 1 hilo, y la aceleración (tiempo con 1 hilo entre tiempo con *P* hilos) con 2, 4 y 8. Compárala con la curva de Amdahl con *s* = 0,1 del capítulo 2 (1,82; 3,08; 4,71): en el equipo de referencia, con hilos POSIX, salió 1,95; 3,55 y 5,55. Fíjate en dónde la aceleración deja de subir y compara ese número con los núcleos físicos y los hilos lógicos de tu procesador (la práctica del capítulo 1). Compila la versión secuencial sin `-fopenmp` y comprueba que el tiempo con 1 hilo es casi el mismo: bifurcar y unir con un solo hilo casi no cuesta.

## La idea clave

El modelo **bifurcar y unir** (*fork-join*) reparte el trabajo en una región paralela y espera a todos en una barrera; entre regiones el programa es secuencial, y esa parte es la fracción *s* de Amdahl. **OpenMP** lo expresa con directivas: `parallel for` reparte las iteraciones, y las variables declaradas antes de la región son compartidas y las declaradas dentro son privadas (un `suma` compartido es una carrera). Cuando las iteraciones cuestan distinto, la **planificación** (`static`, `dynamic`, `guided`) decide cuánto se pierde esperando en la barrera: el filtro tiene costo uniforme y usa `static`. Una acumulación necesita una **reducción**, que da a cada hilo una copia privada y combina al final, aunque el resultado en punto flotante cambia con el número de hilos. Las **tareas** expresan la recursión, y el **robo de trabajo** las reparte con colas distribuidas y una garantía de tiempo, T_P ≤ T₁/P + O(T∞). El filtro acelera 3,55 veces con 4 hilos y 5,55 con 8, por encima de Amdahl con *s* = 0,1 pero lejos del ideal: la aceleración real la limitan las partes secuenciales, la frecuencia, las cachés y el hecho de que los hilos SMT no son núcleos. Divide, ejecuta en paralelo y une: *fork-join* con robo de trabajo es la forma por defecto de usar muchos núcleos.

## Pruébate

### Pruébate

- **¿Por qué un compilador sin OpenMP puede compilar el mismo archivo y dar el mismo resultado?**
  Respuesta: Porque las directivas `#pragma omp` son indicaciones: un compilador que no las conoce las ignora y el programa corre en un solo hilo. Por eso la versión secuencial y la paralela comparten el código.
- **En el filtro, ¿por qué `suma` no genera una carrera de datos y `suma` declarada fuera del bucle sí?**
  Respuesta: Declarada dentro del bucle, cada hilo tiene la suya en su pila (privada). Declarada fuera, es una sola variable compartida que todos los hilos reinician y acumulan a la vez, y los resultados se mezclan.
- **16 iteraciones de costo 1, 2, …, 16 en 4 hilos con `schedule(static)`: ¿cuánto tarda el bucle y cuál es la eficiencia? ¿Y con `guided`?**
  Respuesta: Con `static`, 58 unidades (el hilo 3 hace las iteraciones 13 a 16, de costo 13 + 14 + 15 + 16), eficiencia 34 / 58 = 58,6 %. Con `guided`, 39 unidades y 87,2 %. El ideal es 136 / 4 = 34.
- **¿Por qué `schedule(dynamic, 1)` puede ser peor que `schedule(static)` en un bucle donde todas las iteraciones cuestan lo mismo?**
  Respuesta: Porque cada toma de una iteración exige una operación atómica sobre la cola compartida, un costo que `static` no paga, y no hay desbalance que compensar. Con 4 iteraciones de costo 8 por hilo y un costo de 1 por tomar cada una, `dynamic, 1` tarda 36 frente a 32.
- **¿Por qué la suma de la foto con 2, 4 y 8 hilos no da exactamente lo mismo que con 1 hilo?**
  Respuesta: Porque la suma de `float` no es asociativa: cada suma redondea, y cada número de hilos agrupa los sumandos en otro orden. Todos los resultados son correctos dentro del error de redondeo, pero distintos.
- **En el robo de trabajo, ¿por qué el ladrón saca de arriba de la cola de la víctima y no de abajo?**
  Respuesta: Porque arriba están las tareas más antiguas, las más cercanas a la raíz del árbol y por tanto las más grandes: una sola trae trabajo para mucho rato y los robos son raros. Además, el dueño y el ladrón usan extremos opuestos de la cola y casi nunca chocan.
- **Una tarea recursiva suma 64 elementos y se divide hasta trozos de 4. Cada división cuesta 1 y cada elemento sumado, 1. ¿Cuáles son T₁, T∞ y la cota de Brent con 4 hilos?**
  Respuesta: Hay 16 hojas y 15 divisiones: T₁ = 64 + 15 = 79. El camino más largo son 4 divisiones y una hoja de 4: T∞ = 8. La cota es 79/4 + 8 = 27,75.
- **El filtro mide 3,55 con 4 hilos y 5,55 con 8. ¿Por qué no llega a 8?**
  Respuesta: Porque solo hay 4 núcleos: los hilos 5 a 8 son SMT y comparten las unidades de ejecución de un núcleo. Además, la frecuencia puede bajar con todos los núcleos activos y la memoria y la L3 son compartidas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace la cláusula `collapse(2)` y cuándo conviene en dos bucles anidados?
   Pista: busca «OpenMP collapse clause nested loops».
2. ¿Qué es la cláusula `nowait` y qué pasa con la barrera implícita al final de un `for`?
   Pista: busca «OpenMP nowait barrier worksharing».
3. ¿Para qué sirven las variables `OMP_PROC_BIND` y `OMP_PLACES` y por qué importan en un servidor de dos procesadores (NUMA, *Non-Uniform Memory Access*, acceso no uniforme a la memoria)?
   Pista: busca «OpenMP thread affinity OMP_PLACES NUMA first touch».
4. ¿Cómo funciona la cola doble de Chase y Lev, que permite a un hilo empujar y sacar sin cerrojo mientras otros roban?
   Pista: busca «Chase-Lev dynamic circular work-stealing deque».
5. ¿Qué hacen las cláusulas `grainsize` y `num_tasks` de `taskloop`, y cómo eligen el tamaño de cada tarea?
   Pista: busca «OpenMP taskloop grainsize num_tasks».

## Para saber más

### Para saber más

- [Tutorial de OpenMP del Lawrence Livermore National Laboratory](https://hpc-tutorials.llnl.gov/openmp/) · un recorrido completo con ejemplos de cada directiva y cláusula, en inglés
- [Manual de libgomp](https://gcc.gnu.org/onlinedocs/libgomp/) · la implementación de OpenMP de GCC, con las variables de entorno OMP_* y sus valores, en inglés
- [Work stealing, en Wikipedia](https://en.wikipedia.org/wiki/Work_stealing) · el algoritmo, su garantía de tiempo y las referencias al artículo de Blumofe y Leiserson, en inglés
- [Cilk, en Wikipedia](https://en.wikipedia.org/wiki/Cilk) · la historia del lenguaje y el artículo de Cilk-5, en inglés
- [Rayon](https://docs.rs/rayon/latest/rayon/) · la documentación de la biblioteca de paralelismo de datos de Rust, en inglés
- [oneTBB](https://uxlfoundation.github.io/oneTBB/) · la documentación de la biblioteca de C++ con parallel_for, parallel_reduce y tareas, en inglés
- [Fearless Concurrency in Firefox Quantum](https://blog.rust-lang.org/2017/11/14/Fearless-Concurrency-In-Firefox-Quantum/) · el relato del proyecto Stylo y de cómo Rust evitó las carreras de datos, en inglés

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

---

# La GPU por dentro

*Un procesador de unos pocos núcleos veloces gasta su silicio en no esperar. Una GPU gasta el suyo en tener miles de hilos listos para cuando otros esperan. Este capítulo abre la GPU de referencia del curso, la NVIDIA T4: cómo se agrupan sus hilos en warps de 32, qué cuesta un if que los separa, por qué necesita estar llena de trabajo para rendir y cómo es su memoria, hasta los núcleos tensoriales que mueven la IA.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html.

El material de Computación está en proceso de curado: puede tener errores.

## De los gráficos al cálculo general: la historia de la GPGPU

Dibujar una imagen de 1.920 × 1.080 píxeles, como la foto del curso, exige calcular el color de 2.073.600 píxeles. A 60 imágenes por segundo son más de 124 millones de colores por segundo, y cada uno sale de un programa corto que **no depende de los vecinos**. Ese trabajo tiene la forma exacta de un mapa del [capítulo 7](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html): millones de cálculos independientes con el mismo programa. El hardware que se construyó para resolverlo no se parece a un procesador común: es una **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico).

> **Imagínalo así.** Una imprenta que imprime millones de billetes iguales no necesita un artesano brillante: necesita miles de prensas simples que trabajen al mismo tiempo, todas con la misma plancha. Una GPU es esa imprenta. Lo que hacía falta, para usarla con otra cosa que no fueran billetes, era poder cambiar la plancha.

La historia, en pocas fechas:

- **1999**: NVIDIA vende la GeForce 256 como «la primera GPU»: el procesador gráfico ya hace en el chip la transformación y la iluminación, no solo el relleno de píxeles. El nombre se queda.
- **2001**: con la GeForce 3 llegan los **sombreadores programables** (*shaders*): el programador escribe el programa que se aplica a cada vértice y a cada píxel. Por primera vez la GPU ejecuta código del usuario.
- **Hacia 2002 a 2004**: algunos investigadores se dan cuenta de que ese código no tiene por qué dibujar. Guardan sus datos en una textura, dibujan un rectángulo que cubre la pantalla y dejan que el sombreador de píxeles haga la cuenta. Nace la **GPGPU** (*General-Purpose computing on GPUs*, cálculo de propósito general en GPU). Era incómodo: todo había que disfrazarlo de gráficos. En 2004, Ian Buck y su grupo de Stanford presentaron Brook, un lenguaje que lo esconde, y Buck pasó después a NVIDIA.
- **2006 y 2007**: la GeForce 8800 (arquitectura Tesla) unifica los procesadores de vértices y de píxeles en un solo tipo de núcleo programable, y NVIDIA publica **CUDA** (*Compute Unified Device Architecture*), el modelo de programación del [capítulo 9](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html). El artículo de Lindholm y colegas (2008) describe esa arquitectura y da nombre a su modelo, **SIMT**, que se verá en la sección 3.
- **2008**: el consorcio Khronos publica OpenCL 1.0, un estándar abierto de la misma idea.
- **2012**: AlexNet gana la competencia ImageNet entrenada en dos tarjetas gráficas de videojuegos, las GeForce GTX 580. Desde entonces la inteligencia artificial (IA) es el gran cliente de las GPU.
- **2017**: la arquitectura Volta agrega los **núcleos tensoriales** (*tensor cores*), unidades que multiplican matrices pequeñas (sección 7).

La arquitectura del computador ya presentó la GPU como acelerador y la matriz sistólica de la **TPU** (*Tensor Processing Unit*, unidad de procesamiento de tensores) en el [capítulo 14 de Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html). Aquí se abre la GPU, y se la compara con la **CPU** (*Central Processing Unit*, unidad central de procesamiento): cómo está organizada, qué le gusta y qué no.

## CPU para latencia, GPU para rendimiento: dónde se gasta el silicio

Hay dos maneras de medir qué tan rápido es algo. La **latencia** (*latency*) es cuánto tarda una tarea; el **rendimiento** (*throughput*) es cuántas tareas termina por segundo. Un taxi minimiza la latencia de un pasajero; un autobús maximiza el rendimiento: tarda más en cada trayecto, pero lleva a cuarenta personas. Un procesador como el Core i7-6700 es un taxi y una GPU es un autobús.

*Diagrama: **Dos formas de gastar el silicio (esquema, sin escala).** La CPU dedica gran parte de cada núcleo al control (predicción de saltos, ejecución fuera de orden) y a cachés grandes, para que un solo hilo no espere; el i7-6700 tiene 4 núcleos y una L3 de 8 MiB. La GPU llena el chip con unidades aritméticas simples y comparte una caché pequeña; la T4 tiene 40 multiprocesadores. En la tabla, el cociente entre la T4 y el equipo de referencia: 18,6 veces en cálculo, 9,4 veces en ancho de banda, pero 17 veces más lenta en un acierto de caché L1, medido en tiempo.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-1))

Un núcleo de CPU gasta transistores en **no esperar**: cachés grandes (la [jerarquía de memoria](https://aaramirez.github.io/arquitectura-del-computador/11-jerarquia-de-memoria.html) de Arquitectura), predicción de saltos y ejecución fuera de orden (el [paralelismo de instrucciones](https://aaramirez.github.io/arquitectura-del-computador/10-paralelismo-de-instrucciones.html)). Eso rinde cuando hay poco paralelismo: el hilo avanza solo, rápido. Una GPU renuncia a casi todo eso. Sus núcleos ejecutan en orden, tienen cachés pequeñas y corren a una frecuencia menor (1,59 GHz en la T4, frente a 3,4 a 4,0 GHz). A cambio, en el mismo chip caben miles de núcleos, y cuando un hilo tiene que esperar a la memoria, **la GPU no lo espera: cambia a otro**. Su método para tolerar la latencia es el paralelismo, no la caché.

Los números de la GPU de referencia del curso, la **NVIDIA T4** (la GPU gratuita de Google Colab, de arquitectura Turing), contra el equipo de referencia, según el informe técnico de Turing, la hoja de datos y los capítulos anteriores. El cálculo se mide en **FLOP/s** (*floating-point operations per second*, operaciones de punto flotante por segundo; un GFLOP/s son mil millones y un TFLOP/s, un billón) y en **FP32**, el formato de punto flotante de 32 bits (*single precision*, precisión simple):

| Magnitud | Core i7-6700 | NVIDIA T4 | Cociente |
|---|---|---|---|
| Pico FP32 | 435,2 GFLOP/s | 8,1 TFLOP/s | 18,6 |
| Ancho de banda de memoria | 34,1 GB/s | 320 GB/s | 9,4 |
| Punto de quiebre del *roofline* | 12,75 FLOP/B | 25,3 FLOP/B | 2 |
| Hilos de hardware a la vez | 8 | 40.960 | 5.120 |

Los 320 GB/s son teóricos, según el informe técnico de Turing (256 bits × 10 Gbit/s); la hoja de datos de marzo de 2019 da 300 GB/s.

Dos cosas se ven de inmediato. La primera es que la GPU gana mucho más en cálculo (18,6 veces) que en memoria (9,4), así que su punto de quiebre del *roofline* es más alto: necesita más operaciones por byte para no quedar limitada por la memoria. El filtro con $r = 4$ tiene intensidad de 10,125 FLOP/B y queda por debajo del quiebre de las dos máquinas, de modo que también en la T4 lo limita la memoria: la cota ideal es leer y escribir la foto una vez, 16,6 MB a 320 GB/s, unos 0,052 ms. Es una cota del modelo, no una medición, y no cuenta el viaje de la foto a la GPU que se verá en el capítulo 9. La segunda es el costo: la GPU es 17 veces más lenta que la CPU en un acierto de L1 medido en tiempo (32 ciclos a 1,59 GHz, unos 20 ns, contra 4 ciclos a 3,4 GHz, 1,2 ns). **No compite en latencia, compite en volumen.**

Eso define lo que le sienta mal: un código con poco paralelismo, con muchos saltos distintos entre hilos vecinos o con accesos a memoria dispersos. El [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html) mostró que la localidad es lo primero; en la GPU lo es todavía más.

## Multiprocesadores (SM), *warps* de 32 hilos y el modelo SIMT

La T4 se organiza en 40 **multiprocesadores de flujo** (*streaming multiprocessors*, **SM**). Cada SM es un pequeño procesador completo, con sus unidades aritméticas, sus registros, su memoria compartida y sus planificadores. Los 40 comparten una caché L2 de 4 MiB y la memoria global de 16 GB. Según el artículo técnico de Turing, cada SM tiene 64 núcleos FP32, 64 de enteros de 32 bits (INT32), 8 tensoriales y cuatro **bloques de procesamiento** (*processing blocks*) con un planificador de instrucciones cada uno, y 96 KB de memoria que se reparte entre caché L1 y memoria compartida.

*Diagrama: **La T4 y uno de sus 40 SM.** A la izquierda, el chip: 5 grupos de procesamiento (GPC, *Graphics Processing Clusters*) de 4 pares de SM, la caché L2, la memoria GDDR6 (*Graphics Double Data Rate 6*, memoria de gráficos de doble tasa) de 320 GB/s y el enlace PCIe (*PCI Express*, el bus de expansión) hacia la CPU. A la derecha, un SM: cuatro bloques de procesamiento, cada uno con un planificador de *warps*, 16 núcleos FP32, 16 INT32, 2 núcleos tensoriales y 64 KB de registros, y debajo la memoria que comparten los cuatro. Las sumas: 64 núcleos FP32 por SM × 40 SM = 2.560 núcleos CUDA, y 2 × 4 × 40 = 320 tensoriales.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-2))

El pico de la hoja de datos sale de multiplicar: 2.560 núcleos × 2 operaciones por ciclo (una multiplicación con suma, **FMA**, *Fused Multiply-Add*) × 1,59 GHz (la frecuencia máxima o de *boost*) = 8,14 TFLOP/s. Es un pico: exige que todos los núcleos tengan una instrucción lista en cada ciclo.

Cómo llega el trabajo a esos núcleos lo define una jerarquía de hilos, que el capítulo 9 usa en el código:

- Un lanzamiento (un *kernel*) crea una **malla** (*grid*) de **bloques de hilos** (*thread blocks*).
- Cada bloque se asigna entero a **un solo SM** y se queda allí hasta que termina. Un SM puede alojar varios bloques a la vez, si le caben sus recursos. Los bloques no pueden esperarse unos a otros: se ejecutan en cualquier orden, en cualquier SM.
- Dentro del SM, los hilos de un bloque se agrupan por su número, de 32 en 32, en **warps** (el nombre viene de la tejeduría: la urdimbre es el conjunto de hilos paralelos de un telar). El **warp** es la unidad de planificación: el planificador no elige un hilo, elige un warp, y le emite una instrucción.

*Diagrama: **De la malla al hilo.** Arriba a la izquierda, una malla de 24 bloques; cada uno va a un SM. A la derecha, un bloque de 128 hilos, dividido en 4 warps de 32 hilos consecutivos. Abajo, un warp: una sola instrucción, `fadd`, llega a sus 32 carriles a la vez, y cada carril la aplica a sus propios registros. En el código del *kernel*, el warp de un hilo es `threadIdx.x / 32` y su carril, `threadIdx.x % 32`.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-3))

Un warp ejecuta una sola instrucción a la vez para sus 32 hilos, en los 32 **carriles** (*lanes*). Ese es el modelo **SIMT** (*Single Instruction, Multiple Threads*, una instrucción, muchos hilos). Se parece al **SIMD** (*Single Instruction, Multiple Data*, una instrucción, muchos datos) del [capítulo 6](https://aaramirez.github.io/computacion-paralela/06-simd.html) y no es lo mismo:

- En SIMD, el programador (o el compilador) escribe sobre un **vector** de ancho explícito y maneja las máscaras. En SIMT escribe el programa de **un solo hilo**, con su `if` y su bucle, como si los hilos fueran independientes. El hardware es quien agrupa 32 hilos y reparte la instrucción.
- Cada hilo tiene sus propios registros y, desde la arquitectura Volta (2017), su propio contador de programa. Por eso los hilos de un warp **pueden tomar caminos distintos**, a un costo que es el tema de la sección siguiente.
- El tamaño del warp (32 en todas las GPU de NVIDIA hasta hoy) no se ve en el código, pero decide el rendimiento: de él depende qué hilos pagan juntos un `if` o un acceso a memoria.

Otra decisión de diseño importa mucho: los registros de todos los hilos residentes viven en el chip durante toda su ejecución. Un SM de la T4 tiene 64 K registros de 32 bits (256 KB) y los 40 SM, 10 MiB, **más que la caché L2**. Cambiar de un warp a otro no cuesta nada: no hay que guardar ni restaurar nada, porque cada hilo ya tiene sus registros. Es lo que hace posible esconder la latencia, como se verá en la sección 5.

### Práctica (en el navegador): Pide una GPU gratuita en Google Colab y compara con la ficha de la T4

Vas a abrir un cuaderno en Google Colab, pedirle una GPU y consultarle sus propiedades. Colab pide una cuenta de Google y no garantiza qué GPU asigna: con el plan gratuito suele ser una T4, y si te toca otra, la tabla de la ficha cambia, pero el ejercicio sirve igual. No instalas nada en tu equipo.

1. Entra en colab.research.google.com y crea un cuaderno nuevo.
2. En el menú *Entorno de ejecución* (*Runtime*), elige *Cambiar tipo de entorno de ejecución* y escoge la GPU disponible (por ejemplo, T4). Los nombres del menú pueden variar un poco.
3. En una celda, escribe y ejecuta:

```
!nvidia-smi --query-gpu=name,memory.total,compute_cap --format=csv
```

4. En otra celda, escribe y ejecuta:

```
import torch
p = torch.cuda.get_device_properties(0)
print(p.name, "| capacidad de cómputo", p.major, p.minor)
print("SM:", p.multi_processor_count, "| memoria:", round(p.total_memory / 2**30, 1), "GiB")
```

**Qué observar:** en una T4, el nombre es «Tesla T4», la capacidad de cómputo 7,5 y los multiprocesadores, 40: justo los 40 SM de la figura. `nvidia-smi` informa unos 15.360 MiB de memoria, no los 16 GB de la ficha: parte queda reservada, y además la ficha cuenta en GB y la herramienta en MiB. Multiplica los SM por 64: 2.560 núcleos CUDA. Si te asignaron otra GPU, compara su número de SM con el de la T4.

## Divergencia: cuando un `if` parte el *warp*

Si los 32 hilos de un warp comparten una instrucción, ¿qué pasa en un `if` en el que unos hilos entran y otros no? La respuesta es la **divergencia de ramas** (*branch divergence*): el warp ejecuta **las dos ramas, una detrás de la otra**. En cada pasada, los carriles cuyo hilo no tomó esa rama quedan apagados por una **máscara**, la misma idea de las máscaras de SIMD. Al terminar, el warp se **reconverge** y sigue junto.

*Diagrama: **Un `if` que parte el warp frente a uno alineado con el warp.** Caso A, `t % 2 == 0` con una ruta A de 4 instrucciones y una B de 3: los carriles pares toman A y los impares B. El warp emite primero A con los pares encendidos y después B con los impares, 7 instrucciones con la mitad de los carriles útiles en cada una. Caso B, `t < 32` en un bloque de 64 hilos: el warp 0 entero toma A y el warp 1 entero toma B, y cada uno emite una sola ruta, con todos sus carriles útiles.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-4))

El costo es concreto. Con una ruta A de $a$ instrucciones y una ruta B de $b$, un warp que diverge emite $a + b$ instrucciones en lugar de $\max(a, b)$, y su eficiencia es la fracción de carriles que trabajan en cada una. Si los hilos se reparten mitad y mitad, la eficiencia es del 50 %. Lo importante es **dónde** cae la frontera:

- **Entre warps, no cuesta nada.** Si la condición es `t < 32`, el warp 0 va entero por una rama y el warp 1 por la otra: cada uno ejecuta un solo camino y los planificadores de distintos warps son independientes.
- **Dentro de un warp, paga las dos ramas.** Con `t % 2 == 0`, todos los warps divergen. Con `t < 48`, solo diverge el warp 1 (sus hilos 32 a 47 van por una rama y 48 a 63 por la otra).

> **Laboratorio interactivo: Divergencia: escribe la condición de un `if` y mira qué carriles del *warp* trabajan en cada rama**
>
> Escribe una condición con `t`, el índice del hilo en el bloque (hay 128 hilos, 4 warps), o usa los botones. Cada fila es un warp y cada casilla, un carril: violeta toma la ruta A y rosa la B. Con `t % 2 == 0` los 4 warps divergen y la eficiencia es del 50 %. Con `t < 32` ninguno diverge. Prueba `t < 48`, `t % 32 < 16` y `(t / 32 | 0) % 2 == 0`, y cambia el número de instrucciones de las rutas.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-lab-2

Un `for` con un número de vueltas distinto por hilo es un caso más de lo mismo: el warp sigue dando vueltas hasta que termina el más lento de sus 32 hilos, y los demás esperan apagados. Por eso un cálculo como el conjunto de Mandelbrot, en el que cada píxel itera un número distinto de veces, rinde menos de lo que sugiere su paralelismo.

Las técnicas para evitarlo son las que ya se vieron en SIMD:

- **Alinear la condición con el warp**, como en el caso B: que los hilos que van juntos (un warp es de índices consecutivos) tomen el mismo camino. Ordenar o agrupar los datos por clase, con la compactación del capítulo 7, hace que hilos vecinos tengan la misma ruta.
- **Evitar el `if` cuando la rama es corta.** El compilador convierte condiciones pequeñas en instrucciones con predicado o en operaciones de selección. El `limitar` del filtro, que recorta un índice al borde de la foto, se puede escribir como `min` y `max` y no genera ramas: solo los píxeles del borde necesitan un valor distinto.
- **Repartir el trabajo por clases**: lanzar un *kernel* para los píxeles de la zona interior y otro para el borde.

Desde Volta, cada hilo tiene su contador de programa y su pila de llamadas (la **planificación independiente de hilos**, *independent thread scheduling*), y el hardware puede intercalar las ramas de un warp. Eso permite que hilos divergentes se sincronicen entre sí (por ejemplo, con un cerrojo, sin interbloqueo), y el programador puede reconvergerlos con `__syncwarp()`. No hace desaparecer el costo: las dos ramas siguen ejecutándose por turnos.

## Esconder la latencia con muchos hilos: la ocupación

Una lectura de la memoria global tarda unos 300 ciclos en la T4: Jia y colaboradores midieron 296 ciclos cuando el dato no está en la L2 y 616 la primera vez que se toca una página. En esos 300 ciclos, un núcleo podría haber ejecutado cientos de instrucciones. La CPU lo resuelve con cachés y ejecución fuera de orden. La GPU lo resuelve con **otros warps**: mientras uno espera, el planificador emite instrucciones de otro que ya tiene sus datos.

Cuántos warps hacen falta sale de una cuenta. Con un modelo sencillo (el que usa el laboratorio): cada warp emite $c$ instrucciones de 2 ciclos cada una (en la T4 un bloque de procesamiento tiene 16 núcleos FP32 y un warp tiene 32 hilos, así que una instrucción de un warp ocupa 2 ciclos) y luego espera una latencia $L$. Con $c = 16$ y $L = 300$, el warp trabaja 32 ciclos y espera 300. Para que el planificador no quede nunca ocioso, tiene que haber otros warps listos durante esos 300 ciclos: hacen falta $(2c + L)/(2c) = 332/32 \approx 10{,}4$ warps por planificador. Es la ley de Little: la concurrencia necesaria es el rendimiento por la latencia.

*Diagrama: **Un planificador con 1, 4 y 8 warps.** Cada warp emite 16 instrucciones y espera 300 ciclos. Con un solo warp, el planificador solo trabaja el 9,6 % del tiempo: la barra verde son tres ráfagas de 32 ciclos en 700. Con 4 warps, el 38,6 %; con 8, el 77,1 %, y con unos 11 la espera queda cubierta del todo. Los warps se turnan: cuando uno empieza a esperar, el siguiente ya tiene una instrucción lista. Es una simulación del modelo, no una medición de la T4.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-5))

La **ocupación** (*occupancy*) es la fracción de los lugares de warp de un SM que están ocupados. En la T4, un SM aloja como máximo 32 warps (1.024 hilos) y 16 bloques, y su capacidad de cómputo es 7,5. Los bloques residentes los limita lo primero que se agote entre cinco recursos:

- **Hilos y warps**: 1.024 hilos o 32 warps por SM.
- **Bloques**: 16 por SM.
- **Registros**: 65.536 de 32 bits por SM, y hasta 255 por hilo.
- **Memoria compartida**: 64 KB por SM.

Con bloques de 256 hilos (8 warps), caben 4 por SM. Los registros por hilo los reparten así:

| Registros por hilo | Bloques que caben por registros | Bloques residentes | Warps | Ocupación |
|---|---|---|---|---|
| 32 | 8 | 4 | 32 | 100 % |
| 64 | 4 | 4 | 32 | 100 % |
| 128 | 2 | 2 | 16 | 50 % |
| 255 | 1 | 1 | 8 | 25 % |

El modelo ignora un detalle: el hardware asigna los registros en bloques de tamaño fijo, así que el límite real puede ser un poco menor. Con la memoria compartida pasa lo mismo: un bloque de 8 KiB (dos tablas de 32 × 32 `float`) no limita nada, uno de 24 KiB deja residir 2 bloques de 256 hilos (50 %) y uno de 48 KiB, uno solo (25 %). Un bloque que pide más de lo que tiene un SM ni siquiera se puede lanzar: CUDA devuelve el error `too many resources requested for launch`.

> **Laboratorio interactivo: Un SM simulado: lanza bloques, mira cómo se reparten los *warps* y cómo se esconde la espera a memoria**
>
> Mueve los hilos por bloque, los registros por hilo y la memoria compartida: arriba ves qué recurso del SM se agota primero, los 32 lugares de warp con un color por bloque y, abajo, la línea de tiempo de un planificador con sus warps. Con los valores por omisión (256 hilos, 32 registros, 8 KiB), caben 4 bloques, la ocupación es del 100 % y el planificador trabaja el 77 % del tiempo. Sube los registros a 128 y mira cómo la ocupación baja a la mitad y con ella el trabajo. Después sube las instrucciones entre cargas: con más aritmética por carga, hacen falta menos warps.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-lab-1

Hay que desconfiar de la conclusión fácil, «más ocupación, más velocidad». La ocupación es un medio, no el fin: lo que se quiere es tener suficientes instrucciones listas para esconder la latencia. Un warp que tiene varias cargas independientes en vuelo a la vez (paralelismo de instrucciones dentro del hilo) necesita menos warps vecinos que uno que carga y espera. Vasily Volkov mostró en 2010 que algunos de los mejores *kernels* de álgebra lineal usan una ocupación baja, a cambio de más registros por hilo. El capítulo 10 lo vuelve a encontrar en la multiplicación de matrices.

## Memoria global, compartida, registros y constante

La memoria de la GPU tiene niveles, como la de la CPU, pero con otro reparto del trabajo.

*Diagrama: **La jerarquía de memoria de la T4.** De arriba abajo, de lo más rápido y privado a lo más grande y lejano. Los **registros** son de cada hilo (256 KB por SM). La **memoria compartida** es de cada bloque, hasta 64 KB por SM, y su acierto tarda 19 ciclos. La **caché L1**, de 32 o 64 KB por SM, 32 ciclos. La **L2**, de 4 MiB para todo el chip, 188 ciclos. La **memoria global**, 16 GB de GDDR6 a 320 GB/s, 296 ciclos. Las latencias son las medidas por Jia y colaboradores (2019).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-6))

- Los **registros** (*registers*) son privados de cada hilo y los más rápidos: una instrucción los lee sin esperar. Hay un límite de 255 por hilo, y si un *kernel* necesita más, el compilador **derrama** (*spill*) valores a la **memoria local** (*local memory*), que en realidad es memoria global con otro nombre, lenta.
- La **memoria compartida** (*shared memory*) está dentro del SM y la comparten los hilos de **un bloque**. Es una memoria que el programador administra a mano: él decide qué datos copia allí y cuándo. Tiene 32 bancos de 4 bytes y su latencia es de 19 ciclos. Es el equivalente, bajo control del programa, de una caché. Sirve para que los hilos de un bloque compartan resultados y reutilicen datos, como en el *tiling* del filtro y de la multiplicación de matrices. En la T4 se reparten 96 KB entre ella y la L1, con hasta 64 KB para compartida.
- La **caché L1** (de 32 o 64 KB por SM) y la **L2** (4 MiB, compartida por todos) funcionan de modo automático, como las de la CPU.
- La **memoria global** (*global memory*) es la GDDR6 de 16 GB que ve cualquier hilo de cualquier bloque. Su ancho de banda teórico es de 320 GB/s (256 bits a 10 Gbit/s por pin), y Jia y colaboradores midieron unos 220 GB/s, el 69 %. Es la única que sobrevive entre *kernels* y la única que el anfitrión puede leer y escribir.
- La **memoria constante** (*constant memory*) son 64 KB de solo lectura, con una caché de 8 KB por SM. Es rapidísima cuando **todos los hilos de un warp leen la misma dirección**, porque el dato se difunde, y lenta si cada uno lee una distinta.

Una cuenta muestra por qué la caché de una GPU es tan distinta. La L1 de un núcleo del i7-6700 tiene 32 KiB para 2 hilos: 16 KiB por hilo. La de un SM de la T4 tiene 32 a 64 KB para hasta 1.024 hilos: de 32 a 64 **bytes** por hilo. No es una caché para que un hilo reutilice sus datos en el tiempo, sino para absorber los accesos de un warp. La reutilización a la medida del programador se hace en la memoria compartida y en los registros.

Los accesos a memoria global también se agrupan por warp: el hardware junta las 32 direcciones que piden los carriles en el menor número de transacciones. Si los 32 hilos leen 32 `float` contiguos, bastan pocas transacciones; si cada uno lee de un lugar disperso, hacen falta muchas, y el ancho de banda útil cae. Ese es el **acceso coalescido** (*coalesced access*) del capítulo 9.

El *roofline* del [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html) se lee igual en la GPU, con otras cifras: techo de cómputo de 8,1 TFLOP/s, techo de memoria de 320 GB/s y quiebre en 25,3 FLOP/B. El filtro (10,125) queda del lado de la memoria. La multiplicación de matrices (170,7 FLOP/B si se reutilizan los datos) queda del lado del cómputo, pero solo si el *kernel* usa la memoria compartida y los registros para reutilizarlos: ese es el trabajo de los capítulos 9 y 10.

### Práctica (en la terminal): Mira la GPU que tienes y los límites que verán los laboratorios

Vas a consultar, sin cambiar nada, qué GPU tiene tu equipo (pasos 1 y 2, en la terminal) y, desde el navegador (pasos 3 y 4), qué límites declara para WebGPU. Son consultas de solo lectura.

```
# Windows (PowerShell)
Get-CimInstance Win32_VideoController | Select-Object Name, AdapterRAM, DriverVersion
nvidia-smi

# macOS
system_profiler SPDisplaysDataType

# Linux
lspci | grep -i -E "vga|3d"
nvidia-smi
```

1. En Windows, `Get-CimInstance` lista tus adaptadores gráficos y su memoria. `nvidia-smi` solo existe si tienes una GPU NVIDIA con su controlador; si no, da un error, y es normal.
2. En macOS, mira *Chipset Model*, *Metal* y los núcleos de la GPU.
3. En el navegador, abre webgpureport.org. Si dice que WebGPU no está disponible, usa Chrome o Edge recientes, o prueba con otro equipo.
4. En ese informe de WebGPU busca los límites `maxComputeInvocationsPerWorkgroup`, `maxComputeWorkgroupSizeX` y `maxComputeWorkgroupStorageSize`.

**Qué observar:** en un equipo con una Intel HD Graphics 530 integrada, `AdapterRAM` informa 1 GiB, lo que declara el controlador: una GPU integrada no tiene memoria propia y usa la memoria principal (RAM, *Random Access Memory*, memoria de acceso aleatorio), por eso no hay copia por PCIe (como en el SoC, *System on a Chip*, sistema en un chip, del capítulo 14 de Arquitectura). `AdapterRAM` es un campo de 32 bits: con más de 4 GiB muestra un valor truncado. En WebGPU, los valores por omisión de la especificación son 256 invocaciones por grupo de trabajo y 16.384 bytes de memoria compartida: los laboratorios del curso se ajustan a ellos (grupos de 16 × 16 = 256) y, si tu equipo permite más, lo verás aquí. En una GPU de escritorio con NVIDIA, `nvidia-smi` da el nombre y la memoria; para saber cuántos SM tiene, busca su capacidad de cómputo en la documentación de NVIDIA.

## Núcleos tensoriales y formatos de baja precisión

Una red neuronal es, sobre todo, multiplicaciones de matrices, y una GPU puede hacerlas con sus núcleos CUDA. Pero esas multiplicaciones se pueden hacer con unidades hechas solo para ellas, y NVIDIA las agregó desde Volta (2017) con el nombre de **núcleos tensoriales** (*tensor cores*). El [capítulo 14 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/14-multinucleo-y-energia.html) mostró la idea en la matriz sistólica de la TPU, una cuadrícula grande de unidades de multiplicar y acumular donde los datos fluyen de vecino a vecino; un núcleo tensorial es la versión pequeña dentro del SM.

*Diagrama: **Un núcleo tensorial y los formatos que usa.** Cada núcleo calcula $D = A \times B + C$ con matrices de 4 × 4: A y B en FP16 (punto flotante de 16 bits), C y D en FP32 (se acumula con más precisión de la que se multiplica). Son 64 multiplicaciones con suma por reloj, 128 operaciones. A la derecha, los bits de signo, exponente y mantisa de cuatro formatos. Abajo, los picos de la T4 según su hoja de datos: 8,1 TFLOP/s con los núcleos CUDA en FP32, 65 TFLOP/s con los tensoriales en FP16, 130 TOPS (*tera operations per second*, billones de operaciones por segundo) en INT8 (enteros de 8 bits) y 260 TOPS en INT4 (de 4 bits).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html#08-diagrama-7))

La cuenta cuadra: 320 núcleos tensoriales × 64 FMA × 2 operaciones × 1,59 GHz = 65,1 TFLOP/s, el pico de la hoja de datos, **8 veces** el pico FP32 del mismo chip. Se usan desde un warp entero (los 32 hilos aportan juntos los fragmentos de las matrices), a través de la interfaz de programación (API, *Application Programming Interface*) `wmma` de CUDA o, lo más común, de bibliotecas como cuBLAS y cuDNN que los usan por dentro, o desde un marco como PyTorch, con precisión mixta.

Los núcleos tensoriales ganan velocidad con **números más cortos**, y eso tiene tres ventajas. Un multiplicador de 16 bits ocupa mucha menos área y energía que uno de 32. Cada número ocupa menos bytes, así que con el mismo ancho de banda de memoria llegan el doble de números por segundo. Y la memoria alcanza para modelos más grandes. El costo es la precisión:

| Formato | Bits (signo, exponente, mantisa) | Rango aproximado | Precisión relativa | Dónde |
|---|---|---|---|---|
| FP32 | 1, 8, 23 | hasta $3{,}4 \cdot 10^{38}$ | $6 \cdot 10^{-8}$ | núcleos CUDA |
| FP16 | 1, 5, 10 | hasta 65.504 | $5 \cdot 10^{-4}$ | tensoriales de la T4 |
| BF16 | 1, 8, 7 | como FP32 | $4 \cdot 10^{-3}$ | A100 y posteriores |
| INT8 | 8 bits enteros | de −128 a 127 | pasos fijos | tensoriales de la T4 |

El FP16 tiene un rango corto (el mayor número es 65.504): en un entrenamiento, un gradiente muy pequeño se redondea a cero, y uno muy grande se desborda. La solución habitual es la **precisión mixta** (*mixed precision*): se multiplica en FP16 pero se acumula y se guarda una copia maestra de los pesos en FP32, y se multiplica la pérdida por un factor para que los gradientes quepan (*loss scaling*). El BF16 (*brain floating point*) conserva el rango del FP32 con menos mantisa y evita ese factor; llegó con la A100, igual que el TF32 (un formato de 19 bits de NVIDIA), y el FP8 (de 8 bits) con Hopper, la arquitectura de la H100. La T4 se quedó con FP16, INT8 e INT4, que sirven más para **inferencia**. Cómo se usa la precisión mixta para entrenar a escala está en el [capítulo 12](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html); cómo se sube una multiplicación de matrices hasta el 94 % de cuBLAS, y cómo los tensoriales cambian el techo, en el [capítulo 10](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html).

> **En la práctica.** **Dónde se ve todo esto.** Las GPU de centros de datos (como la T4 o la A100) y las de videojuegos comparten la organización de este capítulo: SM, warps de 32, memoria compartida y núcleos tensoriales. Las GPU de AMD agrupan 64 hilos en un *wavefront* (32 en los diseños más recientes) y las de Apple, Intel y los teléfonos usan nombres y tamaños propios, pero la idea es la misma. Por eso los conceptos de este capítulo valen también para CUDA, WebGPU, HIP (la plataforma de AMD), Metal y OpenCL, que se comparan en el capítulo 9.

## La idea clave

Una CPU gasta su silicio en **no esperar** (cachés, predicción, ejecución fuera de orden); una GPU lo gasta en **tener otros hilos listos** cuando unos esperan. La T4 tiene 40 SM; cada uno agrupa sus hilos en **warps** de 32 que ejecutan la misma instrucción (SIMT) y tiene miles de registros, para que cambiar de warp no cueste nada. Un `if` que separa a los hilos de un warp lo obliga a ejecutar las **dos ramas** (divergencia); uno alineado con el warp no cuesta nada. Para esconder una latencia de unos 300 ciclos hacen falta del orden de 10 warps por planificador, y la **ocupación** la limitan los registros, la memoria compartida y el tamaño de los bloques. La memoria tiene registros, compartida (la administra el programador), cachés y la global, de 320 GB/s, que sigue siendo el cuello de botella. Y los núcleos tensoriales dan 8 veces el pico FP32 al precio de números más cortos. La GPU rinde cuando hay muchísimo trabajo independiente, regular y con accesos contiguos; todo lo demás es lo que el capítulo 9 enseña a lograr.

## Pruébate

### Pruébate

- **¿Cuántos núcleos CUDA tiene la T4 y cómo salen del número de SM?**
  Respuesta: 2.560: 40 SM × 64 núcleos FP32 por SM (4 bloques de procesamiento de 16).
- **Un bloque de 100 hilos, ¿cuántos warps ocupa y qué le pasa al último?**
  Respuesta: Ocupa 4 warps (100 / 32, redondeado hacia arriba). El último tiene 4 hilos activos (96 a 99) y 28 carriles apagados: se paga un warp entero por ellos.
- **¿Diverge el warp 0 de un bloque en `if (t < 20)`, con `t = threadIdx.x`? ¿Y el warp 1?**
  Respuesta: El warp 0 sí: sus hilos 0 a 19 entran y los 20 a 31, no. El warp 1 (hilos 32 a 63) no entra en ninguno: no diverge, pasa de largo.
- **Con $c = 16$ instrucciones de 2 ciclos y una latencia de 300 ciclos, ¿qué fracción del tiempo trabaja un planificador con 4 warps?**
  Respuesta: Cada warp aporta 32 ciclos de trabajo por ciclo de 332: 4 × 32 / 332 = 38,6 %.
- **Un *kernel* usa 128 registros por hilo y bloques de 256 hilos, ¿qué ocupación tiene en la T4?**
  Respuesta: Cada bloque necesita 128 × 256 = 32.768 registros y un SM tiene 65.536: caben 2 bloques, 16 warps de 32: 50 %.
- **¿Por qué la caché de una GPU no sirve para que cada hilo reutilice sus datos?**
  Respuesta: Porque la L1 de 32 a 64 KB se reparte entre hasta 1.024 hilos: de 32 a 64 bytes por hilo. Para reutilizar datos se usa la memoria compartida y los registros, que el programa administra.
- **Los núcleos tensoriales de la T4 dan 65 TFLOP/s en FP16, frente a 8,1 en FP32, ¿cuál es el precio?**
  Respuesta: Menor precisión (10 bits de mantisa) y un rango más corto (el mayor número es 65.504): hay que acumular en FP32 y escalar la pérdida para que los gradientes no se pierdan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se compara el modelo de ejecución de AMD (CDNA y RDNA) con SIMT en divergencia y registros?
   Pista: busca «AMD AMD wavefront divergence».
2. ¿Qué son los *cooperative groups* de CUDA y qué problema resuelven con respecto a `__syncthreads`?
3. ¿Qué son los conflictos de bancos de la memoria compartida y por qué se agrega una columna de relleno a una tabla para evitarlos?
   Pista: busca «CUDA shared memory bank conflicts padding».
4. ¿Qué es la ejecución con predicado (*predication*) y cuándo el compilador la prefiere a una rama?
   Pista: busca «GPU predicated execution divergence».
5. ¿Cómo se organizan las GPU integradas de Apple y por qué no copian los datos entre CPU y GPU?
6. ¿Qué es un RT Core (*Ray Tracing core*, núcleo de trazado de rayos) y para qué sirve en las GPU de NVIDIA, si el capítulo no lo usa?
   Pista: busca «Turing RT core ray tracing».

## Para saber más

### Para saber más

- [NVIDIA T4 Tensor Core GPU, hoja de datos](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-t4/t4-tensor-core-datasheet-951643.pdf) · las cifras oficiales de la GPU de referencia (marzo de 2019), en inglés
- [NVIDIA Turing GPU Architecture, whitepaper](https://images.nvidia.com/aem-dam/en-zz/Solutions/design-visualization/technologies/turing-architecture/NVIDIA-Turing-Architecture-Whitepaper.pdf) · la organización del SM, los núcleos tensoriales y la tabla comparativa de la T4, en inglés
- [Dissecting the NVidia Turing T4 GPU via Microbenchmarking](https://arxiv.org/abs/1903.07486) · Jia, Maggioni, Smith y Scarpazza (2019): las latencias y anchos de banda medidos de cada nivel de memoria, en inglés
- [Capacidades de cómputo, en la guía de programación de CUDA](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html) · los límites por SM y por bloque de cada generación, en inglés
- [WebGPU, especificación del consorcio W3C](https://www.w3.org/TR/webgpu/) · los límites de los grupos de trabajo y de la memoria compartida, en inglés

---

# Programar la GPU: CUDA y WebGPU

*El capítulo anterior abrió la GPU por dentro: multiprocesadores, *warps* de 32 hilos y una jerarquía de memoria con su propia reglamentación. Este la programa. Escribe el filtro de desenfoque como un *kernel* que cada hilo ejecuta para un solo píxel, lo lanza sobre una malla de 8.160 bloques, mide lo que cuesta llevar la foto a la GPU y traerla de vuelta, y recorre las dos reglas de memoria que más cambian el tiempo: que los accesos vayan juntos y que los datos reutilizados vivan en la memoria compartida. El código va en CUDA y en WGSL, el lenguaje de WebGPU, que corre en el navegador.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html.

El material de Computación está en proceso de curado: puede tener errores.

## El modelo de programación: anfitrión, dispositivo y *kernel*

> **Imagínalo así.** Una cocina industrial tiene 2.560 cocineros, todos capaces de hacer la misma receta a la vez, pero con su propia despensa. El gerente está en la oficina de al lado: anota pedidos y decide qué se cocina. Para que la cocina trabaje, el gerente tiene que llevar los ingredientes a la despensa de la cocina, entregar la receta y esperar a que terminen, y después recoger los platos. Por rápida que sea la cocina, cada viaje de ingredientes cuesta tiempo. La CPU (*Central Processing Unit*, procesador central) es el gerente; la GPU (*Graphics Processing Unit*, procesador gráfico), la cocina.

En la programación de una GPU se distinguen dos mundos con memorias separadas. El **anfitrión** (*host*) es la CPU con su memoria RAM (*Random-Access Memory*), y ejecuta el programa principal. El **dispositivo** (*device*) es la GPU con su propia memoria, que en la T4 de referencia del curso (la GPU gratuita de Google Colab) es de 16 GB de GDDR6 (memoria gráfica de alta velocidad) a 320 GB/s. El programa del anfitrión reserva memoria en el dispositivo, copia los datos, **lanza** una función y recoge el resultado.

Esa función se llama ***kernel*** (núcleo, en el sentido de «lo que se ejecuta»; no tiene que ver con el núcleo del sistema operativo). Tiene una particularidad: **se escribe para un solo hilo**. El código describe lo que hace un hilo con un elemento, y el lanzamiento crea miles de copias, cada una con su identificador. Es el mismo paso de pensar que dio el capítulo 5 con `parallel for`, llevado a miles de hilos: nadie escribe el bucle sobre los píxeles; se escribe el cuerpo del bucle, y el hardware reparte las iteraciones.

**CUDA** (*Compute Unified Device Architecture*) es la plataforma de NVIDIA para esto. La lanzó en 2007, y sigue siendo la forma más usada de programar GPU para cálculo. Un archivo `.cu` es C++ con unas pocas palabras clave más: `__global__` marca un *kernel* (se llama desde el anfitrión y corre en el dispositivo) y la sintaxis `<<<malla, bloque>>>` lo lanza.

*Diagrama: **La vida de un *kernel*.** Tres participantes: el anfitrión (CPU y su RAM), la memoria de la GPU y la GPU con sus multiprocesadores. ① `cudaMalloc` reserva en la GPU el espacio de la foto de entrada y de salida. ② `cudaMemcpy` copia la foto, 8,29 MB, por el bus PCIe (*PCI Express*, el bus que une la CPU con la GPU): unos 0,66 ms a 12,5 GB/s. ③ El lanzamiento `desenfocar<<<malla, bloque>>>` vuelve al anfitrión de inmediato, porque es asíncrono. ④ La GPU lee la entrada y escribe la salida; la cota del modelo en la T4 es de 0,05 ms. ⑤ El segundo `cudaMemcpy` espera a que el *kernel* termine y trae el resultado, otros 0,66 ms. ⑥ `cudaFree` libera. A la derecha, el tiempo de cada fase.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-1))

Hay un detalle del paso ③ que explica muchos errores de medición: el lanzamiento no espera. El anfitrión sigue con la siguiente línea mientras la GPU trabaja, y por eso medir con el reloj de la CPU justo después del lanzamiento mide casi nada. La copia del paso ⑤ sí espera, porque necesita el resultado. Para medir bien se usan **eventos** (`cudaEvent_t`), que son marcas puestas en la cola de la GPU, o se sincroniza con `cudaDeviceSynchronize()` antes de leer el reloj.

## Malla, bloques e hilos: cómo cada hilo sabe qué dato le toca

> **Imagínalo así.** Para retocar una foto enorme se corta en baldosas cuadradas de 16 × 16 píxeles. A cada baldosa se asigna una cuadrilla de 256 trabajadores, uno por píxel. Cada trabajador sabe dos cosas: el número de su baldosa y su lugar dentro de ella. Con esos dos datos calcula, sin preguntar a nadie, qué píxel de la foto le toca. Las cuadrillas no se hablan entre sí; los trabajadores de una misma cuadrilla sí pueden coordinarse.

La baldosa es el **bloque** (*block*), la foto cubierta de baldosas es la **malla** (*grid*), y cada trabajador es un **hilo** (*thread*). Los tres son de una, dos o tres dimensiones; para una imagen usamos dos. Cada hilo dispone de variables predefinidas:

- `threadIdx.x`, `threadIdx.y`: su posición dentro del bloque.
- `blockIdx.x`, `blockIdx.y`: la posición de su bloque en la malla.
- `blockDim.x`, `blockDim.y`: el tamaño del bloque, en hilos.

El filtro de desenfoque del curso, la misma función `desenfocar` de C del capítulo 1, queda así como *kernel*:

```
__global__ void desenfocar(const float *ent, float *sal, int ancho, int alto, int r) {
    int x = blockIdx.x * blockDim.x + threadIdx.x;   // columna del píxel de este hilo
    int y = blockIdx.y * blockDim.y + threadIdx.y;   // fila del píxel de este hilo
    if (x >= ancho || y >= alto) return;             // los hilos sobrantes del borde no hacen nada
    float suma = 0.0f;
    for (int dy = -r; dy <= r; dy++) {
        int yy = min(max(y + dy, 0), alto - 1);      // en el borde se repite el píxel del borde
        for (int dx = -r; dx <= r; dx++) {
            int xx = min(max(x + dx, 0), ancho - 1);
            suma += ent[yy * ancho + xx];
        }
    }
    sal[y * ancho + x] = suma / ((2 * r + 1) * (2 * r + 1));
}
```

Desaparecieron los dos bucles externos sobre `y` y sobre `x`: los reemplaza el par de índices que calcula cada hilo. El lanzamiento decide cuántos hilos hay:

```
dim3 bloque(16, 16);                                          // 256 hilos por bloque
dim3 malla((ancho + 15) / 16, (alto + 15) / 16);              // 120 x 68 bloques
desenfocar<<<malla, bloque>>>(d_ent, d_sal, ancho, alto, 4);
```

La foto de 1.920 × 1.080 píxeles necesita 120 bloques a lo ancho (1.920 / 16 = 120 exacto) y 68 a lo alto: 1.080 / 16 es 67,5, y se redondea hacia arriba. Son 8.160 bloques y 2.088.960 hilos, 15.360 más que píxeles. Esos sobrantes son los de las últimas ocho filas del último renglón de bloques, y el `if` del comienzo los manda a casa. Es el patrón de todo *kernel*: **lanzar de más y recortar con un `if`**.

*Diagrama: **La malla del filtro.** A la izquierda, la malla de 120 × 68 bloques; se dibujan 7 × 5 y el bloque (3, 1) está marcado. En el centro, ese bloque ampliado: 16 × 16 = 256 hilos, 8 *warps* de 32, con el hilo (5, 2) marcado. A la derecha, las cuentas: el hilo (5, 2) del bloque (3, 1) calcula x = 3 · 16 + 5 = 53 e y = 1 · 16 + 2 = 18, el elemento 18 · 1.920 + 53 = 34.613 de la foto. Abajo a la derecha, el borde: 8 filas de hilos sobrantes que salen por el `if`.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-2))

¿Por qué bloques de 16 × 16 y no de 1 × 1 o de 40 × 40? Hay reglas de hardware. Un bloque tiene como máximo 1.024 hilos y siempre se ejecuta entero en un solo multiprocesador (SM, *Streaming Multiprocessor*), donde sus hilos se reparten en *warps* de 32. Por eso el tamaño del bloque debería ser múltiplo de 32 (uno de 20 hilos desperdicia 12 carriles de su *warp*, como vio el capítulo 8), y 256 es una elección corriente: ocho *warps* por bloque dan al SM con qué esconder la latencia. Los bloques son **independientes**: pueden ejecutarse en cualquier orden y en cualquier SM, y ninguno puede esperar a otro. Esa independencia es lo que permite que la misma malla de 8.160 bloques corra en una GPU de 40 SM y en una de 100, sin cambiar una línea.

## Copiar datos a la GPU: el costo que se olvida

> **Imagínalo así.** Un camión de reparto lleva los ingredientes a la despensa de la cocina industrial. La cocina es velocísima, pero el camión pasa por una calle de un solo carril. Si el pedido es una sola receta de 5 segundos, el viaje de ida y vuelta dura más que la cocción. La cocina rinde cuando el mismo cargamento sirve para cocinar mucho.

La GPU y la CPU no comparten memoria: los datos viajan por el bus **PCIe**. La T4 usa PCIe 3.0 con 16 carriles: unos 16 GB/s por sentido en teoría y de 12 a 13 GB/s en la práctica, que se escribe con 12,5. Compárese con los 320 GB/s de la memoria de la propia GPU: **la memoria local es 25 veces más rápida que el camino hacia ella**.

Para el filtro de la foto, subir 8,29 MB (1.920 × 1.080 píxeles de 4 bytes) toma unos 0,66 ms, y traer el resultado, otros 0,66. El *kernel* hace 168 MFLOP (millones de operaciones de punto flotante, *floating-point operations*, FLOP) y mueve 16,6 MB dentro de la GPU, y el modelo *roofline* del capítulo 3 le pone un piso de 0,05 ms: la memoria de 320 GB/s limita (la intensidad del filtro con r = 4 es de 10,1 FLOP/B, por debajo del quiebre de 25,3 de la T4). Las copias son unos 1,3 ms y el cálculo, 0,05: **la copia es el 96 % del tiempo**.

*Diagrama: **El tiempo del filtro en la T4 (modelo, r = 4).** Tres barras a la misma escala. Arriba, con copias: subir la foto 0,66 ms, calcular 0,05 ms y traer el resultado 0,66 ms; total 1,38 ms, y el cálculo es el 3,8 %. En el medio, con la foto ya en la GPU, solo el cálculo: 0,05 ms. Abajo, la CPU con 4 núcleos, cuya cota de memoria es 0,49 ms. Al pie, la cuenta de que aun si el *kernel* real tardara diez veces la cota, la copia seguiría siendo el 72 %.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-3))

Esto cambia la manera de decidir si una tarea merece la GPU. Para que el cálculo domine, hay que hacer mucho trabajo por cada byte que cruza el bus. La cuenta es corta: el pico de la T4 es de 8,1 TFLOP/s (billones de FLOP por segundo) y el bus entrega 12,5 GB/s, así que hacen falta **8,1·10¹² / 12,5·10⁹ ≈ 650 FLOP por cada byte copiado** para que el cálculo dure lo mismo que la copia. El filtro con r = 4 tiene unos 10; la multiplicación de matrices, n/6 FLOP por byte (170 con n = 1.024). Con n = 1.024 el cálculo toma 0,27 ms al pico y copiar las tres matrices (12 MiB) toma 1,0 ms; igualan alrededor de n ≈ 3.900.

Las armas del programador contra la copia son:

- **Dejar los datos en la GPU.** Si hay varias etapas, se encadenan *kernels* sin volver al anfitrión entre una y otra. Es lo que hacen PyTorch y los demás: los tensores viven en la GPU y solo salen los resultados finales.
- **Solapar copia y cálculo.** Con **flujos** (*streams*) y memoria del anfitrión **fijada** (*pinned*), la GPU puede copiar un trozo mientras calcula otro. Para la foto, partida en franjas, el tiempo se acerca al del paso más lento en vez de a la suma.
- **Memoria unificada** (`cudaMallocManaged`), donde el sistema mueve las páginas por demanda: más cómoda, y no más rápida; el viaje sigue ocurriendo.
- **GPU integradas**, como la de muchos portátiles, que comparten la RAM con la CPU y no pagan PCIe. Es por lo que los laboratorios de este capítulo, que miden con WebGPU en tu equipo, pueden dar copias muy cortas.

## Acceso coalescido a la memoria global

> **Imagínalo así.** Un autobús de 32 plazas sale a recoger a 32 pasajeros. Si todos esperan en la misma parada, un solo viaje basta. Si cada uno vive en una calle distinta, el autobús da 32 viajes para llevar la misma gente. La memoria global trae los datos de a bloques, y lo que importa es cuántos bloques hay que traer para servir a los 32 hilos de un *warp*.

Cuando un *warp* ejecuta una lectura, el hardware mira las 32 direcciones que piden sus hilos y las agrupa en **transacciones**. En las GPU de NVIDIA actuales, la memoria global se mueve en **sectores de 32 bytes**, y la caché L1 los agrupa en líneas de 128 bytes. Si los 32 hilos piden 32 `float` consecutivos (128 bytes seguidos y alineados), la lectura se sirve con 4 sectores: es el mínimo, y se dice que el acceso está **coalescido** (*coalesced*, «fusionado»). Si piden direcciones separadas, cada hilo puede necesitar su propio sector, y se traen 32 × 32 = 1.024 bytes para usar 128: la GPU gasta el ancho de banda en bytes que nadie lee.

*Diagrama: **Sectores que toca un *warp*.** Tres filas, cada una con los 32 hilos arriba y 4.096 bytes de memoria abajo, dibujados como 128 sectores de 32 B; los verdes son los que el *warp* toca. Zancada 1: 4 sectores, 128 B para usar 128 B, eficiencia del 100 %. Zancada 2 (un `float` de cada dos): 8 sectores, 50 %. Zancada 32 (un hilo por fila de 128 bytes, como al leer una columna): 32 sectores, 12,5 %.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-4))

La regla práctica: **los hilos consecutivos de un *warp* (`threadIdx.x` consecutivo) deben acceder a direcciones consecutivas.** En el filtro, `x` varía más rápido entre hilos vecinos y la foto se guarda por filas (`ent[yy * ancho + xx]`), así que los hilos de un *warp* leen píxeles contiguos de una misma fila: coalescido, sin esfuerzo. El error clásico es intercambiar los ejes y hacer que los hilos vecinos recorran una columna: la misma cantidad de trabajo con hasta ocho veces más tráfico. Lo mismo vale para el arreglo de estructuras frente a la estructura de arreglos del capítulo 6: si cada hilo lee el campo `x` de una partícula guardada como (x, y, z, m), la zancada es 4 y el *warp* toca 16 sectores en vez de 4. Con la estructura de arreglos, vuelve a ser coalescido.

> **Laboratorio interactivo: Coalescencia: elige cómo acceden los 32 hilos de un *warp* y mira cuántos sectores de memoria toca**
>
> Empieza con zancada 1 y mira los 4 sectores del mínimo. Sube la zancada a 2, a 4 y a 8 y mira cómo la eficiencia cae a 50, 25 y 12,5 %. Elige «Una columna de la foto». Prueba una carga de 16 bytes (`float4`) con zancada 1: cada hilo lee más, pero los sectores siguen siendo los mínimos. Mueve la desalineación: el inicio corrido toca un sector de más. Usa «Otra muestra al azar» para ver direcciones sin patrón.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-lab-2

## Memoria compartida, conflictos de banco y sincronización con `__syncthreads`

> **Imagínalo así.** En un taller, cada obrero puede ir a la bodega central a buscar una herramienta, que queda lejos, o el equipo puede dejar las herramientas del trabajo en una mesa común, al alcance de todos. Quien las trae de la bodega las pone en la mesa; los demás las usan sin viajar. Pero antes de que todos empiecen, hay que esperar a que la mesa esté puesta.

La **memoria compartida** (*shared memory*) es una memoria pequeña y rápida que está dentro de cada SM y que es **visible para todos los hilos de un bloque**. Se declara con `__shared__`, se reserva una vez por bloque y vive lo que el bloque. Es la manera de organizar a mano la reutilización: los hilos cargan un trozo de la memoria global una vez, y entonces todos lo leen muchas veces desde la memoria compartida, que tiene unas 15 veces menor latencia que la global (19 frente a unos 300 ciclos, capítulo 8). En la T4 un bloque puede usar hasta 64 KiB (con una opción especial; por omisión, 48 KiB).

Como los hilos de un bloque no avanzan al mismo ritmo, hace falta una **barrera**: `__syncthreads()` detiene a cada hilo hasta que todos los del bloque la alcanzan, y garantiza que las escrituras en memoria compartida anteriores a la barrera son visibles después de ella. Es la barrera del capítulo 5 (la de OpenMP) reducida a un bloque. Un ejemplo corto: la suma de 256 números de un bloque, con el árbol de reducción del capítulo 7.

```
__global__ void suma_bloque(const float *ent, float *salida) {
    __shared__ float t[256];                         // la mesa común del bloque
    int i = threadIdx.x;
    t[i] = ent[blockIdx.x * 256 + i];                // cada hilo sube un elemento
    __syncthreads();                                 // espera a que todos hayan subido el suyo
    for (int paso = 128; paso > 0; paso /= 2) {      // 8 pasos: profundidad log2(256)
        if (i < paso) t[i] += t[i + paso];
        __syncthreads();                             // nadie lee t[] antes de que todos escriban
    }
    if (i == 0) salida[blockIdx.x] = t[0];           // el hilo 0 publica la suma del bloque
}
```

Dos reglas con `__syncthreads()`. Primero, **todos los hilos del bloque deben llegar a la misma barrera**: ponerla dentro de un `if` que solo algunos cumplen deja a los demás esperando para siempre. Segundo, solo sincroniza **dentro** de un bloque: entre bloques no hay barrera, y la única manera de que los bloques se vean es terminar el *kernel* y lanzar otro.

Queda un detalle de hardware. La memoria compartida está dividida en **32 bancos** (*banks*) de 4 bytes, de modo que la palabra `k` cae en el banco `k mod 32`, y puede atender un acceso por banco en cada ciclo. Si los 32 hilos de un *warp* usan 32 bancos distintos, se sirve todo de una vez. Si dos hilos piden palabras distintas del **mismo banco**, hay un **conflicto de banco** (*bank conflict*) y el acceso se serializa: con 32 hilos en el mismo banco son 32 pasadas. El caso típico es una matriz de 32 × 32 `float`: leer una fila (`t[0][tx]`) usa un banco por hilo, pero leer una **columna** (`t[tx][0]`) pone la dirección `32 · tx` en todos los hilos, y todas caen en el banco 0. La solución es de una línea: declarar `t[32][33]`, una columna de relleno que corre cada fila un banco; ahora la dirección `33 · tx` reparte los 32 hilos en 32 bancos distintos.

*Diagrama: **Conflictos de banco.** Tres gráficas de barras, una por patrón, con el número de banco (0 a 31) en el eje horizontal y, en la altura, cuántos hilos de un *warp* caen en ese banco. Leer una fila de `t[32][32]`: un hilo por banco, una pasada. Leer una columna de `t[32][32]`: los 32 hilos en el banco 0, conflicto de 32 vías, 32 pasadas. Leer una columna de `t[32][33]` (con una columna de relleno): un hilo por banco, una pasada.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-5))

## WebGPU y WGSL: los mismos conceptos en el navegador

CUDA es de NVIDIA. **WebGPU** es el estándar del W3C (*World Wide Web Consortium*) para usar la GPU desde el navegador, sea de quien sea: sobre Vulkan (la interfaz gráfica abierta de Khronos) en Linux y Android, Metal en macOS y iOS y Direct3D 12 (la de Microsoft) en Windows. Chrome lo activó por omisión en 2023 en Windows, macOS y ChromeOS (Chrome 113), y más tarde en Android y Linux; los demás navegadores lo han ido incorporando; en [webgpureport.org](https://webgpureport.org) puedes ver si el tuyo lo tiene y qué límites informa. Su lenguaje de *shaders* es **WGSL** (*WebGPU Shading Language*), y un programa que calcula, sin dibujar nada, es un ***compute shader***. Es el equivalente de un *kernel* de CUDA, con otros nombres.

*Diagrama: **Los mismos conceptos, dos notaciones.** Tabla de nueve filas. Lanzar: `kernel<<<malla, bloque>>>` frente a `dispatchWorkgroups(gx, gy)`. Tamaño del bloque: `dim3 bloque(16, 16)` frente a `@workgroup_size(16, 16)`. Índice local: `threadIdx` frente a `local_invocation_id`. Índice de bloque: `blockIdx` frente a `workgroup_id`. Índice global: la cuenta a mano frente a `global_invocation_id`. Memoria global: un puntero de `cudaMalloc` frente a una variable `storage`. Memoria compartida: `__shared__` frente a `var<workgroup>`. Barrera: `__syncthreads()` frente a `workgroupBarrier()`. Copia a la GPU: `cudaMemcpy` frente a `queue.writeBuffer`.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-6))

El mismo filtro en WGSL es casi una traducción línea por línea:

```
struct Params { ancho: u32, alto: u32, r: u32, relleno: u32 }
@group(0) @binding(0) var<storage, read> ent: array<f32>;
@group(0) @binding(1) var<storage, read_write> sal: array<f32>;
@group(0) @binding(2) var<uniform> p: Params;

@compute @workgroup_size(16, 16)
fn desenfocar(@builtin(global_invocation_id) id: vec3<u32>) {
  if (id.x >= p.ancho || id.y >= p.alto) { return; }
  let r = i32(p.r);
  var suma = 0.0;
  for (var dy = -r; dy <= r; dy++) {
    let yy = clamp(i32(id.y) + dy, 0, i32(p.alto) - 1);
    for (var dx = -r; dx <= r; dx++) {
      let xx = clamp(i32(id.x) + dx, 0, i32(p.ancho) - 1);
      suma += ent[u32(yy) * p.ancho + u32(xx)];
    }
  }
  sal[id.y * p.ancho + id.x] = suma / f32((2 * r + 1) * (2 * r + 1));
}
```

Las diferencias están en lo que rodea al *kernel*. En CUDA, `cudaMalloc` y `cudaMemcpy` son llamadas de C. En WebGPU el anfitrión es JavaScript, y todo se hace con **buffers**, una **pipeline** compilada de antemano y un **codificador de comandos** que graba las órdenes y las envía de una vez con `queue.submit`. Casi todo es asíncrono y devuelve promesas: incluso para leer el resultado hay que pedir `mapAsync` y esperar. Y como el código corre en tu máquina sin que el sitio sepa qué GPU hay, el navegador impone **límites por omisión conservadores**: 256 invocaciones por grupo de trabajo (`maxComputeInvocationsPerWorkgroup`, de modo que 16 × 16 cabe y 32 × 32 no) y 16.384 bytes de memoria de grupo (`maxComputeWorkgroupStorageSize`), con lo que dos bloques de 32 × 32 `float` (8 KiB) sí caben.

*Diagrama: **Un cálculo en WebGPU.** Tres participantes: el JavaScript de la página, el dispositivo con su cola y la GPU. ① `requestAdapter` y `requestDevice`; si no hay GPU, la página usa un respaldo en la CPU. ② `createBuffer` y `writeBuffer` suben la foto y los parámetros. ③ `createShaderModule` compila el WGSL y `createComputePipeline` arma la *pipeline*; los errores de compilación llegan aquí. ④ Se graba un codificador con `dispatchWorkgroups(120, 68)`; todavía no corre nada. ⑤ `queue.submit` envía las órdenes y la GPU las ejecuta en orden, 8.160 grupos de trabajo. ⑥ `mapAsync(READ)` devuelve una promesa que se cumple al terminar, y `getMappedRange()` entrega el resultado.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-diagrama-7))

## Otros caminos: OpenCL, HIP, SYCL, Metal y Triton

CUDA y WebGPU no son los únicos. Casi todos comparten el modelo (anfitrión, *kernel*, malla de bloques, memoria compartida) con otros nombres:

- **OpenCL** (*Open Computing Language*): el estándar abierto de Khronos, de 2008, para GPU de cualquier fabricante, y también para CPU. Su *kernel* es de un dialecto de C; hoy se usa menos que CUDA.
- **HIP** (*Heterogeneous-computing Interface for Portability*): la capa de AMD dentro de ROCm (*Radeon Open Compute*, la plataforma de cómputo de AMD). Es casi CUDA con otros prefijos (`hipMalloc`, `hipMemcpy`), de modo que un programa CUDA suele pasarse a HIP con pocos cambios.
- **SYCL**: el estándar de Khronos de C++ de fuente única, en que el anfitrión y el *kernel* están en el mismo archivo, con implementaciones para NVIDIA, AMD e Intel.
- **Metal**: la API (*Application Programming Interface*) de Apple para sus GPU, con su propio lenguaje de *shaders*. WebGPU la usa por debajo en macOS.
- **Triton**: un lenguaje de Python, de OpenAI, en que no se programa un hilo sino un **bloque** completo de datos, y el compilador decide cómo repartirlo entre los hilos y cuándo usar la memoria compartida. Muchos *kernels* de los modelos de inteligencia artificial (IA) se escriben hoy así.

Y arriba de todos, lo que casi todo el mundo usa: bibliotecas que ocultan el *kernel*. `cuBLAS` para el álgebra lineal (lo retoma el capítulo 10), `CuPy` o `Numba` desde Python, y `PyTorch`, donde mover un tensor con `.to("cuda")` ya lanza *kernels* escritos por otros.

## El filtro de desenfoque en la GPU

Con todo junto, el programa completo en CUDA tiene la forma de la práctica de más abajo: generar la foto en el anfitrión, reservar, copiar, lanzar, copiar de vuelta y medir cada fase con eventos. El *kernel* es el de la segunda sección, sin tocar. La versión de un hilo en C tarda unos 160 ms con r = 4 en el equipo de referencia; el modelo da a la T4 un piso de 0,05 ms para el cálculo, y lo que se pierde en el camino es lo que mide la práctica.

Hay una forma de hacerlo mejor que el modelo ya sugiere. Cada píxel se lee 81 veces (una por cada vecino de la ventana de 9 × 9), y los hilos vecinos comparten casi toda su ventana. Un bloque puede cargar una vez en memoria compartida el trozo de foto que necesita, con un borde (*halo*) de r píxeles alrededor, y desde ahí calcular todos sus píxeles: es el *tiling* de la multiplicación de matrices, aplicado a una plantilla. Además, el desenfoque de caja es **separable**: se puede hacer en dos pasadas, una por filas y otra por columnas, con 2 · (2r + 1) lecturas por píxel en vez de (2r + 1)². Con r = 4 son 18 en vez de 81. El halo es del capítulo 7 (plantillas); la separabilidad se usa aquí por primera vez. Ambas mejoras las recompensa más la GPU que la CPU.

> **Laboratorio interactivo: Editor de WGSL en vivo: escribe el *kernel* del filtro, cambia el tamaño del grupo de trabajo y mira la imagen y el tiempo**
>
> El código del filtro está en el cuadro de texto. Pulsa «Ejecutar el kernel» y mira la imagen desenfocada y el desglose del tiempo: subir, calcular, traer. Cambia el radio, cambia el tamaño del grupo de trabajo (el selector reescribe `@workgroup_size`) y repite. Elige 32 × 32: 1.024 invocaciones pasan del límite por omisión de WebGPU, y el laboratorio lo avisa en vez de fallar. Edita el código (cambia el `suma / ventana` o quita el `clamp`) y mira qué pasa con el resultado y con el aviso de coincidencia. Si tu navegador no tiene WebGPU, el laboratorio muestra el mismo código, corre el equivalente en JavaScript en la CPU y lo dice en la lectura.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html#09-lab-1

### Práctica (en el navegador): Corre el filtro en la GPU del navegador y luego en CUDA con Google Colab

La primera parte usa el laboratorio anterior y no instala nada. La segunda necesita una cuenta de Google (Colab es gratuito y da una GPU T4, sujeta a disponibilidad). No usa datos tuyos: la foto es la sintética del curso.

1. En el laboratorio «Editor de WGSL en vivo», con r = 4 y el grupo de 16 × 16, pulsa «Ejecutar el kernel» tres veces y anota los tres tiempos: subir, calcular y traer.
2. Abre [colab.research.google.com](https://colab.research.google.com), crea un cuaderno nuevo y elige **Entorno de ejecución, Cambiar tipo de entorno, GPU T4**. En la primera celda escribe este comando y ejecútalo (confirma que ves una GPU y la versión de CUDA):

```
!nvidia-smi
```

3. En una celda nueva, pega el programa completo. La primera línea, `%%writefile`, lo guarda como `desenfoque.cu`:

```
%%writefile desenfoque.cu
#include <cstdio>
#include <cstdlib>
#include <cuda_runtime.h>

#define ANCHO 1920
#define ALTO 1080

__global__ void desenfocar(const float *ent, float *sal, int ancho, int alto, int r) {
    int x = blockIdx.x * blockDim.x + threadIdx.x;
    int y = blockIdx.y * blockDim.y + threadIdx.y;
    if (x >= ancho || y >= alto) return;
    float suma = 0.0f;
    for (int dy = -r; dy <= r; dy++) {
        int yy = min(max(y + dy, 0), alto - 1);
        for (int dx = -r; dx <= r; dx++) {
            int xx = min(max(x + dx, 0), ancho - 1);
            suma += ent[yy * ancho + xx];
        }
    }
    sal[y * ancho + x] = suma / ((2 * r + 1) * (2 * r + 1));
}

int main(int argc, char **argv) {
    int r = argc > 1 ? atoi(argv[1]) : 4;
    int bx = argc > 2 ? atoi(argv[2]) : 16;
    int by = argc > 3 ? atoi(argv[3]) : 16;
    size_t bytes = (size_t)ANCHO * ALTO * sizeof(float);
    float *h_ent = (float *)malloc(bytes), *h_sal = (float *)malloc(bytes);
    for (int y = 0; y < ALTO; y++)
        for (int x = 0; x < ANCHO; x++)
            h_ent[y * ANCHO + x] = 0.7f * (((x / 64) + (y / 64)) % 2) + 0.3f * (float)x / ANCHO;

    float *d_ent, *d_sal;
    cudaMalloc(&d_ent, bytes);
    cudaMalloc(&d_sal, bytes);
    dim3 bloque(bx, by);
    dim3 malla((ANCHO + bx - 1) / bx, (ALTO + by - 1) / by);

    desenfocar<<<malla, bloque>>>(d_ent, d_sal, ANCHO, ALTO, r);   // calentamiento
    cudaDeviceSynchronize();

    cudaEvent_t e0, e1, e2, e3;
    cudaEventCreate(&e0); cudaEventCreate(&e1); cudaEventCreate(&e2); cudaEventCreate(&e3);
    cudaEventRecord(e0);
    cudaMemcpy(d_ent, h_ent, bytes, cudaMemcpyHostToDevice);
    cudaEventRecord(e1);
    desenfocar<<<malla, bloque>>>(d_ent, d_sal, ANCHO, ALTO, r);
    cudaEventRecord(e2);
    cudaMemcpy(h_sal, d_sal, bytes, cudaMemcpyDeviceToHost);
    cudaEventRecord(e3);
    cudaEventSynchronize(e3);

    float subir, calcular, traer;
    cudaEventElapsedTime(&subir, e0, e1);
    cudaEventElapsedTime(&calcular, e1, e2);
    cudaEventElapsedTime(&traer, e2, e3);
    printf("r=%d bloque=%dx%d malla=%dx%d\n", r, bx, by, malla.x, malla.y);
    printf("subir %.3f ms | calcular %.3f ms | traer %.3f ms | el calculo es el %.1f %%\n",
           subir, calcular, traer, 100.0f * calcular / (subir + calcular + traer));
    printf("error de CUDA: %s, h_sal[centro]=%.4f\n", cudaGetErrorString(cudaGetLastError()),
           h_sal[(ALTO / 2) * ANCHO + ANCHO / 2]);
    cudaFree(d_ent); cudaFree(d_sal); free(h_ent); free(h_sal);
    return 0;
}
```

4. En otra celda, compila y ejecuta. La T4 es de arquitectura Turing (`sm_75`):

```
!nvcc -O2 -arch=sm_75 desenfoque.cu -o desenfoque
!./desenfoque 4 16 16
!./desenfoque 4 32 32
!./desenfoque 8 16 16
```

5. Si tienes una GPU NVIDIA propia con el kit CUDA instalado, puedes compilar el mismo archivo en tu equipo, sin Colab:

```
# Windows (PowerShell)
nvcc -O2 desenfoque.cu -o desenfoque.exe
.\desenfoque.exe 4 16 16

# macOS no tiene CUDA: usa Colab

# Linux
nvcc -O2 desenfoque.cu -o desenfoque
./desenfoque 4 16 16
```

**Qué observar:** en la T4, el modelo del capítulo predice copias de unos 0,66 ms en cada sentido y un cálculo de décimas de milisegundo o menos: el cálculo debería ser una fracción pequeña del total, de unos pocos por ciento. Compara con el laboratorio del navegador, donde el cálculo se mide en tu GPU y las copias pueden ser mucho más cortas si tu GPU comparte memoria con la CPU. Con r = 8 el cálculo crece unas 3,6 veces ((17/9)² = 3,57 ventanas por píxel) y la copia no cambia: la proporción se mueve hacia el cálculo. Si los tiempos de tu ejecución difieren de las cifras del modelo, es normal: el modelo es una cota, y los tiempos reales dependen de la GPU que te toque en Colab y de si otra tarea la comparte.

> **En la práctica.** **Dónde vive esto hoy.** Casi nadie escribe un *kernel* a mano para multiplicar matrices o hacer una convolución: lo hacen las bibliotecas de los fabricantes (`cuBLAS`, de álgebra lineal; `cuDNN`, de redes neuronales; y `Thrust`, de algoritmos paralelos en C++, en NVIDIA; `rocBLAS`, el equivalente de cuBLAS, en AMD), y los marcos de IA como PyTorch y JAX (la biblioteca de Google para cálculo numérico) los llaman por debajo. Los *kernels* a mano se escriben donde ninguna biblioteca llega: una operación nueva, una fusión de varias operaciones en una sola pasada por memoria para evitar viajes, o una atención más eficiente. Las GPU de Colab, de un laboratorio o de la nube se usan para eso, y WebGPU lleva la misma idea al navegador: modelos de IA que corren en tu máquina sin enviar datos a un servidor y visualizaciones con millones de partículas. En todos los casos, las dos reglas de este capítulo son las que deciden si el programa es rápido: que el cálculo justifique el viaje y que los accesos vayan juntos.

## La idea clave

En la GPU se escribe el cuerpo del bucle, un **kernel** para un solo hilo, y se lanza sobre una **malla de bloques de hilos**; cada hilo calcula su índice con `blockIdx`, `blockDim` y `threadIdx`, y los hilos sobrantes se descartan con un `if`. El **anfitrión** y el **dispositivo** tienen memorias separadas unidas por PCIe, 25 veces más lento que la memoria de la GPU, y por eso hay que decidir si el cálculo justifica el viaje: en el filtro, la copia es más del 95 % del tiempo. Dentro de la GPU, el rendimiento depende de que los hilos de un *warp* accedan a direcciones juntas (**acceso coalescido**) y de que los datos reutilizados vivan en la **memoria compartida**, con una barrera `__syncthreads()` y sin **conflictos de banco**. WebGPU y WGSL ofrecen los mismos conceptos en el navegador, con otros nombres y con límites por omisión más conservadores.

## Pruébate

### Pruébate

- **Para la foto de 1.920 × 1.080 con bloques de 16 × 16, ¿cuántos bloques, cuántos hilos y cuántos sobran?**
  Respuesta: 120 × 68 = 8.160 bloques; 8.160 × 256 = 2.088.960 hilos; sobran 2.088.960 − 2.073.600 = 15.360, los de las últimas 8 filas de hilos, que salen por el `if`.
- **¿Qué bloque y qué hilo atienden el píxel (x = 1.000, y = 500)?**
  Respuesta: x: 1.000 = 62 · 16 + 8, así que `blockIdx.x` = 62 y `threadIdx.x` = 8. y: 500 = 31 · 16 + 4, así que `blockIdx.y` = 31 y `threadIdx.y` = 4.
- **¿Cuántos FLOP por byte copiado necesita un cálculo en la T4 para que su tiempo iguale al de la copia por PCIe?**
  Respuesta: 8,1 TFLOP/s dividido entre 12,5 GB/s da unos 650 FLOP por byte. La multiplicación de matrices (n/6 FLOP por byte) lo logra con n ≈ 3.900.
- **Un *warp* lee `float` con zancada 4 entre hilos vecinos, ¿cuántos sectores de 32 bytes toca y qué eficiencia tiene?**
  Respuesta: Cada hilo está a 16 bytes del siguiente, así que cada sector de 32 B sirve a 2 hilos: 16 sectores, 512 bytes para usar 128; eficiencia del 25 %.
- **¿Por qué un `__syncthreads()` dentro de un `if (i < 100)` en un bloque de 256 hilos es un error?**
  Respuesta: Porque solo los hilos con `i < 100` llegan a la barrera, y esperan a los demás, que nunca llegan: el bloque se queda bloqueado (o el comportamiento es indefinido). Todos los hilos del bloque deben alcanzar la misma barrera.
- **En WebGPU con los límites por omisión, ¿cabe un grupo de trabajo de 32 × 32? ¿Y dos bloques de 32 × 32 `float` en memoria de grupo?**
  Respuesta: El grupo no cabe: 1.024 invocaciones pasan de las 256 permitidas. Los dos bloques de memoria sí: 2 · 32 · 32 · 4 B = 8.192 B, menos de 16.384.
- **¿Qué arreglo de memoria compartida evita el conflicto al leer una columna, `t[32][32]` o `t[32][33]`?**
  Respuesta: `t[32][33]`: la dirección de `t[tx][0]` es `33 · tx`, y esas 32 direcciones caen en 32 bancos distintos. Con `t[32][32]`, la dirección `32 · tx` cae siempre en el banco 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué garantiza el orden de las operaciones dentro de un flujo de CUDA que usa `cudaMemcpyAsync`, y cómo se ordenan dos flujos distintos con eventos (`cudaStreamWaitEvent`)?
   Pista: busca «CUDA stream ordering cudaStreamWaitEvent».
2. Con la memoria unificada, ¿qué pasa cuando la GPU toca una página que está en la RAM (fallo de página en la GPU), y cómo ayuda `cudaMemPrefetchAsync`?
   Pista: busca «CUDA unified memory page fault prefetch».
3. ¿Por qué las GPU de los chips Apple M comparten memoria con la CPU, y qué ventajas y límites tiene eso frente a una GPU discreta con memoria propia?
4. ¿Qué son los *warp shuffle* (`__shfl_sync`) y cómo permiten sumar entre hilos de un *warp* sin memoria compartida?
5. ¿Qué son los gráficos de CUDA (*CUDA Graphs*) y qué problema del lanzamiento de muchos *kernels* pequeños resuelven?

## Para saber más

### Para saber más

- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) · la referencia oficial de CUDA: el modelo de hilos, las memorias y los accesos coalescidos, en inglés
- [Using Shared Memory in CUDA C/C++](https://developer.nvidia.com/blog/using-shared-memory-cuda-cc/) · el blog técnico de NVIDIA sobre la memoria compartida y los conflictos de banco, en inglés
- [Especificación de WebGPU](https://www.w3.org/TR/webgpu/) · el estándar del W3C, con los límites (limits) y sus valores por omisión, en inglés
- [Especificación de WGSL](https://www.w3.org/TR/WGSL/) · el lenguaje de shaders de WebGPU, en inglés
- [WebGPU Fundamentals](https://webgpufundamentals.org/) · tutoriales en inglés, con ejemplos de cálculo en la GPU y de copia de datos
- [webgpureport.org](https://webgpureport.org) · muestra si tu navegador tiene WebGPU y los límites de tu adaptador
- [NVIDIA T4](https://www.nvidia.com/en-us/data-center/tesla-t4/) · la ficha pública de la GPU de referencia: 2.560 núcleos CUDA, 320 núcleos tensoriales, 16 GB y 8,1 TFLOP/s en FP32 (punto flotante de 32 bits), en inglés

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

---

# Memoria distribuida y MPI

*Una máquina tiene un número limitado de núcleos y de memoria. Cuando eso no alcanza, se juntan muchas máquinas con una red, y desaparece lo que los capítulos anteriores daban por hecho: ya no hay una memoria que todos lean y escriban. Cada proceso tiene sus datos y la única manera de compartirlos es enviarlos. Este capítulo presenta MPI (*Message Passing Interface*, interfaz de paso de mensajes), la biblioteca con que se programa casi toda la computación científica en clústeres, sus operaciones colectivas, el *allreduce* en anillo, un modelo de costo con dos números para saber cuánto tarda hablar, y el filtro del curso partido entre cuatro procesos. La regla que lo resume: se calcula mucho y se habla poco.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/11-mpi.html.

El material de Computación está en proceso de curado: puede tener errores.

## Sin memoria compartida: cada proceso con sus datos

Hasta aquí los hilos del curso vivían en una sola máquina y compartían una memoria: el filtro de desenfoque del [capítulo 5, Hilos y OpenMP](https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html), reparte las filas de la foto entre hilos que leen la misma imagen de entrada y escriben en la misma imagen de salida, sin enviarse nada. Esa comodidad tiene un techo. Una máquina de servidor tiene decenas de núcleos y algunos terabytes de memoria; un modelo de lenguaje o una simulación del clima pide mucho más. Lo que se hace entonces es juntar muchas máquinas, llamadas **nodos** (*nodes*), con una red rápida: un **clúster** (*cluster*).

> **Imagínalo así.** Piensa en una empresa con cuatro oficinas en ciudades distintas, cada una con su propio archivador. Nadie puede abrir el archivador de otra oficina: si la oficina 2 necesita una carpeta de la oficina 0, alguien la tiene que fotocopiar y mandarla. Mandar algo tiene un costo fijo (el tiempo de ir al correo y esperar que llegue, igual para una hoja que para una carpeta) y un costo por cantidad (cuánto pesa lo que se envía). Una buena empresa reparte el trabajo para que cada oficina trabaje casi siempre con sus propios papeles y se escriba poco.

En un clúster cada nodo corre uno o varios **procesos** (*processes*), cada uno con su propio espacio de direcciones. Es la **memoria distribuida** (*distributed memory*): un proceso no puede leer una variable de otro, ni con un puntero ni de ninguna otra forma. Lo único que existe es el **paso de mensajes** (*message passing*): un proceso envía bytes y otro los recibe. Las cachés, los hilos y la coherencia del [capítulo 4, Coherencia y consistencia](https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html) siguen valiendo dentro de cada nodo, pero entre nodos no hay hardware que mantenga copias al día: lo que el programa quiere que otro vea, lo envía.

*Diagrama: **Memoria compartida frente a memoria distribuida.** A la izquierda, cuatro hilos de un proceso unidos a una sola memoria: se comunican leyendo y escribiendo variables. A la derecha, cuatro procesos, cada uno con su memoria propia, unidos por una red de interconexión: se comunican enviando mensajes, y cada mensaje de n bytes cuesta α + n/BW, con α = 2 µs de latencia y un ancho de banda BW (*bandwidth*) de 12,5 GB/s (100 Gb/s), los datos de red del curso.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-1))

La memoria distribuida tiene dos ventajas y un precio. Escala más: se agregan nodos mientras la red aguante, sin un límite de núcleos por máquina. Obliga a pensar en los datos: el programador decide quién tiene qué, y por eso los programas bien repartidos casi no se ven afectados por la coherencia. Y el precio es que **comunicar es explícito y caro**: cada byte que cruza la red cuesta mucho más que uno que cruza la memoria. De ahí sale la regla del capítulo: en memoria distribuida el costo es la comunicación, y el programador paga o ahorra según cuánto hable.

En la práctica los dos modelos se combinan. Un clúster típico usa **MPI entre nodos y hilos (OpenMP, *Open Multi-Processing*, las directivas del capítulo 5) dentro de cada nodo** (con GPU, *Graphics Processing Unit*, unidad de procesamiento gráfico, en muchos casos), porque dentro del nodo compartir memoria es más barato que enviar mensajes; a esa mezcla se le llama programación híbrida (*hybrid*, «MPI+X»). La misma separación aparecerá en el capítulo 12: la comunicación rápida entre las GPU de un nodo y la lenta entre nodos.

Una nota sobre lo que este capítulo no cubre. Cuando hay muchas máquinas, algunas fallan, los mensajes se pierden o se retrasan, y hay que ponerse de acuerdo en un estado común. Esos problemas (fallas, consenso, replicación) son de Sistemas distribuidos: empieza por su [capítulo 1](https://aaramirez.github.io/sistemas-distribuidos/01-que-es-un-sistema-distribuido.html) y el de [modelos de sistema y fallas](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html). La computación de alto rendimiento hace una apuesta distinta: asume que la red y los procesos funcionan y que, si algo falla, el trabajo entero se detiene y se reinicia desde la última copia guardada (un **punto de control**, *checkpoint*). Por omisión, un error de MPI aborta todo el trabajo.

## MPI: rangos, `send` y `recv`, bloqueante y no bloqueante

**MPI** es un estándar, no un programa. Lo definió un foro de universidades, laboratorios y fabricantes a comienzos de los años noventa, y su versión 1.0 salió en 1994. Hoy el foro mantiene la versión 4.1 (noviembre de 2023) y ya aprobó la 5.0 (junio de 2025). Lo que se instala son **implementaciones** del estándar: Open MPI y MPICH (de *MPI Chameleon*, del laboratorio Argonne) en Linux y macOS, MS-MPI (*Microsoft MPI*) en Windows, y las de los fabricantes de supercomputadoras. Un programa MPI funciona con cualquiera: se compila con un envoltorio (`mpicc`) y se lanza con `mpirun` (o `mpiexec`), que arranca p copias del mismo programa.

Esa es la idea central de MPI, llamada **SPMD** (*Single Program, Multiple Data*): todos los procesos corren el mismo código, y cada uno se distingue por su **rango** (*rank*), un número de 0 a p − 1. El rango decide qué parte de los datos le toca y con quién habla. Un **comunicador** (*communicator*) es un grupo de procesos con sus rangos; `MPI_COMM_WORLD` es el que los contiene a todos.

```
#include <mpi.h>
#include <stdio.h>
int main(int argc, char **argv) {
    MPI_Init(&argc, &argv);
    int rango, p;
    MPI_Comm_rank(MPI_COMM_WORLD, &rango);   /* quién soy: 0 .. p-1 */
    MPI_Comm_size(MPI_COMM_WORLD, &p);       /* cuántos somos */
    printf("soy el proceso %d de %d\n", rango, p);
    MPI_Finalize();
    return 0;
}
```

Las dos operaciones básicas son `MPI_Send` y `MPI_Recv`: un envío y una recepción **punto a punto** (*point-to-point*), entre dos rangos. Cada una dice qué datos (dirección, cuántos elementos y de qué tipo), con quién hablan y una **etiqueta** (*tag*), un número entero que permite distinguir mensajes entre los mismos dos procesos.

```
float borde[1920];
if (rango == 0)
    MPI_Send(borde, 1920, MPI_FLOAT, 1, 7, MPI_COMM_WORLD);                       /* a: rango 1, etiqueta 7 */
else if (rango == 1)
    MPI_Recv(borde, 1920, MPI_FLOAT, 0, 7, MPI_COMM_WORLD, MPI_STATUS_IGNORE);    /* de: rango 0, etiqueta 7 */
```

`MPI_Send` es **bloqueante** (*blocking*): no devuelve el control hasta que el búfer de envío se puede reutilizar. Cuándo ocurre eso lo decide la implementación. Los mensajes pequeños se copian a un búfer interno y el envío termina enseguida (el protocolo ansioso, *eager*); los grandes esperan a que el receptor haya llamado a `MPI_Recv` y los datos viajan directo (el protocolo de cita, *rendezvous*). El umbral entre ambos depende de la implementación y de la red. El diagrama siguiente muestra la diferencia en su parte C.

De ahí sale un error clásico. Si dos procesos se envían mensajes uno al otro y ambos llaman primero a `MPI_Send`, con mensajes pequeños funciona (los dos se copian a búferes y siguen); con mensajes grandes, cada uno espera que el otro reciba y ninguno recibe nunca: un **bloqueo mutuo** (*deadlock*), el mismo del [capítulo de interbloqueos de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html). Lo traicionero es que el programa pasa las pruebas con datos pequeños y se cuelga en producción.

*Diagrama: **Enviar y recibir: el bloqueo mutuo y cómo evitarlo.** Dos participantes, el rango 0 y el rango 1. Parte A: ① los dos llaman a `Send` con 100 MB y ninguno ha llamado a `Recv`; los dos quedan esperando y no hay salida. Parte B: ② los dos publican `Irecv`, ③ luego llaman a `Isend` y los mensajes viajan; ④ mientras tanto calculan el interior de su franja, que no necesita los bordes; ⑤ `Waitall` espera a que lleguen; ⑥ calculan los bordes. No hay bloqueo, y la comunicación se solapa con el cálculo. Parte C: por dentro de `Send`. ⑦ Con un mensaje pequeño de 1 KB (protocolo ansioso), los datos viajan de una vez, quedan en un búfer del receptor y el `Send` termina enseguida. ⑧ Con uno grande de 100 MB (protocolo de cita), el rango 0 envía primero un aviso; ⑨ el receptor responde «listo» cuando llama a `Recv`; ⑩ solo entonces viajan los datos, directo a su destino. Si nadie llama a `Recv`, el `Send` espera: es el bloqueo de la parte A.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-2))

La solución son las operaciones **no bloqueantes** (*nonblocking*): `MPI_Isend` e `MPI_Irecv` devuelven el control de inmediato con una solicitud (`MPI_Request`) y el programa sigue; más tarde `MPI_Wait` o `MPI_Waitall` espera a que terminen. El patrón es publicar primero las recepciones, enviar, hacer el trabajo que no depende de lo que viene y esperar al final. Eso resuelve el bloqueo y además **solapa** (*overlap*) la comunicación con el cálculo: mientras los bytes viajan, el procesador no está parado. Cuando solo se quiere un intercambio con un vecino existe `MPI_Sendrecv`, que hace el envío y la recepción en una sola llamada y deja a MPI evitar el bloqueo.

```
MPI_Request pedidos[4];
MPI_Irecv(de_arriba, n, MPI_FLOAT, arriba, 0, MPI_COMM_WORLD, &pedidos[0]);
MPI_Irecv(de_abajo,  n, MPI_FLOAT, abajo,  1, MPI_COMM_WORLD, &pedidos[1]);
MPI_Isend(a_arriba,  n, MPI_FLOAT, arriba, 1, MPI_COMM_WORLD, &pedidos[2]);
MPI_Isend(a_abajo,   n, MPI_FLOAT, abajo,  0, MPI_COMM_WORLD, &pedidos[3]);
calcular_el_interior();                                   /* no usa los bordes */
MPI_Waitall(4, pedidos, MPI_STATUSES_IGNORE);             /* ahora los bordes ya llegaron */
calcular_los_bordes();
```

## Colectivas: difusión, dispersión, recolección y reducción

Casi nunca se programa a mano quién le envía a quién. Los patrones de comunicación se repiten tanto que MPI los trae hechos: las **operaciones colectivas** (*collective operations*), en las que participan **todos** los procesos de un comunicador y todos las llaman. Son las que ya conoces del [capítulo 7, Patrones y algoritmos paralelos](https://aaramirez.github.io/computacion-paralela/07-algoritmos-paralelos.html) (la reducción y el *scan*) puestas en varias máquinas.

- **Difusión** (*broadcast*, `MPI_Bcast`): un proceso, la **raíz** (*root*), tiene un dato y todos terminan con una copia. Sirve para repartir parámetros.
- **Dispersión** (*scatter*, `MPI_Scatter`): la raíz tiene un arreglo y reparte un trozo distinto a cada proceso. Así se reparte la foto en franjas.
- **Recolección** (*gather*, `MPI_Gather`): lo inverso, cada proceso aporta un trozo y la raíz los junta en orden.
- **Reducción** (*reduce*, `MPI_Reduce`): cada proceso aporta un valor y se combinan con una operación asociativa (`MPI_SUM`, `MPI_MAX`, ...) en la raíz.
- **Todos con todos**: `MPI_Allgather` deja a todos con el resultado de la recolección, y `MPI_Allreduce` deja a todos con el resultado de la reducción. `MPI_Reduce_scatter` reduce y deja a cada proceso con un trozo de la suma.

*Diagrama: **Las colectivas de MPI con cuatro procesos.** Siete cuadros, cada uno con el estado de los cuatro rangos antes (arriba, en azul) y después (abajo, en verde). Bcast: el rango 0 tiene A y todos terminan con A. Scatter: el rango 0 tiene ABCD y cada uno recibe una letra. Gather: lo inverso. Allgather: cada uno aporta una letra y todos terminan con ABCD. Reduce: los valores 1, 2, 3 y 4 se suman en el rango 0 y dan 10. Allreduce: todos terminan con 10. Reduce-scatter: cada rango queda con la suma de un trozo (Σa, Σb, Σc, Σd).* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-3))

Las colectivas son más que comodidad. La biblioteca conoce la red y elige el algoritmo: una difusión a 1.000 procesos no es la raíz enviándole a cada uno por separado, sino un árbol en que cada proceso que ya tiene el dato lo reenvía a otros. Escribir eso a mano con `Send` y `Recv` es más lento y más largo. Por eso la regla práctica es: si lo que necesitas es una colectiva, llámala; reserva el punto a punto para los intercambios con vecinos. Con ellas, la foto del curso se reparte con un `MPI_Scatter` de la imagen (cada proceso recibe sus filas), se filtra y se junta con `MPI_Gather`; y para comprobar que el resultado es el mismo con cualquier número de procesos basta un `MPI_Reduce` con la suma de los píxeles, que es lo que hace el programa `11-desenfoque-mpi.c` del curso.

Hay una regla que no se perdona: **todos los procesos del comunicador deben llamar a la misma colectiva, en el mismo orden**. Si el rango 3 se salta un `MPI_Bcast`, los demás esperan para siempre.

## El *allreduce* en anillo y en árbol, y su costo

De todas las colectivas, la que más importa hoy es el **allreduce**: cada proceso tiene un vector de n números y todos necesitan al final la suma elemento a elemento de los p vectores. Es la que usa el entrenamiento de modelos de inteligencia artificial (IA) para promediar los gradientes ([capítulo 12](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html)). Hay dos formas de hacerla.

**En árbol** (*tree*): primero una reducción hacia la raíz, en que los procesos se emparejan y en cada ronda la mitad envía su vector a la otra mitad, que lo suma; son log₂p rondas. Luego una difusión del resultado por el mismo árbol hacia abajo, otras log₂p rondas. En cada ronda viaja el vector **entero**. Total: 2·log₂p rondas de n bytes. Tiene pocos pasos, pero cada uno mueve todo.

**En anillo** (*ring*): los procesos forman un círculo, y cada uno parte su vector en p trozos. La operación tiene dos fases de p − 1 pasos. En la primera, **reducir-dispersar** (*reduce-scatter*), en cada paso cada proceso envía un trozo a su vecino de la derecha y suma el que recibe de su vecino de la izquierda; después de p − 1 pasos, cada proceso tiene **un** trozo completo, con las aportaciones de los p. En la segunda, **recolectar** (*allgather*), esos trozos completos dan una vuelta al anillo y se copian, otros p − 1 pasos. En cada paso viaja un solo trozo, de n/p bytes. Total: 2(p − 1) pasos de n/p bytes.

*Diagrama: **El allreduce en anillo con cuatro procesos, paso a paso.** Una tabla con los cuatro rangos en filas y siete columnas, el inicio y los seis pasos. Cada rango tiene cuatro trozos de su vector y cada celda dice cuántos de los cuatro rangos ya aportaron a ese trozo. En los pasos 1 a 3 (reducir-dispersar) cada rango envía un trozo a su vecino de la derecha, que lo suma: los números crecen hasta que cada rango tiene un trozo con las cuatro aportaciones (verde). En los pasos 4 a 6 (recolectar) esos trozos dan la vuelta y se copian hasta que todas las celdas valen 4. El contorno naranja marca lo que cambió en cada paso.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-4))

El anillo manda menos datos que el árbol. Cada proceso envía en total 2(p − 1)/p · n bytes, que es **casi 2n sin importar cuántos procesos haya**: crecer de 4 a 16 nodos casi no encarece la operación. En el árbol, en cambio, el costo crece con log₂p porque el vector entero viaja en cada ronda. Se sabe que el anillo es óptimo en ancho de banda: Patarasuk y Yuan (2009) dieron una cota inferior de los datos que cada proceso debe enviar en un allreduce, 2(p − 1)/p · n bytes, y mostraron que el anillo la alcanza. El precio del anillo es que da 2(p − 1) pasos, y cada paso paga la latencia de la red; con vectores pequeños eso duele. Por eso las bibliotecas reales eligen: MPICH, por ejemplo, usa un algoritmo de recursión doble para mensajes cortos y otro de reducir-dispersar más recolectar para largos (Thakur, Rabenseifner y Gropp, 2005), y la biblioteca NCCL (*NVIDIA Collective Communications Library*), que veremos en el capítulo 12, escoge entre anillos y árboles según el tamaño y la red.

> **Laboratorio interactivo: *Allreduce* en anillo animado: mueve el número de procesos y el tamaño del vector, recorre los pasos y compara con el árbol**
>
> Con p = 4 y 100 MB pulsa «Paso siguiente» seis veces: los números de la tabla son cuántos procesos aportaron a cada trozo, y al final todo queda en 4. Luego baja el vector a 1 KB y sube p a 16: el árbol gana. Con p = 8, busca entre qué dos tamaños cambia el ganador (16 KB y 64 KB; el cruce teórico está en unos 47 KB).
>
> Cada proceso parte su vector en p trozos. La tabla muestra cuántos de los p procesos ya aportaron a cada trozo (rojo: parcial; verde: completo; borde naranja: lo que cambió en este paso). El tiempo sale del modelo α-β con α = 2 µs y 12,5 GB/s (100 Gb/s); son números del modelo, no mediciones.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-lab-1

El anillo pasó de la computación científica al entrenamiento de redes neuronales a finales de la década de 2010; la biblioteca Horovod (Sergeev y Del Balso, 2018) lo empaquetó para TensorFlow y PyTorch. Hoy es la base del paralelismo de datos.

## El modelo α-β: latencia más tamaño entre ancho de banda

Para saber cuánto tarda hablar se usa un modelo con dos números. Enviar un mensaje de n bytes cuesta

`T(n) = α + n / BW`

donde **α** (alfa) es la **latencia** (*latency*): lo que cuesta empezar, igual para un byte que para mil, y **BW** es el **ancho de banda** (*bandwidth*), los bytes por segundo que la red sostiene una vez que empezó. En el curso usamos una red de **α = 2 µs** y **BW = 12,5 GB/s** (100 Gb/s). Con eso, un mensaje de 1 byte cuesta casi α, y uno de 100 MB cuesta 8 ms (los 2 µs de α no se notan). El tamaño donde las dos partes pesan lo mismo es n = α · BW = 25 KB: por debajo, el mensaje es casi todo latencia; por encima, casi todo ancho de banda. Es la misma idea del *roofline* del [capítulo 3, La jerarquía de memoria y el modelo *roofline*](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html), aplicada a la red: hay un tamaño de mensaje mínimo para aprovechar el enlace. Juntar muchos mensajes pequeños en uno grande es una de las optimizaciones más rentables en MPI.

Con el modelo se calculan los dos algoritmos. Sea x = n/BW el tiempo de pasar todo el vector por el enlace:

- **Anillo:** `2(p − 1)α + 2(p − 1)/p · n/BW`. Son 2(p − 1) pasos, cada uno con su latencia, y 2(p − 1) trozos de n/p.
- **Árbol:** `2 · log₂p · (α + n/BW)`. Son 2·log₂p rondas con el vector entero.

Con n = 100 MB (x = 8 ms) y p = 4, el anillo cuesta 6 × 2 µs + 1,5 × 8 ms = 12,0 ms y el árbol 4 × (2 µs + 8 ms) = 32,0 ms. La tabla completa, con los datos del curso:

| p | Anillo, 1 MB | Árbol, 1 MB | Anillo, 100 MB | Árbol, 100 MB |
|---|---|---|---|---|
| 2 | 0,084 ms | 0,164 ms | 8,0 ms | 16,0 ms |
| 4 | 0,132 ms | 0,328 ms | 12,0 ms | 32,0 ms |
| 8 | 0,168 ms | 0,492 ms | 14,0 ms | 48,0 ms |
| 16 | 0,210 ms | 0,656 ms | 15,1 ms | 64,0 ms |

*Diagrama: **Allreduce en el modelo α-β: anillo frente a árbol.** Dos gráficos de barras horizontales para 4, 8 y 16 procesos. A la izquierda, con 100 MB: el anillo tarda 12,0, 14,0 y 15,1 ms y el árbol 32,0, 48,0 y 64,0 ms. A la derecha, con 1 MB: el anillo tarda 0,132, 0,168 y 0,210 ms y el árbol 0,328, 0,492 y 0,656 ms. El anillo casi no crece con p; el árbol crece con log₂p. Abajo, un caso en que el árbol gana: n = 1 KB con 16 procesos, anillo unos 60 µs y árbol 16,6 µs.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-5))

Lee la tabla dos veces. Con 100 MB, pasar de 4 a 16 procesos sube el anillo de 12,0 a 15,1 ms (un 26 % más para cuatro veces más procesos), y el árbol de 32,0 a 64,0 ms (el doble). El anillo gana siempre en estos tamaños. Pero hay un cruce: igualando las dos fórmulas, el anillo deja de ser mejor por debajo de unos 20 KB con p = 4, unos 47 KB con p = 8 y unos 90 KB con p = 16. Con 1 KB y 16 procesos, el árbol tarda 16,6 µs y el anillo unos 60 µs: con mensajes tan pequeños no hay nada que repartir, solo latencias que sumar. Los vectores de gradientes del capítulo 12 miden cientos de megabytes: el anillo.

El modelo es una caricatura útil y hay que saber dónde se rompe. No cuenta la **contención** (*contention*): si varios mensajes comparten un enlace, cada uno recibe una fracción. No distingue las redes de un nodo, que son mucho más rápidas que las de un clúster, ni el protocolo ansioso del de cita. Ignora que el procesador pueda calcular mientras viaja el mensaje. Y supone que α y BW son constantes, cuando se miden y varían con el tamaño. Sirve para decidir entre alternativas y para ver hacia dónde crece el costo; las cifras finales siempre se miden.

### Práctica (en la terminal): Mide un `allreduce` de MPI en tu propio equipo

Vas a compilar el programa `11-allreduce.c` del curso, que mide cuánto tarda un `MPI_Allreduce` de n números `float` con p procesos, y a correrlo con varios tamaños y varios procesos. Solo reserva memoria, comunica entre procesos de tu máquina y escribe una línea; no toca archivos ni la red. Si prefieres Python, abajo hay la misma práctica con `mpi4py`.

```
#include <mpi.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv) {
    MPI_Init(&argc, &argv);
    int rango, p;
    MPI_Comm_rank(MPI_COMM_WORLD, &rango);
    MPI_Comm_size(MPI_COMM_WORLD, &p);
    long n = argc > 1 ? atol(argv[1]) : 262144;       /* floats por proceso */
    int reps = 20;
    float *x = malloc(sizeof(float) * n), *y = malloc(sizeof(float) * n);
    for (long i = 0; i < n; i++) x[i] = (float)(rango + 1);
    MPI_Allreduce(x, y, (int)n, MPI_FLOAT, MPI_SUM, MPI_COMM_WORLD);   /* calentamiento */
    MPI_Barrier(MPI_COMM_WORLD);
    double t0 = MPI_Wtime();
    for (int i = 0; i < reps; i++)
        MPI_Allreduce(x, y, (int)n, MPI_FLOAT, MPI_SUM, MPI_COMM_WORLD);
    double t = (MPI_Wtime() - t0) / reps, peor;
    MPI_Reduce(&t, &peor, 1, MPI_DOUBLE, MPI_MAX, 0, MPI_COMM_WORLD);   /* cuenta el más lento */
    if (rango == 0) printf("p = %d, n = %ld floats: %.3f ms por allreduce\n", p, n, peor * 1e3);
    free(x); free(y);
    MPI_Finalize();
    return 0;
}
```

Guárdalo como `allreduce.c` (la versión completa, que además comprueba el resultado, está en `herramientas/programas/11-allreduce.c`). En Linux y macOS usa Open MPI o MPICH; en Windows, MS-MPI (se instalan el ejecutor y el SDK, *Software Development Kit*, kit de desarrollo, desde la página de MS-MPI en GitHub, y el SDK define las variables `MSMPI_INC` y `MSMPI_LIB64`), o WSL (*Windows Subsystem for Linux*, subsistema de Windows para Linux) con los comandos de Linux.

```
# Windows (PowerShell, con MS-MPI y MSVC)
cl /O2 /I "$env:MSMPI_INC" allreduce.c /link /LIBPATH:"$env:MSMPI_LIB64" msmpi.lib
# Tamaños, con 4 procesos (cinco líneas)
mpiexec -n 4 allreduce.exe 256
mpiexec -n 4 allreduce.exe 65536
mpiexec -n 4 allreduce.exe 131072
mpiexec -n 4 allreduce.exe 262144
mpiexec -n 4 allreduce.exe 524288
# Procesos, con 262144 floats (dos líneas más; la de 4 procesos ya la tienes)
mpiexec -n 2 allreduce.exe 262144
mpiexec -n 8 allreduce.exe 262144

# macOS
brew install open-mpi
mpicc -O2 allreduce.c -o allreduce
# Tamaños, con 4 procesos (cinco líneas)
mpirun -np 4 ./allreduce 256
mpirun -np 4 ./allreduce 65536
mpirun -np 4 ./allreduce 131072
mpirun -np 4 ./allreduce 262144
mpirun -np 4 ./allreduce 524288
# Procesos, con 262144 floats (dos líneas más; la de 4 procesos ya la tienes)
mpirun -np 2 ./allreduce 262144
mpirun -np 8 --oversubscribe ./allreduce 262144

# Linux (Debian y Ubuntu)
sudo apt install -y openmpi-bin libopenmpi-dev
mpicc -O2 allreduce.c -o allreduce
# Tamaños, con 4 procesos (cinco líneas)
mpirun -np 4 ./allreduce 256
mpirun -np 4 ./allreduce 65536
mpirun -np 4 ./allreduce 131072
mpirun -np 4 ./allreduce 262144
mpirun -np 4 ./allreduce 524288
# Procesos, con 262144 floats (dos líneas más; la de 4 procesos ya la tienes)
mpirun -np 2 ./allreduce 262144
mpirun -np 8 --oversubscribe ./allreduce 262144
```

La alternativa en Python, con un entorno virtual y `mpi4py` (que necesita Open MPI, MPICH o MS-MPI ya instalado). Guárdala como `allreduce.py`:

```
import sys
import numpy as np
from mpi4py import MPI

comm = MPI.COMM_WORLD
rango, p = comm.Get_rank(), comm.Get_size()
n = int(sys.argv[1]) if len(sys.argv) > 1 else 262144
x = np.full(n, rango + 1, dtype=np.float32)
y = np.empty_like(x)
comm.Allreduce(x, y, op=MPI.SUM)                      # calentamiento
comm.Barrier()
t0 = MPI.Wtime()
for _ in range(20):
    comm.Allreduce(x, y, op=MPI.SUM)
t = (MPI.Wtime() - t0) / 20
peor = comm.reduce(t, op=MPI.MAX, root=0)
if rango == 0:
    print(f"p = {p}, n = {n} floats: {peor * 1e3:.3f} ms por allreduce")
```

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1
pip install mpi4py numpy
mpiexec -n 4 python allreduce.py 262144

# macOS y Linux
python3 -m venv venv
source venv/bin/activate
pip install mpi4py numpy
mpirun -np 4 python allreduce.py 262144
```

1. Corre las cinco líneas del grupo «Tamaños» (4 procesos): el vector empieza en 256 `float` (1 KB) y salta a 65.536 (256 KB), y desde ahí se duplica cada vez. Anota el tiempo de cada una.
2. Corre las dos líneas del grupo «Procesos» (2 y 8 procesos con 262.144 `float`). Junto con la línea de 4 procesos y 262.144 `float` del paso anterior, tienes 2, 4 y 8 procesos con el mismo vector.
3. Con tus tiempos calcula cuánto creció cada medida frente a la anterior.

**Qué observar:** el vector de 256 `float` (1 KB) está muy por debajo del umbral de unos 25 KB del capítulo: su tiempo es casi todo latencia, y al pasar a 65.536 `float` (256 KB, el vector es 256 veces mayor) el tiempo crece mucho menos de 256 veces. Desde 256 KB hacia arriba domina el ancho de banda y el tiempo casi se duplica al duplicar el tamaño. Al duplicar los procesos el tiempo crece poco con el anillo, siempre que cada proceso tenga un núcleo propio: con 8 procesos en un equipo de 4 núcleos (`--oversubscribe`) compiten por la CPU (*Central Processing Unit*, unidad central de procesamiento) y el resultado deja de parecerse al modelo. Aquí no hay red: los «mensajes» pasan por la memoria de tu equipo, así que α y BW son otros que los del curso. Los tiempos dependen de tu equipo y de la implementación.

## Descomposición de dominio y celdas fantasma: el filtro en varias máquinas

Llevemos el filtro de desenfoque del curso a cuatro procesos. La idea general, que sirve para casi todo programa científico, se llama **descomposición de dominio** (*domain decomposition*): se parte el dato en trozos, cada proceso se queda con uno y calcula solo en él. La foto es de 1920 × 1080 píxeles. La partimos en **franjas horizontales**: con 4 procesos, cada uno recibe 1080 / 4 = **270 filas** y las 1920 columnas, que son 2.073.600 bytes.

Un píxel de salida es la media de una ventana de (2r + 1)² píxeles, y con r = 4 mira 4 píxeles hacia arriba y 4 hacia abajo. Los píxeles de la fila 0 de la franja del proceso 1 (la fila 270 de la foto) necesitan las filas 266 a 269, que son del proceso 0. Cada proceso necesita entonces, además de sus filas, **r filas de más de cada vecino**: las llamadas **celdas fantasma** (*ghost cells* o *halo*). Antes de calcular, cada proceso intercambia con su vecino de arriba y con el de abajo esas r filas: 4 filas × 1920 × 4 B = **30.720 B** por vecino. Los procesos de los extremos (0 y 3) tienen un solo vecino; en los bordes de la foto, el filtro repite el píxel del borde, como hace la función `limitar` del programa de un hilo.

*Diagrama: **El filtro en 4 procesos: franjas de 270 filas y celdas fantasma.** La foto dibujada como cuatro franjas separadas, rango 0 con las filas 0 a 269, rango 1 con 270 a 539, rango 2 con 540 a 809 y rango 3 con 810 a 1079. En naranja, las filas de borde que cada franja recibe del vecino. Entre cada par hay dos flechas, una hacia abajo y otra hacia arriba, cada una con 4 × 1920 × 4 B = 30.720 B. A la derecha, las cuentas: una franja pesa 2.073.600 B, así que el borde es el 1,5 %.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-6))

Así queda el intercambio con `MPI_Sendrecv`, en el programa `11-desenfoque-mpi.c` del curso. Cada llamada envía y recibe a la vez, y por eso no se bloquea:

```
int cuenta = r * ANCHO;                                    /* r filas: 4 x 1920 floats = 30.720 B */
MPI_Sendrecv(loc + r*ANCHO,        cuenta, MPI_FLOAT, arriba, 0,    /* mis primeras filas suben... */
             loc + (r+filas)*ANCHO, cuenta, MPI_FLOAT, abajo,  0,    /* ...y llegan las de abajo */
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
MPI_Sendrecv(loc + filas*ANCHO,    cuenta, MPI_FLOAT, abajo,  1,    /* mis últimas filas bajan... */
             loc,                   cuenta, MPI_FLOAT, arriba, 1,    /* ...y llegan las de arriba */
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

Para los procesos de los extremos, `arriba` o `abajo` vale `MPI_PROC_NULL`, un destino especial que MPI ignora sin error, y así el mismo código sirve para todos los rangos.

¿Cuánto cuesta? Con el modelo α-β, el proceso del medio envía dos mensajes de 30.720 B: 2 × 2 µs + 61.440 B / 12,5 GB/s = 8,9 µs. Su cálculo, con la rapidez de un hilo del [capítulo 1](https://aaramirez.github.io/computacion-paralela/01-por-que-paralelo.html) (1,05 GFLOP (mil millones de operaciones de punto flotante, *floating-point operations*) por segundo), son 518.400 píxeles × 81 FLOP = 42 MFLOP (millones de FLOP), unos 40 ms. La comunicación pesa 0,02 % del cálculo. Es un caso excepcionalmente favorable, y vale entender por qué: el cálculo crece con el **área** de la franja (todos sus píxeles, cada uno con 81 operaciones) y la comunicación con su **perímetro** (solo r filas de borde). Cuanto más píxeles tenga cada proceso, mayor es el cálculo por byte enviado. Si en lugar de r = 4 el filtro fuera de radio 16, el borde se cuadruplicaría y el cálculo, que depende de (2r + 1)², crecería más de 13 veces: se comunica un poco más, pero se calcula mucho más.

La **forma del trozo** también importa. Con 4 procesos, las franjas obligan a que los dos del medio intercambien 61.440 B cada uno. Partir la foto en una cuadrícula de 2 × 2 bloques de 960 × 540 hace que cada proceso tenga solo dos vecinos laterales y uno diagonal: 8.640 B por el lado, 15.360 B por arriba o por abajo y 64 B por la esquina, 24.064 B en total. A cambio, hay más mensajes. Entre más procesos, más gana el bloque: a igual área, un cuadrado tiene menos perímetro que una franja. El laboratorio calcula las dos formas.

> **Laboratorio interactivo: Descomposición de la imagen: parte la foto entre procesos, mira qué bordes se intercambian y comprueba que el resultado es el mismo**
>
> Con 4 procesos y franjas, pulsa ① y mira las flechas naranjas: 30.720 B entre cada par. Pulsa ② y compara con el filtro entero. Luego marca «Intercambiar solo r − 1 filas»: con la foto del curso no pasa nada (el tablero no cambia cerca del corte), pero con ruido la comparación falla. Cambia a bloques y mira cuántos bytes envía el proceso que más envía.
>
> La foto es la de 1920 × 1080 píxeles del curso. Los bytes y los tiempos son los de ese tamaño real (4 B por píxel, α = 2 µs, 12,5 GB/s, 1,05 GFLOP/s por proceso). La comprobación del paso ② corre el filtro de verdad en JavaScript sobre una versión reducida de 192 × 120 píxeles, con el mismo radio, y compara cada proceso con el filtro de la imagen entera. Los bordes del dibujo no están a escala.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-lab-2

Esta descomposición tiene una parte que no se reparte: la foto llega de un archivo. Si el proceso 0 la lee entera y la reparte con `MPI_Scatter`, esa lectura es el 10 % secuencial del [capítulo 2, Las leyes del rendimiento](https://aaramirez.github.io/computacion-paralela/02-leyes-del-rendimiento.html) y limita la aceleración total a 10 veces, haya los procesos que haya. La salida real de los programas de este tamaño es que cada proceso lea su propia franja de un sistema de archivos paralelo (MPI-IO, *MPI Input/Output*, la parte de MPI para leer y escribir archivos en paralelo, lo permite). Y para cálculos que repiten el paso muchas veces, como una simulación del calor en una placa en que cada paso mezcla cada celda con sus vecinas, el intercambio de bordes se repite en **cada** paso: ahí la relación perímetro-área decide si escala o no.

## BSP y el modelo LogP (las fallas, el consenso y la replicación están en Sistemas distribuidos)

El modelo α-β cuenta un mensaje. Para razonar sobre un programa completo hay dos modelos clásicos, que ayudan a pensar aunque pocos programas se midan con ellos.

**BSP** (*Bulk Synchronous Parallel*, paralelismo síncrono por bloques) lo propuso Leslie Valiant en 1990. El programa se organiza en **superpasos** (*supersteps*). En cada uno, todos los procesos calculan con sus datos locales, luego intercambian mensajes, y al final hay una **barrera** (*barrier*) que nadie cruza hasta que todos llegaron. Los mensajes enviados en un superpaso se ven en el siguiente. El costo de un superpaso es `w + g·h + l`, donde w es el cálculo del proceso más lento (los demás esperan), h es el mayor número de mensajes que un proceso envía o recibe (la **h-relación**), g es el costo de enviar una palabra y l el costo de la barrera. La ventaja de BSP es que el costo se calcula sumando superpasos y la intuición es clara: cada superpaso termina cuando termina el más lento, así que repartir bien la carga importa tanto como reducir los mensajes. El filtro de este capítulo es un solo superpaso (intercambiar y calcular). Muchos sistemas de procesamiento de grafos a gran escala, como Pregel de Google (2010), siguen este modelo.

**LogP** (Culler y otros, 1993) mira el mensaje de más cerca, con cuatro parámetros: **L** (*latency*), el tiempo que tarda un mensaje pequeño en cruzar la red; **o** (*overhead*), el tiempo que el procesador está ocupado enviando o recibiendo, durante el cual no puede hacer otra cosa; **g** (*gap*), el intervalo mínimo entre dos envíos o dos recepciones seguidos de un mismo proceso (su inversa es el ancho de banda por proceso); y **P**, el número de procesadores. El modelo α-β junta L y los dos o en un solo α, y esconde g dentro de BW. LogP distingue lo que α-β mezcla: la latencia de la red, que se puede **esconder** con trabajo útil, y el overhead, que no se puede esconder porque es de la CPU.

*Diagrama: **BSP y LogP.** Arriba, dos superpasos de cuatro procesos en BSP: cálculo local (azul, de largos distintos), espera de los más rápidos (gris), mensajes (rojo) y una barrera (línea naranja). El costo de un superpaso es w + g·h + l. Abajo, LogP con dos procesos: el emisor paga un overhead o por cada envío, entre dos envíos pasa al menos g, cada mensaje tarda L en la red y el receptor paga otro o al recibir.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/11-mpi.html#11-diagrama-7))

> **En la práctica.** **Dónde vive MPI hoy.** Casi todo programa de simulación de clima, dinámica molecular, ingeniería o astronomía que corre en una supercomputadora usa MPI, a menudo combinado con OpenMP o CUDA (la plataforma de NVIDIA para programar GPU) dentro del nodo. En el aprendizaje profundo, las mismas colectivas se llaman con otros nombres y otra biblioteca: NCCL ofrece *AllReduce*, *AllGather* y *ReduceScatter* entre GPU con los mismos algoritmos de anillo y de árbol que viste aquí, y el entrenamiento a escala del [capítulo 12](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html) es, en buena parte, un allreduce bien hecho.

Como se ve, comunicar es siempre lo caro. Lo que en la ley de Amdahl era una fracción secuencial se vuelve ahora una fracción de comunicación, y todas las técnicas del capítulo apuntan a lo mismo: repartir de modo que cada proceso tenga mucho que calcular, enviar pocos bytes y en mensajes grandes, usar las colectivas que la biblioteca ya optimizó y esconder la comunicación detrás del cálculo.

## La idea clave

En **memoria distribuida** cada proceso tiene sus datos y la única forma de compartirlos es enviarlos. **MPI** ejecuta el mismo programa en p procesos con su **rango**, y ofrece `Send` y `Recv` punto a punto (bloqueantes, con riesgo de bloqueo mutuo, o no bloqueantes para solapar comunicación y cálculo) y las **colectivas** (difusión, dispersión, recolección, reducción y su versión «todos»). El **allreduce en anillo** hace 2(p − 1) pasos de n/p bytes: casi 2n por proceso sin importar p, y es óptimo en ancho de banda; el de **árbol** da 2·log₂p rondas con el vector entero y gana con mensajes pequeños. El **modelo α-β**, `T = α + n/BW`, con α = 2 µs y 12,5 GB/s da 12,0 ms para el anillo y 32,0 ms para el árbol con 100 MB y 4 procesos. El filtro se parte en **franjas de 270 filas** que intercambian **30.720 B** de celdas fantasma. En memoria distribuida el costo es la comunicación: se calcula mucho y se habla poco.

## Pruébate

### Pruébate

- **¿Por qué un proceso MPI no puede leer la variable de otro, aunque estén en la misma máquina?**
  Respuesta: Porque cada proceso tiene su propio espacio de direcciones: un puntero de uno no significa nada en el otro. Lo que necesita lo recibe en un mensaje.
- **Dos procesos llaman a `MPI_Send` uno al otro con 100 MB y después a `MPI_Recv`. ¿Qué pasa y cómo se arregla?**
  Respuesta: Se bloquean: con mensajes grandes cada `Send` espera a que el otro llame a `Recv`, y ninguno llega. Se arregla con `MPI_Sendrecv` o con `MPI_Irecv` e `MPI_Isend` seguidos de `MPI_Waitall`.
- **Con α = 2 µs y 12,5 GB/s, ¿cuánto cuesta enviar 25 KB y qué tiene de especial ese tamaño?**
  Respuesta: 2 µs + 25.000 B / 12,5 GB/s = 2 µs + 2 µs = 4 µs. Es n = α · BW, el tamaño en que la latencia y el ancho de banda pesan lo mismo; por debajo manda la latencia y por encima el ancho de banda.
- **Con 8 procesos y 1 MB, ¿cuánto tarda el allreduce en anillo y cuánto en árbol, y por qué difieren?**
  Respuesta: Anillo: 14 × 2 µs + 1,75 × 80 µs = 0,168 ms. Árbol: 6 × (2 µs + 80 µs) = 0,492 ms. El árbol manda el vector entero en cada una de sus 6 rondas; el anillo manda en total 1,75 vectores.
- **En el filtro de 4 procesos con r = 4, ¿cuántos bytes envía el proceso 2 en cada paso y por qué el 3 envía menos?**
  Respuesta: El 2 es del medio: manda 4 filas × 1920 × 4 B = 30.720 B a cada vecino, 61.440 B en total. El 3 es de un extremo y solo tiene el vecino de arriba, así que manda 30.720 B.
- **Un cálculo en que cada proceso intercambia bordes en cada paso, ¿mejora o empeora la relación comunicación-cálculo si se usan más procesos sobre el mismo dato?**
  Respuesta: Empeora: cada proceso tiene menos área (cálculo) pero casi el mismo perímetro (mensajes), así que el cociente comunicación/cálculo sube.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Con qué parámetros (`btl_*_eager_limit`) se consulta y se cambia en Open MPI el umbral entre el protocolo ansioso y el de cita, y qué efecto tiene sobre un programa que se cuelga con `Send` grandes?
   Pista: busca «ompi_info eager_limit mca btl».
2. ¿Qué es RDMA (*Remote Direct Memory Access*) y por qué InfiniBand puede copiar de la memoria de un nodo a la de otro sin ocupar la CPU del receptor?
   Pista: busca «RDMA InfiniBand zero copy».
3. ¿Cómo se usan `MPI_File_read_at_all` y las vistas de archivo (`MPI_File_set_view`) para que cada proceso lea solo su franja?
   Pista: busca «MPI_File_set_view MPI_File_read_at_all collective I/O».
4. ¿Qué diferencia hay entre los niveles de seguridad de hilos de `MPI_Init_thread` (`MPI_THREAD_SINGLE`, `FUNNELED`, `SERIALIZED` y `MULTIPLE`) y cuál necesita un programa con OpenMP?
   Pista: busca «MPI_THREAD_FUNNELED MPI_THREAD_MULTIPLE».
5. ¿Qué algoritmo de allreduce usa Open MPI para vectores medianos y cómo se ve cuál eligió?
   Pista: busca «coll tuned allreduce algorithm Open MPI».

## Para saber más

### Para saber más

- [Estándar MPI 4.1](https://www.mpi-forum.org/docs/mpi-4.1/mpi41-report.pdf) · la referencia oficial de todas las llamadas, con su semántica exacta, en inglés
- [Introduction to MPI, Lawrence Livermore National Laboratory](https://hpc-tutorials.llnl.gov/mpi/) · un tutorial claro de rangos, punto a punto y colectivas, con ejercicios, en inglés
- [Bandwidth optimal all-reduce algorithms for clusters of workstations](https://doi.org/10.1016/j.jpdc.2008.09.002) · Patarasuk y Yuan (2009) demuestran que el anillo es óptimo en ancho de banda, en inglés
- [Horovod: fast and easy distributed deep learning in TensorFlow](https://arxiv.org/abs/1802.05799) · Sergeev y Del Balso (2018), el allreduce en anillo llevado al entrenamiento de redes, en inglés
- [mpi4py](https://mpi4py.readthedocs.io/en/stable/) · la documentación de MPI para Python, con ejemplos, en inglés

---

# Paralelismo en el entrenamiento de modelos de IA

*Entrenar un modelo de 7.000 millones de parámetros con Adam pide 112 GB de memoria solo para guardar sus pesos, sus gradientes y el estado del optimizador, y una GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico) de centro de datos de referencia, la A100 de 80 GB, tiene 80. Ninguna GPU alcanza, y aunque alcanzara, una sola tardaría años. Este capítulo reúne todo el curso: el allreduce (reducción de todos con todos, del capítulo 11) y el modelo de costo de la comunicación, los bloques de la multiplicación de matrices, la jerarquía de memoria y las burbujas de un pipeline, para ver cómo se reparte un entrenamiento entre cientos o miles de GPU. Hay tres maneras de partir el trabajo, datos, tensores y capas, una forma de repartir también la memoria, ZeRO (*Zero Redundancy Optimizer*, optimizador sin redundancia), y una red con dos velocidades que decide cuál va dónde.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html.

El material de Computación está en proceso de curado: puede tener errores.

## Por qué un modelo grande no cabe en una GPU: pesos, gradientes, optimizador y activaciones (el entrenamiento en sí está en Aprendizaje profundo)

Este capítulo supone que ya viste entrenarse una red: cómo la retropropagación calcula los gradientes ([capítulo 3 de Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/03-retropropagacion.html)), cómo Adam los usa para actualizar los pesos ([capítulo 4](https://aaramirez.github.io/aprendizaje-profundo/04-optimizacion.html)) y cómo se escribe eso en PyTorch ([capítulo 10](https://aaramirez.github.io/aprendizaje-profundo/10-pytorch.html)). Aquí solo nos importa **cuánta memoria y cuánto cálculo** pide cada paso, y qué se hace cuando una GPU (*Graphics Processing Unit*, unidad de procesamiento gráfico) no alcanza.

> **Imagínalo así.** Una editorial prepara una enciclopedia de miles de páginas. Cada editor necesita la enciclopedia entera sobre su escritorio, una copia de las correcciones que va anotando, y un cuaderno con el historial de cambios de cada página para decidir cómo corregirla. Cuando la enciclopedia es tan grande que ni su copia cabe en un escritorio, hay tres salidas: repartir los capítulos entre editores, partir cada página entre dos editores que trabajan juntos, o que cada uno guarde solo un trozo del cuaderno y lo pida prestado cuando lo necesita. Eso, con otros nombres, es lo que hace este capítulo.

Durante el entrenamiento, una GPU guarda cuatro cosas:

1. **Los pesos** (*weights* o *parameters*): el modelo mismo.
2. **Los gradientes** (*gradients*): uno por peso, que calcula el paso atrás.
3. **El estado del optimizador** (*optimizer state*): para Adam, dos números más por peso, el **momento** (*momentum*, la media de los gradientes) y la **varianza** (*variance*, la media de sus cuadrados).
4. **Las activaciones** (*activations*): los resultados intermedios del paso adelante, que el paso atrás necesita para calcular los gradientes.

Las tres primeras tienen un tamaño que depende solo del número de parámetros, Ψ. Con **precisión mixta** (se explica en la sección 6) los pesos y los gradientes se guardan en 16 bits (FP16, *half precision*, media precisión; 2 bytes cada uno), y el optimizador trabaja en 32 bits (FP32, *single precision*, precisión simple): una **copia maestra** de los pesos (4 bytes), el momento (4) y la varianza (4). Suman 2 + 2 + 4 + 4 + 4 = **16 bytes por parámetro**, sin contar las activaciones; es la cuenta del artículo de ZeRO (Rajbhandari y otros, 2020), donde el estado del optimizador es el bloque K = 12.

*Diagrama: **Lo que pide entrenar 7.000 millones de parámetros.** Una barra horizontal apilada: pesos FP16 14 GB, gradientes FP16 14 GB, copia maestra FP32 28 GB, momento 28 GB y varianza 28 GB, en total 112 GB. Una línea naranja marca los 80 GB de una GPU A100: la barra se pasa. Debajo, la misma cuenta con ZeRO-3 entre 8 GPU: 14 GB por GPU, que cabe con espacio para las activaciones.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-1))

Con esa cuenta, 1.300 millones de parámetros piden 20,8 GB, 7.000 millones piden 112 GB y 70.000 millones piden 1.120 GB. La GPU de referencia del capítulo es la **NVIDIA A100 de 80 GB**: según su hoja de datos tiene 80 GB de memoria HBM2e (*High Bandwidth Memory*, memoria de alto ancho de banda) con un ancho de banda de unos 2 TB/s (2.039 GB/s en la versión SXM de 80 GB, el formato de módulo que se monta directo en la placa del servidor), 312 TFLOP/s (billones de operaciones de punto flotante por segundo, *floating-point operations per second*, FLOP/s) en FP16 o BF16 con núcleos tensoriales (sin contar la versión con matrices dispersas, que declara el doble), 19,5 TFLOP/s en FP32 y 600 GB/s de NVLink (el enlace directo entre GPU de NVIDIA). Un modelo de 7.000 millones **no cabe**, aunque la GPU no hiciera nada más; uno de 70.000 millones necesita al menos 14 GPU solo para guardar su estado.

Las **activaciones** son el cuarto bloque y el más engañoso, porque crecen con el tamaño del lote y de la secuencia. Korthikanti y otros (2022) calculan, para una capa de transformador en 16 bits, s·b·h·(34 + 5·a·s/h) bytes, con s la longitud de la secuencia, b el tamaño del lote, h el ancho del modelo y a el número de cabezas de atención. Para una capa de la clase de los 7.000 millones (h = 4.096, a = 32, 32 capas) con una secuencia de s = 2.048 tokens (los trozos de texto, palabras o partes de palabra, que lee el modelo) y un lote de b = 1, son unos 956 MB por capa y **30,6 GB** en las 32 capas, para una sola muestra. El término 5·a·s/h, que viene de la matriz de atención de s × s, pesa más que todo lo demás junto: en la sección 6 veremos cómo quitarlo.

Hay una segunda razón para repartir: el tiempo. Una regla práctica dice que entrenar cuesta unos 6 FLOP por parámetro y por token (2 en el paso adelante y 4 en el atrás). Entrenar 7.000 millones de parámetros con un billón de tokens son 6 × 7 × 10⁹ × 10¹² = 4,2 × 10²² FLOP. Una A100 que mantiene el 40 % de su pico, unos 125 TFLOP/s, tardaría 3,4 × 10⁸ segundos: más de 10 años. Con 1.024 GPU y reparto perfecto, unos 4 días. Son estimaciones de orden de magnitud, no mediciones, y la segunda se parece a la ley de Gustafson: más GPU permiten un problema mayor, y el límite lo pone la comunicación. De ahí salen las secciones que siguen.

## Paralelismo de datos y el *allreduce* de gradientes

La forma más simple de usar N GPU es el **paralelismo de datos** (*data parallelism*): cada GPU tiene una copia **completa** del modelo, y el lote de entrenamiento se reparte en N partes, una por GPU. Cada GPU hace el paso adelante y el atrás con su parte y obtiene gradientes **distintos**, porque sus datos son distintos. Antes de actualizar, hay que promediarlos: un **allreduce** de los gradientes (el del [capítulo 11](https://aaramirez.github.io/computacion-paralela/11-mpi.html), sección 4). Después del allreduce todas las GPU tienen el mismo gradiente, aplican el mismo paso de Adam y quedan con los mismos pesos. Es matemáticamente un entrenamiento con un lote N veces mayor.

*Diagrama: **Un paso con paralelismo de datos en 4 GPU.** Cuatro columnas, una por GPU, cada una con el modelo completo. ① Cada GPU recibe su cuarto del lote. ② Paso adelante: cada una calcula su pérdida. ③ Paso atrás: cada una obtiene gradientes locales, distintos. ④ Una banda ancha cruza las cuatro: el allreduce de los gradientes, por anillo, al final del cual todas tienen el mismo promedio. ⑤ Cada GPU aplica el paso de Adam y los pesos quedan idénticos. Solo el paso ④ usa la red; la cuenta de bytes es 2(p − 1)/p · 2Ψ.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-2))

El costo de comunicación es el del anillo del capítulo 11. Con gradientes en 16 bits, el vector que se reduce mide 2Ψ bytes. Para 7.000 millones de parámetros son 14 GB, y con 8 GPU cada una envía 2 × 7/8 × 14 GB = 24,5 GB. Si el enlace dentro del nodo aporta 300 GB/s por sentido (la mitad de los 600 GB/s que da NVIDIA al sumar los dos sentidos), el modelo da **82 ms** como cota, y menos que eso no se puede. Si cada GPU tiene en el paso unos 4.096 tokens, su cálculo cuesta 6 × 7 × 10⁹ × 4.096 ≈ 1,7 × 10¹⁴ FLOP, unos 1,4 s a 125 TFLOP/s: la comunicación es alrededor del 6 %. Y con un truco, ni eso: el allreduce se parte en **cubetas** (*buckets*) de gradientes de unas capas y empieza apenas están listas, mientras el paso atrás sigue calculando las capas anteriores. Es la **superposición** (*overlap*) de comunicación y cálculo del capítulo 11, y es lo que hace `DistributedDataParallel` de PyTorch (Li y otros, 2020, que reportan una escalabilidad casi lineal hasta 256 GPU).

El paralelismo de datos es la primera estrategia que se prueba y resuelve el tiempo, pero **no ahorra memoria**: cada GPU guarda los 16 bytes por parámetro completos. Cuando el modelo no cabe en una GPU, hay que partirlo.

## Paralelismo de tensores: partir una multiplicación de matrices entre GPU

En el **paralelismo de tensores** (*tensor parallelism*) cada multiplicación de matrices de una capa se parte entre varias GPU, de modo que cada una guarda y calcula una fracción de cada matriz de pesos. Es la idea de Megatron-LM (Shoeybi y otros, 2019), y se apoya en una propiedad del álgebra que viste en el [capítulo 10, Una multiplicación de matrices, optimizada paso a paso](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html): una multiplicación se puede partir por bloques.

Un bloque de un transformador tiene dos multiplicaciones seguidas, Y = GeLU(X · A) y Z = Y · B, donde GeLU (*Gaussian Error Linear Unit*, unidad lineal de error gaussiano) es la función de activación. Para dos GPU, A se parte **por columnas**, A = [A₁ A₂], y B **por filas**, B = [B₁; B₂]. Cada GPU recibe la misma X y calcula Yᵢ = GeLU(X · Aᵢ), que es la mitad de las columnas de Y, sin hablar con la otra (la función GeLU actúa elemento a elemento, así que se puede aplicar por separado). Luego multiplica por su trozo de B y obtiene Zᵢ = Yᵢ · Bᵢ, un resultado **parcial**. La Z verdadera es la suma Z₁ + Z₂: un **allreduce**.

*Diagrama: **Paralelismo de tensores en un bloque de dos multiplicaciones.** A la izquierda, la entrada X copiada en las dos GPU. Cada GPU, en una fila: su mitad de A (columnas), la función GeLU, su mitad Yᵢ del resultado, su mitad de B (filas) y su resultado parcial Zᵢ. A la derecha, un allreduce suma los dos parciales y da Z. Al pie: en el paso adelante hay un allreduce por bloque y, en el paso atrás, otro simétrico.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-3))

La atención se parte igual, por **cabezas**: cada GPU se queda con una parte de las cabezas de atención, que son independientes. En todo el bloque de transformador hay **dos allreduce en el paso adelante y dos en el atrás** por capa (Shoeybi y otros, 2019). Y su tamaño es el de las activaciones de la capa, b · s · h elementos: con b = 1, s = 2.048 y h = 4.096 en 16 bits son 16,8 MB.

Esos allreduce están en el camino crítico: la capa siguiente no puede empezar sin el resultado. Con t = 8 GPU en un nodo y 300 GB/s por sentido, el modelo del capítulo 11 da 2 × 7/8 × 16,8 MB / 300 GB/s ≈ 98 µs cada uno; las 32 capas hacen 64 en el paso adelante, unos 6 ms, frente a unos 29 ms de cálculo por GPU (2 × 7 × 10⁹ × 2.048 / 8 FLOP a 125 TFLOP/s). Es un costo del 22 %, tolerable. Si esos mismos allreduce cruzaran enlaces de 25 GB/s entre nodos, tardarían 12 veces más, unos 75 ms, más del doble que el cálculo. De ahí la regla: **el paralelismo de tensores va dentro de un nodo**, sobre NVLink (sección 7). Las cifras de este párrafo son del modelo, no mediciones.

## Paralelismo de *pipeline* y las burbujas

El **paralelismo de *pipeline*** (*pipeline parallelism*) parte el modelo **por capas**: las primeras capas van a la GPU 0, las siguientes a la GPU 1, y así. Cada GPU es una **etapa** (*stage*) y solo guarda sus capas. Lo único que viaja entre etapas son las activaciones de la frontera, b · s · h elementos (los mismos 16,8 MB de arriba, una sola vez por etapa y por microlote, en un envío punto a punto), mucho menos tráfico que un allreduce por capa. Por eso el *pipeline* tolera una red más lenta y se usa entre nodos.

El problema es que las etapas dependen unas de otras: la GPU 1 no puede empezar hasta que la 0 termine. Si el lote entero pasa por el *pipeline* de una vez, en cada instante trabaja **una sola** GPU. GPipe (Huang y otros, 2018) lo arregla partiendo el lote en **microlotes** (*micro-batches*): apenas la GPU 0 termina el microlote 1 lo pasa a la GPU 1 y empieza el 2, y así las etapas trabajan a la vez en microlotes distintos, como las etapas de una línea de montaje (la misma idea de la segmentación del [capítulo 9 de Arquitectura](https://aaramirez.github.io/arquitectura-del-computador/09-segmentacion.html), pero con capas de red en lugar de instrucciones). Cuando todos los pasos adelante terminan, vienen los pasos atrás, en sentido contrario.

*Diagrama: **Calendario de un pipeline de 4 etapas con 8 microlotes.** Una fila por GPU y 22 columnas de tiempo. Los pasos adelante (azul, numerados 1 a 8) forman una diagonal que tarda 11 casillas; después, los pasos atrás (naranja) forman otra de 11. Cada GPU trabaja 16 casillas y descansa 6, las casillas grises: la burbuja es 6 de 22, el 27,3 %.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-4))

Mientras la diagonal se llena y se vacía, hay GPU sin trabajo: la **burbuja** (*bubble*). Con p etapas y m microlotes, la fracción de tiempo perdida es

`burbuja = (p − 1) / (m + p − 1)`

Con p = 4 etapas: un solo microlote deja ociosas a las GPU el 75,0 % del tiempo; con 4 microlotes, el 42,9 %; con **8**, el **27,3 %**; con 32, el 8,6 %. Con p = 8 y m = 8 la burbuja es del 46,7 %. Más microlotes la reducen, hasta donde el lote total lo permita y siempre que cada microlote siga siendo lo bastante grande para ocupar la GPU. GPipe observó que la burbuja es despreciable cuando m ≥ 4 × p.

> **Laboratorio interactivo: Burbujas del *pipeline*: mueve el número de etapas y de microlotes y mira el tiempo ocioso de cada GPU**
>
> Con p = 4 y m = 8 la burbuja es 6 de 22 casillas, 27,3 %. Sube m a 32 y baja a 8,6 %. Con m = 1 solo trabaja una GPU a la vez. Cambia el calendario a 1F1B (un adelante y un atrás alternados): la burbuja es la misma, pero mira cuántos microlotes guarda a la vez la primera etapa.
>
> Cada casilla es el tiempo de un microlote en una etapa, con el paso atrás del mismo costo que el adelante (en la práctica cuesta cerca del doble, y la fracción ociosa no cambia). La burbuja es (p − 1)/(m + p − 1). Con 1F1B la burbuja es la misma, pero cada etapa guarda las activaciones de menos microlotes a la vez.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-lab-2

Hay variantes. El calendario **1F1B** (*one forward, one backward*, de PipeDream) alterna un paso adelante y uno atrás en cuanto puede: tiene la misma burbuja, pero la primera etapa guarda las activaciones de a lo sumo p microlotes en lugar de los m de GPipe. El calendario **intercalado** (*interleaved*) de Megatron-LM (Narayanan y otros, 2021) le da a cada GPU varios trozos pequeños del modelo en lugar de uno grande y reduce la burbuja a cambio de más comunicación.

## ZeRO y FSDP: repartir el estado del optimizador

El paralelismo de datos no ahorra memoria porque las N GPU guardan **copias idénticas** de los 16 bytes por parámetro. ZeRO (Rajbhandari y otros, 2020) elimina esa redundancia **repartiendo** el estado entre las GPU de datos, en tres etapas acumulativas:

- **ZeRO-1** reparte el **estado del optimizador**, el bloque más grande (12 de 16 bytes). Cada GPU actualiza solo su trozo.
- **ZeRO-2** reparte además los **gradientes**: en lugar de un allreduce, cada GPU recibe solo la suma de su trozo, es decir, un *reduce-scatter* (reducir y repartir).
- **ZeRO-3** reparte también los **pesos**. Antes de calcular una capa, las GPU reúnen sus trozos con un *all-gather* (recolectar de todos: cada GPU termina con todos los trozos), la usan y la sueltan (el segundo diagrama de esta sección sigue una capa paso a paso).

*Diagrama: **La memoria por GPU baja al repartir cada pieza.** Barras apiladas para un modelo de 7.500 millones de parámetros con 64 GPU de datos: datos puros, 120 GB (15 de pesos, 15 de gradientes, 90 de estado de Adam); ZeRO-1, 31,4 GB; ZeRO-2, 16,6 GB; ZeRO-3, 1,88 GB. A la derecha, el volumen de comunicación por paso: 2Ψ en las tres primeras y 3Ψ en ZeRO-3. Cifras del artículo de ZeRO.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-5))

*Diagrama: **Qué hace ZeRO-3 con una capa.** Cuatro GPU, cada una con un cuarto de los pesos. ① Un *all-gather* de los pesos de la capa: cada GPU aporta su cuarto y todas quedan con la capa completa. ② Cada GPU hace el paso adelante de la capa con su parte del lote. ③ Suelta los tres cuartos ajenos, que ya no necesita. ④ En el paso atrás, otro *all-gather* de la misma capa. ⑤ Cada GPU calcula los gradientes de la capa. ⑥ Un *reduce-scatter*: cada GPU se queda con la suma de su cuarto de gradientes y suelta el resto. ⑦ Cada GPU aplica Adam a su cuarto. A la derecha, el volumen: un Ψ por cada *all-gather* y otro por el *reduce-scatter*, 3Ψ en total.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-6))

Las cifras del artículo para Ψ = 7,5 mil millones y 64 GPU son 120 GB sin repartir, 31,4 GB con ZeRO-1, 16,6 GB con ZeRO-2 y 1,88 GB con ZeRO-3. En general, la memoria por GPU es 2Ψ + 2Ψ + 12Ψ/N con ZeRO-1, 2Ψ + 14Ψ/N con ZeRO-2 y 16Ψ/N con ZeRO-3: con ZeRO-3 baja **linealmente** con el número de GPU. Con la cuenta del curso, 7.000 millones de parámetros en 8 GPU son 112/8 = **14 GB por GPU**, y 70.000 millones en 64 GPU, 17,5 GB.

Nada es gratis. Las etapas 1 y 2 mueven el mismo volumen que el paralelismo de datos (2Ψ por paso, porque el allreduce es, justamente, un *reduce-scatter* más un *all-gather*). La etapa 3 agrega el *all-gather* de los pesos antes de cada capa en el paso adelante y otra vez en el atrás: 3Ψ en total, **1,5 veces** más. A cambio de una comunicación mayor, la memoria cae casi N veces. Por eso ZeRO-3 pide una red buena y buena superposición: si se piden los pesos de la capa siguiente mientras se calcula la actual, el costo se esconde.

La implementación nativa de PyTorch se llama **FSDP** (*Fully Sharded Data Parallel*, paralelismo de datos totalmente repartido; Zhao y otros, 2023) y es, en esencia, ZeRO-3; DeepSpeed es la biblioteca de Microsoft donde nació ZeRO. El laboratorio calcula la memoria de cada estrategia.

> **Laboratorio interactivo: Calculadora de memoria: elige el tamaño del modelo, la precisión y la estrategia, y mira cuántas GPU hacen falta**
>
> Con 7.000 millones de parámetros, precisión mixta y ZeRO-3 en 8 GPU, cada una guarda 14 GB de estado (112 GB entre 8). Cambia la estrategia a «Datos»: 112 GB por GPU, no cabe en 80. Sube el modelo a 70.000 millones y busca qué combinación cabe: ¿bastan los ZeRO solos, o hay que sumar tensores o pipeline? Marca el recálculo de activaciones y mira cuánto cambia el total.
>
> Bytes por parámetro: mixta 2 (pesos) + 2 (gradientes) + 12 (copia maestra FP32, momento y varianza); FP32 4 + 4 + 8; todo en 16 bits 2 + 2 + 4. Con tensores y pipeline cada GPU guarda 1/(t·p) del modelo, y ZeRO reparte lo que queda entre las N GPU de datos. 1 GB = 10⁹ B. Las activaciones las pones tú: dependen del lote, de la longitud de la secuencia y de la arquitectura.
>
> Se usa en la página: https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-lab-1

### Práctica (en la terminal): Calcula la memoria de entrenamiento de un modelo y comprueba los 16 bytes por parámetro

Vas a guardar un script de Python que crea con NumPy un modelo pequeño (un perceptrón de dos capas) con su estado de Adam y mide cuántos bytes ocupa cada parte, y que después calcula con la regla de ZeRO lo que pediría uno de miles de millones de parámetros, sin crearlo. No descarga nada ni toca la red. Guárdalo como `memoria.py` (el original está en `herramientas/programas/12-memoria.py`).

```
import sys
import numpy as np

# Parte 1: medir un modelo pequeño
entrada, oculta, salida = 1024, 4096, 1024
pesos16 = [np.zeros((entrada, oculta), np.float16), np.zeros((oculta, salida), np.float16)]
grads16 = [np.zeros_like(w) for w in pesos16]
maestra = [w.astype(np.float32) for w in pesos16]
momento = [np.zeros_like(m) for m in maestra]
varianza = [np.zeros_like(m) for m in maestra]
n_params = sum(w.size for w in pesos16)
total = 0
print(f"modelo pequeño: {n_params:,} parámetros")
for nombre, lista in {"pesos FP16": pesos16, "gradientes FP16": grads16, "copia maestra FP32": maestra,
                      "momento de Adam FP32": momento, "varianza de Adam FP32": varianza}.items():
    b = sum(a.nbytes for a in lista)
    total += b
    print(f"  {nombre:<24} {b / 1e6:8.2f} MB  ({b / n_params:.0f} B por parámetro)")
print(f"  {'total':<24} {total / 1e6:8.2f} MB  ({total / n_params:.0f} B por parámetro)")

# Parte 2: calcular uno grande
mil_millones = float(sys.argv[1]) if len(sys.argv) > 1 else 7.0
gpus = int(sys.argv[2]) if len(sys.argv) > 2 else 8
psi, A100 = mil_millones * 1e9, 80e9
print(f"\n{mil_millones:g} mil millones de parámetros en {gpus} GPU (sin activaciones):")
for nombre, b in {"datos (todo replicado)": 16 * psi,
                  "ZeRO-1": 4 * psi + 12 * psi / gpus,
                  "ZeRO-2": 2 * psi + 14 * psi / gpus,
                  "ZeRO-3 / FSDP": 16 * psi / gpus}.items():
    print(f"  {nombre:<24} {b / 1e9:8.2f} GB por GPU   {'cabe' if b <= A100 else 'NO cabe'} en 80 GB")
```

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1
pip install numpy
python memoria.py 7 8
python memoria.py 70 64

# macOS y Linux
python3 -m venv venv
source venv/bin/activate
pip install numpy
python3 memoria.py 7 8
python3 memoria.py 70 64
```

Si ya tienes PyTorch (capítulo 10 de Aprendizaje profundo), el mismo conteo de parámetros de cualquier modelo es `sum(p.numel() for p in modelo.parameters())`.

**Qué observar:** que cada parte mide exactamente los bytes por parámetro del capítulo (2, 2, 4, 4 y 4: 16 en total), y que con 7 mil millones en 8 GPU la estrategia de datos pide 112 GB por GPU y no cabe, mientras ZeRO-3 pide 14 GB. Con 70 mil millones en 64 GPU solo ZeRO-3 cabe en 80 GB (17,5 GB): ZeRO-1 y ZeRO-2 todavía piden cientos de gigabytes porque los pesos siguen replicados. El script no cuenta activaciones, así que lo que dice «cabe» es una condición necesaria, no suficiente.

## Precisión mixta, recálculo de activaciones y *FlashAttention*

Hasta aquí repartimos el estado. Quedan tres técnicas que lo reducen o lo aceleran sin repartirlo.

**Precisión mixta** (*mixed precision*; Micikevicius y otros, 2018). Los números de 16 bits ocupan la mitad y las GPU los multiplican mucho más rápido: la A100 da 312 TFLOP/s en FP16 con núcleos tensoriales frente a 19,5 TFLOP/s en FP32, **16 veces más**. Pero con 16 bits la actualización de los pesos pierde precisión: un cambio pequeño en un peso grande se redondea a cero. La receta es conservar una **copia maestra en 32 bits** de los pesos, actualizar esa copia con Adam y redondearla a 16 bits para el siguiente paso adelante. Además, el formato FP16 tiene poco rango: gradientes muy pequeños se vuelven cero (*underflow*), y se evita multiplicando la pérdida por un factor grande antes del paso atrás (**escalado de la pérdida**, *loss scaling*) y dividiendo los gradientes después. El formato **BF16** (*brain floating point*, de 16 bits) conserva los 8 bits de exponente del FP32, con menos mantisa: tiene el mismo rango y casi nunca necesita escalado, y las A100 le dan el mismo pico de 312 TFLOP/s que a FP16. Importante: la precisión mixta **no reduce los 16 bytes por parámetro** (la copia maestra los mantiene); reduce las activaciones, el ancho de banda y el tiempo.

**Recálculo de activaciones** (*activation recomputation* o *checkpointing*; Chen y otros, 2016). En lugar de guardar todas las activaciones del paso adelante, se guardan solo las de la entrada de algunas capas y el resto se **recalcula** durante el paso atrás. Chen y otros muestran que con O(√n) memoria se entrena una red de n capas con el costo de un paso adelante extra por lote: alrededor de un tercio más de cálculo (el adelante repetido es 1 de las 3 unidades de un adelante más un atrás) a cambio de borrar casi todo el bloque de activaciones. En el ejemplo de la sección 1, guardar solo la entrada de cada capa ocupa 2·s·b·h = 16,8 MB por capa, **0,54 GB** en las 32 capas, en lugar de 30,6 GB.

> **En la práctica.** **FlashAttention: la atención sin la matriz de s × s.** La atención calcula, para cada par de tokens, una puntuación: una matriz de s × s por cabeza. Con la implementación directa se escribe y se vuelve a leer de la memoria de la GPU, que es lenta, varias veces: el cuello de botella no son las cuentas sino los accesos a memoria, el mismo problema del *roofline* del [capítulo 3](https://aaramirez.github.io/computacion-paralela/03-memoria-y-localidad.html). *FlashAttention* (Dao y otros, 2022) calcula la atención **exacta** por bloques (*tiling*, el mismo del [capítulo 10](https://aaramirez.github.io/computacion-paralela/10-multiplicacion-de-matrices.html)) que caben en la memoria compartida de cada multiprocesador (SRAM, *Static Random-Access Memory*, memoria estática de acceso aleatorio; 19 TB/s en la A100 frente a 1,5 TB/s de la HBM, según el artículo), sin escribir nunca la matriz completa. Con eso la memoria de la atención pasa de crecer con s² a crecer linealmente con s, y el artículo reporta una atención de GPT-2 (*Generative Pre-trained Transformer 2*, un modelo de lenguaje de OpenAI) hasta 7,6 veces más rápida y un entrenamiento de GPT-2 con secuencias de 1.000 tokens 3 veces más rápido. En el ejemplo de la sección 1 quita el término 5·a·s/h: las activaciones bajan de 30,6 a unos 9,1 GB. No cambia el resultado y es hoy la forma estándar de calcular atención.

Las tres técnicas se combinan casi siempre: precisión mixta por velocidad, FlashAttention porque es gratis y el recálculo cuando las activaciones todavía no caben.

## La red entre GPU: NVLink, InfiniBand y NCCL

Todo el capítulo depende de cuán rápido hablan las GPU, y una A100 en un clúster tiene al menos tres canales distintos:

- **NVLink y NVSwitch**: la red dentro del nodo. Según la hoja de datos, una A100 SXM tiene **600 GB/s** de NVLink (NVIDIA suma los dos sentidos: son 300 por sentido), y el NVSwitch deja que todas las GPU de un nodo de 8 hablen entre sí a esa velocidad.
- **PCIe** (*PCI Express*): el bus que une la GPU con el procesador y con las tarjetas de red. PCIe Gen4 da 64 GB/s según la misma hoja (también sumando los dos sentidos), casi 10 veces menos que NVLink.
- **InfiniBand**: la red entre nodos. En el clúster Selene de NVIDIA, que describe el artículo de Megatron-LM, cada nodo de 8 GPU A100 tiene ocho tarjetas InfiniBand HDR (*High Data Rate*) de 200 Gb/s, es decir 25 GB/s cada una, y los nodos se unen con una red de conmutadores en tres niveles.

Esa diferencia, de **un orden de magnitud**, decide el diseño. Con el modelo α-β del [capítulo 11](https://aaramirez.github.io/computacion-paralela/11-mpi.html): el allreduce de gradientes de 14 GB (7.000 millones de parámetros en 16 bits) en un nodo cuesta, como cota, 82 ms; si tuviera que pasar por enlaces de 25 GB/s serían 0,98 s. Los patrones de comunicación se colocan donde la red los aguanta: el paralelismo de tensores, que hace un allreduce por capa, dentro del nodo; el *pipeline*, que manda activaciones una vez por etapa, y los datos, con un allreduce por paso, entre nodos.

Quien ejecuta las colectivas entre GPU es **NCCL** (*NVIDIA Collective Communications Library*, que se pronuncia «nickel»). Ofrece *AllReduce*, *Broadcast*, *Reduce*, *AllGather*, *ReduceScatter* y envíos punto a punto sobre PCIe, NVLink, InfiniBand y conexiones IP (*Internet Protocol*, protocolo de internet), entre GPU del mismo nodo o de varios. Detecta la topología, arma anillos y árboles que la aprovechan y elige el algoritmo según el tamaño del mensaje: la variable `NCCL_ALGO` permite forzar *Ring* o *Tree*, y por omisión NCCL decide con la topología. Es el mismo problema de elegir entre anillo y árbol del capítulo 11, resuelto en una biblioteca. Cada colectiva se ejecuta como un solo *kernel* de la GPU que hace a la vez la comunicación y la suma, y los *frameworks* (PyTorch y JAX, la biblioteca de Google para cálculo numérico) la llaman por debajo de `DistributedDataParallel` o FSDP.

## Paralelismo 3D: cómo se combinan en un clúster real

Los modelos más grandes usan las tres formas a la vez: **paralelismo 3D**. Las tres dimensiones multiplican el número de GPU: t (tensores) × p (etapas de *pipeline*) × d (réplicas de datos). La receta, de Narayanan y otros (2021), sigue la jerarquía de la red:

1. **t** igual al número de GPU de un nodo (8): los allreduce por capa viajan por NVLink.
2. **p** lo bastante grande para que cada etapa quepa en memoria: las activaciones entre etapas cruzan InfiniBand, que las tolera.
3. **d** con todo el resto de las GPU, para multiplicar el tamaño del lote: un allreduce por paso, que se puede esconder detrás del paso atrás. A esta dimensión se le puede sumar ZeRO.

*Diagrama: **Paralelismo 3D de un modelo de 70.000 millones de parámetros en 64 GPU.** Ocho nodos de 8 GPU en una cuadrícula de 2 filas por 4 columnas. Cada nodo es un grupo de paralelismo de tensores de 8 (por NVLink). Las 4 columnas son las etapas del *pipeline*; las flechas moradas llevan las activaciones de una etapa a la siguiente. Las 2 filas son las réplicas de datos; las flechas naranjas punteadas son el allreduce de gradientes entre las dos réplicas de cada etapa. Abajo, la cuenta: 70.000 M × 16 B = 1.120 GB, repartidos entre los 32 GPU de una réplica, son 35 GB por GPU.* ([ver el diagrama](https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html#12-diagrama-7))

Un ejemplo con números del curso: un modelo de 70.000 millones de parámetros en 64 GPU, con t = 8, p = 4 y d = 2 (8 × 4 × 2 = 64). Los 1.120 GB del estado se reparten entre las 32 GPU de una réplica: **35 GB por GPU**, antes de las activaciones. Cabe holgadamente en 80 GB. Los 8 nodos usan NVLink dentro de cada nodo y InfiniBand entre ellos. Si además se usa ZeRO-1 en la dimensión de datos, ese estado se parte otra vez entre las 2 réplicas.

El caso más grande que publicaron Narayanan y otros es un modelo de **un billón de parámetros** (1.008 mil millones, según su tabla) entrenado en **3.072 GPU A100** con t = 8 y p = 64, es decir d = 3.072 / (8 × 64) = 6. Cada GPU sostuvo 163 TFLOP/s, el 52 % de su pico teórico de 312, y todo el sistema 502 PFLOP/s (miles de billones de FLOP por segundo, *peta*FLOP/s). El modelo de 76.000 millones de la misma tabla, en 1.024 GPU, sostuvo el 45 %: la eficiencia sube porque hay más cálculo por byte comunicado cuanto más grande es el modelo, el mismo argumento de perímetro y área del filtro del [capítulo 11](https://aaramirez.github.io/computacion-paralela/11-mpi.html). El resto se va en la burbuja, la comunicación, el recálculo y las operaciones que no son multiplicaciones de matrices. Y con miles de GPU las fallas dejan de ser raras: el entrenamiento guarda puntos de control y se reinicia desde el último, y entra en juego lo que estudia Sistemas distribuidos en su [capítulo de modelos de sistema y fallas](https://aaramirez.github.io/sistemas-distribuidos/02-modelos-de-sistema-y-fallas.html).

> **En la práctica.** **Con qué se hace hoy.** Con PyTorch se usa `DistributedDataParallel` para datos y FSDP para el reparto tipo ZeRO-3, sobre NCCL. DeepSpeed ofrece ZeRO-1, -2 y -3 y Megatron-LM, el paralelismo de tensores y de *pipeline* y su combinación; muchos entrenamientos reales usan las dos juntas. Para modelos pequeños, la regla es empezar por el paralelismo de datos y subir de nivel solo cuando el modelo o las activaciones no caben, porque cada nivel agrega comunicación y complejidad.

## La idea clave

Entrenar con Adam y precisión mixta pide **16 bytes por parámetro** (2 de pesos, 2 de gradientes y 12 del optimizador) más las activaciones: 112 GB para 7.000 millones de parámetros, que no caben en una A100 de 80 GB. El **paralelismo de datos** replica el modelo y promedia los gradientes con un allreduce; resuelve el tiempo, no la memoria. El de **tensores** parte cada multiplicación de matrices (A por columnas, B por filas) y exige allreduce en cada capa (dos en el paso adelante y dos en el atrás): va dentro del nodo, sobre NVLink. El de ***pipeline*** parte por capas y paga una burbuja de (p − 1)/(m + p − 1): 27,3 % con 4 etapas y 8 microlotes. **ZeRO** y **FSDP** reparten el estado: con ZeRO-3, 7.000 millones en 8 GPU son 14 GB por GPU, a cambio de 1,5 veces más comunicación. La precisión mixta, el recálculo y *FlashAttention* reducen activaciones y tiempo, y el **paralelismo 3D** combina todo siguiendo la red: NVLink 12 veces más rápido que InfiniBand. Entrenar a escala es repartir pesos, datos y estado del optimizador para que ninguna GPU espere a otra.

## Pruébate

### Pruébate

- **¿Cuántos bytes por parámetro pide entrenar con Adam y precisión mixta, y qué contiene cada parte?**
  Respuesta: 16: 2 de pesos FP16, 2 de gradientes FP16 y 12 del optimizador en FP32 (4 de copia maestra de los pesos, 4 del momento y 4 de la varianza), sin contar activaciones.
- **¿Cuánta memoria de estado piden 7.000 millones de parámetros y por qué no caben en una A100 de 80 GB?**
  Respuesta: 7 × 10⁹ × 16 B = 112 GB, más de los 80 GB de la GPU, sin contar las activaciones.
- **¿Por qué el paralelismo de datos no ahorra memoria? ¿Qué resuelve?**
  Respuesta: Porque cada GPU guarda una copia completa de pesos, gradientes y estado. Resuelve el tiempo: cada GPU procesa una parte del lote y un allreduce promedia los gradientes.
- **En un *pipeline* de 4 etapas con 8 microlotes, ¿cuál es la burbuja y cómo baja?**
  Respuesta: (4 − 1)/(8 + 4 − 1) = 3/11 = 27,3 %. Baja con más microlotes: con 32, 3/35 = 8,6 %.
- **¿Cuánto es la memoria por GPU de 7.000 millones de parámetros con ZeRO-3 en 8 GPU, y qué costo tiene?**
  Respuesta: 112 GB / 8 = 14 GB. Costo: 3Ψ de comunicación por paso en lugar de 2Ψ, 1,5 veces más, por el all-gather de los pesos antes de cada capa.
- **¿Por qué el paralelismo de tensores se usa dentro de un nodo y el de datos entre nodos?**
  Respuesta: El de tensores hace un allreduce por capa en el camino crítico y necesita el enlace más rápido (NVLink, 300 GB/s por sentido). El de datos hace un allreduce por paso, que se esconde detrás del paso atrás y tolera InfiniBand (25 GB/s).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el paralelismo de secuencia o de contexto y para qué sirve cuando la secuencia es muy larga?
   Pista: busca «sequence parallelism Megatron» y «ring attention».
2. ¿Qué es una mezcla de expertos (*Mixture of Experts*) y qué paralelismo de expertos requiere?
   Pista: busca «expert parallelism all-to-all».
3. ¿Qué es el tamaño crítico del lote (*critical batch size*) y por qué pasarse de él desperdicia GPU?
   Pista: busca «critical batch size gradient noise scale».
4. ¿Qué hace el desplazamiento de estado a la CPU (*Central Processing Unit*, unidad central de procesamiento) o al disco (ZeRO-Offload y ZeRO-Infinity) y qué ancho de banda lo limita?
   Pista: busca «ZeRO-Offload ZeRO-Infinity PCIe».
5. ¿Qué es la utilización de FLOP del modelo (MFU, *Model FLOPs Utilization*) y cómo se calcula?
   Pista: busca «MFU model flops utilization PaLM».

## Para saber más

### Para saber más

- [ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/abs/1910.02054) · Rajbhandari y otros (2020), con la cuenta de los 16 bytes por parámetro y las tres etapas, en inglés
- [Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM](https://arxiv.org/abs/2104.04473) · Narayanan y otros (2021): el paralelismo 3D y el entrenamiento en 3.072 GPU, en inglés
- [GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism](https://arxiv.org/abs/1811.06965) · Huang y otros (2018), el pipeline con microlotes y recálculo, en inglés
- [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135) · Dao y otros (2022), en inglés
- [Hoja de datos de la NVIDIA A100](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet-us-nvidia-1758950-r4-web.pdf) · las cifras de la GPU de referencia del capítulo, en inglés
- [Guía de NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html) · las colectivas entre GPU y la variable NCCL_ALGO, en inglés
