---
titulo: "Goroutines: miles de tareas a la vez"
curso: "Go"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/go/05-goroutines.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Goroutines: miles de tareas a la vez

*El verificador de Gonzalo Zambrano revisa los cinco servicios de Tienda Ejemplo uno tras otro y tarda unos 1,55 segundos: la suma de lo que demora cada uno. Pero los cinco no dependen entre sí, y mientras el verificador espera a notificaciones, que tarda 900 ms, podría estar preguntando por todos los demás. Este capítulo enseña la herramienta con la que Go lo resuelve en una línea, la palabra `go`: qué es una goroutine, por qué cuesta tan poco, quién la reparte entre los procesadores y cómo se espera a que todas terminen. Al final el verificador tarda unos 0,9 segundos, lo que demora el más lento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/05-goroutines.html.

## Concurrencia no es paralelismo

Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, ejecuta su verificador y mira el reloj: 1,55 segundos para saber si cinco servicios están en pie. Le parece una eternidad para algo que debería ser instantáneo. El problema no es que Go sea lento: el verificador pregunta a `pedidos`, espera su respuesta, pregunta a `pagos`, espera la suya, y así hasta `notificaciones`, que tarda 900 ms. Casi todo ese tiempo el programa no hace nada: espera a la red. Este capítulo lo arregla, y para entender cómo hay que empezar por dos palabras que se confunden.

> **Imagínalo así.** Imagina un solo cocinero que prepara cinco platos. Pone el arroz a hervir y, mientras hierve, pica las verduras; mientras las verduras se sofríen, revisa el horno. Hay cinco platos **en curso** al mismo tiempo, pero él nunca hace dos cosas con las manos en el mismo instante: se turna. Eso es **concurrencia**. Ahora imagina cinco cocineros, cada uno con su plato y su fogón: cinco cosas ocurren de verdad en el mismo instante. Eso es **paralelismo**. Una cocina puede ser concurrente sin ser paralela (un cocinero que se turna) y, con cinco cocineros, ser las dos cosas.

La **concurrencia** (*concurrency*) es una forma de **estructurar** un programa: dividirlo en tareas independientes que pueden estar en curso a la vez, se turnen o no. El **paralelismo** (*parallelism*) es una forma de **ejecutarlo**: varias tareas corriendo en el mismo instante, cada una en su propio núcleo del procesador. Rob Pike, uno de los tres diseñadores de Go, lo resumió en una charla de 2012 que se volvió famosa: la concurrencia trata de *lidiar* con muchas cosas a la vez; el paralelismo, de *hacer* muchas cosas a la vez. Un programa bien estructurado de forma concurrente puede correr en un solo núcleo y funcionar; y si dispone de varios, Go reparte las tareas y, sin cambiar una línea, gana además paralelismo.

*Diagrama: **Concurrencia frente a paralelismo.** Arriba, un solo núcleo: las tareas A, B y C se turnan en el tiempo, con pedazos de cada una intercalados; las tres están en curso, pero en cada instante solo una corre. Abajo, tres núcleos: A, B y C corren en el mismo instante, cada una en el suyo. Para el verificador, que casi todo el tiempo espera la red, la concurrencia ya basta para ganar tiempo; el paralelismo ayuda a los cálculos que sí usan el procesador.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-1))

Para un programa que espera la red, como el de Gonzalo, la concurrencia ya es una ganancia enorme, porque mientras una tarea espera, otra avanza; el paralelismo no hace falta. Para un cálculo que usa el procesador sin parar, solo ayuda el paralelismo. Go ofrece las dos con la misma herramienta.

## La palabra `go`: lanzar una tarea en una línea

Para lanzar una función como tarea independiente en Go se escribe la palabra `go` delante de la llamada:

```
func main() {
	go fmt.Println("hola desde una goroutine")
	fmt.Println("hola desde main")
}
```

