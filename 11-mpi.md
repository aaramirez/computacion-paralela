---
titulo: "Memoria distribuida y MPI"
curso: "Computación paralela y GPU"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/computacion-paralela/11-mpi.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
