---
titulo: "El lenguaje: tipos, structs y colecciones"
curso: "Go"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/go/02-el-lenguaje.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El lenguaje: tipos, structs y colecciones

*Go no tiene clases ni herencia: tiene structs con métodos, slices que comparten memoria y mapas. Este capítulo recorre esas piezas con el verificador de servicios de Tienda Ejemplo: la ficha de cada servicio es un struct, la lista de resultados es un slice y el conteo de respuestas por código es un mapa. Vas a ver por qué un método puede modificar su struct o solo una copia, y cuándo un `append` toca el arreglo de otro slice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/02-el-lenguaje.html.

El verificador de Gonzalo Zambrano sale del capítulo 1 con una pieza improvisada: dos campos sueltos, `nombre` y `url`, en un struct sencillo. Para crecer necesita lo que este capítulo enseña. Una **ficha** por servicio, que anote cuántas veces se revisó y cuántas falló (un struct con métodos). La **lista** de los cinco resultados de una revisión (un slice). Y el **conteo** de cuántos servicios dieron 200 y cuántos 503 (un mapa). Al terminar, esas tres piezas tendrán nombre, y sabrás por qué Go no necesita clases para nada de esto.

Si vienes de Python, JavaScript o Java: la sintaxis te va a parecer familiar en un 80 %. El otro 20 % (el valor cero, los receptores, que un slice comparta memoria con otro) es lo que se explica aquí despacio. Lo que es común a todos los lenguajes (qué es una variable, una función o un bucle) está en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html) y aquí solo se muestra cómo se escribe en Go.

## Repaso de la sintaxis en Go: variables, constantes, `:=`, el valor cero y el control de flujo

Una **variable** (*variable*) se declara con `var nombre tipo`, con el tipo después del nombre, o con `:=`, la **declaración corta** (*short variable declaration*), que declara y asigna a la vez y deja que el compilador deduzca el tipo:

```
var intentos int      // vale 0
estado := 200         // declara estado como int, valor 200
estado = 503          // asignar a una variable que ya existe: sin los dos puntos
```

El `:=` solo funciona dentro de una función; fuera de ellas (a nivel de paquete) se usa `var`. Las **constantes** (*constants*) se declaran con `const` y no pueden cambiar:

```
const (
	Listo        = 200
	NoDisponible = 503
)
```

Go es de **tipado estático** (*static typing*): cada variable tiene un tipo que se fija al compilar, como en Java y a diferencia de Python o JavaScript. La diferencia con Java es que casi nunca lo escribes, gracias a `:=`. Los tipos básicos son `int` (y sus variantes `int64`, `uint8`…), `float64`, `string`, `bool` y `byte`/`rune` (un `rune` es un carácter Unicode). Un `string` es una secuencia de bytes en **UTF-8** (*8-bit Unicode Transformation Format*, la forma estándar de guardar texto en bytes) que no se puede modificar: `len("añil")` es 5 (la `ñ` ocupa dos bytes) y recorrerla con `range` da cuatro caracteres. Aquí no hace falta más.

### El valor cero

Una variable declarada sin valor **no queda sin inicializar**: Go le da su **valor cero** (*zero value*), que depende del tipo. Un número vale `0`, un texto vale `""`, un `bool` vale `false`, y un puntero, un slice, un mapa, una función, un canal (*channel*, el conducto por el que se pasan datos entre las **goroutines**, las tareas que Go corre a la vez; capítulos 5 y 6) o una interfaz (*interface*, una lista de métodos que un tipo puede cumplir; capítulo 4) valen `nil` (la «nada» de Go, como `None` en Python o `null` en JavaScript). En un struct, cada campo vale el cero de su tipo. Es la respuesta de Go a las variables con basura de C y al `undefined` de JavaScript: siempre sabes cuánto vale.

*Diagrama: **El valor cero de cada tipo.** Seis tarjetas: los números valen 0; el texto, la cadena vacía; el `bool`, `false`; los punteros, slices, mapas y funciones, `nil`; un struct, cada campo en cero; un arreglo, cada elemento en cero. Abajo, las dos consecuencias prácticas: un slice `nil` sirve con `append`, y un mapa `nil` se puede leer pero no escribir.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-1))

Esto simplifica el código. Un contador declarado así ya sirve:

```
var fallas int
fallas++ // ahora vale 1
```

### El control de flujo

Go tiene tres sentencias de control y casi todo cabe en ellas.

