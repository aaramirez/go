---
titulo: "Context, cancelación y sincronización"
curso: "Go"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/go/07-context-y-sincronizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Context, cancelación y sincronización

*Gonzalo ya tiene un verificador concurrente: revisa los cinco servicios de Tienda Ejemplo en unos 0,9 segundos, lo que tarda el más lento. Pero un día notificaciones se cuelga, y el verificador se queda esperando a un servicio que no va a contestar. Este capítulo le enseña a cancelar: ponerle un plazo a toda la revisión, avisarles a las goroutines que ya no hace falta su trabajo y no dejar ninguna huérfana. Y cuando varias goroutines tienen que tocar el mismo dato, cómo protegerlo con un candado, con una operación atómica o con el detector de carreras.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/07-context-y-sincronizacion.html.

## El problema: goroutines que siguen trabajando cuando nadie espera su resultado

En el capítulo 5, Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, volvió concurrente su verificador de servicios: una goroutine por servicio y todas a la vez. El tiempo total pasó de unos 1,55 s (la suma de las cinco demoras) a unos 0,9 s (lo que tarda la más lenta, `notificaciones`). Funciona. Pero hay dos situaciones que ese verificador no sabe manejar. La primera: **¿y si notificaciones tarda 30 segundos, o no responde nunca?** Gonzalo quiere saber en un segundo si los servicios están en pie, no esperar a que el peor de ellos se decida. La segunda: **¿y si ya tienes la respuesta que necesitabas?** Si la función solo necesita la primera respuesta, las otras cuatro goroutines siguen trabajando para nadie.

> **Imagínalo así.** Imagina que mandas a cinco repartidores a cinco tiendas a preguntar si tienen un producto. El primero vuelve con el «sí». Ya no necesitas a los otros cuatro, pero siguen caminando: no saben que tú ya te fuiste. Si les diste un radio, los llamas por él y se devuelven; si no, siguen hasta llegar, esperan en la puerta con el «sí» en la mano y nadie los recibe nunca. Una goroutine sin radio es un repartidor sin radio. En Go, ese radio se llama `context.Context`: un canal de aviso que baja por toda la cadena de trabajo y que cada goroutine revisa de vez en cuando. Lo mismo pasa con un plazo: «si en 500 milisegundos no volviste, vuélvete».

El problema tiene nombre: una **fuga de goroutines** (*goroutine leak*) es una goroutine que se queda bloqueada para siempre, sin que nadie la espere ni pueda despertarla. Cada una ocupa memoria (unos pocos kilobytes, como viste en el [capítulo 5](https://aaramirez.github.io/go/05-goroutines.html)) y, si en cada petición se fuga una, el servicio se infla hasta que el sistema lo mata. No hay error ni mensaje: solo un consumo que sube.

Esta es la fuga más típica, y la que escribe casi todo el que empieza. `cap07-context-y-sincronizacion/fuga/main.go` lanza una goroutine por servicio, todas envían su respuesta a un mismo canal, y la función vuelve con la primera:

```
func primeroConFuga() int {
	salida := make(chan int)
	for _, d := range demoras {
		go func() {
			time.Sleep(d * time.Millisecond)
			salida <- int(d)
		}()
	}
	return <-salida
}
```

El canal `salida` no tiene búfer (el [capítulo 6](https://aaramirez.github.io/go/06-canales-y-select.html) explica por qué): un envío espera a que alguien reciba. La función recibe **una sola vez**. Las otras cuatro goroutines llegan a `salida <- …` y se quedan ahí, para siempre. El programa llama a la función tres veces y cuenta con `runtime.NumGoroutine()`:

```
goroutines al empezar: 1
después de 3 llamadas con fuga: 13
después de 3 llamadas más, sin fuga: 13
```

Doce goroutines perdidas: cuatro por cada una de las tres llamadas. La tercera línea es la versión arreglada, que se explica más adelante: no suma ninguna, y por eso el número no cambia; pero las doce de antes no se van solas.

*Diagrama: **Una goroutine sin dueño frente a una con contexto.** Arriba, sin contexto: cinco goroutines revisan servicios y la función vuelve con la más rápida, inventario, a los 80 ms. Las otras cuatro siguen hasta sus 120, 250, 200 y 900 ms, y después se quedan bloqueadas para siempre intentando enviar su resultado: una fuga. Abajo, con contexto: al volver, la función llama a `cancelar()` y las cuatro goroutines salen en ese mismo instante. La línea punteada marca el momento en que la función vuelve.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-1))

## `context.Context`: cancelación, plazos y valores por petición

El paquete `context` de la biblioteca estándar da el radio del repartidor. Un **contexto** (*context*, de tipo `context.Context`) es un valor que viaja de función en función y que lleva tres cosas: una señal de cancelación, un plazo opcional y algunos valores asociados a la petición. Lo que ve una goroutine de él es muy poco:

- `ctx.Done()` devuelve un canal que **se cierra** cuando el contexto se cancela o vence su plazo. Se usa en un `select`, como cualquier canal del capítulo anterior.
- `ctx.Err()` dice por qué terminó: `context.Canceled` si alguien canceló, o `context.DeadlineExceeded` si venció el plazo. Mientras el contexto siga vivo, devuelve `nil`.
- `ctx.Deadline()` dice cuándo vence, si tiene plazo.
- `ctx.Value(clave)` devuelve un valor asociado, o `nil`.

Nadie crea un `Context` desde cero con un literal: se parte de una **raíz** y se **derivan** hijos. `context.Background()` es la raíz de un programa: nunca se cancela y no tiene plazo ni valores. Cada función de derivación devuelve un contexto nuevo, hijo del que recibió, y casi siempre una función `cancelar`:

```
ctx, cancelar := context.WithCancel(padre)               // se cancela cuando llames a cancelar()
ctx, cancelar := context.WithTimeout(padre, 500*time.Millisecond) // vence a los 500 ms, o antes si cancelas
ctx, cancelar := context.WithDeadline(padre, instante)   // vence en un instante exacto
ctx, cancelar := context.WithCancelCause(padre)          // cancelar(err) guarda la causa (Go 1.20)
ctx := context.WithValue(padre, clave, valor)            // un hijo que lleva un valor
```

`WithTimeout` es solo `WithDeadline(padre, ahora+duración)`. Y la regla que hay que grabarse: **siempre se llama a `cancelar`**, normalmente con `defer cancelar()` justo después de crear el contexto. Aunque el plazo ya haya vencido, llamarla libera los temporizadores y las referencias que el contexto reservó; `go vet` avisa si se te olvida (el análisis se llama `lostcancel`).

Los contextos forman un **árbol**. Cancelar un nodo cancela a **todos sus descendientes**, y nunca a sus ancestros ni a las otras ramas. Un hijo puede tener un plazo más corto que el padre, pero no más largo: si el padre vence a los 500 ms, el hijo vence a los 500 ms aunque su propio plazo sea de 5 s.

*Diagrama: **El árbol de contextos del verificador.** La raíz es `context.Background`. De ella cuelgan dos ramas: `peticion` (un `WithCancel`) y `aparte`, otro `WithCancel` independiente. De `peticion` cuelgan `revision` (un `WithTimeout` de 500 ms) y la goroutine de pagos; de `revision` cuelgan las goroutines de pedidos y notificaciones y el nodo `inventario`, con un plazo propio de 50 ms; de `aparte` cuelga la de envios. Cancelar un nodo cancela a sus descendientes y nunca a sus ancestros ni a las otras ramas. Un hijo puede acortar el plazo del padre, no alargarlo.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-2))

