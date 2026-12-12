---
titulo: "Interfaces implícitas y genéricos"
curso: "Go"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/go/04-interfaces-y-genericos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interfaces implícitas y genéricos

*El informe del verificador de Gonzalo Zambrano tiene que poder salir a la pantalla, a un archivo o a la memoria, y tiene que poder probarse sin red, con un servicio de mentira. Las dos cosas se resuelven con la misma idea: una interfaz, que en Go un tipo cumple sin declararlo. Este capítulo explica esa idea con las interfaces más pequeñas de la biblioteca estándar (io.Reader, io.Writer, fmt.Stringer), el any y los type switches, y los genéricos que llegaron en Go 1.18, que también se apoyan en interfaces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/04-interfaces-y-genericos.html.

## Interfaces implícitas: si tiene los métodos, la cumple

El verificador de Gonzalo hoy imprime en la pantalla y revisa con la red. Mañana Gonzalo querrá el informe en un archivo, y el equipo querrá probar la lógica sin levantar cinco servidores. En muchos lenguajes eso pide un diseño previo: una jerarquía de clases, una interfaz que cada clase declara implementar. En Go no se declara nada.

> **Imagínalo así.** Una tienda necesita un repartidor y lo pide así: «alguien que sepa hacer una entrega». No pide que sea de una agencia en particular ni que alguna vez le hayan dicho «eres repartidor», y tampoco le importa si llega en moto, en bicicleta o a pie. Si el candidato sabe hacer la entrega, sirve. Una **interfaz** (*interface*) de Go es esa petición: una lista de cosas que hay que saber hacer (los **métodos**) y nada más. Y se cumple **de forma implícita** (*implicit*): el tipo no firma un contrato; basta con que sepa hacer lo que se pide.

Una interfaz es un tipo que enumera métodos. Esta es la que define el programa `informe` del proyecto, con un solo método:

```
// Revisor es la interfaz que define quien la usa: «algo que sabe revisar un servicio».
type Revisor interface {
	Revisar(s servicios.Servicio) servicios.Resultado
}
```

Y estos son dos tipos que la cumplen, sin que ninguno mencione la palabra `Revisor`:

```
// Devuelve siempre los resultados de la tabla del curso: sin red.
type RevisorFijo struct{}

func (RevisorFijo) Revisar(s servicios.Servicio) servicios.Resultado { /* … */ }

// Revisa de verdad, con el simulador.
type RevisorHTTP struct{ Cliente *http.Client }

func (h RevisorHTTP) Revisar(s servicios.Servicio) servicios.Resultado {
	return servicios.Verificar(context.Background(), h.Cliente, s)
}
```

Todo lo que se pide es que el tipo tenga un método con **ese nombre y esa firma** (los tipos de sus parámetros y de su resultado). Cualquier función que reciba un `Revisor` acepta los dos, y el compilador comprueba el encaje en el momento de asignar. Si falta un método, o tiene otra firma, el programa no compila.

*Diagrama: **Una interfaz que ningún tipo declara.** Arriba, la interfaz `Revisor`, definida por quien la usa, con un único método. Debajo, tres tipos: `RevisorFijo` y `RevisorHTTP` tienen `Revisar` con la misma firma, así que la cumplen sin escribir nada; `RevisorLento` tiene un método `Revisar` con otra firma (recibe un texto) y el compilador lo rechaza. Abajo, la comparación: en Java y C# el tipo escribe `implements`; en Go basta con tener los métodos.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-1))

Si vienes de otro lenguaje, la comparación es útil. En **Java** o **C#** el tipo declara `implements Revisor` y la interfaz tiene que existir antes que quien la cumple. En **Python**, el «tipado de pato» (*duck typing*) también acepta lo que tiene los métodos, pero lo comprueba al ejecutar, cuando ya es tarde; Go lo comprueba al compilar. El que más se le parece es el tipado estructural de **TypeScript**. La consecuencia es una libertad poco común: puedes definir una interfaz **después** de que los tipos existan, incluso para tipos de la biblioteca estándar o de otro equipo, sin tocarlos.

