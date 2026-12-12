---
titulo: "Canales y select"
curso: "Go"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/go/06-canales-y-select.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Canales y select

*El verificador concurrente de Gonzalo Zambrano funciona, pero tiene un truco: cada goroutine escribe su resultado en un lugar de una slice y `main` espera con un `WaitGroup`. Es suficiente para esperar a todos, pero no para hacer cosas más finas: mostrar cada resultado apenas llega, quedarse con el primero que responda, dejar de esperar a los 500 ms o limitar cuántas revisiones corren a la vez. Para eso Go tiene una pieza propia, el canal, y una instrucción para esperar varios a la vez, `select`. Este capítulo enseña las dos, el error que las acompaña (el bloqueo mutuo) y los tres patrones con los que se arma casi cualquier programa concurrente en Go.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/06-canales-y-select.html.

## El canal: enviar `<-` y recibir

En el capítulo anterior, las cinco goroutines del verificador dejaban cada una su resultado en su propio lugar de una slice, y `main` los leía al final. Funciona, pero es una conversación torpe: `main` no sabe cuándo está listo cada resultado hasta que todos lo están. Lo natural sería que cada goroutine **entregara** su resultado a quien lo espera, apenas lo tenga. Go tiene una pieza hecha para eso.

> **Imagínalo así.** Piensa en la ventanilla de una tienda de barrio por la que la dueña pasa los pedidos al repartidor. Entre los dos hay un mostrador: ella pone el pedido en el mostrador y el repartidor lo toma. Ninguno entra a la zona del otro ni toca sus cosas; solo comparten ese lugar de paso. Si el repartidor llega y el mostrador está vacío, espera. Si la dueña tiene un pedido y el mostrador está ocupado, espera. Ese mostrador es el **canal**.

Un **canal** (*channel*) es un conducto tipado por el que una goroutine **envía** valores y otra los **recibe**. Se crea con `make`, y el tipo dice qué valores lleva:

```
canal := make(chan servicios.Resultado) // un canal de Resultado
canal <- r                              // enviar: el valor r entra al canal
r := <-canal                            // recibir: sale un valor del canal
```

La flecha `<-` apunta hacia donde va el valor. Enviar y recibir **bloquean**: la goroutine que envía espera hasta que el valor pueda entregarse, y la que recibe espera hasta que haya un valor. Esa espera es lo que sincroniza a las dos sin candados ni contadores. Un canal también es un valor de primera clase: se guarda en una variable, se pasa a una función, se devuelve.

Se puede restringir un canal a un solo sentido en el tipo, para que el compilador compruebe que cada extremo hace lo suyo: `chan<- T` solo envía y `<-chan T` solo recibe. Es la forma de documentar en la firma de una función quién produce y quién consume:

```
func productor(salida chan<- string) { salida <- "pedidos" } // solo puede enviar
func consumidor(entrada <-chan string) { fmt.Println(<-entrada) } // solo puede recibir
```

Detrás de este diseño hay una idea con nombre propio, que la guía oficial *Effective Go* resume en una frase: «No te comuniques compartiendo memoria; comparte memoria comunicándote» (*Do not communicate by sharing memory; instead, share memory by communicating*). En vez de que dos goroutines lean y escriban la misma variable con candados, el valor **viaja** por un canal y, mientras viaja, solo una goroutine lo tiene. Si solo una goroutine tiene el valor a la vez, no hay carreras de datos. Este modelo viene de los **procesos secuenciales comunicantes** (CSP, *Communicating Sequential Processes*), que Tony Hoare publicó en 1978 y que el capítulo 1 presentó como una de las herencias de Go. Cuando de verdad hace falta compartir memoria, el capítulo 7 enseña `sync.Mutex`.

*Diagrama: **Un canal conecta dos goroutines.** A la izquierda, la goroutine emisora, que ejecuta `canal <- r`; a la derecha, la receptora, que ejecuta `r := <-canal`. Entre las dos, el canal dibujado como un tubo con una flecha: los valores viajan en un sentido. Debajo, los tres tipos de canal según su sentido: `chan T` (envía y recibe), `chan<- T` (solo envía) y `<-chan T` (solo recibe). Una nota recuerda que enviar y recibir bloquean hasta que el otro extremo esté listo.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-1))

## Canales sin búfer (cita) y con búfer (cola)

`make(chan T)` crea un canal **sin búfer** (*unbuffered*): no guarda nada. Es una **cita**: enviar y recibir tienen que ocurrir a la vez, como una entrega en mano, y el primero en llegar espera al otro. El programa `cap06-canales-y-select/canal` lo muestra con un receptor que llega tarde a propósito:

```
canal := make(chan string) // sin búfer: capacidad 0
go func() {
	for _, n := range nombres {
		fmt.Println("emisor:   voy a enviar", n)
		canal <- n // se queda aquí hasta que alguien reciba
		fmt.Println("emisor:   entregado", n)
	}
}()
```

La salida deja ver la cita:

```
emisor:   voy a enviar pedidos
receptor: recibí pedidos
emisor:   entregado pedidos
emisor:   voy a enviar pagos
receptor: recibí pagos
emisor:   entregado pagos
emisor:   voy a enviar inventario
receptor: recibí inventario
```

El emisor no puede decir «entregado» hasta que el receptor reciba. (La última línea del emisor, «entregado inventario», aparece solo a veces: `main` termina apenas imprime «recibí inventario» y, si la goroutine del emisor no alcanza a imprimir, se la lleva por delante. En unas 3 de 10 corridas salen las nueve líneas. Otra vez: cuando `main` acaba, acaba todo.)

`make(chan T, n)` crea un canal **con búfer** (*buffered*) de capacidad `n`: una **cola** de `n` lugares. Enviar solo espera si la cola está llena, y recibir solo espera si está vacía. Los valores salen en el mismo orden en que entraron, el primero en entrar es el primero en salir. Es el buzón con espacio para varias cartas.

```
cola := make(chan string, 3)
cola <- "pedidos" // no espera: hay lugar
fmt.Println(len(cola), cap(cola)) // 1 3
```

`len(canal)` dice cuántos valores hay en la cola y `cap(canal)` cuántos caben. `cap06-canales-y-select/bufer` muestra cómo se llena y qué pasa con un cuarto envío, que se prueba con `select` y `default` para no quedarse bloqueado:

```
envié pedidos    len=1 cap=3
envié pagos      len=2 cap=3
envié inventario len=3 cap=3
la cola está llena: envios no cabe
recibí pedidos    len=2
recibí pagos      len=1
recibí inventario len=0
```

*Diagrama: **Sin búfer frente a con búfer.** Dos paneles. A la izquierda, un canal sin búfer: una cita. El emisor llega primero y espera con la mano extendida; el receptor llega después; el valor pasa de mano en mano y los dos siguen. Capacidad 0. A la derecha, un canal con búfer de 3: una cola con tres lugares, dos ocupados. El emisor deja el valor y sigue sin esperar al receptor; solo se detiene si la cola se llena (a la derecha, el cuarto envío espera). Los valores salen en el orden en que entraron.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-2))

¿Cuál usar? **Sin búfer por defecto**: obliga a los dos lados a sincronizarse, y es más fácil razonar sobre él. **Con búfer** cuando hay una razón concreta: absorber ráfagas entre un productor y un consumidor que van a ritmos distintos, o, como veremos, dejar que una goroutine que llega tarde entregue su resultado y termine en vez de quedarse bloqueada para siempre. El búfer no es un lujo: esconde problemas. Un canal con un búfer grande puesto «para que no se trabe» suele ocultar un consumidor que no da abasto.

> **Laboratorio interactivo: Canales animados: productores y consumidores con y sin búfer, con cada mensaje viajando por el canal**
>
> Elige el tamaño del búfer (0 es sin búfer), cuántos productores y consumidores hay y qué tan lento es el consumidor. Pulsa Iniciar y mira cómo viaja cada mensaje: los productores que quedan **bloqueados enviando** (el canal está lleno o no hay receptor) y los consumidores que **esperan** (el canal está vacío). Empieza con búfer 0, un productor y un consumidor lento, y después agrega búfer: mira cómo cambian los bloqueos y cuántos mensajes se entregan. Es una simulación por pasos, no una medición.
>
> Se usa en la página: https://aaramirez.github.io/go/06-canales-y-select.html#06-lab-1

### Práctica (en la terminal): La cita, la cola y el cierre

Desde la carpeta `verificador-go`. No necesitas el simulador.

```
go run ./cap06-canales-y-select/canal
go run ./cap06-canales-y-select/bufer
go run ./cap06-canales-y-select/cierre
```

1. Corre `canal` y lee el orden de las líneas del emisor y del receptor.
2. En `cap06-canales-y-select/canal/main.go`, cambia `make(chan string)` por `make(chan string, 3)` y corre otra vez.
3. Corre `bufer`. Después cambia `make(chan string, 3)` por `make(chan string, 4)` y corre otra vez.
4. Corre `cierre` y lee la última línea.