- **`if`**, sin paréntesis alrededor de la condición y con llaves obligatorias. Puede llevar una instrucción previa, cuyas variables solo existen dentro del `if`: `if n, ok := cuenta[404]; !ok { … }`.
- **`for`**, el único bucle. Tiene la forma clásica (`for i := 0; i < 3; i++`), la de condición sola (`for hayMas { … }`, el `while` de otros lenguajes), el bucle infinito (`for { … }`) y el que recorre una colección (`for i, x := range lista`). Desde Go 1.22 también se puede recorrer un número: `for i := range 3` da 0, 1 y 2. Y desde esa misma versión, cada vuelta del bucle tiene su propia variable `i`, con lo que se acabó un error clásico de las funciones que «capturan» la variable del bucle.
- **`switch`**, que no cae al caso siguiente por omisión (no hay `break` por todas partes) y puede no llevar expresión, caso en el que cada `case` es una condición.

```
func describir(estado int) (string, bool) {
	switch {
	case estado == Listo:
		return "listo", true
	case estado >= 500:
		return "caído", false
	case estado == 0:
		return "sin respuesta", false
	default:
		return "raro", false
	}
}
```

Ese es el código de `cap02-el-lenguaje/basico/main.go`. No hay paréntesis, ni punto y coma al final de las líneas (el compilador los inserta), y las llaves van en la misma línea que la instrucción: `gofmt`, que viste en el capítulo 1, lo fuerza. Las funciones se declaran con `func`, y esta devuelve dos valores a la vez, lo que nos lleva a la siguiente sección.

## Funciones con varios valores de retorno

En Go una función puede devolver **varios valores** (*multiple return values*), y quien la llama los recibe a la vez:

```
texto, ok := describir(estado)
```

Es la herramienta que usa Go en lugar de las excepciones: una función que puede fallar devuelve su resultado y un `error` como último valor. Lo que en Python harías con una tupla (`return resultado, error`) o con `try`/`except`, en Go es parte del lenguaje. El capítulo [3](https://aaramirez.github.io/go/03-errores-como-valores.html) se dedica a eso. Mira dos usos en el verificador:

```
resp, err := http.Get(s.url)   // dos valores: la respuesta y un error
n, hay := cuenta[404]          // dos valores: el valor y si la clave estaba
```

Cuando de los valores no quieres uno, lo descartas con el **identificador en blanco** (*blank identifier*) `_`: `for _, e := range estados` ignora el índice. Go no te deja dejar una variable declarada y sin usar, así que `_` es la forma de decir «no me importa».

Las funciones son valores como cualquier otro: se guardan en variables y se pasan a otras funciones, igual que en JavaScript. Una función puede además **nombrar sus resultados** (`func (…) (texto string, ok bool)`), lo que sirve como documentación en funciones cortas. Una función que recibe un número variable de argumentos se declara con `...` (`fmt.Println` lo hace) y se llama con una lista; no hace falta más por ahora.

## Structs y métodos: receptores por valor y por puntero

Un **struct** (*struct*, estructura) agrupa campos con nombre y tipo. Es el sustituto de las clases:

```
type Ficha struct {
	Nombre     string
	Revisiones int
	Fallas     int
}
```

Se crea con un **literal** (`Ficha{Nombre: "envios"}`, y los campos que no nombras valen cero) y se accede a sus campos con un punto. En Python una clase junta los datos y los métodos en un solo bloque `class`; en Go el struct declara solo los datos, y los **métodos** (*methods*) se escriben aparte, en cualquier lugar del mismo paquete, como funciones con un **receptor** (*receiver*) antes del nombre:

```
func (f Ficha) Resumen() string {
	return fmt.Sprintf("%s: %d revisiones, %d fallas", f.Nombre, f.Revisiones, f.Fallas)
}
```

Aquí `(f Ficha)` es el receptor: el valor sobre el que se llama el método (el `self` de Python o el `this` de JavaScript, pero con un nombre que tú eliges). Se usa así: `envios.Resumen()`. Lo importante es **qué recibe** ese receptor, porque hay dos formas.

- **Receptor por valor** (`func (f Ficha) …`): el método recibe una **copia** de la ficha. Lo que haga con ella no afecta a la original.
- **Receptor por puntero** (`func (f *Ficha) …`): el método recibe la **dirección** de la ficha, y lo que haga con ella sí la cambia.

> **Imagínalo así.** Imagina una ficha de papel de cada servicio en un archivador. Con receptor por valor, le entregas al método una **fotocopia**: puede tachar lo que quiera en ella, pero el original en el archivador no cambia. Con receptor por puntero, le dices **en qué cajón está el original**: lo que anote ahí queda anotado.

La diferencia, con código, es la clave de este capítulo:

```
// por valor: cambia una copia
func (f Ficha) RegistrarMal(ok bool) {
	f.Revisiones++
	if !ok {
		f.Fallas++
	}
}

// por puntero: cambia la original
func (f *Ficha) Registrar(ok bool) {
	f.Revisiones++
	if !ok {
		f.Fallas++
	}
}
```

Y su ejecución (`cap02-el-lenguaje/estructuras/main.go`):

```
envios := Ficha{Nombre: "envios"}
envios.RegistrarMal(false)  // no cambia nada: la copia se descarta
envios.Registrar(false)     // envios.Revisiones pasa a 1 y envios.Fallas a 1
```

*Diagrama: **Receptor por valor frente a receptor por puntero.** A la izquierda, `RegistrarMal`: `f` es una copia de `envios`; el `f.Revisiones++` cambia la copia, y al volver la copia se descarta, así que `envios.Revisiones` sigue en 0. A la derecha, `Registrar`: `f` es un puntero a `envios`; el `f.Revisiones++` cambia la original, que queda en 1.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-2))

