---
titulo: "La GPU por dentro"
curso: "Computación paralela y GPU"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/computacion-paralela/08-gpu-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