**Qué observar:** con canal sin búfer, el «entregado» del emisor sale **después** del «recibí» del receptor: no hay entrega sin cita. Con búfer de 3, el emisor ya no espera: imprime los tres «voy a enviar» y «entregado» seguidos y es el receptor el que va a su ritmo. En `bufer` con capacidad 4, el cuarto envío sí cabe: desaparece el mensaje de «la cola está llena». En `cierre`, el `for … range` termina solo cuando el canal se cierra, y recibir de un canal cerrado da el valor cero y `ok=false`: `n="" ok=false`.

## Cerrar un canal y recorrerlo con `range`

¿Cómo sabe el receptor que ya no vienen más valores? El emisor lo anuncia con `close(canal)`: «no voy a enviar más». Después de cerrado:

- **Recibir** de un canal cerrado **nunca bloquea**: primero entrega los valores que aún quedaran en la cola y después, el valor cero del tipo.
- La forma `v, ok := <-canal` distingue los dos casos: `ok` es `false` cuando el canal está cerrado y vacío.
- **Enviar** a un canal cerrado, o cerrarlo dos veces, provoca un `panic` (el capítulo 3 explicó qué es).

El recorrido natural de un canal es `for … range`, que recibe valor tras valor y **sale cuando el canal está cerrado y vacío**:

```
go func() {
	defer close(canal) // "no voy a enviar más"
	for _, n := range []string{"pedidos", "pagos", "inventario"} {
		canal <- n
	}
}()

for n := range canal { // sale del for cuando el canal está cerrado y vacío
	fmt.Println("recibí", n)
}
```

Hay una regla de oro, que evita la mayoría de los errores: **quien envía cierra, quien recibe no**. Solo el emisor sabe cuándo terminó; si el receptor cierra, un emisor que siga enviando provocará un `panic`. Y cuando hay varios emisores, nadie cierra «a mano»: se espera a que todos terminen (con un `WaitGroup`) y entonces se cierra una sola vez, como en el *worker pool* del final de este capítulo. Tampoco es obligatorio cerrar siempre: un canal que nadie recorre con `range` se limpia solo cuando ya nadie lo usa. Se cierra para **avisar**, no para liberar memoria.

*Diagrama: **Cerrar un canal y recorrerlo con `range`.** Un diagrama de flujo con dos carriles. En el del emisor: enviar «pedidos», enviar «pagos», enviar «inventario» y `close(canal)`. En el del receptor: un rombo «¿hay valor o está cerrado?» que repite: si hay valor, lo recibe y lo procesa y vuelve al rombo; si el canal está cerrado y vacío, sale del `for`. Una nota debajo: recibir de un canal cerrado da el valor cero y `ok == false`; enviar a uno cerrado provoca `panic`.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-3))

## `select`: esperar varios canales a la vez

Recibir de un canal espera **ese** canal. Pero a veces hay que esperar varios a la vez y reaccionar al primero que tenga algo: el primer servicio que responda, un resultado o un plazo que venció. Es para lo que sirve `select`. Se parece a un `switch`, pero cada caso es una operación de canal:

```
select {
case r := <-canales[0]:
	fmt.Println("primero en responder:", r)
case r := <-canales[1]:
	fmt.Println("primero en responder:", r)
case r := <-canales[2]:
	fmt.Println("primero en responder:", r)
}
```

Las reglas, que vienen de la especificación del lenguaje:

1. `select` **bloquea** hasta que al menos un caso pueda avanzar, y ejecuta solo ese.
2. Si **varios** casos están listos a la vez, elige **uno al azar** (de forma uniforme): ningún canal tiene prioridad ni pasa hambre.
3. Con un caso `default`, `select` **no bloquea**: si ningún canal está listo, ejecuta el `default` en el acto. Sirve para intentar sin esperar, como en el cuarto envío del programa `bufer`.
4. Un canal `nil` no está listo nunca: un caso con un canal `nil` queda desactivado. Es un truco para apagar un caso en un bucle.

*Diagrama: **`select` elige el primer canal que esté listo.** Una goroutine en el centro con un recuadro `select` y tres canales que le llegan: «pedidos», «pagos» e «inventario». Una línea de tiempo muestra cuándo tendría datos cada uno: inventario a los 80 ms, pedidos a los 120 ms y pagos a los 250 ms. `select` toma el primero que llega, inventario a los 80 ms, e ignora los demás. Debajo, dos variantes: con `default`, `select` no espera; con varios listos, elige uno al azar.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-4))