Una **goroutine** (*goroutine*, de *go* y *coroutine*, corrutina) es una función ejecutándose de forma concurrente con el resto del programa. La instrucción `go f(x)` hace tres cosas: evalúa los argumentos ahora, crea la goroutine para `f` y **sigue de inmediato** con la línea siguiente, sin esperar. No devuelve nada: la goroutine no tiene un valor de retorno que recoger. Cuando `f` termina, su goroutine desaparece. Si vienes de JavaScript, es como llamar a una función `async` sin `await`; en Python, se parece a lanzar una tarea con `asyncio.create_task`, sin el `async` que contagia a todo el código.

Si corres `cap05-goroutines/hola`, casi siempre ves **solo** la línea de `main`. La razón es la regla más importante de este capítulo: **cuando `main` termina, el programa termina**, y se lleva por delante a todas las goroutines que sigan vivas, hayan empezado o no. La línea de la goroutine solo sale si el planificador alcanza a ejecutarla antes de que `main` llegue al final, y eso no está garantizado: a veces sale y a veces no. Un programa cuyo resultado depende de una carrera así está mal escrito, aunque «funcione» en tu máquina.

*Diagrama: **`go` lanza y sigue; cuando `main` termina, todo termina.** Una línea de tiempo con tres carriles: `main`, la goroutine 1 y la goroutine 2. En `main`, dos instrucciones `go` lanzan las goroutines y `main` continúa sin esperar. Las goroutines trabajan en sus carriles. A la derecha, `main` llega a su última línea y el programa termina: la goroutine 2, que aún no había acabado, se corta a la mitad y su trabajo se pierde.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-2))

Las goroutines no son hilos del sistema operativo, y la diferencia es la que hace que Go pueda lanzar cien mil sin inmutarse. La siguiente sección la explica.

## Goroutines frente a hilos del sistema: memoria y costo de cambio

Un **hilo** (*thread*) del sistema operativo es una línea de ejecución que el núcleo del sistema conoce, reparte entre los procesadores y suspende o reanuda cuando le toca. Es un recurso caro: el sistema le reserva una **pila** (*stack*, la memoria donde guarda las llamadas a funciones y sus variables locales) de un tamaño fijo, del orden de 1 a 8 MB según el sistema, y cada **cambio de contexto** (*context switch*, pausar un hilo y reanudar otro) obliga a entrar al núcleo. Con un hilo por tarea, unos miles de tareas ya son un problema. Cómo se ve esto desde el sistema operativo está en [Sistemas operativos, capítulo 4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).

Una goroutine es otra cosa. Su pila **empieza muy pequeña** (unos 2 KB en Linux y macOS, que es el mínimo; desde Go 1.19 el tiempo de ejecución puede empezar con más, según el promedio de pilas que observa, con `debug.adaptivestackstart`) y **crece y se encoge sola** según lo que necesite: el compilador de Go inserta una comprobación al entrar a cada función y, si la pila no alcanza, el programa la copia a otra más grande. Y cambiar de una goroutine a otra no pide nada al núcleo: lo hace el propio programa, guardando unos pocos registros. Las preguntas frecuentes de Go (la **FAQ**, *Frequently Asked Questions*) lo resumen así: las goroutines tienen «poco costo más allá de la memoria de la pila, que es de unos pocos kilobytes».

|  | Hilo del sistema | Goroutine |
|---|---|---|
| Pila inicial | fija, de 1 a 8 MB reservados | mínimo de unos 2 KB (Linux y macOS), puede empezar con más desde Go 1.19; crece sola |
| Quién la planifica | el núcleo del sistema | el planificador de Go, dentro del programa |
| Cambiar a otra | entra al núcleo | unos pocos registros, sin entrar al núcleo |
| Cuántas caben | miles | cientos de miles, hasta millones |

*Diagrama: **El costo de una tarea: un hilo frente a una goroutine.** A la izquierda, una barra larga: la pila reservada de un hilo, de 1 a 8 MB. A la derecha, una barra mínima: una goroutine empieza con unos 2 KB y crece solo si lo necesita. Debajo, la cuenta para 100.000 tareas: unos 200 MB de pilas de goroutines frente a más de 100 GB reservados por hilos de 1 MB, que no caben. Las cifras son órdenes de magnitud, y las de las goroutines salen del código del tiempo de ejecución de Go.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-3))

