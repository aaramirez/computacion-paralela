---
titulo: "Programar la GPU: CUDA y WebGPU"
curso: "Computación paralela y GPU"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/computacion-paralela/09-cuda-y-webgpu.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