Hay un detalle que viene del capítulo 2: el **receptor** (*receiver*) importa. Si los métodos se declaran con receptor por puntero (`func (r *RevisorHTTP) Revisar…`), solo el puntero `*RevisorHTTP` los tiene; un valor `RevisorHTTP` no. Por eso asignar `RevisorHTTP{}` falla con «method Revisar has pointer receiver» y asignar `&RevisorHTTP{}` funciona. Para tener algo que pueda faltar, el laboratorio y la práctica del Playground usan una variante de `Revisor` con un segundo método, `Nombre() string`; el programa `informe` del proyecto y la figura usan la de un solo método. El laboratorio deja jugar con las cuatro piezas, y su compilador es el de verdad: los mensajes salen de compilar cada combinación con Go 1.27.5.

> **Laboratorio interactivo: ¿Cumple la interfaz? Agrega o quita métodos a un tipo y mira el veredicto del compilador**
>
> La interfaz `Revisor` pide dos métodos: `Nombre() string` y `Revisar(s Servicio) Resultado`. Elige cuáles tiene el tipo `RevisorHTTP`, con qué firma y con qué receptor, y qué se le asigna a un `Revisor`. Debajo de la figura ves el código y el mensaje exacto del compilador, que se comprobó contra `go build` en las 24 combinaciones posibles. Empieza con la configuración inicial (a `RevisorHTTP` le falta `Nombre`) y agrégalo. Después cambia el receptor a puntero y mira por qué ahora falla con un valor.
>
> Se usa en la página: https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-lab-1

### Práctica (en el navegador): ¿Cumple la interfaz? En el Go Playground

Vas a romper y arreglar una interfaz y a leer los mensajes del compilador. Abre https://go.dev/play/ (público, gratuito y sin registro) y pega este código:

```
package main

import "fmt"

type Revisor interface {
	Nombre() string
	Revisar(servicio string) int
}

type RevisorFijo struct{}

func (RevisorFijo) Nombre() string { return "fijo" }
func (RevisorFijo) Revisar(servicio string) int { return 200 }

func main() {
	var r Revisor = RevisorFijo{}
	fmt.Println(r.Nombre(), r.Revisar("pedidos"))
}
```

1. Pulsa **Run**.
2. Borra la línea del método `Nombre` y vuelve a ejecutar.
3. Devuelve `Nombre` y cambia el resultado de `Revisar` de `int` a `string` (con `return "200"`).
4. Restaura todo y cambia los dos receptores a `(*RevisorFijo)`, sin tocar `main`.
5. En `main`, cambia `RevisorFijo{}` por `&RevisorFijo{}`.

**Qué observar:** en el primer paso imprime `fijo 200`. En el segundo, el compilador dice que `RevisorFijo does not implement Revisor (missing method Nombre)`. En el tercero, `wrong type for method Revisar` con dos líneas, `have Revisar(string) string` y `want Revisar(string) int`. En el cuarto, `method Nombre has pointer receiver`, y en el quinto vuelve a imprimir `fijo 200`. Los textos pueden variar un poco con la versión de Go del Playground, pero el motivo es el mismo. En ningún momento escribiste «implements».

## Interfaces pequeñas: `io.Reader`, `io.Writer` y `fmt.Stringer`

Las mejores interfaces de Go son diminutas. Una de las frases más citadas del lenguaje, de Rob Pike, dice que *cuanto más grande es la interfaz, más débil es la abstracción*. Una interfaz de un solo método es fácil de cumplir, y por eso se cumple en cientos de lugares. Tres de la biblioteca estándar sostienen buena parte del ecosistema:

```
type Reader interface { Read(p []byte) (n int, err error) }   // io.Reader: «de aquí salen bytes»
type Writer interface { Write(p []byte) (n int, err error) }  // io.Writer: «aquí entran bytes»
type Stringer interface { String() string }                   // fmt.Stringer: «sé escribirme como texto»
```

`fmt.Stringer` ya está en el verificador sin que lo notes. `servicios.Resultado` tiene un método `String()`, así que cuando el programa hace `fmt.Println(resultado)`, el paquete `fmt` pregunta «¿cumples `Stringer`?» y, como sí, usa tu método y la línea sale como `pedidos 200 120 ms`. Nadie le dijo a `Resultado` que se uniera a `fmt`.