En el proyecto, `cap05-goroutines/miles` lanza 100.000 goroutines que se quedan esperando y mide la memoria de pila. Hay una sorpresa honesta: en Windows cada goroutine mide **8 KB** y no 2, porque el sistema pide 4 KB más a cada pila y Go redondea a la potencia de dos siguiente (se lee en `runtime/stack.go`, en el código fuente de Go). En Linux y macOS son los 2 KB que dice la documentación. Con 8 KB, las 100.000 goroutines ocupan unos 780 MB; con 2 KB serían unos 200 MB. Con hilos, no se podrían crear.

Una advertencia: «barata» no es «gratis». Una goroutine que nadie espera y que nunca termina es una **fuga de goroutines** (*goroutine leak*), que gasta memoria hasta que el programa se cae. El capítulo 7 enseña a evitarlas con `context`.

## El planificador de Go: el modelo G, M y P

Si las goroutines no son hilos del sistema, ¿quién las ejecuta? El **planificador** (*scheduler*) del tiempo de ejecución de Go, que reparte miles de goroutines sobre unos pocos hilos. El código fuente de Go lo describe con tres letras, y conviene aprenderlas:

- **G** es una **goroutine**: la tarea, con su pila y el punto donde se quedó.
- **M** es una **máquina** (*machine*): un hilo del sistema operativo, el que de verdad ejecuta el código.
- **P** es un **procesador** (*processor*) lógico: el permiso y el contexto para ejecutar Go. Cada P tiene una **cola local** de goroutines listas para correr (hasta 256).

La regla: **una M necesita una P para ejecutar código Go**. El número de P lo fija `GOMAXPROCS`, que desde Go 1.5 (2015) vale por omisión el número de núcleos de la máquina. Desde Go 1.25 también respeta el límite de **CPU** (*Central Processing Unit*, unidad central de procesamiento: el procesador) de un contenedor en Linux, algo que importa en Kubernetes (un *orquestador de contenedores*, *container orchestrator*: el sistema que reparte y vigila contenedores); los contenedores están en [DevOps, capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html). Las G listas esperan en la cola local de una P o en una **cola global**. Cada P toma una G de su cola, la ejecuta hasta que termina, se bloquea o agota su turno, y toma la siguiente.

*Diagrama: **El modelo G, M y P.** Abajo, los núcleos del procesador. Encima, hilos del sistema (M); cada uno lleva enganchada una P (un procesador lógico) mientras ejecuta Go. Cada P tiene su cola local de goroutines (G) listas. Hay también una cola global. Una goroutine en ejecución se dibuja pegada a su M. Cuando la cola de una P se vacía, **roba** la mitad de la cola de otra P. Una goroutine que se bloquea en una llamada al sistema suelta su P para que otra M la use.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-4))

Tres comportamientos hacen que este diseño funcione tan bien:

1. **Robo de trabajo** (*work stealing*). Si la cola local de una P se vacía, esa P no se queda ociosa: mira la cola global y, si no hay nada, **roba la mitad** de la cola de otra P. Así el trabajo se reparte solo, sin que el programador pida nada.
2. **Las esperas no bloquean un procesador.** Cuando una goroutine espera la red o un canal, el planificador la aparta y corre otra en la misma P. Si una goroutine entra a una llamada al sistema que bloquea, la P se desengancha de esa M y se engancha a otra: el procesador lógico sigue trabajando.
3. **Desalojo** (*preemption*). Una goroutine no puede monopolizar un núcleo. Desde Go 1.14 (2020) el planificador puede interrumpir de forma asíncrona incluso a un bucle sin llamadas a funciones; el turno máximo ronda los 10 ms.

Este modelo se llama **M:N**: M goroutines repartidas en N hilos. El capítulo 3 de Backend y APIs lo compara con otros modelos, y el de Sistemas operativos lo mira desde el núcleo.

