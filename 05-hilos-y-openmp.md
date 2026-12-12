---
titulo: "Hilos y OpenMP: bifurcar y unir"
curso: "Computación paralela y GPU"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/computacion-paralela/05-hilos-y-openmp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