El segundo laboratorio te deja elegir el tipo de receptor y mirar qué pasa con la ficha original paso a paso. También muestra algo que sorprende: un método con receptor por puntero no se puede llamar sobre un elemento de un mapa.

> **Laboratorio interactivo: Receptor por valor frente a receptor por puntero: cambia uno y mira qué copia se modifica**
>
> Elige el tipo de receptor de `Registrar`, dónde vive la ficha y cuántas veces llamas el método. «Paso» avanza una línea: se prepara la llamada, se entrega el receptor (una copia o una dirección), se ejecuta el cuerpo y se vuelve. Mira qué ficha cambia. Con receptor por puntero y la ficha dentro de un mapa, Go ni compila: el laboratorio muestra el error que da el compilador.
>
> Se usa en la página: https://aaramirez.github.io/go/02-el-lenguaje.html#02-lab-2

**¿Cuál elegir?** La regla práctica es esta: usa receptor por puntero si el método **modifica** el struct, o si el struct es grande (copiarlo cada vez cuesta) o contiene algo que no debe copiarse (un **mutex**, de *mutual exclusion*, exclusión mutua: un candado que deja pasar a una sola goroutine a la vez, como verás en el capítulo 7). Usa receptor por valor para structs pequeños que el método solo lee. Y sé consistente: si un método de un tipo usa puntero, lo normal es que todos lo usen. Cuando llamas un método con receptor por puntero sobre una variable, Go toma la dirección por ti (`envios.Registrar(false)` es lo mismo que `(&envios).Registrar(false)`).

Dos propiedades más de los structs. Son **valores**: asignar un struct a otra variable copia todos sus campos (`copia := envios`). Y son **comparables** con `==` si todos sus campos lo son. Un struct no tiene constructor: por convención se escribe una función `NuevaFicha(…)` que devuelve una `Ficha` o un `*Ficha` ya lista.

## Punteros sin aritmética y el análisis de escape

Un **puntero** (*pointer*) es un valor que guarda la dirección de otra variable. `&x` da la dirección de `x`, y `*p` es la variable a la que apunta `p`. Si vienes de C, la diferencia es que **Go no tiene aritmética de punteros**: no puedes sumarle uno a un puntero para «avanzar a la siguiente celda». Un puntero solo apunta a una variable, y con eso se evitan clases enteras de errores. Un puntero que no apunta a nada vale `nil`, y desreferenciarlo produce un **pánico** (*panic*, un error que detiene el programa, capítulo 3). Para campos y métodos, Go desreferencia por ti: `p.Revisiones` es lo mismo que `(*p).Revisiones`. Desde Go 1.26, la función integrada `new` acepta además una expresión con el valor inicial, por ejemplo `new(42)` crea un entero ya valiendo 42 y devuelve su dirección.

Si has programado en C, sabrás que devolver la dirección de una variable local es un error: la variable desaparece al volver la función. En Go es perfectamente legal:

```
func alMonticulo() *punto {
	p := punto{3, 4}
	return &p // legal: p sobrevive a la función
}
```

La razón es el **análisis de escape** (*escape analysis*). El compilador mira si la dirección de una variable «escapa» de la función. Si no escapa, la variable vive en la **pila** (*stack*), la memoria rápida de cada llamada que se libera sola al volver. Si escapa, el compilador la pone en el **montículo** (*heap*), la memoria compartida que limpia el **recolector de basura** (*garbage collector*) cuando nadie la usa. Tú no escribes nada para esto: no hay `malloc` ni `free`. Qué es la pila y el montículo y cómo se organizan está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html); cómo trabaja el recolector, en [Compiladores](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html).