`cap06-canales-y-select/primero` lanza la revisión de `pedidos`, `pagos` e `inventario` y se queda con la primera que responda. Cada servicio tiene su canal **con búfer de 1**, para que las goroutines que lleguen tarde puedan dejar su resultado y terminar en vez de bloquearse sin nadie que las reciba. La salida es siempre la misma, porque inventario es el servicio más rápido:

```
primero en responder: inventario      200      86 ms
```

## Plazos con `time.After` y canales que nunca se cierran

El caso más útil de `select` es poner un **plazo**. El paquete `time` ofrece `time.After(d)`, que devuelve un canal que recibe un valor cuando pasa el tiempo `d`. Combinado con `select`, es un cronómetro:

```
resultados := make(chan servicios.Resultado, len(lista)) // con búfer para todos
for _, s := range lista {
	go func() { resultados <- servicios.Verificar(context.Background(), cliente, s) }()
}

limite := 500 * time.Millisecond
plazo := time.After(limite)
llegaron := 0
for llegaron < len(lista) {
	select {
	case r := <-resultados:
		llegaron++
		fmt.Println(r)
	case <-plazo:
		fmt.Printf("plazo de %d ms agotado: llegaron %d de %d\n", limite.Milliseconds(), llegaron, len(lista))
		return
	}
}
```

Ahora los resultados se muestran **a medida que llegan**, no en el orden de la lista. Con el simulador, `plazo` imprime:

```
inventario      200      86 ms
pedidos         200     126 ms
envios          503     206 ms
pagos           200     256 ms
plazo de 500 ms agotado: llegaron 4 de 5
```

Cuatro de cinco: `notificaciones`, que tarda 900 ms, no alcanzó. El verificador dejó de **esperar**, pero ojo con lo que no pasó: la goroutine de `notificaciones` **no recibió ninguna orden de detenerse**. En este programa corto el efecto no se ve, porque `main` retorna enseguida, el proceso termina, las conexiones se cierran y el simulador cancela la petición: el proceso se lleva a las goroutines. En un programa que sigue vivo, como un servidor, la goroutine seguiría su camino hasta que el servicio responda y entonces dejaría su resultado en el canal, que tiene búfer justamente para que no se quede bloqueada. Por eso el búfer importa en los programas largos. Dejar de esperar y cancelar el trabajo son cosas distintas, y cancelar de verdad es lo que enseña `context` en [el capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html).

Esto lleva a la otra mitad del título de la sección: **canales que nunca se cierran** (o a los que nadie escribe). Una goroutine que espera en `<-canal` y nunca recibirá nada se queda dormida para siempre. Si el programa sigue vivo, esa goroutine y su memoria quedan ahí: una **fuga**, la misma del capítulo anterior. Por eso hay dos hábitos: usar canales con búfer cuando quien envía puede llegar tarde, y asegurar que todo canal que alguien recorre con `range` tenga quien lo cierre.

Dos precisiones sobre `time.After` para quien lee código en uso:

- Hasta Go 1.22, un `time.After` dentro de un bucle largo mantenía vivo su temporizador (*timer*) hasta que vencía, y se usaba `time.NewTimer` con `Stop` para evitarlo. Desde **Go 1.23** (2024), los temporizadores que ya nadie referencia se liberan solos, aunque no se detengan, y su canal es sin búfer. Con el `go 1.25` de este proyecto, `time.After` en un bucle ya no es un problema.
- Para algo que se repite cada cierto tiempo está `time.NewTicker`, que envía por su canal un valor en cada intervalo.

### Práctica (en la terminal): Quedarse con el primero y poner un plazo

Necesitas **dos terminales** en la carpeta `verificador-go`. En la primera, el simulador (se detiene con Ctrl+C):

```
go run ./cmd/simulador
```

En la segunda:

```
go run ./cap06-canales-y-select/primero
go run ./cap06-canales-y-select/plazo
```

1. Corre `primero` varias veces. ¿Cuál sale siempre?
2. Corre `plazo` y mira en qué orden salen las líneas y cuántos servicios llegan.
3. En `cap06-canales-y-select/plazo/main.go` cambia `500 * time.Millisecond` (en la línea `limite := …`) por `250 * time.Millisecond` y corre otra vez. Después prueba con `1000 * time.Millisecond`.

