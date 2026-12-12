---
titulo: "Coherencia de cachés y modelos de memoria"
curso: "Computación paralela y GPU"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/computacion-paralela/04-coherencia-y-consistencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