*Diagrama: **Pila y montículo según el análisis de escape.** A la izquierda, la pila: `main` guarda `a`, una copia del punto `{1 2}` que devolvió `enLaPila`, y `b`, un puntero. El marco de `enLaPila` ya terminó. A la derecha, el montículo: la variable `p` de `alMonticulo` vive ahí, porque se devolvió su dirección, y `b` apunta a ella. El compilador lo informa con `moved to heap: p`.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-3))

Puedes ver lo que decide el compilador con una opción de `go build`. La práctica de este capítulo lo hace con `cap02-el-lenguaje/escape/main.go`. Para el día a día, lo que importa es: **no te preocupes por pila o montículo** al escribir; si el programa es lento por exceso de memoria en el montículo, los perfiles del capítulo 8 lo mostrarán.

## Arreglos y slices: longitud, capacidad y `append`

Un **arreglo** (*array*) tiene un tamaño fijo que forma parte de su tipo: `[5]string` y `[4]string` son tipos distintos. Es un valor: asignarlo a otra variable copia todo. Casi nunca se usan directamente; sirven de almacén para los slices.

Un **slice** (*slice*, porción de un arreglo) es lo que sí se usa para listas. Es una **vista** de un arreglo, y por dentro es un pequeño struct de tres valores: un **puntero** al primer elemento que ve, su **longitud** (*length*, cuántos elementos tiene, `len`) y su **capacidad** (*capacity*, hasta dónde podría crecer sin salirse del arreglo, `cap`). La capacidad cuenta desde el primer elemento del slice hasta el final del arreglo.

```
arreglo := [5]string{"pedidos", "pagos", "inventario", "envios", "notificaciones"}
a := arreglo[1:3]   // pagos, inventario: len 2, cap 4
```

`arreglo[1:3]` no copia nada: crea un slice que apunta a la celda 1, con longitud 2. Su capacidad es 4 porque desde la celda 1 hasta el final del arreglo hay cuatro. Por eso, cambiar un elemento del slice cambia el arreglo:

```
a[0] = "PAGOS"
fmt.Println(arreglo[1]) // PAGOS: comparten memoria
```

`append` agrega elementos, y aquí está el comportamiento que más sorprende. Si el slice **tiene capacidad de sobra**, `append` escribe en el mismo arreglo, aunque eso pise datos de otro slice. Si **no cabe**, Go reserva un arreglo nuevo más grande, copia los elementos y el slice pasa a apuntar al nuevo; el arreglo viejo no se toca.

```
a = append(a, "n1")   // cabe (len 2, cap 4): escribe en arreglo[3] y pisa "envios"
```

*Diagrama: **Un slice sobre un arreglo.** Arriba: `a := arreglo[1:3]` tiene puntero a la celda 1, longitud 2 y capacidad 4. En medio: el primer `append` cabe y escribe en la celda 3 del arreglo original, pisando `env`. Abajo: cuando la longitud llega a la capacidad, el siguiente `append` no cabe, Go reserva un arreglo de capacidad 8, copia, y `a` deja de compartir memoria con `arreglo`.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-4))

Así que `append` se usa **siempre asignando el resultado** (`a = append(a, x)`), porque puede devolver un slice con otro arreglo. Cuánto crece al reservar de nuevo lo decide el runtime: para listas chicas duplica la capacidad, y desde cierto tamaño crece más despacio. Los números exactos cambian entre versiones de Go y según el tamaño de cada elemento (con Go 1.27.5 un `[]int` vacío pasa a capacidad 4 al primer `append` y un `[]string` a 2), así que **no cuentes con ellos**: cuenta con que, si hace falta, el arreglo se reserva de nuevo.

El primer laboratorio te deja hacer estas operaciones y mirar qué comparte cada slice.

> **Laboratorio interactivo: Visualizador de slices: haz `append` y mira cuándo el slice comparte el arreglo y cuándo se copia**
>
> Elige cómo se corta el slice `a` del arreglo de cinco servicios, y usa los botones: `append` agrega un elemento, `a[0] =` cambia el primero, `slices.Clone` hace una copia independiente. Mira la cabecera del slice (puntero, longitud y capacidad), qué celdas cubre y si el arreglo original cambió. Es una simulación de las reglas del capítulo, con duplicación de capacidad al reservar de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/go/02-el-lenguaje.html#02-lab-1