**Qué observar:** `primero` imprime siempre `inventario` (80 ms), el más rápido de los tres. En `plazo`, las líneas salen por orden de llegada (inventario, pedidos, envios, pagos) y cierra con «plazo de 500 ms agotado: llegaron 4 de 5», porque solo `notificaciones` pasa de 500 ms. Con 250 ms es un caso de borde: `pagos` tarda justo 250 ms más lo que cuesta la red, así que llega apenas tarde y salen 3 de 5 (inventario, pedidos y envios) y el mensaje dice ahora «plazo de 250 ms agotado: llegaron 3 de 5», porque el plazo se imprime con la variable. Con 1000 ms llegan los cinco y el programa imprime «llegaron todos a tiempo». El plazo corta la espera, no el trabajo: aquí el trabajo muere porque el proceso termina, pero en un programa vivo seguiría.

## Bloqueos mutuos (*deadlocks*): cuando todos esperan

Un **bloqueo mutuo** (*deadlock*) ocurre cuando **todas** las goroutines están esperando algo que solo otra goroutine dormida podría darles. Nadie avanza, y como nadie avanza, nadie despierta a nadie. La analogía es la de dos personas que se cruzan en un pasillo estrecho y cada una espera a que la otra le abra paso.

Go tiene un detector útil, aunque parcial: si **todas** las goroutines del programa están dormidas, el tiempo de ejecución lo sabe y detiene el programa con un mensaje claro y el código de salida 2. Si queda al menos una despierta (aunque sea esperando un temporizador, una conexión de red o trabajando para siempre), el detector no se activa y el programa simplemente se cuelga. El programa `cap06-canales-y-select/deadlock` reproduce **cuatro** bloqueos con `-caso 1` a `-caso 4`, y cada uno tiene su arreglo con `-arreglo`:

| Caso | Qué hace el código | Por qué se bloquea | Arreglo |
|---|---|---|---|
| 1 | `main` envía a un canal sin búfer y nadie recibe | enviar espera a un receptor que no existe | un búfer de 1, o una goroutine que reciba |
| 2 | `main` recorre con `range` un canal que nadie cierra | espera un valor más, o el cierre, que no llegan | que el emisor cierre con `close` |
| 3 | `wg.Add(2)` pero solo una goroutine llama a `Done` | `Wait` espera un contador que no llega a cero | un `Done` por cada `Add` |
| 4 | `main` espera a la goroutine y la goroutine espera a `main` | espera circular: ninguno envía primero | que uno envíe primero |

Esto es lo que imprime el caso 1 (las rutas y las direcciones de memoria cambian en cada máquina):

```
envío pedidos...
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
```

Y el caso 4, donde hay **dos** goroutines dormidas, cada una esperando a la otra:

```
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan receive]:
main.main()

goroutine 19 [chan receive]:
main.main.func4()
created by main.main in goroutine 1
```

Lo valioso del mensaje es la lista: cada goroutine con **en qué está dormida** entre corchetes (`chan send`, `chan receive`, `sync.WaitGroup.Wait`) y la línea de código donde quedó. Con eso se encuentra el nudo. El mismo problema, con candados, lo trata [Sistemas operativos, capítulo 8](https://aaramirez.github.io/sistemas-operativos/08-interbloqueos.html).

*Diagrama: **Cuatro bloqueos mutuos, cada uno con su causa.** Cuatro recuadros. Caso 1: `main` con una flecha de envío hacia un canal sin búfer al que no llega nadie (estado `chan send`). Caso 2: `main` con `range` sobre un canal cuyo emisor ya terminó sin cerrarlo (estado `chan receive`). Caso 3: `main` en `Wait()` con un contador en 1 y ninguna goroutine viva que llame a `Done` (estado `sync.WaitGroup.Wait`). Caso 4: dos goroutines con flechas que se esperan una a la otra, formando un ciclo (los dos en `chan receive`). En cada uno, una etiqueta con el arreglo.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-5))

> **Laboratorio interactivo: Provoca un deadlock y mira dónde quedó bloqueada cada goroutine**
>
> Elige uno de los cuatro casos y pulsa Ejecutar. Mira cómo avanza cada goroutine hasta quedarse dormida y qué dice Go cuando **todas** lo están: el mensaje `fatal error` y la lista de goroutines con su estado, que son los que imprimió el programa de verdad en esta máquina. Después activa «Aplicar el arreglo» y vuelve a ejecutar: el programa termina bien. Prueba los cuatro casos y compara en qué estado, `chan send`, `chan receive` o `sync.WaitGroup.Wait`, queda cada goroutine.
>
> Se usa en la página: https://aaramirez.github.io/go/06-canales-y-select.html#06-lab-2

## Patrones: tubería, *fan-out* y *fan-in*, grupo de trabajadores

Con goroutines, canales y `select` se arma casi cualquier programa concurrente. Tres patrones se repiten tanto que tienen nombre.