`cap07-context-y-sincronizacion/arbol/main.go` construye una versión chica de ese árbol (`peticion`, `revision`, `traza` y `aparte`), lanza una goroutine en cada nodo y cancela `peticion` a los 100 ms con una causa. Esto imprime:

```
a los 100 ms: se cancela «peticion»
peticion  se detuvo: context canceled (causa: el cliente cerró la conexión)
revision  se detuvo: context canceled (causa: el cliente cerró la conexión)
traza     se detuvo: context canceled (causa: el cliente cerró la conexión)
aparte    terminó su trabajo
traceId que baja por el árbol: 9daa37e51b591d75
traceId visto desde «aparte»: <nil>
```

Los tres descendientes de `peticion` se detienen. `aparte`, en otro árbol, termina su trabajo. `ctx.Err()` siempre dice `context canceled`, y la causa concreta sale de `context.Cause(ctx)`. Las dos últimas líneas muestran el tercer uso de un contexto: **valores por petición**. `context.WithValue` pega un dato al contexto, y todos los que lo derivan lo ven; `aparte` no, porque no desciende de `traza`.

```
type claveTraza struct{} // un tipo propio: nadie más puede chocar con esta clave

ctx = context.WithValue(ctx, claveTraza{}, "9daa37e51b591d75")
traza, _ := ctx.Value(claveTraza{}).(string)
```

La clave es un tipo propio que no se exporta, para que dos paquetes distintos nunca usen la misma. Y el uso correcto es estrecho: el contexto lleva datos **de la petición que cruzan fronteras de funciones y paquetes**, como el identificador de traza de un servicio, no parámetros opcionales de una función. Si una función necesita un número, que lo reciba como parámetro: un valor escondido en el contexto no aparece en la firma ni lo revisa el compilador.

Otras ideas parecidas en lo que ya conoces: `AbortController` y `AbortSignal.timeout(500)` en JavaScript, o `asyncio.timeout(0.5)` y la cancelación de tareas en Python. La diferencia de Go es que el contexto es un valor ordinario que **tú pasas explícitamente**, no algo que el lenguaje agrega por detrás.

> **Laboratorio interactivo: Árbol de contextos: cancela un nodo y mira qué goroutines se detienen**
>
> El árbol es el de la figura anterior, con las cinco goroutines del verificador en las hojas y sus demoras de siempre. Pulsa Iniciar para que corra el reloj (o avanza de a 50 ms con Paso) y, en cualquier momento, elige un nodo y pulsa «Cancelar este nodo». Mira qué ramas se apagan y con qué error: `context canceled` si alguien canceló, `context deadline exceeded` si venció un plazo. Prueba tres cosas: cancela `aparte` y comprueba que no toca a las demás; cancela `revision` y mira que `pagos` sigue; deja correr hasta los 500 ms y mira qué hace el plazo de `revision` con notificaciones, y a los 50 ms qué pasa con `inventario`, que trabaja 80. Todo es una simulación con los mismos plazos del programa `arbol` y del verificador.
>
> Se usa en la página: https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-lab-1

## Pasar el contexto por toda la cadena de llamadas

Un contexto solo sirve si **llega** hasta quien espera. La convención de Go es estricta, y por eso el código de Go se parece tanto de un proyecto a otro:

1. Toda función que puede tardar (red, disco, una espera) **recibe el contexto como primer parámetro**, llamado `ctx`.
2. No se guarda en un struct: se pasa de llamada en llamada. (Hay una razón, que explica un artículo del blog de Go: un contexto pertenece a *una* petición, y un struct vive más que ella.)
3. No se pasa `nil`: si todavía no sabes cuál usar, `context.TODO()` deja una marca visible para completarla después.
4. Quien lo crea con `WithTimeout` o `WithCancel` es quien llama a `cancelar`.

El verificador ya sigue esa cadena desde el capítulo 5. `servicios.Verificar(ctx, cliente, s)` lo recibe primero y lo entrega a la petición:

```
func Verificar(ctx context.Context, cliente *http.Client, s Servicio) Resultado {
	inicio := time.Now()
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, s.URL, nil)
	// ...
	resp, err := cliente.Do(req)
```

`http.NewRequestWithContext` ata la petición al contexto: si el contexto se cancela o vence, `cliente.Do` interrumpe la espera y devuelve un error. Y ese error **envuelve** el del contexto, así que se reconoce con lo que aprendiste en el [capítulo 3](https://aaramirez.github.io/go/03-errores-como-valores.html): `errors.Is(err, context.DeadlineExceeded)` es verdadero. Lo mismo pasa con `database/sql` (`db.QueryContext(ctx, …)`) y con casi cualquier biblioteca de entrada y salida.

`cap07-context-y-sincronizacion/plazo/main.go` es el verificador concurrente con un único contexto con plazo para **toda** la revisión. El contexto nace en `main` y baja a cada goroutine:

```
ctx, cancelar := context.WithTimeout(context.Background(), plazo)
defer cancelar()

resultados := make([]servicios.Resultado, len(lista))
var espera sync.WaitGroup
for i, s := range lista {
	espera.Go(func() {
		resultados[i] = servicios.Verificar(ctx, http.DefaultClient, s)
	})
}
espera.Wait()
```

(`espera.Go` es la forma de Go 1.25 de lanzar una goroutine y sumarla al grupo en un solo paso; cada goroutine escribe **su propia casilla** del slice, así que no pisan los mismos datos.) Con el simulador en marcha y un plazo de 500 ms, el programa imprime:

```
pedidos         200     123 ms
pagos           200     255 ms
inventario      200      83 ms
envios          503     203 ms
notificaciones  error   501 ms  Get "http://127.0.0.1:8204/salud/lista": context deadline exceeded
3 de 5 servicios en pie; total 502 ms (plazo 500ms)
```

Solo `notificaciones` vence: tarda unos 900 ms y el plazo es de 500. `envios` no es un error del programa: respondió, con un 503. Con 250 ms vencen `pagos` (tarda unos 250, justo en el borde) y `notificaciones`; con 100 ms solo alcanza a responder `inventario`. Y como el simulador mira el contexto de cada petición, cuando el verificador se va, **el servidor también se entera**: la conexión se cierra y la petición del lado del servidor se cancela. La cancelación cruza la red.

*Diagrama: **El plazo de 500 ms sobre las cinco revisiones, en milisegundos.** Pedidos responde 200 a los unos 120 ms, inventario 200 a los unos 80, pagos 200 a los unos 250 y envios 503 a los unos 200. Notificaciones tardaría unos 900: a los 500 ms vence el plazo y su petición termina con `context deadline exceeded`. El contexto con plazo nace en `main` y baja hasta cada llamada a `Verificar`.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-3))

> **Laboratorio interactivo: El verificador con plazo: baja el tiempo límite y mira qué servicios alcanzan a responder**
>
> Mueve el deslizador del plazo, de 0 a 2000 ms. A la izquierda de la línea del plazo, el servicio alcanzó a responder; a la derecha, vence. Abajo aparece la salida del verificador línea por línea, como la imprime `Resultado.String()`. Prueba tres valores: 500 ms (solo vence notificaciones), 250 ms (pagos queda justo en el borde y también vence) y 100 ms (solo responde inventario). Después cambia a «secuencial»: con un único plazo para toda la cadena, los servicios que quedan al final ni siquiera llegan a empezar. Las duraciones son las de una corrida real, cambian unos milisegundos en cada corrida; el modo secuencial es simulado con las mismas demoras.
>
> Se usa en la página: https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-lab-2

### Práctica (en la terminal): Ponle plazo al verificador y baja el tiempo límite