`io.Reader` e `io.Writer` son el idioma común de **todo lo que mueve bytes**. Un archivo abierto (`*os.File`), un texto en memoria (`strings.Reader`), el cuerpo de una respuesta HTTP (`resp.Body`), un descompresor de **gzip** (*gzip*, un formato de compresión muy usado en la web; `gzip.Reader`) y la entrada de la consola son `Reader`; la pantalla, un archivo, un **búfer** (*buffer*, un espacio de memoria que guarda datos mientras se mueven) en memoria, una conexión de red y un compresor son `Writer`. Como todos hablan el mismo idioma, se **encadenan**, como mangueras que se conectan por el extremo: `io.Copy(destino, fuente)` copia de cualquier `Reader` a cualquier `Writer`, `io.LimitReader` pone un tope, `io.TeeReader` copia lo que pasa hacia un segundo `Writer` y `io.MultiWriter` escribe en varios destinos a la vez. El programa `tuberia` del proyecto arma exactamente eso con `servicios.txt`:

```
var entrada contador // un io.Writer propio que solo cuenta los bytes
lectura := io.TeeReader(io.LimitReader(r, tope), &entrada)

var comprimido bytes.Buffer
zw := gzip.NewWriter(&comprimido)
io.Copy(zw, lectura) // lee del archivo, cuenta, y comprime hacia el búfer
```

*Diagrama: **La tubería de `io.Reader` y `io.Writer` con `servicios.txt`.** Arriba, de izquierda a derecha: el archivo (un `os.File`, que es un `Reader`) entrega 419 bytes; `io.LimitReader` pone un tope; `io.TeeReader` copia lo que pasa hacia un contador; `io.Copy` lo empuja a un `gzip.Writer`, que comprime; el resultado, unos 229 bytes, queda en un `bytes.Buffer`. Abajo, el camino de vuelta: el búfer se lee con un `gzip.Reader`, y `io.Copy` lo empuja a un `io.MultiWriter` que escribe a la vez en la pantalla y en un contador: vuelven los 419 bytes. Cada pieza solo conoce `Read` o `Write`.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-2))

Hay un punto fino de `Read`: devuelve cuántos bytes puso en el búfer **y** un error, y el fin de los datos se anuncia con un error especial, `io.EOF` (*end of file*, fin de archivo), que no es una falla: es la señal normal de «no hay más». Por eso quien lee a mano procesa primero los `n` bytes y después mira el error. `io.Copy` y compañía ya lo manejan.

> **Laboratorio interactivo: Tuberías con io.Reader: conecta un archivo, un compresor y la red, y mira pasar los bytes**
>
> Elige la fuente (el archivo `servicios.txt`, un texto en memoria o la respuesta del servicio `pedidos`) y un tope para el `io.LimitReader`, y pulsa Iniciar: unos puntos recorren la tubería y cada pieza cuenta los bytes que pasan por ella. Los números son los que imprime el programa `tuberia` del proyecto (se comprobaron con las seis combinaciones, con Go 1.27.5); el recorrido animado es una ilustración. Fíjate en que la fuente cambia y ninguna otra pieza lo nota. Con el tope de 100 bytes sobre el archivo mira qué pasa con el tamaño comprimido.
>
> Se usa en la página: https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-lab-2

### Práctica (en la terminal): Las interfaces del informe y la tubería, en tu terminal

Vas a correr los programas de `informe` y `tuberia` y a cambiar la fuente de los bytes. Necesitas Go 1.25 o más nuevo y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip)). Desde la raíz del proyecto:

```
go run ./cap04-interfaces-y-genericos/informe
go run ./cap04-interfaces-y-genericos/tuberia texto
go run ./cap04-interfaces-y-genericos/tuberia archivo
go run ./cap04-interfaces-y-genericos/tuberia archivo 100
```

1. Lee la salida de `informe`: el mismo informe sale a la pantalla, a un `strings.Builder`, a un contador y a dos destinos a la vez.
2. Compara las tres corridas de `tuberia`: cuántos bytes entran, cuántos salen comprimidos y cuántos vuelven.
3. Para la fuente `red`, abre **otra terminal** y deja corriendo el simulador (se detiene con Ctrl+C):

```
go run ./cmd/simulador
```

4. En la primera, corre `go run ./cap04-interfaces-y-genericos/tuberia red`.

**Qué observar:** `informe` imprime cuatro veces las mismas líneas (`pedidos 200 120 ms` … `envios 503 200 ms` …), con `4 de 5 servicios responden 200`, y los contadores coinciden con el largo del texto: 155 bytes en total y 62 en las dos primeras líneas. En `tuberia`, la fuente cambia y el código no: con `texto` entran 36 bytes y salen unos 61 comprimidos; con `archivo`, 419 y unos 229; con `archivo 100`, 100 y unos 125, y el texto queda cortado a media línea. Con `red` entran 49 bytes (la respuesta del servicio `pedidos`) y salen unos 74. En todos vuelven exactamente los bytes que entraron. Un texto muy corto pesa más comprimido que sin comprimir; el tamaño comprimido puede cambiar un poco con la versión de Go.