**Tubería** (*pipeline*). Una serie de etapas conectadas por canales: cada etapa es una goroutine que lee de un canal de entrada, hace su trabajo y escribe en uno de salida. Quien produce cierra su canal al terminar, y la etapa siguiente lo recorre con `range`, de modo que el cierre se propaga solo hasta el final. `cap06-canales-y-select/tuberia` tiene tres etapas: generar los servicios, verificarlos y mostrarlos.

```
func generar(lista []servicios.Servicio) <-chan servicios.Servicio {
	salida := make(chan servicios.Servicio)
	go func() {
		defer close(salida)
		for _, s := range lista {
			salida <- s
		}
	}()
	return salida
}
```

Cada etapa devuelve el canal de salida (`<-chan`, solo lectura) y se encadenan como funciones: `verificar(cliente, generar(lista))`. La tubería separa el trabajo en pasos que se pueden cambiar o reutilizar, pero ojo: la etapa del medio tiene **una sola** goroutine, así que revisa un servicio a la vez y la tubería tarda lo mismo que la versión secuencial, unos 1,56 s. Para acelerarla hace falta el segundo patrón.

**Fan-out y fan-in.** *Fan-out* (abanico de salida) es que **varias goroutines lean del mismo canal** y se repartan el trabajo; cada valor lo toma una sola. *Fan-in* (abanico de entrada) es que **varias goroutines escriban en el mismo canal** y un solo lector recoja lo de todas.

**Grupo de trabajadores** (*worker pool*). Es el abanico con un número **fijo** de trabajadores: un canal de trabajos, N goroutines que lo leen y un canal de resultados donde dejan lo que hicieron. Es el patrón de este capítulo, y el que se usa cuando hay que **limitar** cuántas cosas corren a la vez (por ejemplo, para no abrir cien conexiones a la vez contra un servicio). El del verificador es así:

```
trabajos := make(chan servicios.Servicio)
resultados := make(chan servicios.Resultado)

var wg sync.WaitGroup
for range *n {
	wg.Go(func() { // fan-out: todos los trabajadores leen del mismo canal
		for s := range trabajos {
			resultados <- servicios.Verificar(context.Background(), cliente, s)
		}
	})
}

go func() { // el productor: reparte los trabajos y cierra el canal
	defer close(trabajos)
	for _, s := range lista {
		trabajos <- s
	}
}()

go func() { // cuando todos los trabajadores terminan, se cierra el canal de resultados
	wg.Wait()
	close(resultados)
}()

for r := range resultados { // fan-in: un solo lector recoge lo de todos
	fmt.Println(r)
}
```

Fíjate en la última pieza: una goroutine que espera con el `WaitGroup` y **recién entonces cierra** `resultados`. Es la regla de oro del capítulo aplicada a varios emisores: nadie cierra el canal hasta que todos hayan terminado, y `main` sale de su `for … range` cuando por fin se cierra. Si faltara ese cierre, `main` esperaría para siempre: el caso 2 de los bloqueos (y, como el verificador usa la red, Go no avisa de inmediato: mientras el cliente **HTTP** (*HyperText Transfer Protocol*, el protocolo de la web) tenga conexiones abiertas el detector no salta, y el programa parece colgado, como verás en la práctica).