> **Laboratorio interactivo: Planificador animado: lanza 10, 1000 o 100.000 goroutines y mira cómo se reparten entre los procesadores**
>
> Elige cuántas goroutines lanzar y cuántos procesadores (P) tiene el programa, y pulsa Iniciar. Todas nacen en la cola local de la P 0, como cuando una sola goroutine lanza las demás; las otras P empiezan vacías y **roban** la mitad de la cola de quien tenga más. Cada goroutine dura 1 ms de tiempo simulado. Mira cómo se reparte la cola, cuánto tarda con 1, 2, 4 u 8 procesadores y cuánta memoria de pilas ocuparían las goroutines frente a los hilos. Es una simulación: ilustra el reparto, no mide tiempos reales.
>
> Se usa en la página: https://aaramirez.github.io/go/05-goroutines.html#05-lab-1

La mejor manera de sentir el planificador es mirar sus números sin tocarlo. `cap05-goroutines/paralelo` reparte el mismo cálculo entre 8 goroutines y deja elegir con `-p` cuántos procesadores puede usar Go:

### Práctica (en la terminal): Concurrencia con un procesador y paralelismo con varios

Necesitas Go 1.25 o más nuevo y el proyecto `verificador-go` (el que descomprimiste en el capítulo 1; si no lo tienes, [verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip)). Desde la carpeta `verificador-go`:

```
go run ./cap05-goroutines/paralelo -p 1
go run ./cap05-goroutines/paralelo -p 4
go run ./cap05-goroutines/paralelo
go run ./cap05-goroutines/miles -n 1000
go run ./cap05-goroutines/miles
```

1. Corre las tres primeras líneas, una por una, y anota los milisegundos de cada una. El programa hace el mismo cálculo; solo cambia cuántos procesadores puede usar.
2. Corre `miles -n 1000` y mira «por goroutine».
3. Corre `miles` sin argumentos (100.000 goroutines) y compara el tiempo en lanzarlas y la memoria.

**Qué observar:** con `-p 1` las 8 tareas se turnan en un solo procesador (concurrencia sin paralelismo); con `-p 4` tardan de 2 a 3 veces menos y sin argumentos usan todos los núcleos. En una máquina de 8 núcleos lógicos salieron unos 1.435 ms, 456 ms y 340 ms (otra corrida, 1.017, 447 y 233 ms): los tuyos serán otros, pero con todos los núcleos tarda varias veces menos que con uno, sin llegar a 8 veces menos, porque los núcleos lógicos comparten recursos del procesador y hay otros programas corriendo. En `miles`, cada goroutine mide unos 8 KB en Windows y unos 2 KB en Linux y macOS; lanzar 100.000 tarda una fracción de segundo.

## Esperar a que terminen: `sync.WaitGroup`

Volvamos al problema del programa que termina antes que sus goroutines. Hace falta una forma de decirle a `main`: «espera a que acaben las cinco». Es lo que hace `sync.WaitGroup`, de la biblioteca estándar. Un **WaitGroup** (*grupo de espera*) es un **contador** con tres operaciones: `Add(n)` suma `n` tareas pendientes, `Done()` resta una, y `Wait()` bloquea a quien la llama hasta que el contador llega a cero.

```
var wg sync.WaitGroup
for nombre, demora := range demoras {
	wg.Add(1) // se cuenta ANTES de lanzar la goroutine
	go func() {
		defer wg.Done() // al terminar, descuenta uno
		time.Sleep(demora)
		fmt.Printf("%-15s listo a los %4d ms\n", nombre, time.Since(inicio).Milliseconds())
	}()
}
wg.Wait() // espera a que el contador llegue a cero
```

Tres detalles que ahorran errores. Primero, `Add` va **antes** del `go`, no dentro de la goroutine: si fuera dentro, `Wait` podría ejecutarse antes de que alguien sumara y volver de inmediato (desde Go 1.25, `go vet`, la herramienta de Go que revisa el código en busca de errores típicos y que se explica en el capítulo 9, avisa de este error). Segundo, `Done` va con `defer`, que garantiza que se llame aunque la función termine por una salida temprana (el capítulo 3 explica `defer`). Tercero, un `WaitGroup` no se copia después de usarlo: se pasa por puntero.

