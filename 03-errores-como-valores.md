---
titulo: "Errores como valores"
curso: "Go"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/go/03-errores-como-valores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Errores como valores

*Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, no quiere que su verificador le diga solo «falló»: quiere saber si el servicio está caído, si tardó demasiado o si responde, pero enfermo. Go no tiene excepciones: cada función devuelve su error como un valor más y quien la llama decide qué hacer. Este capítulo enseña a devolverlo, a agregarle contexto en cada capa, a preguntarle qué es, a limpiar con defer pase lo que pase y a dejar panic para lo que no debería ocurrir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/03-errores-como-valores.html.

## `if err != nil`: el error como un valor más

El verificador de Gonzalo ya lee su lista de servicios y, en el capítulo 5, revisará los cinco a la vez. Pero antes tiene que contestar una pregunta más difícil que «¿cuánto tardó?»: **¿qué pasó cuando algo salió mal?** Esa palabra, «algo», esconde tres historias distintas. El servicio puede estar caído (nadie atiende esa dirección), puede tardar demasiado (se acabó la paciencia del verificador) o puede responder, pero con un 503, es decir, «estoy vivo, pero enfermo». Cada una pide una reacción distinta, y para distinguirlas el programa necesita que los errores sean algo que se pueda **mirar**, no solo imprimir.

> **Imagínalo así.** Piensa en una cadena de ventanillas, como en un trámite de oficina. Si el sello falla en la ventanilla 3, hay dos formas de avisar. Una es tocar la alarma del edificio: suena en todos los pisos y alguien, lejos de allí, decide qué hacer; nadie en el camino supo qué pasó. La otra es que la ventanilla 3 devuelva el formulario a la 2 con una nota grapada, la 2 le agregue la suya y se lo pase a la 1. La primera es una **excepción** (*exception*): el aviso salta de golpe hasta quien sabe atraparlo. La segunda es la que eligió Go: el error es un **valor** (*value*) que sube por el mismo camino por el que bajó la llamada, y cada ventanilla puede leerlo, anotarlo y decidir.