*Diagrama: **Tubería, abanico y grupo de trabajadores.** Arriba, una tubería de tres etapas: generar, verificar y mostrar, unidas por canales. Abajo, el grupo de trabajadores del verificador: el productor envía los cinco servicios al canal de trabajos; tres trabajadores leen del mismo canal (*fan-out*); cada uno deja su resultado en el canal de resultados; `main` los recoge (*fan-in*). Una goroutine aparte espera a los trabajadores con un `WaitGroup` y cierra el canal de resultados.* ([ver el diagrama](https://aaramirez.github.io/go/06-canales-y-select.html#06-diagrama-6))

El número de trabajadores decide el tiempo. Con los cinco servicios del verificador y las demoras de la tabla, el reparto es una cuenta: con un trabajador tarda la suma (unos 1,55 s); con dos, uno atiende `pedidos`, `inventario` y `envios` mientras el otro hace `pagos` y después `notificaciones` (900 ms), y tarda unos 1,15 s; con tres, unos 1,02 s; con cuatro, unos 0,98 s; y con cinco no hay más ganancia, porque el total es el del más lento: unos 0,9 s. Más trabajadores que trabajos no sirve de nada, y más trabajadores que lo que el servicio de destino aguanta puede hacer daño. Elegir el número es una decisión de diseño.

> **Laboratorio interactivo: Arma un worker pool: cambia el número de trabajadores y mira el rendimiento y la cola**
>
> Elige cuántos trabajadores hay (de 1 a 8) y qué trabajos hay en el canal: los cinco servicios del verificador o veinte revisiones (cada servicio, cuatro veces). Pulsa Iniciar: cada trabajador toma el siguiente trabajo de la cola apenas queda libre, y verás la cola de trabajos pendientes vaciarse y una barra por trabajador. Mira el tiempo total, cuánto más rápido es que con un solo trabajador y qué porcentaje del tiempo estuvo ocupado cada uno. Con los cinco servicios, desde cinco trabajadores ya no ganas nada. Los tiempos son los de la cuenta con las demoras de la tabla; en la terminal salen unos milisegundos más.
>
> Se usa en la página: https://aaramirez.github.io/go/06-canales-y-select.html#06-lab-3

### Práctica (en la terminal): Una tubería y un grupo de trabajadores

Con el simulador corriendo en otra terminal (`go run ./cmd/simulador`), desde la carpeta `verificador-go`:

```
go run ./cap06-canales-y-select/tuberia
go run ./cap06-canales-y-select/pool -trabajadores 1
go run ./cap06-canales-y-select/pool -trabajadores 2
go run ./cap06-canales-y-select/pool -trabajadores 3
go run ./cap06-canales-y-select/pool -trabajadores 5
```

1. Corre `tuberia` y anota el total.
2. Corre `pool` con 1, 2, 3 y 5 trabajadores, y anota el total de cada uno.
3. Corre `pool -trabajadores 2` tres veces y mira el orden de las líneas.
4. Para ver el bloqueo del cierre: en `cap06-canales-y-select/pool/main.go` pon en comentario la línea `close(resultados)` y corre `pool` otra vez. Restaura la línea después.

**Qué observar:** `tuberia` tarda unos 1,56 s, lo mismo que el verificador secuencial, porque su etapa del medio es una sola goroutine. El grupo baja el total así: 1 trabajador, unos 1,58 s; 2, unos 1,16 s; 3, unos 1,03 s; 5, unos 0,90 s. Las líneas salen por orden de llegada, que cambia de una corrida a otra (con 2 trabajadores, `pedidos` e `inventario` se alternan). Sin `close(resultados)` el programa imprime los cinco resultados y **se queda colgado**: `main` espera un sexto valor que nunca llegará. Puedes cortar con Ctrl+C, o esperar unos 90 segundos. Fíjate en que Go no avisa de inmediato con `fatal error`: el cliente HTTP mantiene conexiones abiertas con sus propias goroutines, y el detector de bloqueos, que solo salta cuando nada del programa puede avanzar, no se activa. Tras unos 90 s (el `IdleConnTimeout` del transporte por omisión, que cierra las conexiones inactivas) las goroutines del cliente terminan y entonces sí sale `fatal error: all goroutines are asleep - deadlock!` con código 2. Un bloqueo mutuo que avisa tarde es más difícil de encontrar.

> **En la práctica.** Los programas de infraestructura escritos en Go usan estos patrones sin llamarlos así. Un servidor de red limita las conexiones que atiende a la vez con un grupo de trabajadores; un proceso que recorre miles de archivos reparte el recorrido en un abanico y recoge los resultados en un solo canal; y un servicio que consulta tres réplicas se queda con la primera respuesta usando `select`, como `primero`. El blog oficial de Go tiene un artículo clásico, «Go Concurrency Patterns: Pipelines and cancellation», que muestra la tubería y el abanico con un ejemplo completo, y el capítulo siguiente agrega lo que le falta a todos estos patrones: una forma de **cancelar** el trabajo que ya nadie espera.

## Lo que te llevas

**Comunicar por canales y coordinar con `select`: tubería, *fan-out*, *fan-in* y *worker pool*.** El problema era que el verificador concurrente del capítulo anterior solo sabía esperar a todos. Un **canal** deja que una goroutine *entregue* un valor a otra: sin búfer es una cita (los dos esperan al otro), con búfer es una cola (solo espera si está llena o vacía). Quien envía cierra, y quien recibe recorre el canal con `range` hasta que se cierra. **`select`** espera varios canales a la vez, elige el primero listo y con `time.After` pone plazos, aunque dejar de esperar no cancela el trabajo (eso es del capítulo 7). Si todas las goroutines quedan esperando, hay un **bloqueo mutuo**, y Go lo detiene con la lista de lo que cada una esperaba. Con estas piezas se arman los patrones de siempre: la **tubería** de etapas conectadas, el **abanico** de varios lectores sobre un mismo canal y el **grupo de trabajadores**, que limita cuántas tareas corren a la vez. Queda lo que ningún canal resuelve: cancelar el trabajo cuando ya no hace falta y proteger la memoria cuando de verdad se comparte, en el capítulo [07 Context y sincronización](https://aaramirez.github.io/go/07-context-y-sincronizacion.html).

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un canal sin búfer y uno con búfer?**
  Respuesta: El canal sin búfer no guarda nada: enviar y recibir ocurren a la vez, como una cita, y el primero en llegar espera al otro. El canal con búfer tiene una cola de capacidad fija: enviar solo espera si la cola está llena y recibir solo espera si está vacía.
- **¿Quién debe cerrar un canal y qué pasa si se envía a uno cerrado?**
  Respuesta: Lo cierra quien envía, porque solo él sabe cuándo terminó. Enviar a un canal cerrado, o cerrarlo dos veces, provoca un `panic`. Recibir de uno cerrado nunca bloquea: da los valores pendientes y luego el valor cero con `ok == false`.
- **¿Cuándo termina un `for … range` sobre un canal?**
  Respuesta: Cuando el canal está cerrado y ya no quedan valores en él. Si nadie lo cierra, el `for` espera para siempre.
- **Si dos casos de un `select` están listos a la vez, ¿cuál se ejecuta?**
  Respuesta: Uno elegido al azar, con probabilidad uniforme. Así ningún canal tiene prioridad ni se queda sin atender.
- **¿Para qué sirve el caso `default` de un `select`?**
  Respuesta: Para no bloquearse: si ningún canal está listo, se ejecuta el `default` en el acto. Sirve para intentar enviar o recibir sin esperar.
- **¿Por qué el verificador de `plazo` usa un canal de resultados con búfer de `len(lista)`?**
  Respuesta: Para que la goroutine que termina después de vencido el plazo pueda dejar su resultado y terminar. Con un canal sin búfer, nadie lo recibiría y esa goroutine quedaría bloqueada para siempre: una fuga.
- **¿Qué detecta Go como bloqueo mutuo y qué no?**
  Respuesta: Detecta que todas las goroutines del programa están dormidas, y detiene el programa con `fatal error: all goroutines are asleep - deadlock!` y su estado. Si queda alguna despierta (esperando un temporizador o la red, por ejemplo), no lo detecta y el programa se cuelga.
- **¿Por qué con 5 servicios no se gana nada con más de 5 trabajadores?**
  Respuesta: Porque solo hay 5 trabajos: el tiempo total ya es el del trabajo más lento (`notificaciones`, unos 0,9 s), y un trabajador extra no tiene nada que hacer.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es CSP, el modelo de Hoare de 1978, y en qué se parece y en qué se diferencia de los canales de Go?
   Pista: busca «Communicating Sequential Processes Hoare 1978».
2. ¿Qué diferencias hay entre `time.After`, `time.NewTimer` y `context.WithTimeout`, y cuándo conviene cada uno?
   Pista: lee la documentación del paquete `time` y la de `context.WithTimeout`.
3. ¿Cómo se implementa un canal por dentro (`hchan`) y qué papel tiene el planificador cuando una goroutine se bloquea en él?
   Pista: busca «Go channel implementation hchan runtime/chan.go».
4. ¿Qué es un semáforo y cómo se imita con un canal con búfer para limitar cuántas tareas corren a la vez?
   Pista: busca «Go semaphore buffered channel».
5. ¿Qué diferencia hay entre un `sync.Mutex` y un canal y cuándo conviene cada uno?
   Pista: busca la entrada «Mutex or channel?» en la wiki de Go, «Go Wiki MutexOrChannel».

## Para saber más

### Para saber más

- [Effective Go: Concurrency](https://go.dev/doc/effective_go#concurrency) · la guía oficial: goroutines, canales, «compartir memoria comunicándose» y los canales de canales, en inglés
- [Share Memory By Communicating](https://go.dev/blog/codelab-share) · el artículo del blog de Go que explica el lema con un ejemplo, en inglés
- [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines) · tubería, abanico y cancelación, con código completo, en inglés
- [La especificación: instrucciones select](https://go.dev/ref/spec#Select_statements) · las reglas exactas de select, en inglés
- [La especificación: tipos de canal](https://go.dev/ref/spec#Channel_types) · direcciones, búfer y cierre, en inglés
- [Notas de Go 1.23: cambios en los temporizadores](https://go.dev/doc/go1.23) · por qué time.After ya no pierde memoria, en inglés