Para tener un slice independiente se usa `copy`, o desde Go 1.21 `slices.Clone` del paquete `slices`, que trae también `slices.Contains`, `slices.Sort` y otras funciones de uso diario. Si quieres limitar la capacidad de un slice para que `append` nunca pise nada ajeno, se usa la **expresión de slice completa** `arreglo[1:3:3]` (la tercera cifra es el tope de la capacidad). Y un slice que no se ha inicializado vale `nil`, con longitud 0 y capacidad 0, y ya sirve con `append`. Para crear uno con longitud y capacidad conocidas se usa `make([]string, 0, 5)`.

Todo esto tiene una consecuencia práctica: **un slice que pasas a una función comparte el arreglo con ella**. La función recibe una copia de la cabecera (puntero, longitud y capacidad), pero el puntero es el mismo: si la función cambia un elemento, tú lo ves. Si la función hace `append` y reserva uno nuevo, tú no. El capítulo 5 retoma esto cuando varias goroutines reciben el mismo slice.

## Mapas y el recorrido con `range`

Un **mapa** (*map*) asocia **claves** con **valores**: es el `dict` de Python y el `Map` (o el objeto) de JavaScript. Se declara con `map[clave]valor` y se crea con `make` o con un literal:

```
cuenta := map[int]int{} // código de respuesta → cuántos servicios lo dieron
for _, e := range []int{200, 200, 503, 200, 200} {
	cuenta[e]++ // la clave ausente da 0 y se suma 1
}
fmt.Println(cuenta[200], cuenta[503], cuenta[404]) // 4 1 0
```

Tres cosas que conviene saber:

- **La clave ausente da el valor cero**, no un error. Para saber si estaba, se usa la forma de dos valores: `n, hay := cuenta[404]`, donde `hay` vale `false` si no estaba.
- Las claves deben ser **comparables** con `==` (números, textos, structs de campos comparables); un slice no puede ser clave.
- Un mapa `nil` se puede **leer**, pero **escribir** en él produce un pánico: `assignment to entry in nil map`. Siempre se crea con `make` o con un literal antes de escribir.

`delete(cuenta, 503)` borra una clave, y `len(cuenta)` dice cuántas hay. Para recorrerlo, `for clave, valor := range cuenta`. Pero **el orden de recorrido de un mapa no está definido**, y Go lo varía a propósito para que nadie dependa de él: dos corridas del mismo programa pueden dar órdenes distintos. Si necesitas un orden, ordena las claves:

```
for _, codigo := range slices.Sorted(maps.Keys(cuenta)) {
	fmt.Printf("%d: %d\n", codigo, cuenta[codigo])
}
```

`maps.Keys` y `slices.Sorted` son de los paquetes `maps` y `slices` de la biblioteca estándar (desde Go 1.23). `maps.Keys` no devuelve un slice sino un **iterador** (*iterator*), una función que entrega las claves de una en una y que `range` también sabe recorrer desde Go 1.23; `slices.Sorted` la consume y deja las claves en una lista ordenada. Un mapa tampoco es seguro para usarlo desde varias goroutines a la vez: el capítulo 7 explica cómo protegerlo.

*Diagrama: **Un mapa y su recorrido.** A la izquierda, `cuenta` con dos claves (200 con 4 y 503 con 1). Al centro, tres corridas de `for k := range cuenta` que pueden dar órdenes distintos. A la derecha, el camino para un orden fijo: sacar las claves, ordenarlas y recorrerlas.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-5))

### Práctica (en la terminal): Corre las seis piezas del capítulo y modifícalas