## «Acepta interfaces, devuelve structs»

De aquí sale un proverbio de la comunidad: **acepta interfaces, devuelve structs** (*accept interfaces, return structs*). Se lee en dos mitades. Los **parámetros** de una función piden lo **mínimo que necesitan**, como interfaz, para que quien llama pueda pasar lo que tenga: la función `Informe` del proyecto recibe un `io.Writer` y un `Revisor`, no un `*os.File` ni un `RevisorHTTP`. El **resultado**, en cambio, es un tipo concreto, para que quien llama pueda usarlo entero y para que tú puedas agregarle métodos mañana sin romper a nadie.

```
// Acepta interfaces (Revisor, io.Writer); devuelve un valor concreto.
func Informe(w io.Writer, r Revisor, lista []servicios.Servicio) int {
	sanos := 0
	for _, s := range lista {
		res := r.Revisar(s)
		fmt.Fprintln(w, res) // usa res.String(): Resultado es un fmt.Stringer
		if res.OK() {
			sanos++
		}
	}
	return sanos
}
```

Gracias a esa firma, la prueba del informe no necesita red: se le pasa un `RevisorFijo` y un `strings.Builder`, y se comprueba el texto. Los dobles de prueba (*test doubles*) con interfaces son el tema del [capítulo 8](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html).

*Diagrama: **Acepta interfaces, devuelve structs.** En el centro, la función `Informe`, que recibe un `io.Writer` y un `Revisor` y devuelve un `int`. A la izquierda, tipos muy distintos se enchufan como `Writer` (`os.Stdout`, un `strings.Builder`, un contador propio, un `io.MultiWriter`) y dos como `Revisor`. A la derecha, el resultado es un tipo concreto. Abajo, la regla: los parámetros piden lo mínimo; el resultado entrega todo.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-3))

Hay una regla compañera, que las guías de revisión de código de Go repiten: **la interfaz pertenece a quien la usa**, no a quien la implementa. El paquete que implementa devuelve tipos concretos; el paquete que los consume declara la interfaz pequeña que necesita (aquí, `Revisor` vive junto a `Informe`, no junto a `RevisorHTTP`). Así, cada consumidor pide solo lo suyo. Y una advertencia contra el exceso: no crees una interfaz antes de tener dos cosas que la cumplan o una razón de prueba; una interfaz de un solo uso es ruido.

## La interfaz vacía, `any`, y los *type switches*

La interfaz más pequeña posible no pide **ningún** método: `interface{}`. Como todo tipo cumple una lista vacía de métodos, una variable de esa interfaz acepta cualquier valor. Desde Go 1.18 tiene un nombre corto, `any`, que es solo un **alias** (*type alias*, otro nombre para exactamente el mismo tipo). La usa, por ejemplo, `fmt.Println(a ...any)`, que por eso imprime enteros, textos y errores con la misma llamada.

Por dentro, una interfaz guarda **dos cosas**: el **tipo** concreto del valor y el **valor** mismo. Con `any` no sabes qué hay, hasta que preguntas. La pregunta es un **type switch** (*type switch*, conmutador de tipos): un `switch` que, en lugar de comparar valores, compara el tipo guardado y entrega el valor **ya con su tipo**:

```
func describir(v any) string {
	switch x := v.(type) {
	case nil:
		return "nada (nil)"
	case int:
		return fmt.Sprintf("un entero: %d", x+1) // x es un int
	case string:
		return fmt.Sprintf("un texto de %d bytes", len(x)) // x es un string
	case servicios.Resultado:
		return "un resultado: " + x.String()
	case error:
		return "un error: " + x.Error() // un caso puede ser una interfaz
	default:
		return fmt.Sprintf("otra cosa (%T)", x)
	}
}
```

Un caso puede ser un tipo concreto o una interfaz (`case error`), y se evalúan en orden. La otra forma de preguntar es la **aserción de tipo** (*type assertion*): `n, ok := v.(int)` dice si `v` guarda un `int`; si no, devuelve el valor cero y `ok = false`, sin riesgo. Sin la «coma ok», `n := v.(int)` con un texto dentro provoca un pánico (el capítulo 3): `interface conversion: interface {} is string, not int`.

