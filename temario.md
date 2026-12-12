---
titulo: "Tabla de contenido"
curso: "Computación paralela y GPU"
url: https://aaramirez.github.io/computacion-paralela/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