La goroutine de arriba usa las variables `nombre` y `demora` del `for` sin pasárselas como argumentos. Antes de Go 1.22 eso era un error clásico: todas las goroutines veían la **misma** variable y casi todas imprimían el último valor. Desde Go 1.22 (2024) cada vuelta del `for` crea variables nuevas, y el código de arriba es correcto. Si lees código antiguo con `nombre := nombre` al principio del cuerpo, es esa vieja protección.

Como el patrón de sumar, lanzar y restar es tan común, Go 1.25 (2025) agregó `WaitGroup.Go`, que lo hace todo en una llamada:

```
var wg sync.WaitGroup
for _, s := range lista {
	wg.Go(func() { // Add(1), lanzar y Done() al terminar
		revisar(s)
	})
}
wg.Wait()
```

*Diagrama: **El contador de `WaitGroup`.** A la izquierda, `main`: `Add(1)` cinco veces deja el contador en 5 y lanza cinco goroutines; luego llama a `Wait()` y se bloquea. En el centro, las cinco goroutines trabajan y cada una llama a `Done()` al terminar, y el contador baja 4, 3, 2, 1, 0. A la derecha, cuando llega a 0, `Wait()` regresa y `main` continúa. En una nota: si falta un `Done`, el contador nunca llega a 0 y `main` queda bloqueado para siempre.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-5))

`cap05-goroutines/espera` usa ese patrón con cinco «trabajos» que solo duermen lo que demora cada servicio. Las goroutines terminan en el orden de sus demoras, no en el orden en que se lanzaron:

```
inventario      listo a los   80 ms
pedidos         listo a los  120 ms
envios          listo a los  200 ms
pagos           listo a los  250 ms
notificaciones  listo a los  900 ms
todos listos: 902 ms
```

### Práctica (en la terminal): Lanza goroutines y espéralas

Desde la carpeta `verificador-go`. No necesitas el simulador.

```
go run ./cap05-goroutines/hola
go run ./cap05-goroutines/espera
```

1. Corre `hola` varias veces seguidas. Cuenta cuántas veces sale la línea de la goroutine.
2. Corre `espera` y compara su salida con la de arriba. Córrelo otra vez.
3. Abre `cap05-goroutines/espera/main.go`, pon en comentario la línea `wg.Wait()` y corre de nuevo.
4. Vuelve a dejar `wg.Wait()` y cambia `wg.Add(1)` por `wg.Add(2)`. Corre otra vez.

**Qué observar:** en `hola`, la línea de la goroutine casi nunca sale, porque `main` termina primero. En `espera` las líneas salen en el orden de las demoras (80, 120, 200, 250 y 900 ms) y el total es el de la más lenta, unos 900 ms (no 1.550). Sin `wg.Wait()`, el programa imprime «todos listos: 0 ms» y termina sin que ninguna goroutine alcance a hablar. Con `Add(2)` salen las cinco líneas, pero el contador nunca llega a cero y Go detiene el programa con `fatal error: all goroutines are asleep - deadlock!`: es un bloqueo mutuo, tema del capítulo siguiente.

## El verificador de servicios, ahora concurrente

Ya hay todo lo necesario. Las dos versiones del verificador usan el mismo paquete `servicios` (`Leer` y `Verificar`); lo único que cambia es el bucle. La secuencial, `cap05-goroutines/secuencial`, es la que Gonzalo tiene ahora:

```
for _, s := range lista {
	r := servicios.Verificar(context.Background(), cliente, s) // espera la respuesta antes de pasar al siguiente
	fmt.Println(r)
}
```

La concurrente, `cap05-goroutines/concurrente`, lanza una goroutine por servicio y las espera:

```
resultados := make([]servicios.Resultado, len(lista)) // un lugar por servicio: cada goroutine escribe solo el suyo
var wg sync.WaitGroup
for i, s := range lista {
	wg.Go(func() {
		resultados[i] = servicios.Verificar(context.Background(), cliente, s)
	})
}
wg.Wait()

for _, r := range resultados { // en el orden de la lista, no en el de llegada
	fmt.Println(r)
}
```

Hay una decisión de diseño escondida. Las goroutines no pueden devolver un valor, así que cada una **deja su resultado en un lugar propio**: la posición `i` de una slice (*slice*, la porción de un arreglo que vimos en el capítulo 2) que se creó antes con el tamaño justo. Como cada goroutine escribe en una posición distinta, ninguna pisa a otra, y el bucle final imprime en el orden de la lista. Lo que **no** se puede hacer es que las goroutines hagan `resultados = append(resultados, r)` todas a la vez: dos `append` simultáneos sobre la misma slice se pisan. Eso es una **carrera de datos** (*data race*), y el capítulo 7 la enseña a detectar. El capítulo siguiente muestra la solución más idiomática de Go: que las goroutines *envíen* sus resultados por un canal.

El resultado, con el simulador corriendo en otra terminal:

```
pedidos         200     125 ms
pagos           200     255 ms
inventario      200      85 ms
envios          503     206 ms
notificaciones  200     905 ms
total: 0.90 s
```

Los cinco servicios se revisan a la vez, y el total es el del más lento, `notificaciones`. Las milésimas varían de una corrida a otra; el orden de la lista y los 503 de `envios` no. Observa que `envios` respondió **503**: el verificador no lo trata como un error de red, porque el servicio sí contestó. Ese `Err` nulo y `Estado` 503 es lo que `Resultado.OK()` distingue.