*Diagrama: **`any` y el type switch.** A la izquierda, cuatro valores guardados en una variable `v` de tipo `any`, cada uno como un par (tipo, valor): un `int`, un `string`, un `servicios.Resultado` y un error. En el centro, `switch x := v.(type)` pregunta qué tipo hay. A la derecha, cada caso entrega `x` ya con su tipo y hace algo distinto. Abajo, la aserción con y sin «coma ok», y el recordatorio de que una interfaz solo es `nil` cuando sus dos mitades están vacías.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-4))

`any` es una salida de emergencia, no una herramienta de diario. Cuando una función recibe `any`, **el compilador deja de ayudarte**: un error de tipos aparece al ejecutar, no al compilar. Se usa donde de verdad no se sabe qué viene: al decodificar un JSON (*JavaScript Object Notation*, un formato de texto para datos) de forma libre (`map[string]any`), al imprimir con `fmt`, al escribir bibliotecas de bajo nivel. Antes de Go 1.18 era también la única forma de escribir una función que sirviera para varios tipos, y de ahí vienen los genéricos.

## Genéricos (Go 1.18, 2022): parámetros de tipo y restricciones

Hasta Go 1.17 no había forma de escribir «filtra una lista de **lo que sea**» sin copiar la función para cada tipo o perder los tipos con `any`. Los **genéricos** (*generics*) llegaron en **Go 1.18**, en marzo de 2022, tras años de discusión (la sección «Lo que Go deja fuera» del [capítulo 1](https://aaramirez.github.io/go/01-por-que-go.html) cuenta por qué tardaron). Una función genérica recibe, además de sus argumentos, uno o más **parámetros de tipo** (*type parameters*) entre corchetes:

```
// Filtrar devuelve los elementos para los que f da true. T puede ser cualquier tipo.
func Filtrar[T any](xs []T, f func(T) bool) []T {
	var salida []T
	for _, x := range xs {
		if f(x) {
			salida = append(salida, x)
		}
	}
	return salida
}
```

`T` es un tipo que se decide en cada llamada. La parte `any` después de `T` es la **restricción** (*constraint*): lo que se le exige a `T`. Aquí, nada. Casi siempre no hay que escribir el tipo al llamar: Go lo **infiere** (*type inference*) de los argumentos.

```
enfermos := coleccion.Filtrar(rs, func(r servicios.Resultado) bool { return !r.OK() }) // T = servicios.Resultado
pares := coleccion.Filtrar([]int{1, 2, 3, 4}, func(n int) bool { return n%2 == 0 })    // T = int
```

Una función puede tener varios parámetros de tipo. `Mapa[T, U any]` transforma una lista de `T` en una de `U`, y en el proyecto convierte los resultados en sus nombres y luego en sus largos. También hay **tipos genéricos**: `Cola[T any]` es una fila de lo que sea, y se usa escribiendo el tipo, `var pendientes coleccion.Cola[string]`. La biblioteca estándar ya trae lo básico, y casi nunca hace falta escribirlo: los paquetes `slices` y `maps` (Go 1.21, 2023) tienen `slices.Sort`, `slices.Contains`, `slices.MaxFunc`, `maps.Keys` y más.

Una novedad reciente: hasta Go 1.26, un método no podía declarar parámetros de tipo propios (solo los de su tipo). **Go 1.27 (agosto de 2026) lo permite**: `func (c *Cola[T]) Mapear[U any](f func(T) U) []U` compila con Go 1.27, y devuelve la lista transformada. Los métodos de una **interfaz** siguen sin poder ser genéricos. Como el proyecto del curso pide Go 1.25, ese ejemplo queda como fragmento del texto, no como código del proyecto.

## Las restricciones son interfaces: `comparable`, `cmp.Ordered` y las propias

Si `T` puede ser cualquier cosa, no se le puede pedir nada: ni sumarlo, ni compararlo con `<`, ni usarlo como llave de un mapa. Si lo intentas con `any`, el compilador lo rechaza:

```
func Mayor[T any](a, b T) T {
	if a > b { // error: invalid operation: a > b (type parameter T cannot use operator >)
		return a
	}
	return b
}
```

La restricción de un parámetro de tipo es, por dentro, **una interfaz**: pero una interfaz que describe un **conjunto de tipos** en lugar de (o además de) una lista de métodos. `any` es el conjunto de todos los tipos. Hay dos que vienen con el lenguaje y la biblioteca:

- **`comparable`**: los tipos que se pueden comparar con `==` y `!=`, como los enteros, `string`, `bool`, los punteros y los structs de campos comparables. Es la restricción de la llave de un mapa, y la usa `Contar` en el proyecto: `Contar[T any, K comparable]`.
- **`cmp.Ordered`** (paquete `cmp`, Go 1.21): los tipos que se pueden ordenar con `<`, `<=`, `>` y `>=`: los enteros, los decimales y `string`. Es la restricción de `MaxPor[T any, K cmp.Ordered]`.

Con `cmp.Ordered`, `Mayor` compila y sirve para números, textos y duraciones: `Mayor(3, 7)` da `7`, `Mayor("pagos", "pedidos")` da `"pedidos"` y `Mayor(250*time.Millisecond, 900*time.Millisecond)` da `900ms`. Pasarle algo que no se ordena, como una lista de enteros, produce un error que lo dice: `[]int does not satisfy cmp.Ordered`. (Para los casos simples, Go 1.21 también trae las funciones `min` y `max` ya incorporadas al lenguaje.)

Una restricción propia se escribe como una interfaz con una **unión de tipos**:

```
// Numero es una restricción propia: cualquier tipo cuyo tipo de base sea uno de estos.
type Numero interface {
	~int | ~int64 | ~float64
}

func Sumar[T Numero](xs []T) T {
	var total T
	for _, x := range xs {
		total += x
	}
	return total
}
```

La **tilde** `~` se lee «cualquier tipo cuyo **tipo de base** sea…». Importa más de lo que parece: `time.Duration` es un tipo definido a partir de `int64`, y sin la tilde no entraría en `Numero`. Con ella, `Sumar` suma una lista de duraciones, y las cinco demoras de la tabla del verificador (120, 250, 80, 200 y 900 ms) dan **1,55 s**, la suma exacta que el capítulo 5 ahorra con la concurrencia.

*Diagrama: **Las restricciones como conjuntos anidados.** Cuatro rectángulos, uno dentro de otro. El más grande es `any`: todos los tipos, incluidos slices, mapas y funciones. Dentro, `comparable`: los que se comparan con `==`. Dentro, `cmp.Ordered`: los que además se ordenan con `<`, que son los enteros, los decimales y `string`. En el centro, `Numero`, la restricción propia, con tilde: `int`, `int64` y `float64` y los tipos definidos a partir de ellos, como `time.Duration`. A la derecha, la restricción que usa cada función del capítulo: `Filtrar` usa `any`, `Contar` usa `comparable` para su llave, `MaxPor` usa `cmp.Ordered` para su llave y `Sumar` usa `Numero`.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-5))