Vas a correr el verificador concurrente con distintos plazos y a ver qué servicios alcanzan a responder. Necesitas Go 1.25 o más nuevo ([instalador en go.dev/dl](https://go.dev/dl/); en Windows también `winget install GoLang.Go`, en macOS `brew install go`) y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip), sin dependencias que instalar). Abre **dos terminales** en la carpeta del proyecto. En la primera, el simulador (se detiene con Ctrl+C):

```
go run ./cmd/simulador
```

En la segunda, el verificador con cuatro plazos distintos (el programa termina con código de salida 1 si algún servicio falla, y `go run` lo avisa con «exit status 1»; es normal):

```
go run ./cap07-context-y-sincronizacion/plazo
go run ./cap07-context-y-sincronizacion/plazo 500ms
go run ./cap07-context-y-sincronizacion/plazo 250ms
go run ./cap07-context-y-sincronizacion/plazo 100ms
go run ./cap07-context-y-sincronizacion/primerafalla
```

1. Corre cada comando y anota qué servicios dicen `error` y cuánto muestra la columna de milisegundos.
2. Prueba `1s` y `900ms`: ¿en qué plazo deja de vencer `notificaciones`?
3. Corre `primerafalla` (el verificador que se cancela al primer 503, de la última sección del capítulo) y mira el total y el mensaje de error de `pagos` y de `notificaciones`.
4. Detén el simulador (Ctrl+C en la primera terminal) y corre el verificador otra vez con `2s`.

**Qué observar:** sin argumento el plazo es de 2 s y todos responden (`envios` con 503, que es una respuesta, no un error). Con `500ms` vence solo `notificaciones`, con `context deadline exceeded`, y el total ronda los 500 ms en lugar de los 900. Con `250ms` también vence `pagos`, que tarda unos 250 ms, y con `100ms` solo responde `inventario`. En `primerafalla` el total es de unos 205 ms (no 900) y las dos tareas canceladas llevan en su error la causa, `envios respondió 503`. Con el simulador detenido, el error es distinto: la conexión se rechaza (el texto cambia según el sistema operativo), y llega casi al instante: no es un plazo, es una falla de red, el caso del capítulo 3. Con `1s` ya no vence nadie; con `900ms` todavía vence `notificaciones` (tarda unos 902-907 ms, apenas más que el plazo), así que el plazo mínimo para que alcance está entre 900 ms y 1 s. Las milésimas varían un poco en cada corrida.

## Fugas de goroutines y cómo detectarlas

Con la idea del contexto, la fuga de la primera sección tiene dos arreglos. El de verdad, el de esta sección, es que cada goroutine tenga **una salida**: que su espera y su envío miren a `ctx.Done()`. Esto es `primeroSinFuga` en `fuga/main.go`:

```
func primeroSinFuga() int {
	ctx, cancelar := context.WithCancel(context.Background())
	defer cancelar() // al volver, avisa a las demás

	salida := make(chan int)
	for _, d := range demoras {
		go func() {
			select {
			case <-time.After(d * time.Millisecond): // el trabajo
			case <-ctx.Done():
				return
			}
			select {
			case salida <- int(d): // entregar...
			case <-ctx.Done():     // ...o irse si ya nadie recibe
			}
		}()
	}
	return <-salida
}
```

Dos detalles. `defer cancelar()` se ejecuta cuando la función vuelve, **justo después** de recibir la primera respuesta: ese es el aviso. Y cada espera es un `select` con `ctx.Done()`: sin esa rama, la goroutine no tiene cómo enterarse. Hay un arreglo más barato para este caso concreto: un canal **con búfer** de tamaño igual al número de goroutines (`make(chan int, len(demoras))`) permite que todas envíen sin esperar a nadie, y la fuga desaparece sin contexto. Pero solo sirve para un envío por goroutine; en cuanto la goroutine espera algo más, el contexto es lo que hace falta.

Detectar una fuga, en cambio, es más difícil que arreglarla, porque no falla nada. Hay cuatro herramientas, de la más simple a la más completa:

1. **Contar.** `runtime.NumGoroutine()` devuelve cuántas hay vivas. Si crece con cada petición y nunca baja, hay fuga. Es lo que hace `fuga/main.go`, y también se puede publicar como métrica.
2. **Mirar quiénes son.** El perfil de goroutines de `pprof` (la herramienta de Go que muestra qué hace un programa por dentro: memoria, procesador, goroutines) lista cada una con su pila: en un servidor con `net/http/pprof`, la dirección `/debug/pprof/goroutine?debug=2` muestra todas y dónde está bloqueada cada una. Las miles de goroutines bloqueadas en la misma línea son la fuga. El [capítulo 8](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html) explica `pprof`.
3. **El perfil `goroutineleak` (Go 1.27).** Es un perfil nuevo del paquete `runtime/pprof` que lista solo las goroutines que **nunca podrán despertar**. Funciona con ayuda del recolector de basura (*garbage collector*, la parte del tiempo de ejecución que libera la memoria que ya nadie usa): si una goroutine está bloqueada esperando un canal, y ese canal ya no lo alcanza ninguna goroutine que pueda correr, ese canal no se va a despertar nunca. Llegó como experimento en Go 1.26 y es general desde Go 1.27, y sus propias notas avisan que detecta una clase grande de fugas, no todas. `cap07-context-y-sincronizacion/detectar/main.go` provoca la fuga con plazos vencidos y la pide:

```
goroutines al empezar: 1
plazo vencido
plazo vencido
plazo vencido
goroutines después de 3 revisiones con plazo vencido: 4
goroutineleak profile: total 3
  bloqueada en main.revisarConPlazo.func1
```

4. **En las pruebas.** El paquete `testing/synctest` (general desde Go 1.25) corre una prueba en una «burbuja» con reloj falso, y si las goroutines de la burbuja quedan bloqueadas para siempre, la prueba falla. El capítulo 8 lo usa. Existe también la biblioteca `goleak`, de terceros, que comprueba al final de una prueba que no sobren goroutines; este proyecto no la usa.

Por último, la forma más barata de no tener fugas es no necesitarlas: lanza goroutines **con un dueño**, un `WaitGroup` o un grupo que las espera y un contexto que las puede cancelar. Una goroutine lanzada con `go f()` y olvidada es el origen de casi toda fuga.

### Práctica (en la terminal): Cuenta las goroutines que se fugan

Vas a correr tres programas que no necesitan el simulador: el primero cuenta goroutines antes y después, el segundo le pide la lista de fugas al propio runtime y el tercero dibuja un árbol de contextos y cancela una rama. Desde la carpeta `verificador-go`:

```
go run ./cap07-context-y-sincronizacion/fuga
go run ./cap07-context-y-sincronizacion/detectar
go run ./cap07-context-y-sincronizacion/arbol
```

1. En `fuga`, mira los tres números y la explicación de la última línea.
2. Abre `fuga/main.go` y cambia `primeroConFuga` para que el canal tenga búfer: `make(chan int, len(demoras))`. Vuelve a correr y mira cuántas goroutines quedan.
3. En `detectar`, mira cuántas goroutines dice `goroutineleak` y dónde están bloqueadas. Si tu Go es anterior a 1.27, el programa lo avisa (el perfil llegó en Go 1.27).
4. En `arbol/main.go`, cambia el plazo de `revision`, `500*time.Millisecond`, por `50*time.Millisecond`, y vuelve a correr: ¿cómo cambia el motivo por el que se detienen `revision` y `traza`?

**Qué observar:** `fuga` termina con 13 goroutines (la principal y 12 perdidas, cuatro por cada llamada con fuga), y la versión sin fuga no suma ninguna. Con el búfer del paso 2, las dos cifras bajan a 1: todas las goroutines pudieron enviar y salir. En `detectar`, el contador de goroutines sube a 4 (la principal y tres que quedaron bloqueadas al enviar) y el perfil dice `total 3`, con la función que las lanzó: la fuga queda señalada con nombre. En `arbol`, `peticion`, `revision` y `traza` se detienen por cancelación y `aparte` termina su trabajo; con el plazo de 50 ms, `revision` y `traza` se detienen por plazo (`context deadline exceeded`) antes de que se cancele `peticion`: un plazo corto en un hijo no afecta a su padre ni a las otras ramas.

## Memoria compartida: `sync.Mutex`, `RWMutex` y `sync.Once`

El capítulo 6 dio el consejo de Go: *no te comuniques compartiendo memoria; comparte memoria comunicándote*. Casi siempre es el camino. Pero a veces hay un dato que **tiene** que ser compartido, como una tabla con el último resultado de cada servicio que varias goroutines actualizan y otras leen. Ahí entra la **sincronización** (*synchronization*): las reglas para que dos goroutines no pisen el mismo dato.

> **Imagínalo así.** Piensa en el cuaderno de cuentas de la tienda de barrio, con un solo lápiz. Si dos personas escriben a la vez en la misma línea, una borra lo de la otra. La solución: **el lápiz es el candado**. Quien lo tiene escribe; el otro espera a que lo suelte. Ese es un **mutex** (*mutual exclusion*, exclusión mutua): `Lock()` toma el lápiz, `Unlock()` lo suelta. Y si muchos solo quieren **leer** el cuaderno, no hace falta turno: pueden mirar todos a la vez, y solo se pide el lápiz para escribir. Eso es un candado de lectura y escritura.

`cap07-context-y-sincronizacion/tablero/main.go` guarda los resultados en un mapa compartido, protegido por un `sync.RWMutex` (*read-write mutex*, mutex de lectura y escritura). El mutex va **junto al dato que protege**, dentro del mismo struct:

```
type Tablero struct {
	mu         sync.RWMutex
	resultados map[string]servicios.Resultado
}

func (t *Tablero) Guardar(r servicios.Resultado) {
	t.mu.Lock()
	defer t.mu.Unlock()
	t.resultados[r.Servicio.Nombre] = r
}

func (t *Tablero) Consultar(nombre string) (servicios.Resultado, bool) {
	t.mu.RLock()
	defer t.mu.RUnlock()
	r, ok := t.resultados[nombre]
	return r, ok
}
```

Hay un patrón y tres reglas. El patrón: `Lock()` seguido de `defer Unlock()`, para que el candado se suelte pase lo que pase, incluso si la función sale por un `return` anticipado o un `panic`. Las reglas: (1) el **valor cero** de un `Mutex` ya sirve, no hay que inicializarlo; (2) un mutex **no se copia** después de usarse (`go vet` lo detecta como `copylocks`), así que el struct que lo contiene se pasa por puntero; (3) la **sección crítica** (*critical section*), lo que está entre `Lock` y `Unlock`, debe ser lo más corta posible, y sin esperar a la red ni al disco: mientras un candado está tomado, todos los demás esperan.

`RWMutex` distingue `RLock` (muchos a la vez) de `Lock` (uno solo, y sin lectores). Suena siempre mejor, pero no lo es: es más pesado que un `Mutex` común y solo compensa cuando hay muchas más lecturas que escrituras. Empieza con `sync.Mutex`.

El tercer actor de `sync` es `sync.Once`: ejecuta una función **una sola vez**, aunque cien goroutines la pidan a la vez, y a todas les entrega el resultado cuando termina. `tablero` lo usa para leer `servicios.txt`:

```
var cargarUnaVez sync.Once

func listaDeServicios() ([]servicios.Servicio, error) {
	cargarUnaVez.Do(func() {
		fmt.Println("(leyendo servicios.txt: esto se imprime una sola vez)")
		lista, errLista = servicios.Leer("servicios.txt")
	})
	return lista, errLista
}
```

El programa pide la lista desde tres goroutines a la vez, y el aviso sale una sola vez. Con el simulador en marcha, imprime (el orden es el alfabético de los nombres):

```
(leyendo servicios.txt: esto se imprime una sola vez)
envios          503     204 ms
inventario      200      86 ms
notificaciones  200     905 ms
pagos           200     255 ms
pedidos         200     125 ms
```

Desde Go 1.21, `sync.OnceValue(f)` empaqueta el mismo patrón: devuelve una función que calcula el valor la primera vez y lo recuerda.

## Operaciones atómicas

Para un dato tan simple como un contador, un mutex es demasiado. El paquete `sync/atomic` ofrece **operaciones atómicas** (*atomic operations*): leer, sumar o escribir en un solo paso **indivisible**, que ninguna otra goroutine puede interrumpir a la mitad. Se usan los tipos `atomic.Int64`, `atomic.Bool` y `atomic.Pointer[T]` (desde Go 1.19):

```
var contador atomic.Int64
contador.Add(1)          // suma 1, sin candado
total := contador.Load() // lee el valor actual
```

Para qué sirve cada cosa, en una línea: el **canal** cuando un dato tiene un solo dueño; la **operación atómica** para un contador o una bandera; el **mutex** para varios campos que deben cambiar juntos o un mapa; el **`Once`** para algo que se inicializa una vez. Para ver la diferencia en limpio, `cap07-context-y-sincronizacion/contador/main.go` suma 1 desde 1.000 goroutines, 1.000 veces cada una: el total correcto es 1.000.000.

*Diagrama: **Elige por lo que quieres proteger.** Cuatro filas: un dato con un solo dueño va en un canal; un contador o una bandera, en una operación atómica (`atomic.Int64`); varios campos o un mapa, en un `Mutex` (o `RWMutex` si casi todo son lecturas); algo que se hace una sola vez, en `sync.Once`. Abajo: esperar a que terminen es `WaitGroup`, cancelar es `context`, y comprobar que no hay carreras es `go test -race`.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-4))