Vas a correr, desde la raíz del proyecto `verificador-go`, los programas de `cap02-el-lenguaje/`, uno por tema. Si todavía no lo tienes, sigue los pasos de la primera práctica del [capítulo 1](https://aaramirez.github.io/go/01-por-que-go.html). Estos programas no necesitan el simulador.

```
go run ./cap02-el-lenguaje/basico
go run ./cap02-el-lenguaje/estructuras
go run ./cap02-el-lenguaje/slices
go run ./cap02-el-lenguaje/mapas
go run ./cap02-el-lenguaje/composicion
```

1. Corre `estructuras` y compara la línea «tras RegistrarMal» con la de «tras Registrar».
2. En `cap02-el-lenguaje/estructuras/main.go`, cambia el receptor de `Registrar` de `*Ficha` a `Ficha` y vuelve a correr: ¿cuánto vale ahora `envios.Revisiones` al final?
3. En `slices`, mira en qué `len` cambia la capacidad. Luego borra `arreglo[1:3:3]` y pon `arreglo[1:3]` en la variable `b`: ¿cambia lo que imprime `arreglo[1]`?
4. En `mapas`, corre el programa varias veces. Después agrega, justo antes del bucle que usa `slices.Sorted`, estas líneas y corre de nuevo varias veces. No quites el bucle ordenado: así `maps` y `slices` siguen en uso y el programa compila.

```
for _, extra := range []int{301, 404, 500, 502} {
	cuenta[extra]++
}
for codigo, n := range cuenta {
	fmt.Println("sin ordenar:", codigo, n)
}
```

5. Mira lo que decide el compilador con el análisis de escape. En Windows y en macOS o Linux la ruta nula se escribe distinto:

```
# Windows
go build -gcflags=-m -o NUL ./cap02-el-lenguaje/escape

# macOS y Linux
go build -gcflags=-m -o /dev/null ./cap02-el-lenguaje/escape
```

**Qué observar:** `RegistrarMal` deja la ficha en 0 revisiones y `Registrar` la sube a 2 revisiones y 1 falla (y a 3 y 2 por el puntero). Con el receptor de `Registrar` por valor, las cuatro líneas dicen `0 revisiones, 0 fallas`: el programa compila igual y ninguna llamada cambia la ficha. En `slices`, la capacidad cambia en cada duplicación (con Go 1.27.5: 2, 4, 8, 16 y 32 en un `[]string`; tu versión puede dar otros números). Con `arreglo[1:3:3]`, la última línea de la parte de `b` dice `PAGOS copia`; con `arreglo[1:3]`, el `append` cabe, `b` sigue compartiendo el arreglo y dice `copia copia`. En `mapas`, sin tu cambio, el orden por claves es 200 y luego 503. Con tu cambio, el bucle ordenado siempre da 200, 301, 404, 500, 502 y 503, y las líneas `sin ordenar:` salen en un orden que cambia entre corridas (con Go 1.27.5 se vieron, por ejemplo, `200 503 301 404 500 502` y `500 502 200 503 301 404`; con solo dos claves no se nota, por eso agregaste cuatro). En el análisis de escape, una línea dice `moved to heap: p` (la de `alMonticulo`) y ninguna dice lo mismo de la `p` de `enLaPila`. Las rutas y los números de línea cambian según tu sistema.

### Práctica (en el navegador): Rompe a propósito un slice y un mapa en el Go Playground

En el [Go Playground](https://go.dev/play/) (público, gratuito y sin registro) vas a provocar tres de los errores que este capítulo explica y a ver cómo los reporta Go.

1. Pega este programa y pulsa «Run»:

```
package main

import "fmt"

func main() {
	arreglo := [5]string{"pedidos", "pagos", "inventario", "envios", "notificaciones"}
	a := arreglo[1:3]
	a = append(a, "n1")
	fmt.Println(arreglo, len(a), cap(a))

	var cuenta map[int]int
	fmt.Println(cuenta[200], len(cuenta))
	cuenta[200]++
}
```

2. Mira la salida y el mensaje final.
3. Borra todo lo que sigue al primer `fmt.Println` (la parte del mapa `cuenta`, que si no quedaría declarada sin usar) y agrega al final de `main` la línea `fmt.Println(a[5])`. Corre de nuevo.
4. Quita la línea de `a[5]`, cambia `a := arreglo[1:3]` por `a := arreglo[1:3:3]` y mira otra vez qué hay en `arreglo`.

**Qué observar:** la primera línea imprime `[pedidos pagos inventario n1 notificaciones] 3 4`: el `append` cupo y pisó `envios`. La lectura de `cuenta[200]` da `0 0` sin error, pero `cuenta[200]++` detiene el programa con `panic: assignment to entry in nil map`. `a[5]` produce `panic: runtime error: index out of range [5] with length 3`. Con la capacidad limitada a 2, el `append` copia a un arreglo nuevo y `arreglo` queda con `envios`: la primera línea imprime `[pedidos pagos inventario envios notificaciones] 3 4`. En el Playground el programa se ejecuta lejos de tu máquina, así que su reloj y su red no son los tuyos; para estos fragmentos no importa.

## Composición con structs embebidos en lugar de herencia

Go no tiene herencia. Tiene **composición** (*composition*): un struct puede llevar otro **embebido** (*embedded*), es decir, declarado solo con su tipo, sin nombre de campo. Sus campos y métodos se **promueven** (*promoted*) al struct de afuera, como un atajo:

```
type Revision struct {
	servicios.Servicio // embebido: sin nombre de campo
	Estado             int
}

r := Revision{Servicio: s, Estado: 200}
fmt.Println(r.Nombre)           // atajo de r.Servicio.Nombre
fmt.Println(r.Servicio.URL)     // el camino largo también vale
```

Esto parece herencia, pero no lo es. **`Revision` no es un `Servicio`**: no puedes pasar una `Revision` donde una función pide un `Servicio`, porque no hay jerarquía de tipos. Lo que hay es «una `Revision` tiene un `Servicio`» (composición), no «una `Revision` es un `Servicio`» (herencia). Para poder pasar valores de distintos tipos a una misma función se usan las **interfaces**, el tema del [capítulo 4](https://aaramirez.github.io/go/04-interfaces-y-genericos.html). Si los dos structs tienen un campo o método con el mismo nombre, gana el del struct de afuera.

> **Imagínalo así.** Piensa en armar un equipo de trabajo. La herencia sería decir «un analista **es un** empleado», con todo lo que eso trae. La composición es decir «un analista **tiene** una credencial de empleado y además un puesto». Cuando alguien pregunta el nombre, la credencial responde. No hay jerarquía que mantener: si mañana el puesto cambia, la credencial sigue igual.

Pike lo explica en «Go at Google» como una decisión deliberada: las jerarquías de tipos han servido para construir mucho software que funciona, pero en su opinión el modelo se ha usado en exceso y vale la pena dar un paso atrás. En su lugar, Go ofrece composición e interfaces. Para comparar con Java: lo que allá es `class Revision extends Servicio`, aquí es un campo embebido más, cuando haga falta, una interfaz.

## Visibilidad por mayúscula: exportado o no

En Go no hay palabras `public` ni `private`. **La primera letra del nombre decide**: si empieza con **mayúscula**, el nombre es **exportado** (*exported*) y otros paquetes lo ven; si empieza con minúscula, solo lo ve su propio paquete. Vale para todo: funciones, tipos, constantes, campos de un struct y métodos.

- `servicios.Servicio`, `servicios.Leer` y el campo `Nombre` se ven desde cualquier paquete que importe `servicios`.
- Una función `leer` (en minúscula) dentro de `servicios` solo la usa código de `servicios`. Si `main` intenta llamarla, el compilador dice que ese nombre no se exporta.
- El `Println` de `fmt.Println` se escribe con mayúscula porque `Println` se exporta desde `fmt`: así se pudo usar desde `main` en el capítulo 1.

*Diagrama: **Composición y visibilidad.** A la izquierda, `Revision` con un `Servicio` embebido: `r.Nombre` es un atajo, pero la revisión no es un servicio. A la derecha, el paquete `servicios` con sus nombres exportados (mayúscula) y uno privado (minúscula); el paquete `main` puede usar los primeros y no el último.* ([ver el diagrama](https://aaramirez.github.io/go/02-el-lenguaje.html#02-diagrama-6))

Es una regla pequeña con un efecto grande: **para saber si un nombre es parte de la interfaz pública de un paquete basta con mirarlo**, sin buscar una palabra clave más arriba. Lo que no quieras que usen otros paquetes, lo escribes en minúscula, y cambiarlo después no rompe a nadie. Más adelante, la carpeta `internal/` (capítulo 9) llevará esto un paso más allá: paquetes enteros que solo puede importar el proyecto que los contiene.

### Práctica (en el navegador): Lee en pkg.go.dev qué exporta un paquete

[pkg.go.dev](https://pkg.go.dev/) es la documentación pública de todos los paquetes de Go, sin registro. Sirve para ver la regla de la mayúscula en acción.

1. Abre [pkg.go.dev/strings](https://pkg.go.dev/strings) y mira el índice (la sección «Index»): lee los nombres de las funciones.
2. Abre [pkg.go.dev/slices](https://pkg.go.dev/slices) y busca `Clone`, `Contains` y `Sorted`.
3. Abre [pkg.go.dev/maps](https://pkg.go.dev/maps) y busca `Keys`.
4. En la página de `strings`, abre una función cualquiera y mira el enlace «Go to» (o «Source») que lleva al código.

**Qué observar:** todos los nombres que muestra la documentación empiezan con mayúscula: `Contains`, `Split`, `Index`. Los nombres con minúscula del código (las funciones de ayuda internas) no aparecen en la documentación, porque no son parte de lo que el paquete exporta. Así sabes qué puedes usar sin leer el código.

## Lo que te llevas

**Datos simples (structs) con comportamiento adosado (métodos), compuestos en lugar de heredados.** Go declara variables con `var` o `:=`, siempre con un valor cero que se conoce; tiene un solo bucle (`for`); las funciones pueden devolver varios valores. Un struct agrupa campos y se le adosan métodos con receptor: **por valor** si solo lee, **por puntero** si modifica o es grande. Los punteros no tienen aritmética, y el análisis de escape decide si una variable vive en la pila o en el montículo. Un slice es una vista (puntero, longitud, capacidad) de un arreglo, y `append` comparte memoria mientras hay capacidad; un mapa asocia claves con valores y su orden de recorrido no está definido. Para reutilizar un tipo se embebe en otro, no se hereda; y la primera letra del nombre dice si es exportado. En el [capítulo 3](https://aaramirez.github.io/go/03-errores-como-valores.html), estas piezas se usan para devolver, envolver y revisar errores.

## Pruébate

### Pruébate

- **¿Cuánto vale una variable `var n int` que no se inicializó, y qué vale un mapa sin crear?**
  Respuesta: `n` vale 0, el valor cero del tipo. Un mapa sin crear vale `nil`: se puede leer (da el valor cero) pero escribir en él produce un pánico.
- **¿Qué diferencia hay entre `var x = 3` y `x := 3`?**
  Respuesta: Las dos declaran `x` con el tipo deducido. `:=` solo se puede usar dentro de funciones; `var` también a nivel de paquete.
- **¿Por qué `RegistrarMal` no cambia la ficha original?**
  Respuesta: Porque su receptor es por valor: recibe una copia de la ficha, cambia la copia y la descarta al volver. Con receptor por puntero (`*Ficha`) recibiría la dirección de la original.
- **¿Qué tiene un slice por dentro?**
  Respuesta: Tres valores: un puntero al primer elemento que ve, su longitud y su capacidad, sobre un arreglo. Dos slices pueden compartir el mismo arreglo.
- **¿Cuándo un `append` pisa los datos de otro slice y cuándo no?**
  Respuesta: Pisa cuando hay capacidad de sobra: escribe en el mismo arreglo. Cuando la longitud ya es igual a la capacidad, Go reserva un arreglo nuevo y copia, y el otro slice queda intacto.
- **¿Por qué no se puede contar con el orden de `range` sobre un mapa?**
  Respuesta: Porque el orden no está definido y Go lo varía a propósito entre corridas. Para un orden fijo se ordenan las claves (por ejemplo con `slices.Sorted(maps.Keys(m))`).
- **¿Qué diferencia hay entre embeber un struct y heredar?**
  Respuesta: Al embeber, sus campos y métodos se promueven al struct de afuera, pero el tipo de afuera no es un subtipo del embebido: no se puede pasar donde se pide el de adentro. Es composición, no jerarquía.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Una «é» puede escribirse como un solo carácter o como una `e` seguida de un acento suelto: se ven igual, pero `==` dice que son distintas. ¿Por qué pasa y qué es la normalización de Unicode?
   Pista: busca «Go unicode normalization x/text norm».
2. ¿Qué es la «lista de métodos» (*method set*) de un tipo y cómo cambia con el receptor por puntero?
   Pista: busca «Go method sets pointer receiver value receiver».
3. ¿Cómo crece un slice cuando `append` necesita más capacidad y qué es una «clase de tamaño» (*size class*)?
   Pista: busca «Go slice growth runtime growslice».
4. ¿Cómo está implementado un mapa de Go por dentro y qué cambió en Go 1.24?
   Pista: busca «Swiss Tables Go 1.24 map».
5. ¿Qué es la memoria de pila de una goroutine y por qué puede crecer?
   Pista: busca «Go goroutine stack growth».

## Para saber más

### Para saber más

- [Una gira por Go](https://go.dev/tour/) · el tutorial oficial, interactivo, con structs, slices y mapas; corre en el navegador
- [Go Slices: usage and internals](https://go.dev/blog/slices-intro) · el artículo oficial sobre cómo funcionan los slices por dentro, en inglés
- [Go maps in action](https://go.dev/blog/maps) · el artículo oficial sobre mapas, en inglés
- [Effective Go](https://go.dev/doc/effective_go) · el estilo idiomático del lenguaje: nombres, structs, punteros y composición, en inglés
- [La especificación del lenguaje](https://go.dev/ref/spec) · la definición completa y precisa de cada pieza de este capítulo, en inglés
- [pkg.go.dev](https://pkg.go.dev/) · la documentación de todos los paquetes, incluida la biblioteca estándar