En Go, una función que puede fallar devuelve el error como **último valor de retorno** (las funciones con varios valores de retorno son del [capítulo 2](https://aaramirez.github.io/go/02-el-lenguaje.html)). Si todo salió bien, ese valor es `nil` (la nada: «sin error»). Quien llama lo recibe y lo revisa en la línea siguiente. Es el patrón más repetido de todo el lenguaje, y ya lo usa `servicios.Leer`, del proyecto:

```
lista, err := servicios.Leer("servicios.txt")
if err != nil {
	fmt.Println("error:", err)
	os.Exit(1)
}
```

Cuatro cosas conviene notar. Primera: el error es un valor **ordinario**, de un tipo llamado `error` (el nombre es del lenguaje; la sección siguiente explica qué es), que se guarda en una variable, se pasa a otra función, se compara o se imprime como cualquier otro. Segunda: no hay `try` ni `catch`: el flujo de control es el `if` de siempre, y cada punto donde algo puede fallar se ve en el código. Tercera: el compilador no te obliga a mirar el error (puedes ignorarlo con `_`), pero si declaras `err` y nunca lo usas, el programa no compila, y herramientas como `go vet` y los linters (analizadores de código) avisan de los errores que se descartan. Cuarta: quien recibe un error **decide**: lo muestra, lo reintenta, lo traduce a otro error o lo devuelve a su propio llamador. En Python eso sería un `try/except` alrededor de la llamada; en JavaScript, un `try/catch` o un `.catch()`; en Go, el `if err != nil` justo debajo.

*Diagrama: **El camino de un error: en Go y con excepciones.** Arriba, en Go: `main` llama a `Revisar`, que llama a `Comprobar`, que llama a `cliente.Get`. `Get` falla y devuelve un error; cada capa lo recibe, le agrega una frase de contexto con `%w` y lo devuelve a la de arriba, hasta que `main` decide qué hacer. Abajo, con excepciones: el error salta de golpe desde `Get` hasta el `catch` de `main`, y las capas intermedias ni se enteran.* ([ver el diagrama](https://aaramirez.github.io/go/03-errores-como-valores.html#03-diagrama-1))

Hay una trampa de diseño que el verificador ya muestra. `servicios.Verificar` devuelve un `Resultado` cuyo campo `Err` es `nil` cuando el servicio **respondió**, aunque haya respondido 503. Para Go, «la llamada funcionó» y «el servicio está sano» son preguntas distintas: un 503 llegó completo, así que no es un error de la llamada. Si Gonzalo quiere tratarlo como un fallo, es una decisión **suya**, y la toma con un error propio. De eso se ocupa la sección siguiente.

## La interfaz `error` y los errores propios

¿Qué es, entonces, ese tipo `error`? Es una **interfaz** (*interface*): una lista de métodos que un tipo debe tener. La de `error` está declarada en el propio lenguaje y tiene un único método:

```
type error interface {
	Error() string
}
```

Cualquier tipo que tenga un método `Error() string` **es** un error, sin declarar nada más (el capítulo 4 explica por qué: las interfaces de Go se cumplen en silencio). Hay dos formas cortas de crear uno. `errors.New("texto")` devuelve un error que solo tiene un texto, y `fmt.Errorf("texto %d", n)` hace lo mismo con formato. Para casos como «el archivo no existe», la biblioteca estándar usa un **error centinela** (*sentinel error*): un valor fijo, declarado una vez, que todos comparan. Por convención su nombre empieza con `Err`:

```
// ErrSinLista es un error centinela: un valor fijo que se compara con errors.Is.
var ErrSinLista = errors.New("la lista de servicios está vacía")
```

Pero a veces el texto no basta: Gonzalo quiere saber **qué estado** devolvió el servicio sin tener que leerlo de una frase. Para eso se define un **error propio** (*custom error*): un tipo cualquiera, casi siempre un struct (del capítulo 2), con un método `Error()`. La convención es nombrarlo con el sufijo `Error` o con el prefijo `Err`, como `fs.PathError` o el `ErrServicio` del proyecto:

```
// ErrServicio es un error propio: el servicio respondió, pero no con 200.
type ErrServicio struct {
	Nombre string
	Estado int
}

func (e *ErrServicio) Error() string {
	return fmt.Sprintf("el servicio respondió %d", e.Estado)
}
```

El método tiene **receptor por puntero** (`*ErrServicio`, tema del capítulo 2), así que el error que se devuelve es un puntero: `&ErrServicio{Nombre: "envios", Estado: 503}`. Lo valioso es que el error ahora **lleva datos**: quien lo reciba puede leer `Estado` como un campo, no adivinarlo de un texto.

*Diagrama: **La interfaz `error` y quién la cumple.** Arriba, la interfaz `error`, que pide un único método, `Error() string`. Abajo, cuatro tipos que la cumplen sin declararlo: el de `errors.New` (un texto), el `ErrServicio` del verificador (nombre y estado), el `fs.PathError` de la biblioteca (operación, ruta y el error de abajo) y el `net.OpError` (el error de red al marcar a un servicio). En el recuadro de abajo, una función con dos valores de retorno: `(lista, nil)` si todo salió bien, `(nil, err)` si algo falló.* ([ver el diagrama](https://aaramirez.github.io/go/03-errores-como-valores.html#03-diagrama-2))

Como la tradición es devolver errores, hay una trampa famosa que conviene conocer desde ya. Una interfaz guarda **dos cosas**: el tipo del valor y el valor mismo. Una interfaz es `nil` solo cuando ambas están vacías. Si una función devuelve un puntero `nil` de un tipo concreto dentro de un `error`, la interfaz ya tiene tipo, y `err != nil` da verdadero:

```
func comprobar() error {
	var e *ErrServicio // un puntero nil
	return e           // ¡no devuelve nil!: (tipo *ErrServicio, valor nil)
}

err := comprobar()
fmt.Println(err != nil) // true
```

La regla práctica: cuando no hay error, devuelve `nil` **literal** (`return nil`), nunca una variable de un tipo concreto que resultó estar vacía. El capítulo 4 retoma las dos mitades de una interfaz.

## Envolver errores con `%w`, y revisarlos con `errors.Is` y `errors.As`

Un error que sube por tres capas sin comentarios dice poco. Si `main` solo ve «connection refused», no sabe **a quién** le marcó el verificador. Por eso cada capa agrega su contexto antes de devolver el error, y lo hace con `fmt.Errorf` y el verbo `%w` (de *wrap*, **envolver**, *wrapping*): crea un error nuevo cuyo texto incluye una frase propia **y guarda dentro al error original**. Desde Go 1.13 (2019) es la forma estándar:

```
func Comprobar(cliente *http.Client, s servicios.Servicio) error {
	resp, err := cliente.Get(s.URL)
	if err != nil {
		return fmt.Errorf("comprobar %s: %w", s.Nombre, err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("comprobar %s: %w", s.Nombre, &ErrServicio{Nombre: s.Nombre, Estado: resp.StatusCode})
	}
	return nil
}
```

Las otras dos capas son una línea cada una. `Revisar` (la función que revisa los cinco servicios, `errors.Join` incluido, que se explica más abajo) agrega la segunda, en `revision.go`, y `main` agrega la tercera, en `errores/main.go`:

```
// en Revisar: la segunda capa envuelve los fallos que junta errors.Join
return fmt.Errorf("revisar los servicios: %w", errors.Join(fallas...))

// en main: la tercera capa
err = fmt.Errorf("arrancar el verificador: %w", err)
```

Con tres capas, el error que llega a `main` se lee como una frase de afuera hacia adentro: `arrancar el verificador: revisar los servicios: comprobar envios: el servicio respondió 503`. Es la primera línea del resumen que imprime el programa `errores` con el simulador en marcha; la línea siguiente es el error de `notificaciones`, que `errors.Join` junta aparte. Lo importante es lo que ya no se ve: el `*ErrServicio` sigue **vivo dentro** de esa frase. Quien recibe el error lo puede recorrer, capa por capa, con dos funciones del paquete `errors`:

- **`errors.Is(err, objetivo)`** (*is*) pregunta «¿hay en esta cadena **este** error?». Sirve para centinelas: `errors.Is(err, fs.ErrNotExist)` es verdadero si, en alguna capa, el error original fue «el archivo no existe». Compara cada eslabón con el objetivo, desenvolviendo uno a uno.
- **`errors.As(err, &destino)`** (*as*) pregunta «¿hay en esta cadena un error **de este tipo**?» y, si lo hay, lo deja en `destino` para leer sus campos. Sirve para errores propios: `errors.As(err, &enfermo)`, con `var enfermo *ErrServicio`, entrega el 503 y su estado.

*Diagrama: **La cadena de errores y cómo la recorren `errors.Is` y `errors.As`.** Arriba, con `%w` en las tres capas: «arrancar el verificador» envuelve a «revisar los servicios», que envuelve a «comprobar envios», que envuelve al `*ErrServicio` con el estado 503. `errors.As` llama a `Unwrap` capa por capa, pregunta en cada una si es un `*ErrServicio` y lo encuentra en la cuarta. (Entre la segunda y la tercera capa, el programa tiene además el `errors.Join` de `Revisar`; no cambia la lectura.) Abajo, si una capa usa `%v` en lugar de `%w`, la cadena se corta en esa capa: el texto sigue igual, pero `errors.As` ya no llega al error de fondo.* ([ver el diagrama](https://aaramirez.github.io/go/03-errores-como-valores.html#03-diagrama-3))

Así Gonzalo puede traducir cada error a una frase que entienda. Esta es la función `Clasificar` del proyecto:

```
func Clasificar(err error) string {
	var enfermo *ErrServicio
	var red net.Error
	var op *net.OpError
	switch {
	case err == nil:
		return "en pie"
	case errors.As(err, &enfermo):
		return fmt.Sprintf("responde, pero enfermo (estado %d)", enfermo.Estado)
	case errors.As(err, &red) && red.Timeout():
		return "tardó demasiado: se acabó el plazo"
	case errors.As(err, &op) && op.Op == "dial":
		return "caído: nadie atiende esa dirección"
	default:
		return "falla desconocida"
	}
}
```

Los tres casos del principio salen de tres tipos distintos de error: el `*ErrServicio` es nuestro; el que vence el plazo es un error de red que contesta `Timeout()`; y el de «nadie atiende» es un `*net.OpError` de la operación `dial` (marcar, *dial*, abrir la conexión). Todo lo que hizo falta fue envolver con `%w` en cada capa. El texto exacto del error de red depende del sistema operativo (en Windows aparece «connectex: No connection could be made…», en Linux y macOS, «connect: connection refused»), y por eso conviene preguntar por el **tipo** y no comparar frases.

El laboratorio siguiente deja envolver y desenvolver a mano, y mostrar qué pasa con un `%v` donde debía ir un `%w`.

> **Laboratorio interactivo: La cadena de errores: envuelve un error en tres capas y desenvuélvelo con errors.Is y errors.As**
>
> Elige un error de fondo y decide, capa por capa, si se envuelve con `%w` o se copia con `%v`. Después elige una pregunta y pulsa Paso o Iniciar: la lupa recorre la cadena de afuera hacia adentro. Las tres capas son las del programa `errores` del proyecto, y la cadena se comprobó contra la ejecución real con Go 1.27.5: con las tres capas en `%w`, cada pregunta encuentra su error de fondo; basta un `%v` en cualquier capa para que ninguna lo encuentre, aunque el texto sea idéntico. Los textos de los errores de red son los de Linux y macOS (en Windows cambian las frases del sistema, no la cadena). Empieza con el 503 y la pregunta `errors.As(err, &enfermo)`, y luego cambia la capa 2 a `%v` y repite.
>
> Se usa en la página: https://aaramirez.github.io/go/03-errores-como-valores.html#03-lab-1

Dos detalles más. Primero, `%w` es una **decisión de diseño**: envolver un error es decir «quien me llame puede depender de este error de abajo». Si no quieres comprometerte con eso (por ejemplo, para no exponer qué base de datos usas por dentro), usa `%v`, que copia el texto y esconde el original. Segundo, a veces hay **varios** errores a la vez: el verificador revisa cinco servicios y puede fallar más de uno. `errors.Join(errs...)` (Go 1.20, 2023) junta una lista de errores en uno solo, y `errors.Is` y `errors.As` miran dentro de todos; `Revisar` en el proyecto lo usa para devolver, de una vez, todos los servicios con problemas.

Go 1.26 (febrero de 2026) agregó `errors.AsType`, una versión de `errors.As` que usa genéricos (el tema del capítulo 4) y no necesita declarar la variable antes: `enfermo, ok := errors.AsType[*ErrServicio](err)`. Es más corta y comprueba el tipo al compilar. Como el proyecto pide Go 1.25 o más nuevo, el curso se queda con `errors.As`, que funciona en todas las versiones.

### Práctica (en la terminal): Provoca los tres errores del verificador

Vas a correr los programas del capítulo y a ver cómo el mismo `Clasificar` reconoce cada error. Necesitas Go 1.25 o más nuevo y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip)): descomprímelo y abre dos terminales en su carpeta. Si no tienes Go, instálalo desde https://go.dev/dl/ (en Windows, `winget install GoLang.Go`; en macOS, `brew install go`). En la primera terminal deja corriendo el simulador (se detiene con Ctrl+C):

```
go run ./cmd/simulador
```

En la segunda, desde la raíz del proyecto:

```
go run ./cap03-errores-como-valores/leer
go run ./cap03-errores-como-valores/leer no-existe.txt
go run ./cap03-errores-como-valores/errores
```

1. Con el simulador en marcha, mira cómo `errores` clasifica a `envios` (responde, pero enfermo) y a `notificaciones` (tardó demasiado), y lee la primera línea del resumen del final: las tres capas de contexto.
2. Detén el simulador con Ctrl+C en la primera terminal y vuelve a correr `go run ./cap03-errores-como-valores/errores`.
3. Corre las pruebas del paquete, que no necesitan el simulador:

```
go test ./cap03-errores-como-valores/...
```

**Qué observar:** con el simulador, `pedidos`, `pagos` e `inventario` salen «en pie», `envios` sale «responde, pero enfermo (estado 503)» y `notificaciones`, «tardó demasiado: se acabó el plazo» (el programa espera 500 ms; el servicio tarda 900). El resumen imprime `arrancar el verificador: revisar los servicios: comprobar envios: el servicio respondió 503` y, en la línea siguiente, el error de `notificaciones`. Sin el simulador, **todos** salen «caído: nadie atiende esa dirección» y la línea de detalle muestra el error original, con el texto de tu sistema operativo, dentro de `comprobar pedidos: …`. Con `no-existe.txt`, el error trae la frase `leer la lista de servicios:` agregada por `servicios.Leer` y el programa reconoce que el archivo no existe con `errors.Is(err, fs.ErrNotExist)`, sin comparar texto. Las milésimas varían de una corrida a otra.

## `defer`: limpiar pase lo que pase

Casi toda operación que puede fallar abre algo que hay que cerrar: un archivo, una conexión, un candado. El problema es que una función con tres puntos de salida (`return` en el medio, `return` de un error, `return` final) tendría que repetir el cierre tres veces, y olvidar una sola deja el recurso abierto. Go lo resuelve con **`defer`** (*defer*, aplazar): se escribe junto a la apertura, y la llamada aplazada se ejecuta cuando la función **termina**, salga por donde salga.

> **Imagínalo así.** Abrir una tienda y cerrarla son pasos en espejo. Por la mañana subes la persiana, enciendes la luz y abres la caja. Por la noche deshaces todo **al revés**: cierras la caja, apagas la luz y bajas la persiana, porque la persiana fue lo primero que hiciste y tiene que ser lo último que deshagas. `defer` es anotar el paso de cierre en una lista **en el mismo momento** en que haces el de apertura, para no olvidarlo; al salir de la función, Go lee la lista de abajo hacia arriba.

El uso de siempre es una línea después de abrir:

```
f, err := os.Open(ruta)
if err != nil {
	return nil, err
}
defer f.Close() // se ejecuta al salir de la función, por cualquier return
```

Hay cuatro reglas, y las cuatro caben en un dibujo:

1. **Los `defer` se apilan**: la última llamada aplazada es la primera que se ejecuta (*último en entrar, primero en salir*).
2. **Corren siempre** al salir de la función: por un `return`, por llegar al final y también si hay un `panic` (la sección siguiente).
3. **Los argumentos se evalúan al aplazar**, no al ejecutar: `defer fmt.Println(n)` con `n = 1` imprimirá 1 aunque `n` valga 2 cuando la función termine.
4. **Un `defer` dentro de un bucle** se apila en cada vuelta, pero no corre hasta que termine la **función**, no la vuelta: abrir mil archivos en un bucle con `defer f.Close()` los mantiene todos abiertos hasta el final. Para eso se mueve el cuerpo del bucle a una función propia.

*Diagrama: **La pila de `defer`.** A la izquierda, una función que abre un archivo, toma un candado y registra su salida, aplazando el cierre de cada cosa. En el centro, la pila crece: cada `defer` queda encima del anterior. A la derecha, al salir de la función se sacan de la cima hacia abajo: primero se registra la salida, luego se suelta el candado y al final se cierra el archivo, el orden inverso al que se apilaron. Abajo, tres reglas para recordar.* ([ver el diagrama](https://aaramirez.github.io/go/03-errores-como-valores.html#03-diagrama-4))

Un `defer` puede además **mirar y cambiar** los valores de retorno con nombre de la función. Es la forma de agregar contexto a un error en un solo lugar, o de no perder el error de un `Close()`. Así lo hace `apilar` en el proyecto:

```
func leer(ruta string) (n int, err error) {
	f, err := os.Open(ruta)
	if err != nil {
		return 0, err
	}
	defer func() {
		cierre := f.Close()
		err = errors.Join(err, cierre) // si Close falla, no se pierde: se junta con el error de leer
	}()
	datos := make([]byte, 64)
	n, err = f.Read(datos)
	return n, err
}
```

Un cuidado: `os.Exit` (y `log.Fatal`, que lo llama) termina el programa **sin** correr los `defer` pendientes. Y una nota de costo: antes de Go 1.14, `defer` tenía un costo medible; desde Go 1.14 es casi gratis, así que no hay razón para evitarlo en código normal.

> **Laboratorio interactivo: El orden de los defer: apila llamadas y mira en qué orden se ejecutan al salir**
>
> Apila hasta seis `defer` (los botones de la izquierda), elige cómo sale la función (`return`, un error o un `panic`) y recorre el programa con Paso o Iniciar. La pila muestra cada `defer` que entra y sale; la consola, lo que imprime. Los resultados se comprobaron contra la ejecución real con Go 1.27.5 en once combinaciones. Pruébalo así: apila tres `defer`, deja `return` y mira el orden inverso; cambia a `panic` y mira que corren igual; agrega el `defer` con `recover()` en el medio y mira qué cambia.
>
> Se usa en la página: https://aaramirez.github.io/go/03-errores-como-valores.html#03-lab-2

### Práctica (en el navegador): El orden de los defer, en el Go Playground

Vas a escribir una función con tres `defer` y a ver en qué orden se ejecutan. Abre https://go.dev/play/ (es público, gratuito y no pide registro), borra el código que trae y pega este:

```
package main

import "fmt"

func cerrar() {
	defer fmt.Println("3. cerrar la lista")
	defer fmt.Println("2. soltar el candado")
	defer fmt.Println("1. registrar la salida")
	fmt.Println("cuerpo: hago el trabajo")
}

func main() {
	cerrar()
}
```

1. Pulsa **Run** y lee la salida.
2. Cambia el orden de las tres líneas `defer` y vuelve a ejecutar.
3. Agrega `n := 1` antes de los `defer`, cambia el primero por `defer fmt.Println("n valía", n)`, escribe `n = 2` justo antes del `fmt.Println("cuerpo…")` y ejecuta.

**Qué observar:** el cuerpo se imprime primero y los `defer` salen en orden inverso al que se escribieron: la línea marcada con 1 aparece antes que la 2 y la 3, aunque esté escrita al final. Al reordenar, el orden de salida se reordena con ellas. En el tercer paso se imprime «n valía 1», porque el argumento se evaluó al aplazar, no al ejecutar. El Playground corre en un servidor de Google, así que no ve tus archivos ni tu red; para este ejercicio no hace falta.

## `panic` y `recover`: solo para lo que no debería pasar

Go también tiene algo que se parece a una excepción, pero es mucho más raro de ver: **`panic`** (*panic*, pánico). Un `panic` detiene la función actual, **deshace la pila** (*unwinds*, desenrolla) ejecutando los `defer` de cada función por la que pasa, y si llega a `main` sin que nadie lo detenga, el programa termina con un mensaje y un volcado de la pila de llamadas. Muchos `panic` los provoca el propio lenguaje, por un error del programador: salirse del rango de un slice, escribir en un mapa nulo, usar un puntero `nil` o afirmar un tipo equivocado.

La función `recover` (*recover*, recuperar) lo detiene. Solo funciona dentro de un `defer`, porque durante el pánico es el único código que corre, y devuelve el valor con que se llamó a `panic`. Así `panico/main.go` convierte un pánico en un error normal:

```
func seguro(f func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("pánico recuperado: %v", r)
		}
	}()
	f()
	return nil
}
```

*Diagrama: **Qué ocurre con un `panic` y cuándo usarlo.** A la izquierda, la pila de llamadas: `main` llama a `seguro`, `seguro` llama a `tercero` y `tercero` se sale del rango de la lista. El pánico sube por la pila corriendo los `defer`; el `defer` de `seguro` llama a `recover`, que lo detiene y lo convierte en un error, y el programa sigue. Sin `recover`, llega a `main` y el programa termina. A la derecha, la regla: lo que puede pasar un día normal (red, archivo, entrada del usuario) es un **error**; lo que nunca debería pasar (un bug, o un **invariante** roto: *invariant*, algo que el programa da por cierto siempre, como «esta lista tiene tres elementos») es un `panic`.* ([ver el diagrama](https://aaramirez.github.io/go/03-errores-como-valores.html#03-diagrama-5))

La regla para escribir tu propio código cabe en una línea: **un error es lo que puede pasar; un `panic` es lo que no debería pasar**. Que un servicio no responda, que un archivo falte o que el usuario escriba algo raro son errores: se devuelven. Un índice fuera de rango en una lista que debía tener tres elementos es un bug: nada sensato se puede hacer salvo arreglarlo. Por eso las funciones del tipo `regexp.MustCompile` (`Must` por «debe»: pánico si falla) se reservan para datos escritos en el código, como una expresión regular fija: si está mal, el programa ni arranca.

Hay un uso legítimo de `recover` en el borde de un servidor, y el paquete `net/http` ya lo hace por ti: si el manejador de **una** petición entra en pánico, el servidor lo recupera, lo registra y cierra esa conexión, para que una petición rota no tumbe a todas las demás. El capítulo 10 construye un servicio así.

Lo que **no** se hace es usar `panic` y `recover` como `throw` y `catch`: eso trae de vuelta el problema que Go quiso evitar, un salto que nadie ve en el código. Si dentro de un paquete usas `panic` para salir de una recursión profunda, `recover` en la frontera del paquete y devuelve un `error`: quien lo use nunca debería ver un pánico cruzar.

### Práctica (en la terminal): Un pánico recuperado y uno sin recuperar

Vas a correr los programas de `apilar` y `panico` y a quitarle a uno su `recover`. Desde la raíz del proyecto `verificador-go` (el simulador no hace falta):

```
go run ./cap03-errores-como-valores/apilar
go run ./cap03-errores-como-valores/panico
```

1. En `cap03-errores-como-valores/panico/main.go`, busca el `fmt.Println("con una lista de un solo servicio:")` de `main` y agrega justo encima la línea `tercero(lista[:1])`, que llama a la función **sin** pasar por `seguro`.
2. Vuelve a correr `go run ./cap03-errores-como-valores/panico`.
3. Quita la línea que agregaste.

**Qué observar:** `apilar` imprime los `defer` en orden inverso (`defer 3`, `defer 2`, `defer 1`), la línea `n valía 1 al apilar` y cierra el archivo solo. `panico` imprime `error: <nil>` con la lista completa y, con una lista de un solo servicio, `error: pánico recuperado: runtime error: index out of range [2] with length 1`, y al final `el programa sigue vivo`. Con tu línea sin `seguro`, el programa imprime `panic: runtime error: index out of range [2] with length 1`, una pila que empieza con `goroutine 1 [running]:` (la **goroutine** principal, la tarea que ejecuta `main`, y su estado: en marcha) con los nombres `main.tercero` y `main.main` (con tus rutas) y termina con `exit status 2`; la frase «el programa sigue vivo» ya no aparece. Es la misma falla, con y sin `recover` en el camino.

## Por qué Go eligió este camino

Los diseñadores de Go no pasaron por alto las excepciones: las rechazaron. La FAQ (*Frequently Asked Questions*, preguntas frecuentes) oficial del lenguaje lo explica así: acoplar las excepciones a una estructura de control, como `try-catch-finally`, produce código enrevesado y **anima a etiquetar como excepcionales demasiados errores ordinarios**, como no poder abrir un archivo. Go prefiere que el error común se vea en el flujo normal del programa, con valores de retorno múltiples y un tipo de error estándar, y que `panic` y `recover` queden para las condiciones realmente excepcionales.

Esa elección tiene un precio, y el curso no lo esconde: el famoso `if err != nil` se repite mucho. Durante años se propuso una sintaxis más corta (algo parecido a un `try` o a un operador `?`), y en 2025 el equipo de Go decidió dejar de buscar una solución **sintáctica** al problema, porque ninguna propuesta atrajo apoyo suficiente y ni siquiera hay acuerdo en que el problema exista como tal. La ganancia de este estilo es otra: el camino de un error siempre es visible, y lo que hace cada capa con él, también.

Que el error sea un valor ordinario permite además **programar con errores**. Rob Pike lo mostró en «Errors are values» (2015) con un ejemplo que está dentro del proyecto: `bufio.Scanner`, el lector de la biblioteca estándar que recorre un texto línea por línea. Un bucle `for sc.Scan()` no revisa un error en cada vuelta: el escáner lo guarda dentro y se consulta **una vez**, al final, con `sc.Err()`. Es lo que hace `servicios.Leer`, el mismo que ya viste. Si el error es un valor, se puede guardar, acumular (`errors.Join`) o esconder dentro de un objeto, y el código queda más corto sin esconder nada.

Una comparación para quien llega de otro lenguaje. Python y JavaScript usan excepciones: el aviso salta y alguien lo atrapa, y el costo es que mirando una función no sabes si puede lanzar algo ni dónde. Rust, un lenguaje más reciente, eligió otra versión de «el error es un valor»: un tipo `Result` que el compilador te obliga a abrir, con el operador `?` para propagarlo (el curso de [Rust](https://aaramirez.github.io/rust/temario.html) está en preparación). Go se queda a mitad de camino: devuelve el valor, pero no te obliga a mirarlo. La comparación completa entre excepciones y el patrón *Result* está en [Ingeniería de software, capítulo 7](https://aaramirez.github.io/desarrollo-de-aplicaciones/07-manejo-de-errores.html).

> **En la práctica.** En un programa en Go de producción se reconoce de lejos un buen manejo de errores por tres rasgos. Cada error que sube lleva una frase de contexto que dice **qué se intentaba** («comprobar envios: …»), no solo qué falló. Los errores que el resto del programa necesita distinguir son tipos propios o centinelas que se revisan con `errors.As` y `errors.Is`, nunca comparando texto. Y los errores se tratan **una vez**: o se registran o se devuelven, no las dos cosas, porque cada capa que registra y devuelve duplica el mensaje en los registros. Los linters del ecosistema (analizadores que leen el código sin ejecutarlo), como `errcheck` (busca errores ignorados) y `staticcheck` (busca fallas y malos usos), avisan cuando se ignora un error sin querer; son herramientas del capítulo 9.

## Lo que te llevas

**Tratar el error en el lugar donde ocurre, con contexto añadido en cada capa.** El problema era que Gonzalo necesitaba distinguir tres fallas del verificador (caído, lento y enfermo), y la respuesta es que en Go el error es un **valor**. Una función lo devuelve como último resultado; quien llama lo revisa con `if err != nil` y decide. El tipo `error` es una interfaz de un solo método, `Error() string`, así que cualquier tipo, como `ErrServicio`, puede serlo y llevar datos. Cada capa lo envuelve con `fmt.Errorf` y `%w` para añadir contexto sin perder el original, y quien lo recibe lo pregunta con `errors.Is` (¿es este error?) y `errors.As` (¿es de este tipo?). `defer` garantiza la limpieza al salir, en orden inverso, aun con un `panic`, y `panic` con `recover` se reserva para lo que no debería pasar. Es un camino más largo de escribir y más corto de entender. En el capítulo siguiente, las interfaces como `error` se explican por dentro, con `io.Reader`, `io.Writer` y los genéricos.

## Pruébate

### Pruébate

- **¿Qué necesita un tipo para ser un `error`?**
  Respuesta: Tener un método `Error() string`. No declara nada más: cualquier tipo con ese método cumple la interfaz `error`.
- **¿Qué diferencia hay entre `%w` y `%v` en `fmt.Errorf`?**
  Respuesta: `%w` envuelve al error original dentro del nuevo, así que `errors.Is` y `errors.As` pueden encontrarlo; `%v` solo copia su texto y la cadena se corta.
- **¿Cuándo usas `errors.Is` y cuándo `errors.As`?**
  Respuesta: `errors.Is` pregunta si en la cadena hay **un error concreto** (un centinela como `fs.ErrNotExist`); `errors.As` pregunta si hay un error **de un tipo** y lo deja en una variable para leer sus campos.
- **Un `defer` se escribió primero y otro después: ¿cuál se ejecuta antes al salir de la función?**
  Respuesta: El que se escribió después: los `defer` forman una pila y salen del último al primero.
- **¿Por qué `defer fmt.Println(n)` imprime el valor que `n` tenía al aplazar y no el de cuando la función termina?**
  Respuesta: Porque los argumentos de una llamada aplazada se evalúan en el momento del `defer`, no cuando se ejecuta.
- **¿Cuándo se usa `panic` en vez de devolver un error?**
  Respuesta: Solo para lo que no debería ocurrir (un bug, un invariante roto). Lo que puede pasar un día normal, como un servicio caído o un archivo que falta, se devuelve como error.
- **¿Qué hace `recover` y dónde funciona?**
  Respuesta: Detiene un pánico y devuelve el valor con que se llamó a `panic`; solo funciona dentro de una función aplazada con `defer`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Un tipo de error puede tener un método `Is(objetivo error) bool` propio: ¿para qué sirve y en qué casos conviene definirlo?
   Pista: busca «errors.Is custom Is method Go».
2. ¿Qué es `runtime.Error` y qué errores de ejecución lo cumplen?
   Pista: busca «runtime.Error interface Go».
3. Los errores de Go no traen la pila de llamadas, como sí las excepciones de Python o Java. ¿Cómo se consigue un rastro del origen de un error, y qué paquetes lo ofrecen?
   Pista: busca «Go error stack trace wrapping».
4. ¿En qué casos es razonable usar `log.Fatal` y en cuáles es mejor devolver el error hasta `main`?
   Pista: busca «when to use log.Fatal Go».
5. Un manejador de `net/http` puede abortar a propósito una respuesta con `panic(http.ErrAbortHandler)`: ¿para qué sirve y qué hace distinto el servidor con ese valor?
   Pista: busca «http.ErrAbortHandler».

## Para saber más

### Para saber más

- [Errors are values](https://go.dev/blog/errors-are-values) · Rob Pike, 12 de enero de 2015, en el blog oficial de Go: el escáner que guarda su error y otras formas de programar con errores, en inglés
- [Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors) · Damien Neil y Jonathan Amsterdam, 17 de octubre de 2019: %w, errors.Is y errors.As con sus razones de diseño, en inglés
- [Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover) · Andrew Gerrand, 4 de agosto de 2010: las tres reglas de defer y el uso de recover, en inglés
- [Why does Go not have exceptions?](https://go.dev/doc/faq#exceptions) · la respuesta oficial de la FAQ del lenguaje, en inglés
- [Paquete errors](https://pkg.go.dev/errors) · la documentación de errors.Is, errors.As, errors.Join y errors.AsType, en inglés