## Carreras de datos y el detector `-race`

El contador tiene tres versiones. La primera no protege nada:

```
contador := 0
// ... 1.000 goroutines, cada una: for range 1000 { contador++ }
```

`contador++` parece un solo paso, pero son tres: **leer** el valor, **sumarle 1** y **escribir** el resultado. Si dos goroutines hacen esos tres pasos entrecruzados, las dos leen el mismo valor, las dos suman 1 y las dos escriben el mismo resultado: se hicieron dos sumas y el contador subió una vez. Eso es una **carrera de datos** (*data race*): dos goroutines acceden a la misma variable al mismo tiempo y al menos una escribe. El resultado deja de ser predecible. Estas son tres corridas de `sin`, una de `mutex` y una de `atomico` (en una máquina de 8 núcleos):

```
sin      esperado 1000000, obtenido 678847 (faltan 321153)
sin      esperado 1000000, obtenido 585066 (faltan 414934)
sin      esperado 1000000, obtenido 564991 (faltan 435009)
mutex    esperado 1000000, obtenido 1000000 (faltan 0)
atomico  esperado 1000000, obtenido 1000000 (faltan 0)
```

La versión sin protección se pierde de un tercio a casi la mitad de las sumas, y **cambia en cada corrida**: la señal clásica de una carrera. Los números exactos de ti serán otros. Las otras dos dan siempre 1.000.000.