*Diagrama: **El verificador secuencial frente al concurrente.** Dos líneas de tiempo con el mismo eje, de 0 a 1.550 ms. Arriba, secuencial: las cinco barras una tras otra (pedidos 120 ms, pagos 250, inventario 80, envios 200 y notificaciones 900), con un total de unos 1,55 s. Abajo, concurrente: las cinco barras empiezan en 0 y la más larga, notificaciones, marca el final: unos 0,9 s. La barra de envios está marcada, porque respondió 503.* ([ver el diagrama](https://aaramirez.github.io/go/05-goroutines.html#05-diagrama-6))

> **Laboratorio interactivo: El verificador secuencial frente al concurrente: el mismo número de servicios, el tiempo total de cada uno**
>
> Elige cuántos servicios revisar (del 1 al 5, en el orden de la lista) y cuántas copias de la lista, y pulsa Ejecutar. Dos líneas de tiempo avanzan a la vez: arriba el verificador secuencial, abajo el concurrente, con las demoras reales de cada servicio. Al final mira el total de cada uno. Con los cinco servicios y una copia salen unos 1,55 s frente a unos 0,9 s, las cifras medidas en la terminal. Prueba con solo `pedidos` y con los cinco, y mira cuándo la ganancia es mayor.
>
> Se usa en la página: https://aaramirez.github.io/go/05-goroutines.html#05-lab-2

### Práctica (en la terminal): Secuencial frente a concurrente, con el simulador

Necesitas **dos terminales** abiertas en la carpeta `verificador-go`. En la primera, deja corriendo el simulador (se detiene con Ctrl+C):

```
go run ./cmd/simulador
```

En la segunda, corre las dos versiones:

```
go run ./cap05-goroutines/secuencial
go run ./cap05-goroutines/concurrente
```

1. Corre `secuencial` y anota el total y el orden de las líneas.
2. Corre `concurrente` y anota lo mismo.
3. Abre `cap05-goroutines/concurrente/main.go` y reemplaza el bloque `wg.Go(func() { … })` por la línea que tiene dentro, la que asigna `resultados[i]`, sin `wg.Go`. Corre otra vez y compara con el primer total.
4. Detén el simulador con Ctrl+C en la primera terminal y corre `concurrente` una vez más.

**Qué observar:** `secuencial` tarda unos 1,56 s, la suma de las demoras; `concurrente`, unos 0,90 s, la del servicio más lento. El orden de las líneas es el de `servicios.txt` en las dos versiones y `envios` responde 503 en ambas. Al quitar la concurrencia, el total vuelve a ser el de la suma (unos 1,57 s). Sin el simulador, las cinco líneas dicen `error` con un mensaje de conexión rechazada: es el error de red del capítulo 3, y tarda milisegundos en vez de segundos.

## Cómo se compara con el bucle de eventos, los hilos y los actores

Go no inventó la idea de hacer varias cosas a la vez. Lo que ofrece es un punto distinto en el mapa:

- **Bucle de eventos** (*event loop*; JavaScript, `asyncio` de Python): un solo hilo y una cola de eventos. Las funciones nunca se interrumpen entre sí, así que no hacen falta candados; pero una función larga congela todo, y para esperar hay que marcar el código con `async` y `await`. El de JavaScript está en [JavaScript, capítulo 6](https://aaramirez.github.io/javascript/06-event-loop.html). En Go, el código **parece secuencial**: no hay `async` ni `await`, solo funciones que se bloquean, y el planificador se encarga de que bloquear una no detenga a las demás.
- **Hilos del sistema** (Java clásico, C++): un hilo por tarea, con memoria compartida y candados. Cada hilo cuesta de 1 a 8 MB de pila, y repartir miles se vuelve imposible. Las goroutines dan el mismo estilo de «una tarea por cosa» a una fracción del costo.
- **Actores** (Erlang, Akka): procesos con su propio estado que solo se comunican por mensajes a un buzón. Es la idea más cercana a los canales de Go, con una diferencia: en Go el canal es un objeto aparte, que se pasa de una goroutine a otra, y no el buzón de una en particular.

Los tres, con más modelos y una tabla comparativa, están en [Backend y APIs, capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html); los de lenguajes en general, en [Lenguajes de programación, capítulo 13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html). Y los problemas de los candados y la memoria compartida (carreras, interbloqueos) los vuelve a mirar Sistemas operativos en [su capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html).

> **En la práctica.** Cuando escribes un servidor con `net/http`, no lanzas ninguna goroutine tú: la biblioteca estándar crea una por cada conexión que llega y llama a tu manejador dentro de ella. Así, un servidor Go corriente atiende miles de clientes a la vez con un código que parece el de un programa de una sola tarea, y por eso Go se volvió el lenguaje de muchos servicios de red. Lo dice la documentación de `http.Server.Serve`: «crea una nueva goroutine de servicio para cada conexión». El capítulo 10 construye uno con el verificador de Gonzalo.

## Lo que te llevas

**Lanzar una goroutine por tarea independiente y esperar a todas con un `WaitGroup`.** El problema era el tiempo del verificador de Gonzalo: 1,55 segundos porque preguntaba a un servicio por vez y casi todo el tiempo esperaba la red. La solución es la concurrencia: la palabra `go` lanza cada revisión como una **goroutine**, una tarea que arranca con unos pocos kilobytes y cuyo cambio de turno hace el propio programa. El **planificador** de Go (el modelo G, M y P) las reparte sobre unos pocos hilos del sistema, tantos como núcleos puedan trabajar a la vez, y las vuelve a repartir si a un procesador se le acaba el trabajo. Como `main` no espera a nadie, un **`sync.WaitGroup`** (o `wg.Go`, desde Go 1.25) cuenta las tareas y bloquea hasta que terminan; cada goroutine deja su resultado en su propio lugar. El tiempo baja a unos 0,9 segundos, lo que tarda el servicio más lento. Queda una pregunta: ¿cómo envía una goroutine su resultado a otra sin pisarse? Con canales, el tema del capítulo [06 Canales y select](https://aaramirez.github.io/go/06-canales-y-select.html).

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre concurrencia y paralelismo?**
  Respuesta: La concurrencia es estructurar un programa en tareas independientes que pueden estar en curso a la vez, aunque se turnen en un solo núcleo. El paralelismo es ejecutar varias a la vez en el mismo instante, en núcleos distintos. Go ofrece las dos con la misma herramienta.
- **¿Qué pasa con las goroutines que siguen vivas cuando `main` termina?**
  Respuesta: Se terminan con el programa, sin avisar y a la mitad de lo que hacían. Por eso `main` tiene que esperar a las que le importan, por ejemplo con un `WaitGroup`.
- **¿Por qué se pueden lanzar cientos de miles de goroutines y no de hilos del sistema?**
  Respuesta: Una goroutine empieza con una pila de unos 2 KB que crece sola y se cambia sin entrar al núcleo; un hilo reserva de 1 a 8 MB de pila fija. Con 100.000 tareas, 200 MB de pilas caben; más de 100 GB, no.
- **¿Qué significan G, M y P?**
  Respuesta: G es una goroutine, M es un hilo del sistema (máquina) y P es un procesador lógico, el permiso para ejecutar código Go, con su cola local de goroutines. Una M necesita una P para ejecutar Go; hay tantas P como indique `GOMAXPROCS`, por omisión el número de núcleos.
- **¿Qué hace una P cuando su cola local queda vacía?**
  Respuesta: Mira la cola global y, si no hay nada, roba la mitad de la cola de otra P (robo de trabajo), para no quedarse ociosa.
- **¿Por qué `wg.Add(1)` va antes de `go` y no dentro de la goroutine?**
  Respuesta: Si fuera dentro, `wg.Wait()` podría ejecutarse antes de que la goroutine alcance a sumar, ver el contador en cero y volver sin esperarla. Sumar antes de lanzar garantiza que `Wait` ya la cuente.
- **¿Por qué cada goroutine del verificador escribe en `resultados[i]` en lugar de usar `append`?**
  Respuesta: Porque cada una escribe en una posición distinta, sin pisarse, y el orden final es el de la lista. Dos `append` simultáneos sobre la misma slice sí se pisan: es una carrera de datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo decide una P a quién robarle trabajo y por qué roba la mitad de la cola y no una sola goroutine?
   Pista: lee la función `runqsteal` y sus comentarios en `runtime/proc.go`.
2. Una goroutine empieza con 2 KB de pila y puede crecer: ¿cómo copia Go una pila a otra más grande sin romper los punteros?
   Pista: busca «Go contiguous stacks copying» y el diseño de las pilas contiguas.
3. ¿Para qué sirve `runtime.Gosched()` y cuándo tendría sentido llamarlo?
   Pista: lee su entrada en la documentación del paquete `runtime`.
4. ¿Qué hace la variable `GODEBUG=containermaxprocs=0` y cuándo querrías usarla?
   Pista: busca `containermaxprocs` en la página «Go, Backwards Compatibility, and GODEBUG» de go.dev.
5. ¿Qué es la herramienta `go tool trace` y qué muestra sobre el reparto de goroutines?
   Pista: busca «go tool trace» en la documentación del paquete `runtime/trace`.

## Para saber más

### Para saber más

- [Concurrency is not parallelism](https://go.dev/blog/waza-talk) · el artículo del blog de Go sobre la charla de Rob Pike (2012), con enlaces a las diapositivas, en inglés
- [Effective Go: Concurrency](https://go.dev/doc/effective_go#concurrency) · la guía oficial sobre goroutines y canales, en inglés
- [Preguntas frecuentes de Go: goroutines](https://go.dev/doc/faq#goroutines) · por qué las goroutines son baratas y por qué no se llaman hilos, en inglés
- [Notas de Go 1.25](https://go.dev/doc/go1.25) · WaitGroup.Go y el GOMAXPROCS que respeta los contenedores, en inglés
- [El paquete sync](https://pkg.go.dev/sync#WaitGroup) · la documentación de WaitGroup, en inglés
- [El planificador de Go en el código fuente](https://github.com/golang/go/blob/master/src/runtime/HACKING.md) · la guía para quien lee el tiempo de ejecución de Go y define G, M y P, en inglés