El programa `genericos` del proyecto junta todo con los cinco resultados fijos de la tabla del curso: filtra los enfermos (`envios`), cuenta por estado (`map[200:4 503:1]`), busca el más lento (`notificaciones`, 900 ms), suma las demoras (1,55 s) y ordena de la más rápida a la más lenta. El código es el mismo para `int`, `string`, `time.Duration` y `servicios.Resultado`.

### Práctica (en el navegador): Genéricos y restricciones, en el Go Playground

Vas a escribir una función genérica y a ver qué rechaza el compilador cuando la restricción no alcanza. En https://go.dev/play/ pega este código:

```
package main

import (
	"cmp"
	"fmt"
	"time"
)

func Mayor[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

func main() {
	fmt.Println(Mayor(3, 7))
	fmt.Println(Mayor("pagos", "pedidos"))
	fmt.Println(Mayor(250*time.Millisecond, 900*time.Millisecond))
}
```

1. Pulsa **Run**.
2. Cambia `cmp.Ordered` por `any` y ejecuta.
3. Vuelve a `cmp.Ordered` y agrega al final de `main` la línea `fmt.Println(Mayor([]int{1}, []int{2}))`.

**Qué observar:** el primer paso imprime `7`, `pedidos` y `900ms`: la misma función sirve para tres tipos distintos. Con `any`, el compilador rechaza la comparación con un mensaje parecido a `invalid operation: a > b (type parameter T cannot use operator >)`: sin una restricción que lo garantice, `>` no tiene sentido. Con la lista, el error dice algo como `[]int does not satisfy cmp.Ordered`, y lista los tipos que sí se aceptan. En los dos casos el error aparece **al compilar**, no al ejecutar: es la ventaja sobre usar `any`.

## Cuándo usar genéricos y cuándo basta una interfaz