*Diagrama: **Una carrera de datos paso a paso.** El contador vale 0 y dos goroutines, A y B, ejecutan `contador++`, que son tres pasos: leer, sumar y escribir. Arriba, sin protección: A lee 0, B lee 0, A escribe 1 y B escribe 1; se hicieron dos sumas y el contador quedó en 1. Abajo, con un mutex: A toma el candado, hace sus tres pasos y lo suelta; solo entonces B toma el candado, lee 1 y escribe 2. El resultado es 2.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-5))

Una carrera es traicionera porque a veces no se nota: con pocas goroutines o poca carga puede dar el resultado correcto mil veces y fallar la mil uno. Por eso Go trae un detector. La bandera `-race` compila el programa con instrumentación que vigila cada acceso a memoria, y cuando dos goroutines chocan sin sincronización, imprime un informe con la pila de cada una:

```
WARNING: DATA RACE
Read by goroutine 8:
  main.sumarSin.func1()
      …/contador/main.go:28 +0x…
Previous write by goroutine 7:
  main.sumarSin.func1()
      …/contador/main.go:28 +0x…
Goroutine 8 (running) created at:
  main.sumarSin()
      …
```

El formato es el que documenta go.dev; aquí va abreviado, y los números y las direcciones varían. Lo que importa es leerlo: dice **qué línea leyó, qué línea escribió antes, y dónde se creó cada goroutine**. Hay tres cosas que saber de `-race`:

- **Pide cgo y un compilador de C.** *cgo* es el mecanismo de Go para llamar código C. Go lo activa solo si encuentra un compilador de C en el sistema; si no, hay que instalar uno y poner `CGO_ENABLED=1` a mano. En Linux y macOS suele bastar con las herramientas de desarrollo instaladas. En Windows pide un `gcc` (por ejemplo, el de MSYS2, *Minimal SYStem 2*, un entorno de herramientas de Unix para Windows) y la variable `CGO_ENABLED=1`.
- **Solo ve las carreras que ocurren en esa corrida.** Si el código no ejecuta el camino con la carrera, no la ve: por eso se usa sobre las pruebas (`go test -race ./...`), que recorren más caminos.
- **Es lento y gasta memoria**: según la documentación, en un programa típico la memoria sube de 5 a 10 veces y el tiempo de 2 a 20 veces. Se usa en pruebas y en integración continua (*continuous integration*, CI: el servidor que corre las pruebas en cada cambio), no en producción.

> **Laboratorio interactivo: Una carrera de datos en cámara lenta: dos goroutines suman al mismo contador**
>
> Dos goroutines, A y B, suman 2 veces cada una al mismo contador: el resultado correcto es 4. Cada suma son tres pasos (leer, sumar, escribir). Tú decides quién avanza: pulsa «Avanza A» o «Avanza B», o deja que el azar elija. Primero con «sin protección»: busca el orden en que las dos leen el mismo valor y comprueba que el total queda corto. Después cambia a «con mutex»: el candado impide que B lea mientras A está en el medio de sus tres pasos. Y con «atómico» la suma es un solo paso, así que no hay nada en medio donde colarse. El botón «1.000 corridas al azar» cuenta cuántas veces sale 4 en cada modo. Es una simulación de los pasos; no mide un programa real.
>
> Se usa en la página: https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-lab-3

### Práctica (en la terminal): Provoca una carrera y mírala con `-race`

Vas a correr el contador tres veces sin protección, con mutex y con operaciones atómicas, y después con el detector de carreras. Desde la carpeta `verificador-go` (no necesita el simulador):

```
go run ./cap07-context-y-sincronizacion/contador sin
go run ./cap07-context-y-sincronizacion/contador sin
go run ./cap07-context-y-sincronizacion/contador mutex
go run ./cap07-context-y-sincronizacion/contador atomico
```

1. Corre `sin` varias veces y anota los resultados. ¿Alguna vez llega a 1.000.000?
2. Corre `mutex` y `atomico` varias veces.
3. Ahora con el detector. Necesitas cgo (el mecanismo de Go para llamar código C, que Go activa solo si encuentra un compilador de C; si no, `CGO_ENABLED=1` a mano) y un compilador de C: en Linux, `gcc` (suele venir con las herramientas de desarrollo); en macOS, las herramientas de línea de comandos de Xcode (`xcode-select --install`); en Windows, un `gcc` como el de MSYS2 y `CGO_ENABLED=1`.

