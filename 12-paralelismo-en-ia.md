---
titulo: "Paralelismo en el entrenamiento de modelos de IA"
curso: "Computación paralela y GPU"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/computacion-paralela/12-paralelismo-en-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