Los genéricos no reemplazan a las interfaces; las dos resuelven problemas distintos. La guía del blog oficial de Go («When To Use Generics») se resume en una pregunta: **¿estás a punto de escribir el mismo código varias veces, cambiando solo los tipos?** Si sí, es buen candidato. Los casos típicos son:

- **Funciones sobre slices, mapas y canales** que no dependen del tipo del elemento (filtrar, mapear, contar, buscar el máximo): para eso están `slices` y `maps`.
- **Estructuras de datos de propósito general**: listas, colas, árboles, conjuntos, como `Cola[T]`.
- **Una operación con la misma implementación para tipos distintos**, como sumar o comparar, donde la restricción dice qué tipos valen.

Y la misma guía dice cuándo **no**:

- **Si solo llamas métodos del valor, usa una interfaz.** `func Copiar(w io.Writer, r io.Reader)` no necesita genéricos: `Read` y `Write` ya son el contrato. Si la función quedaría como `func F[T io.Reader](r T)`, probablemente basta con `io.Reader`.
- **Si la implementación es distinta para cada tipo**, tampoco: eso es lo que expresa una interfaz con un método por tipo (como `Revisar`), o, en casos raros, la **reflexión** (*reflection*, inspeccionar los tipos y los valores mientras el programa corre), que es lo que usa `encoding/json` porque codificar un struct y codificar un número no se parecen.
- **No los uses por adelantado.** La regla de fondo del lenguaje es escribir código, no definir tipos: escribe la función con un tipo concreto y generaliza cuando veas la repetición.