```
# Windows (PowerShell)
$env:CGO_ENABLED = "1"
go run -race ./cap07-context-y-sincronizacion/contador sin
go run -race ./cap07-context-y-sincronizacion/contador mutex

# macOS y Linux
go run -race ./cap07-context-y-sincronizacion/contador sin
go run -race ./cap07-context-y-sincronizacion/contador mutex
```

**Qué observar:** `sin` da un número distinto y menor que 1.000.000 en cada corrida; `mutex` y `atomico` dan siempre 1.000.000. Con `-race`, la versión `sin` imprime uno o varios informes `WARNING: DATA RACE` que señalan la línea `contador++`, y el programa termina con código de salida 66, el que usa el detector; la versión `mutex` no imprime ningún informe. Si `-race` falla con un error sobre cgo o `gcc`, es porque falta el compilador de C: no es un error de tu código.

## `errgroup`: un grupo de tareas que se cancela si una falla

El verificador puede aún mejorar. Si `envios` ya respondió con un 503, a veces conviene **dejar de esperar al resto**: el problema ya se encontró. Combinar `WaitGroup` con un contexto que se cancela al primer fallo es un patrón tan común que existe una biblioteca para él: `errgroup`, del módulo `golang.org/x/sync`. Es una biblioteca mantenida por el propio equipo de Go, pero **no es parte de la biblioteca estándar** ni está en este proyecto, así que aquí va como fragmento:

```
g, ctx := errgroup.WithContext(ctx)
for _, s := range lista {
	g.Go(func() error {
		r := servicios.Verificar(ctx, http.DefaultClient, s)
		if !r.OK() {
			return fmt.Errorf("%s: %v", s.Nombre, r)
		}
		return nil
	})
}
err := g.Wait() // el primer error que devolvió alguna tarea
```

`errgroup.WithContext` devuelve un grupo y un contexto derivado, que **se cancela la primera vez que una tarea devuelve un error** (o cuando `Wait` retorna). `g.Wait()` espera a todas y devuelve ese primer error. Y `g.SetLimit(n)` limita cuántas corren a la vez, el *worker pool* del capítulo 6 sin escribir el canal. Se instala con `go get golang.org/x/sync`, algo que veremos en el [capítulo 9](https://aaramirez.github.io/go/09-herramientas.html).

La biblioteca no hace magia: lo mismo se arma con lo que ya conoces. `cap07-context-y-sincronizacion/primerafalla/main.go` usa `sync.WaitGroup.Go` y `context.WithCancelCause`:

```
ctx, cancelar := context.WithCancelCause(context.Background())
defer cancelar(nil)
// ...
espera.Go(func() {
	r := servicios.Verificar(ctx, http.DefaultClient, s)
	resultados[i] = r
	if !r.OK() && r.Err == nil { // respondió, pero no con 200: es una falla de verdad
		cancelar(fmt.Errorf("%s respondió %d", s.Nombre, r.Estado))
	}
})
```

Cuando `envios` responde 503, llama a `cancelar` con la causa. Las tareas que seguían esperando (`pagos` y `notificaciones`) reciben el aviso y salen, en lugar de esperar los 250 y 900 ms que les faltaban:

```
pedidos         200     125 ms
pagos           error   205 ms  Get "http://127.0.0.1:8201/salud/lista": envios respondió 503
inventario      200      85 ms
envios          503     205 ms
notificaciones  error   205 ms  Get "http://127.0.0.1:8204/salud/lista": envios respondió 503
total 205 ms; causa de la cancelación: envios respondió 503
```

El total pasa de unos 900 a unos 205 ms. Fíjate en dos cosas. La causa de la cancelación llegó hasta el mensaje de error de las tareas canceladas. Y `inventario` y `pedidos`, que ya habían terminado, conservan su resultado. La elección entre «esperar a todos» o «cancelar al primer fallo» es del programa: para un tablero que muestra el estado de los cinco servicios hay que esperar a todos; para un paso previo a un despliegue (si falla uno, no sigas), el primer fallo basta.

*Diagrama: **Un grupo de tareas que se cancela si una falla, en milisegundos.** Cinco servicios se revisan a la vez con un contexto compartido. Inventario responde 200 a los 80 ms y pedidos a los 120. Envios responde 503 a los 200 ms y su falla llama a `cancelar` con la causa. Pagos y notificaciones, que tardarían 250 y 900 ms, se interrumpen a los 200 ms con el error del contexto. El grupo termina en unos 205 ms en lugar de esperar 900.* ([ver el diagrama](https://aaramirez.github.io/go/07-context-y-sincronizacion.html#07-diagrama-6))

> **En la práctica.** En un servidor HTTP (*HyperText Transfer Protocol*, el protocolo de la web) de Go cada petición trae su contexto (`r.Context()`), y el paquete lo cancela solo cuando el cliente cierra la conexión: un servicio bien escrito pasa ese contexto a la base de datos (`db.QueryContext(ctx, …)`) y a las llamadas a otros servicios, y así, cuando el usuario se va, todo el trabajo que se había encadenado se detiene. Es el patrón de este capítulo en producción: el simulador del proyecto lo hace, y el capítulo 10 lo hace en el servicio completo. La regla del equipo se vuelve una frase fácil de revisar en una revisión de código: «toda función que hace entrada y salida recibe `ctx` como primer parámetro». Cuando falta, el síntoma es el de la primera sección: goroutines y conexiones que se acumulan sin error, hasta que el servicio se queda sin memoria.

## Lo que te llevas

**Toda operación que puede tardar recibe un `context` y respeta su cancelación.** El problema era que el verificador de Gonzalo esperaba al servicio más lento y que las goroutines que ya no hacían falta no se enteraban. La respuesta es `context.Context`: un valor que nace en la raíz del programa (`Background`), se deriva en un árbol (`WithCancel`, `WithTimeout`, `WithValue`) y baja como **primer parámetro** por toda la cadena de llamadas hasta la petición de red. Cancelar un nodo cancela a sus descendientes; `ctx.Done()` es el canal que cada goroutine mira en su `select`; `ctx.Err()` y `context.Cause` dicen por qué. Sin esa salida, una goroutine bloqueada es una **fuga**, que se detecta con `runtime.NumGoroutine`, los perfiles de `pprof` (incluido `goroutineleak` desde Go 1.27) y las pruebas. Y cuando hay memoria compartida de verdad, se protege con un `sync.Mutex` (o `RWMutex`), una operación **atómica** para un contador, `sync.Once` para lo que se hace una vez, y se comprueba con `go test -race`. Un grupo que se cancela al primer error (`errgroup`) es la unión de las dos mitades. En el siguiente capítulo, [Pruebas, benchmarks y perfiles](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html), el verificador se prueba con un doble de prueba y un reloj falso (`testing/synctest`), para comprobar plazos como estos sin esperar de verdad.

## Pruébate

### Pruébate

- **¿Qué es una fuga de goroutines y por qué no da ningún error?**
  Respuesta: Una goroutine que queda bloqueada para siempre, sin que nadie la espere ni pueda despertarla (por ejemplo, enviando a un canal que nadie va a leer). No falla nada: solo sube el número de goroutines y el consumo de memoria hasta que el programa se queda sin recursos.
- **¿Qué ve una goroutine de un `context.Context` y qué hace con `ctx.Done()`?**
  Respuesta: Ve un canal, `ctx.Done()`, que se cierra cuando el contexto se cancela o vence su plazo; la goroutine lo mira dentro de un `select` junto a su trabajo y se va si se cierra. `ctx.Err()` dice por qué: `context.Canceled` o `context.DeadlineExceeded`.
- **¿Por qué se llama siempre a `cancelar`, aunque el plazo ya haya vencido?**
  Respuesta: Porque libera los temporizadores y las referencias que el contexto reservó. `go vet` avisa si se olvida; la forma habitual es `defer cancelar()` justo después de crear el contexto.
- **En el árbol de contextos, ¿qué pasa al cancelar `revision`, el nodo con plazo de 500 ms que está dentro de `peticion`?**
  Respuesta: Se cancelan `revision` y todos sus descendientes (pedidos, notificaciones e inventario), pero no `peticion` (su padre), ni `pagos` (otra rama de `peticion`), ni `aparte`.
- **¿Por qué `contador++` desde varias goroutines da un resultado distinto cada vez?**
  Respuesta: Porque son tres pasos (leer, sumar, escribir) y otra goroutine puede colarse entre ellos: dos leen el mismo valor y una escritura pisa a la otra. Es una carrera de datos.
- **¿Cuándo basta una operación atómica y cuándo hace falta un mutex?**
  Respuesta: La atómica sirve para una sola variable simple (un contador, una bandera). Si varios campos deben cambiar juntos, o es un mapa, hace falta un mutex que proteja toda la sección.
- **¿Qué detecta `-race` y qué no?**
  Respuesta: Detecta carreras de datos que ocurren de verdad durante esa ejecución, con la pila de cada acceso; no ve las que el programa no llegó a ejecutar. Necesita cgo y un compilador de C, y vuelve el programa varias veces más lento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué problema resuelve `context.WithoutCancel` y en qué casos un trabajo debe seguir aunque la petición se cancele?
   Pista: busca «context.WithoutCancel Go».
2. ¿Qué diferencia hay entre `context.WithTimeout` y `context.WithTimeoutCause`, y para qué sirve poner una causa?
   Pista: busca «context.WithTimeoutCause».
3. ¿Qué es el modelo de memoria de Go y qué significa que un evento «ocurre antes» (*happens-before*) que otro?
   Pista: busca «The Go Memory Model happens before».
4. ¿Qué hace `sync.Cond` y cuándo se prefiere a un canal?
   Pista: busca «sync.Cond Wait Signal Broadcast».
5. ¿Qué es `sync.Map`, en qué casos conviene más que un mapa con `Mutex` y por qué no es un reemplazo general?
   Pista: lee la documentación de `sync.Map` en pkg.go.dev.
6. ¿Qué hace `context.AfterFunc` y qué problema resuelve frente a lanzar una goroutine que espere a `ctx.Done()`?
   Pista: lee `AfterFunc` en la documentación del paquete `context`.

## Para saber más

### Para saber más

- [Go Concurrency Patterns: Context](https://go.dev/blog/context) · el artículo del blog de Go (2014) que presenta context, con un ejemplo completo de cancelación, en inglés
- [Contexts and structs](https://go.dev/blog/context-and-structs) · por qué el contexto se pasa como parámetro y no se guarda en un struct, en inglés
- [Data Race Detector](https://go.dev/doc/articles/race_detector) · la guía oficial de -race: formato del informe, requisitos y costo, en inglés
- [The Go Memory Model](https://go.dev/ref/mem) · la especificación de cuándo una goroutine ve lo que escribió otra, en inglés
- [Package context](https://pkg.go.dev/context) · la documentación del paquete, con todas las funciones de derivación
- [Package errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup) · la biblioteca para grupos de tareas que se cancelan, en inglés
- [Notas de Go 1.27](https://go.dev/doc/go1.27) · incluye el perfil goroutineleak, ya general, en inglés