*Diagrama: **¿Genéricos o interfaz?** Un diagrama de decisión con tres preguntas. ¿Solo llamas métodos del valor (`Read`, `Write`, `String`, `Error`)? Entonces una interfaz. ¿La lógica es la misma para cualquier tipo (listas, mapas, colas)? Entonces genéricos. ¿Hay una sola implementación y nadie más la necesita? Entonces un tipo concreto. Si ninguna se cumple, empieza con un tipo concreto y generaliza cuando veas la repetición.* ([ver el diagrama](https://aaramirez.github.io/go/04-interfaces-y-genericos.html#04-diagrama-6))

Una comparación con otros lenguajes, para ubicarte. Los genéricos de Java se borran al compilar y los de C++ (plantillas) generan una copia del código por tipo; Go hace algo intermedio, y por eso la eficiencia depende del caso. Los de TypeScript existen solo para el verificador de tipos. Lo que sí es común a casi todos es que sirven para el mismo problema, y que usarlos de más complica el código. Los detalles de sistemas de tipos y polimorfismo, en [Lenguajes de programación, capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html).

> **En la práctica.** Casi todo lo que hace útil a la biblioteca estándar de Go es una interfaz pequeña. `net/http` pide un `http.Handler` (un método, `ServeHTTP`) para servir una ruta; `sort.Sort` pide tres métodos, y `slices.SortFunc` pide solo una función de comparación; `database/sql` define interfaces para que un mismo código funcione con distintas bases de datos. Los genéricos, en cambio, llegaron para cerrar huecos concretos: `slices`, `maps`, `cmp` y, cada año, algo más. Si ves un código de Go que usa genéricos para todo, mira con sospecha; si ves uno que usa `any` para todo, también.

## Lo que te llevas

**Interfaces pequeñas definidas por quien las usa, no por quien las implementa.** El problema era que el informe del verificador tenía que salir a cualquier destino y revisarse sin red, y la respuesta es que en Go una **interfaz** es una lista de métodos que un tipo cumple **sin declararlo**: basta con tener el nombre y la firma. Las mejores son diminutas (`io.Reader`, `io.Writer`, `fmt.Stringer`, `error`), y por eso se encadenan en tuberías. Las funciones aceptan interfaces y devuelven tipos concretos, y la interfaz vive en el paquete que la **usa**. `any` es la interfaz vacía: sirve cuando de verdad no se sabe el tipo, y un *type switch* o una aserción lo averiguan, pero el compilador deja de ayudar. Desde Go 1.18, los **genéricos** escriben una función una vez para muchos tipos, con **restricciones** que también son interfaces (`any`, `comparable`, `cmp.Ordered`, o una propia con `~`). Se usan cuando el código sería idéntico salvo por los tipos; si solo llamas métodos, basta una interfaz. En el capítulo siguiente, el verificador deja de revisar los servicios de uno en uno: con goroutines, los revisa todos a la vez.

## Pruébate

### Pruébate

- **¿Qué necesita un tipo para cumplir una interfaz en Go?**
  Respuesta: Tener todos los métodos que la interfaz pide, con el mismo nombre y la misma firma. No declara nada: el compilador lo comprueba al asignar.
- **¿Por qué un valor `RevisorHTTP` puede no cumplir una interfaz que sí cumple `&RevisorHTTP{}`?**
  Respuesta: Porque si los métodos tienen receptor por puntero, solo el puntero `*RevisorHTTP` los tiene en su conjunto de métodos; el valor no.
- **¿Para qué sirve `fmt.Stringer` y quién lo usa en el verificador?**
  Respuesta: Es la interfaz de un método `String() string`; `fmt` la usa para escribir un valor. `servicios.Resultado` la cumple, y por eso `fmt.Println(resultado)` imprime una línea de la tabla.
- **¿Qué significa «acepta interfaces, devuelve structs»?**
  Respuesta: Los parámetros piden lo mínimo que necesitan, como interfaz, para que quien llama pueda pasar lo que tenga; el resultado es un tipo concreto, para que quien llama lo use entero y se le puedan agregar métodos sin romper a nadie.
- **¿Qué hace un type switch y cuándo usarías `any`?**
  Respuesta: Compara el tipo concreto guardado en una interfaz y entrega el valor ya con ese tipo. `any` se usa solo cuando de verdad no se sabe el tipo (JSON libre, `fmt`): el compilador deja de comprobar los tipos.
- **¿Por qué `Mayor[T any]` con `a > b` no compila y con `cmp.Ordered` sí?**
  Respuesta: Porque `any` no garantiza que `T` se pueda ordenar; `cmp.Ordered` es la restricción que lo garantiza (enteros, decimales y `string`).
- **¿Cuándo basta una interfaz y no hacen falta genéricos?**
  Respuesta: Cuando solo llamas métodos del valor (`Read`, `Write`, `String`) o cuando la implementación es distinta por tipo. Los genéricos son para el mismo código repetido con tipos distintos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Los genéricos de Go se implementan con una técnica llamada *stenciling* por «forma» de tipo, más diccionarios. ¿Qué significa y cómo afecta al rendimiento frente a las plantillas de C++?
   Pista: busca «Go generics implementation gcshape stenciling dictionaries».
2. Una interfaz con una unión de tipos (como `Numero`) solo sirve como restricción: no se puede declarar una variable de ese tipo. ¿Por qué, y qué pasa si una interfaz mezcla métodos con una unión?
   Pista: busca «Go interface type constraints cannot be used as variable type».
3. ¿Qué diferencia hay entre `comparable` antes y después de Go 1.20, y por qué los tipos de interfaz tardaron en cumplirlo?
   Pista: busca «Go 1.20 comparable interface types satisfy».
4. ¿Cómo decide Go la inferencia de los parámetros de tipo y cuándo hay que escribirlos a mano?
   Pista: busca «Go type inference generic function explicit instantiation».
5. ¿Qué son las etiquetas de un struct (`json:"nombre"`) y cómo las lee `encoding/json`? ¿Cuánto cuesta ese mecanismo frente a código generado?
   Pista: busca «Go struct tags encoding/json reflect cost».
6. ¿Qué cambió en Go 1.26 con los tipos genéricos que se refieren a sí mismos en su lista de parámetros?
   Pista: busca «Go 1.26 release notes generic type refer to itself».

## Para saber más

### Para saber más

- [An Introduction To Generics](https://go.dev/blog/intro-generics) · Ian Lance Taylor y Robert Griesemer, 22 de marzo de 2022, en el blog oficial: parámetros de tipo, restricciones e inferencia, en inglés
- [When To Use Generics](https://go.dev/blog/when-generics) · Ian Lance Taylor, 12 de abril de 2022: cuándo conviene usar genéricos y cuándo no, en inglés
- [Tutorial: Getting started with generics](https://go.dev/doc/tutorial/generics) · el tutorial oficial paso a paso, en inglés
- [Go Proverbs](https://go-proverbs.github.io/) · los proverbios de Rob Pike, entre ellos «The bigger the interface, the weaker the abstraction», en inglés
- [Paquete io](https://pkg.go.dev/io) · la documentación de io.Reader, io.Writer, io.Copy y compañía, en inglés
- [Notas de Go 1.27](https://go.dev/doc/go1.27) · incluye los métodos genéricos, en inglés
