---
titulo: "Pruebas, benchmarks y perfiles"
curso: "Go"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pruebas, benchmarks y perfiles

*El verificador de Gonzalo ya revisa los cinco servicios a la vez y respeta un plazo, pero todavía no hay nada que le diga si sigue funcionando después de cada cambio, ni cuánto cuesta, ni qué pasa con una línea de servicios.txt que alguien escribió mal. Este capítulo usa lo que Go trae incluido, sin instalar nada: pruebas, pruebas por tabla, un servidor HTTP falso para probar clientes, benchmarks, fuzzing y perfiles para encontrar dónde se va el tiempo de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html.

## Archivos `_test.go` y `go test`

Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, quiere cambiar el verificador sin miedo: agregar un servicio, tocar el manejo del plazo, mover código de lugar. Para eso necesita que algo le diga, en segundos, si todo sigue igual. En muchos lenguajes eso significa elegir una biblioteca de pruebas (en Python, `pytest`; en JavaScript, `jest` o el ejecutor de Node; en Java, JUnit) y configurarla. En Go no hay nada que elegir: **`go test` viene con el lenguaje**.

> **Imagínalo así.** Imagina un taller que arma relojes. Cada reloj pasa por una mesa de control antes de salir: una lista de comprobaciones (¿da la hora?, ¿suena la alarma?) que el relojero ejecuta siempre igual. Si después cambia una pieza, vuelve a pasar todos los relojes por la mesa y sabe al instante qué se rompió. Una **prueba** (*test*) es esa lista de comprobaciones escrita como código, y `go test` es la mesa de control, que viene instalada con el taller.

Las reglas son pocas y no se configuran:

1. Un archivo cuyo nombre termina en **`_test.go`** es de pruebas. `go build` lo ignora: no entra en el binario.
2. Una función llamada **`TestAlgo(t *testing.T)`** es una prueba. Lleva el prefijo `Test`, lo que sigue no puede empezar con minúscula (`TestAlgo`, `Test_algo` y `Test1` valen; `Testalgo` no) y recibe un `*testing.T`.
3. Dentro de la prueba se comprueba con `if` y se avisa con `t.Error` (marca la prueba como fallida y sigue) o `t.Fatal` (la marca y se detiene). No hay un `assert` en el lenguaje: se escribe el `if` y el mensaje, que debe decir qué se probó, qué llegó y qué se esperaba.
4. Se corre con **`go test`** en la carpeta del paquete, o `go test ./...` para todo el proyecto.

El proyecto `verificador-go` ya trae una prueba en `servicios/servicios_test.go`. El código de este capítulo está en `cap08-pruebas-y-benchmarks/`: el paquete `pruebas` con lo que se prueba (`ParsearLinea`, `Clasificar`, `RevisarTodos`, `Tabla`) y dos archivos de pruebas. Esta es la más simple, junto a lo que prueba:

```
func TestParsearLineaVaciaYComentario(t *testing.T) {
	for _, linea := range []string{"", "   ", "# Servicios de Tienda Ejemplo"} {
		if _, err := ParsearLinea(linea); !errors.Is(err, ErrLineaVacia) {
			t.Errorf("ParsearLinea(%q): se esperaba ErrLineaVacia y llegó %v", linea, err)
		}
	}
}
```

(`errors.Is` es la comprobación del [capítulo 3](https://aaramirez.github.io/go/03-errores-como-valores.html).) Con `go test` en la raíz, el resultado de todo el proyecto cabe en pocas líneas, y con `-v` (*verbose*, detallado) lista cada prueba y cada subprueba. Algunas banderas que se usan todos los días: `-run 'Patrón'` corre solo las pruebas cuyo nombre coincide con una expresión regular; `-count=1` evita el caché (si nada cambió, Go no vuelve a correr una prueba y lo avisa con `(cached)`); y `-race` activa el detector de carreras del [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html). Antes de correr las pruebas, `go test` además corre una parte de `go vet`, que ya detecta cosas como un formato de `Printf` mal escrito.

Hay dos parientes cercanos de las pruebas. Una función `ExampleAlgo()` con un comentario `// Output:` es un **ejemplo** (*example*): `go test` lo ejecuta y compara lo que imprime con el comentario, y además aparece en la documentación de `go doc` y de pkg.go.dev. Y las pruebas del mismo paquete pueden estar en el paquete `algo_test` (de «caja negra»), que solo ve lo que el paquete exporta.

*Diagrama: **Las cuatro herramientas de `go test`, de abajo hacia arriba.** Base, la prueba: un `_test.go` con funciones `TestXxx` que responde «¿hace lo que debe?» y se corre con `go test`. Segundo nivel, el benchmark: `BenchmarkXxx` con `b.Loop`, que responde «¿cuánto tarda y cuánta memoria usa?» (`go test -bench`). Tercer nivel, el fuzzing: `FuzzXxx`, que busca entradas que rompen el código (`go test -fuzz`). Cima, el perfil de pprof: «¿dónde se va el tiempo y la memoria?» (`-cpuprofile` y `go tool pprof`). Cuanto más arriba, menos veces se usa y más se necesita medir antes de decidir. Benchmark, fuzzing y pprof son un adelanto: cada uno se explica en su sección, más abajo.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-1))

Una pirámide, por cierto, que no es la de la ingeniería de software: la **pirámide de pruebas** (muchas unitarias, menos de integración, pocas de extremo a extremo) y **TDD** (*Test-Driven Development*, el desarrollo guiado por pruebas), están en [Ingeniería de software, capítulo 8](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html). Esta es la de las herramientas que trae Go.

## Pruebas por tabla y subpruebas

La forma de probar más común en Go no es escribir una función por caso, sino una **prueba por tabla** (*table-driven test*): una lista de casos y un solo bucle que los recorre. Es la forma natural en un lenguaje con structs y literales de slice. Esto es `TestParsearLinea`:

```
func TestParsearLinea(t *testing.T) {
	casos := []struct {
		nombre  string
		linea   string
		want    servicios.Servicio
		wantErr bool
	}{
		{"servicio normal", "pedidos http://127.0.0.1:8000/salud/lista", servicios.Servicio{Nombre: "pedidos", URL: "http://127.0.0.1:8000/salud/lista"}, false},
		{"sin URL", "pedidos", servicios.Servicio{}, true},
		{"esquema que no es http", "pedidos ftp://127.0.0.1/x", servicios.Servicio{}, true},
		// … y otros tres casos
	}
	for _, c := range casos {
		t.Run(c.nombre, func(t *testing.T) {
			got, err := ParsearLinea(c.linea)
			if (err != nil) != c.wantErr {
				t.Fatalf("ParsearLinea(%q): error = %v, se esperaba error: %v", c.linea, err, c.wantErr)
			}
			if got != c.want {
				t.Errorf("ParsearLinea(%q) = %+v, se esperaba %+v", c.linea, got, c.want)
			}
		})
	}
}
```

Hay tres piezas. La **tabla** es un slice de structs anónimos: el struct se declara en el mismo lugar donde se usa. El **bucle** es uno solo para todos los casos. Y **`t.Run(nombre, func)`** convierte cada caso en una **subprueba** (*subtest*): una prueba con nombre propio que pasa o falla por separado. Sin `t.Run`, el primer `t.Fatal` detendría la prueba entera y los casos siguientes ni se verían. Con `t.Run`, la salida de `go test -v` dice exactamente cuáles pasan (los espacios del nombre se vuelven guiones bajos), y `go test -run 'TestParsearLinea/sin_URL'` corre solo uno.

Agregar un caso es agregar una fila: una línea de código, no una función. Por eso las pruebas por tabla crecen bien, y por eso cuando alguien reporta «esa línea de `servicios.txt` rompe el verificador», el primer paso es agregar su fila a la tabla y ver que falla.

*Diagrama: **Una prueba por tabla.** A la izquierda, la lista de casos, cada uno con su nombre, su línea de entrada y si se espera un error. En el centro, un solo bucle `for` que llama a `t.Run` con el nombre de cada caso. A la derecha, la salida de `go test -v` con una versión de `ParsearLinea` que no revisa el esquema ni el host: pasan los casos «servicio normal», «espacios de más», «sin URL» y «tres campos», y fallan «esquema que no es http» y «URL sin host», con un mensaje que dice la entrada y lo que se esperaba.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-2))

Cuando una prueba falla, el mensaje es lo único que tienes. Esta es la salida real de `go test` con la tabla de arriba contra una versión de `ParsearLinea` que solo comprueba que `url.Parse` no falle (y acepta `ftp://…` y `http://` sin host):

```
--- FAIL: TestParsearLinea (0.00s)
    --- FAIL: TestParsearLinea/esquema_que_no_es_http (0.00s)
        pruebas_test.go:36: ParsearLinea("pedidos ftp://127.0.0.1/x"): error = <nil>, se esperaba error: true
    --- FAIL: TestParsearLinea/URL_sin_host (0.00s)
        pruebas_test.go:36: ParsearLinea("pedidos http://"): error = <nil>, se esperaba error: true
FAIL
```

Dice **qué función**, **con qué entrada**, **qué llegó** y **qué se esperaba**: el patrón `f(entrada) = obtenido, se esperaba esperado` es la convención. Una prueba con un mensaje que solo dice «falló» obliga a quien la lee a depurar. Otras dos herramientas de `testing` que se usan en casi cualquier archivo: **`t.Helper()`**, para marcar una función auxiliar y que el error apunte a la línea del llamador, y **`t.Cleanup(f)`**, para registrar una limpieza (cerrar un servidor, borrar un archivo) que corre al terminar, pase lo que pase. Para archivos temporales, `t.TempDir()` da una carpeta que Go borra solo.

> **Laboratorio interactivo: Pruebas por tabla: agrega casos y mira cuáles pasan y cuáles fallan**
>
> Elige una versión de `ParsearLinea` (la completa o una con un defecto) y marca qué casos entran en la tabla. La salida de abajo es la de `go test -v` con esos casos, calculada a partir de resultados reales de cada versión en Go 1.27.5. Prueba tres cosas: empieza con la versión «ingenua» y los seis casos iniciales (dos fallan); quita los casos que fallan y mira cómo la tabla ya no ve el defecto, y agrega «localhost sin esquema» para que lo vuelva a ver. Después elige «sin comentarios»: solo la fila «nombre que empieza con #» la delata. Por último, cambia lo que se espera en un caso de la versión completa y mira qué pasa cuando el que está mal es la prueba.
>
> Se usa en la página: https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-lab-1

### Práctica (en la terminal): Corre las pruebas, mira un fallo y mide la cobertura

Vas a correr las pruebas del capítulo, a romper una a propósito para ver el mensaje y a medir la **cobertura** (*coverage*: el porcentaje de las líneas del código que ejecutan las pruebas; la sección «Cobertura», al final, la explica). Necesitas Go 1.25 o más nuevo ([go.dev/dl](https://go.dev/dl/); en Windows `winget install GoLang.Go`, en macOS `brew install go`) y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip), sin dependencias). Estas pruebas no necesitan el simulador. Desde la carpeta del proyecto:

```
go test ./cap08-pruebas-y-benchmarks
go test -v ./cap08-pruebas-y-benchmarks
go test -v -run TestParsearLinea/sin_URL ./cap08-pruebas-y-benchmarks
go test -cover ./cap08-pruebas-y-benchmarks
```

1. Corre el primer comando dos veces seguidas. ¿Qué cambia en la segunda salida?
2. Con `-v`, cuenta cuántas subpruebas tiene `TestParsearLinea`.
3. Abre `cap08-pruebas-y-benchmarks/pruebas.go` y, en `ParsearLinea`, borra el bloque `if (u.Scheme != "http" && …) { … }` junto con su `return` (y cambia `u, err :=` por `_, err :=`). Corre otra vez `go test -v ./cap08-pruebas-y-benchmarks`.
4. Deshaz el cambio: vuelve a escribir el bloque que borraste (o baja el zip otra vez).

**Qué observar:** la segunda corrida del primer comando dice `(cached)`: Go sabe que ni el código ni las pruebas cambiaron y no las repite (`-count=1` lo evita). `TestParsearLinea` tiene seis subpruebas. Tras borrar la revisión del esquema y el host, fallan exactamente dos: `esquema_que_no_es_http` y `URL_sin_host`, cada una con el mensaje `error = <nil>, se esperaba error: true`; las otras cuatro siguen pasando. La cobertura del paquete ronda el 98 %.

## Dobles de prueba con interfaces

`RevisarTodos` revisa los servicios a la vez y devuelve los resultados en el mismo orden de la lista. Para probarlo, ¿hay que levantar los cinco servicios y esperar 900 ms? No: se le pasa un **doble de prueba** (*test double*), un objeto que ocupa el lugar del real. La función no pide un cliente HTTP (*HyperText Transfer Protocol*, el protocolo de la web), pide algo que sepa revisar:

```
type Revisor interface {
	Revisar(ctx context.Context, s servicios.Servicio) servicios.Resultado
}

func RevisarTodos(ctx context.Context, rev Revisor, lista []servicios.Servicio) []servicios.Resultado { … }
```

Es la regla del [capítulo 4](https://aaramirez.github.io/go/04-interfaces-y-genericos.html), «acepta interfaces, devuelve structs», puesta a trabajar. La interfaz la define quien la **usa** (`RevisarTodos`), es de un solo método, y el tipo real, `ClienteHTTP`, la cumple sin declararlo. En la prueba, un tipo propio también la cumple:

```
type falso struct {
	demoras map[string]time.Duration // cuánto tarda cada servicio
	estados map[string]int
}

func (f falso) Revisar(ctx context.Context, s servicios.Servicio) servicios.Resultado {
	select {
	case <-time.After(f.demoras[s.Nombre]):
		return servicios.Resultado{Servicio: s, Estado: f.estados[s.Nombre], Duracion: f.demoras[s.Nombre]}
	case <-ctx.Done():
		return servicios.Resultado{Servicio: s, Err: ctx.Err()}
	}
}
```

`falso` no toca la red: responde lo que la prueba le diga, y respeta el contexto igual que el verdadero. Con él, `TestRevisarTodosConservaElOrden` comprueba que los resultados salen en el orden de la lista aunque las goroutines terminen en desorden (en la prueba, la primera es la más lenta y termina última), y que un 503 no cuenta como servicio en pie. En Go no hace falta un marco de «mocks» para esto: una interfaz pequeña y un struct de diez líneas bastan, y en el proyecto no hay ninguna biblioteca de terceros. (Hay generadores de dobles, como `gomock` o `mockery`, pero para interfaces de uno o dos métodos casi nunca compensan.)

*Diagrama: **Un doble de prueba con una interfaz.** En el centro, la interfaz `Revisor` con un método `Revisar(ctx, servicio)`. A la izquierda, `RevisarTodos`, que la recibe y no sabe quién hay detrás. A la derecha, dos tipos que la cumplen sin declararlo: `ClienteHTTP`, el de verdad, que sale a la red con `servicios.Verificar`, y `falso`, el doble de prueba, que responde lo que la prueba diga, sin red y sin esperar. En producción se le pasa `ClienteHTTP{}`; en una prueba, `falso{…}`.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-3))

Probar plazos tiene una trampa: una prueba que espera de verdad 900 ms es lenta, y una que apuesta a un margen de tiempo («debería tardar menos de 600 ms») falla de vez en cuando en una máquina cargada. Desde Go 1.25, el paquete **`testing/synctest`** resuelve eso. `synctest.Test` corre la prueba en una **burbuja** (*bubble*) con un **reloj falso**: dentro de la burbuja, `time.Sleep`, `time.After` y los plazos de `context` usan un tiempo virtual que avanza **solo cuando todas las goroutines de la burbuja están bloqueadas esperando**, y lo hace instantáneamente. Así se prueba el plazo del capítulo anterior:

```
func TestRevisarTodosConPlazo(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		lista := []servicios.Servicio{{Nombre: "pedidos"}, {Nombre: "notificaciones"}}
		rev := falso{demoras: map[string]time.Duration{"pedidos": 900 * time.Millisecond, "notificaciones": 900 * time.Millisecond}, estados: map[string]int{"pedidos": 200, "notificaciones": 200}}

		ctx, cancelar := context.WithTimeout(context.Background(), 500*time.Millisecond)
		defer cancelar()
		got := RevisarTodos(ctx, rev, lista)

		for _, r := range got {
			if !errors.Is(r.Err, context.DeadlineExceeded) {
				t.Errorf("%s: se esperaba plazo vencido y llegó %v", r.Servicio.Nombre, r.Err)
			}
		}
	})
}
```

La prueba simula 500 ms de plazo y 900 ms de trabajo y termina en microsegundos, de forma determinista. Y si alguna goroutine de la burbuja quedara bloqueada para siempre, `synctest.Test` falla: es la forma de detectar fugas del capítulo 7 dentro de una prueba. Fue un experimento en Go 1.24 y es general desde Go 1.25.

## Probar código HTTP con `httptest`

El verificador es un cliente HTTP, y el servicio del capítulo 10 será un servidor HTTP. Los dos se prueban sin salir de la máquina con el paquete **`net/http/httptest`**, que ofrece dos herramientas.

La primera es **`httptest.NewRecorder`**, para probar un **manejador** (*handler*) sin red. La prueba construye una petición con `httptest.NewRequest`, llama a `ServeHTTP` del manejador directamente y lee lo que quedó en el **grabador** (*recorder*), un `ResponseWriter` que guarda el código, las cabeceras y el cuerpo:

```
req := httptest.NewRequest(http.MethodGet, "/salud/lista", nil)
rec := httptest.NewRecorder()

Salud("pedidos", 503).ServeHTTP(rec, req)

// rec.Code es 503; rec.Body trae el JSON {"error": {...}, "traceId": "..."}
```

`Salud(nombre, estado)` es el manejador de `/salud/lista` con el sobre de errores del curso: lo mismo que hace el simulador, sin la demora. No hay un puerto ni un socket: es una llamada de función, rápida y determinista, ideal para los casos de borde de un manejador (el código, el JSON (*JavaScript Object Notation*, el formato de texto de la web), las cabeceras).

La segunda es **`httptest.NewServer`**, para probar un **cliente**. Levanta un servidor HTTP de verdad en `127.0.0.1` con un puerto libre que el sistema elige; `srv.URL` es su dirección. El cliente le hace una petición por la red local, igual que en producción, y se registra `t.Cleanup(srv.Close)` para detenerlo al final:

```
ok := httptest.NewServer(Salud("pedidos", 200))
t.Cleanup(ok.Close)
caido := httptest.NewServer(Salud("envios", 503))
t.Cleanup(caido.Close)

lista := []servicios.Servicio{{Nombre: "pedidos", URL: ok.URL}, {Nombre: "envios", URL: caido.URL}}
got := RevisarTodos(context.Background(), ClienteHTTP{}, lista)
// Clasificar(got[0]) es "en pie"; Clasificar(got[1]) es "caído"
```

Esta prueba recorre el camino completo del cliente: la URL, la petición, el código de estado, el cierre del cuerpo. Y `servicios.Verificar` y `RevisarTodos` no cambian para ella: reciben un `ClienteHTTP` y direcciones, no saben que el servidor es de prueba. Ninguna de las dos herramientas toca servicios ajenos.

*Diagrama: **Dos formas de probar código HTTP con `httptest`.** Arriba, `NewRecorder`: la prueba crea una petición con `NewRequest`, llama directamente a `ServeHTTP` del manejador y lee lo que este escribió en el grabador (código, cabeceras y cuerpo); no hay red ni puerto. Abajo, `NewServer`: levanta un servidor real en `127.0.0.1` con un puerto libre, el cliente le hace una petición por la red local y la prueba lee el `Resultado`; `Close` lo detiene al final. El primero prueba un manejador; el segundo, un cliente completo.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-4))

## Benchmarks y `b.Loop`

Una prueba dice si el código es correcto. Un **benchmark** (*benchmark*, prueba de rendimiento) dice cuánto cuesta. Se escribe como una función `BenchmarkAlgo(b *testing.B)` en un archivo `_test.go`, y desde Go 1.24 se usa **`b.Loop`**:

```
func BenchmarkParsearLinea(b *testing.B) {
	for b.Loop() {
		ParsearLinea("pedidos http://127.0.0.1:8000/salud/lista")
	}
}
```

`b.Loop()` devuelve `true` mientras Go quiera seguir midiendo: el marco repite el cuerpo las veces necesarias, mide el tiempo total y lo divide entre el número de repeticiones. Antes de `b.Loop` se escribía `for i := 0; i < b.N; i++`, y había que cuidar a mano que el compilador no descartara el resultado por inútil. `b.Loop` se encarga de eso, y además ejecuta la preparación una sola vez por cada `-count`. Los benchmarks no corren con `go test` a secas: se piden con `-bench` (una expresión regular; `.` es «todos»), y como también correrían las pruebas, se acompaña de `-run '^$'` para saltarlas:

```
go test -run '^$' -bench . -benchmem ./cap08-pruebas-y-benchmarks
```

La salida, en una máquina de ocho núcleos:

```
BenchmarkParsearLinea-8              	 3088584	       394.5 ns/op	     176 B/op	       2 allocs/op
BenchmarkTabla/filas=5-8             	  658677	      1992 ns/op	     752 B/op	      15 allocs/op
BenchmarkTabla/filas=5000-8          	     633	   1848468 ns/op	  954995 B/op	   13491 allocs/op
BenchmarkTablaLenta/filas=5-8        	  645289	      1965 ns/op	     936 B/op	      17 allocs/op
BenchmarkTablaLenta/filas=5000-8     	       8	 125243138 ns/op	405367265 B/op	   19242 allocs/op
```

Cada línea dice el nombre (con `-8`, los núcleos disponibles), cuántas veces se repitió, y **ns/op** (nanosegundos por operación). Con `-benchmem` aparecen también **B/op** (bytes asignados por operación) y **allocs/op** (asignaciones de memoria por operación). Esas dos cifras casi no cambian de una corrida a otra; el tiempo sí.

Aquí hay una lección importante. Los dos benchmarks de tabla comparan dos formas de armar el informe: `Tabla` con un `strings.Builder` y `TablaLenta` pegando con `+=`. Con 5 filas son parecidos (unos 2 microsegundos). Con 5.000 filas, `TablaLenta` asigna unos 405 MB por llamada y `Tabla`, unos 955 KB: unas cuatrocientas veces menos memoria, y decenas de veces menos tiempo (aquí, de 1,8 ms contra 125 ms), porque cada `+=` copia todo lo que ya se había armado. **El tamaño de la entrada importa**: un benchmark con 5 filas habría dicho «da igual», y habría sido cierto solo ahí.

Y una advertencia sobre las cifras de tiempo: **cambian mucho entre corridas**. Estas son de una corrida con la máquina tranquila; en otra, con otras cosas corriendo, el mismo `BenchmarkParsearLinea` dio 2260 ns/op (casi seis veces más) y `Tabla/filas=5000` dio entre 3 y 18 ms. Para decidir algo se repite con `-count=10` y se compara con la herramienta `benchstat` (del repositorio `golang.org/x/perf`), que agrega las corridas y dice si la diferencia es real. Esta herramienta no está en el proyecto.

## Fuzzing: entradas generadas al azar

Una tabla de casos solo prueba lo que a ti se te ocurrió. El **fuzzing** (*fuzzing*, «prueba de entradas aleatorias») le deja la imaginación a la máquina: `go test` inventa entradas, las muta a partir de unos ejemplos, mide qué partes del código recorre cada una y se queda con las que abren caminos nuevos. Existe en la biblioteca estándar desde Go 1.18.

Un fuzz no dice **cuál es la respuesta correcta** (no puede saber qué debería devolver `ParsearLinea` para una cadena inventada). Dice qué debe cumplirse **siempre**: una **propiedad** (*property*). Esta es la de `ParsearLinea`:

```
func FuzzParsearLinea(f *testing.F) {
	f.Add("pedidos http://127.0.0.1:8000/salud/lista") // el corpus de partida
	f.Add("pedidos")
	f.Add("# comentario")

	f.Fuzz(func(t *testing.T, linea string) {
		s, err := ParsearLinea(linea)
		if err != nil {
			return // rechazar está bien; lo que no puede pasar es un pánico
		}
		u, err := url.Parse(s.URL)
		if err != nil || (u.Scheme != "http" && u.Scheme != "https") || u.Host == "" {
			t.Fatalf("la URL %q de la línea %q no sirve para una petición", s.URL, linea)
		}
		otra, err := ParsearLinea(s.Nombre + " " + s.URL) // ida y vuelta
		if err != nil || otra != s {
			t.Fatalf("la ida y vuelta falló: %+v -> %+v (%v)", s, otra, err)
		}
	})
}
```

Tres propiedades: no hay pánico, lo que se acepta sirve de verdad, y si lo escribes de nuevo y lo vuelves a leer, da lo mismo. Se corre con `go test -fuzz=FuzzParsearLinea -fuzztime=15s` (sin `-fuzztime`, corre hasta que lo detengas con Ctrl+C). Contra la versión correcta pasó cientos de miles de ejecuciones sin fallar:

```
fuzz: elapsed: 15s, execs: 415871 (31346/sec), new interesting: 42 (total: 302)
PASS
```

El resultado interesante es contra una versión **con un defecto**. Con la versión ingenua de `ParsearLinea` (la que solo comprueba que `url.Parse` no falle), el fuzzer encontró un contraejemplo **en menos de un segundo**:

```
--- FAIL: FuzzParsearLinea (0.18s)
    rendimiento_test.go:80: la URL "0" de la línea "0 0" no sirve para una petición

    Failing input written to testdata\fuzz\FuzzParsearLinea\b0118fa98fb2891d
    To re-run:
    go test -run=FuzzParsearLinea/b0118fa98fb2891d
```

La línea `0 0` (nombre «0», URL «0») no es una dirección que sirva, pero `url.Parse("0")` no se queja. La entrada se guardó, **minimizada**, en `testdata/fuzz/FuzzParsearLinea/`, y desde entonces `go test` a secas la corre como una prueba de regresión: el contraejemplo no se pierde. El archivo guardado tiene dos líneas: `go test fuzz v1` y `string("0 0")`.

*Diagrama: **Cómo trabajan un benchmark y el fuzzing.** A la izquierda, el benchmark: `go test` elige un número de repeticiones N, ejecuta el cuerpo de `for b.Loop()` N veces, mide el tiempo total y lo divide entre N para dar ns/op; con `-benchmem` también da bytes y asignaciones por operación. A la derecha, el fuzzing: parte de un corpus de ejemplos, muta una entrada al azar, la ejecuta contra la función, y si descubre un camino de código nuevo la guarda en el corpus; si la propiedad falla, guarda la entrada que rompió el código en `testdata/fuzz` y se vuelve una prueba de regresión.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-5))

Los argumentos de `f.Fuzz` solo pueden ser tipos simples (`string`, `[]byte`, números, `bool`). Funciona sobre todo con código que **procesa entradas ajenas**: un analizador de texto, un decodificador, una función de validación. Y encuentra errores en los que nadie pensó, como un `panic` por un índice fuera de rango con una cadena vacía.

### Práctica (en la terminal): Mide con un benchmark y deja que el fuzzer busque

Vas a correr los benchmarks con 5 y 5.000 filas y después el fuzzing 15 segundos; los pasos 1 y 2 son de benchmarks y los 3 y 4, de fuzzing, así que hazla después de leer las dos secciones. No necesitan el simulador. Desde la carpeta del proyecto:

```
go test -run '^$' -bench ParsearLinea -benchmem ./cap08-pruebas-y-benchmarks
go test -run '^$' -bench Tabla -benchmem ./cap08-pruebas-y-benchmarks
go test -run '^$' -fuzz FuzzParsearLinea -fuzztime 15s ./cap08-pruebas-y-benchmarks
```

1. En la salida del segundo comando, compara `Tabla/filas=5000` con `TablaLenta/filas=5000`: tiempo y también `B/op`.
2. Corre el segundo comando dos o tres veces y mira cuánto cambian `ns/op` y cuánto `B/op`.
3. En el fuzz, anota cuántas ejecuciones por segundo (`execs`) hace tu máquina.
4. Abre `cap08-pruebas-y-benchmarks/pruebas.go` y borra la revisión del esquema y el host en `ParsearLinea` (como en la práctica anterior). Corre otra vez el tercer comando.

**Qué observar:** con 5.000 filas, `TablaLenta` asigna cientos de megabytes por llamada y `Tabla`, menos de un megabyte; el tiempo de `TablaLenta` es decenas de veces mayor. `B/op` casi no cambia entre corridas; `ns/op` sí, a veces mucho, así que no se decide con una sola medida. En el fuzz, contra la versión correcta no pasa nada (termina con `PASS`); con la versión modificada, falla casi de inmediato con una entrada corta como `0 0`, y deja un archivo en `cap08-pruebas-y-benchmarks/testdata/fuzz/FuzzParsearLinea/` que desde entonces `go test` corre solo. Borra esa carpeta `testdata` y deshaz el cambio al terminar.

## Perfiles con `pprof`: CPU, memoria y goroutines

Un benchmark dice que `TablaLenta` es lento. No dice **dónde**. Para eso está el **perfil** (*profile*): una muestra de dónde estaba el programa mientras corría. Go incluye el perfilador **`pprof`** (herramienta `go tool pprof`), que viene con el lenguaje. Funciona por **muestreo**: unas 100 veces por segundo, el *runtime* (el código de apoyo que Go incluye en todo programa: reparte las goroutines y administra la memoria) anota qué pila de llamadas está ejecutándose, y al final cuenta cuántas veces apareció cada función. Una función que aparece en el 30 % de las muestras es donde se fue el 30 % del tiempo.

Hay varios tipos de perfil: de **CPU** (*Central Processing Unit*: dónde se gasta el procesador), de **memoria** o *heap* (el montículo, la zona de memoria donde viven los datos que sobreviven a la llamada: quién la asigna) y de **goroutines** (cuántas hay y dónde están bloqueadas, la herramienta del capítulo 7 para las fugas). Los benchmarks los generan con una bandera:

```
go test -run '^$' -bench 'TablaLenta/filas=5000' -cpuprofile cpu.prof ./cap08-pruebas-y-benchmarks
go tool pprof -top -cum cpu.prof
```

La salida de `-top` es una tabla de funciones con dos columnas que hay que distinguir: **flat** es el tiempo dentro de la función misma, y **cum** (*cumulative*, acumulado) incluye todo lo que ella llama. Esta es una parte de la salida real (la ruta de la biblioteca recortada; en la tuya los porcentajes cambiarán un poco):

```
      flat  flat%   sum%        cum   cum%
         0     0%     0%      0.97s 32.12%  …/cap08-pruebas-y-benchmarks.TablaLenta
         0     0%     0%      0.86s 28.48%  runtime.concatstrings
         0     0%     0%      0.65s 21.52%  runtime.gcBgMarkWorker.func2
     0.55s 18.21% 18.54%      0.55s 18.21%  runtime.memmove
```

Léela así: `TablaLenta` está en el 32 % de las muestras (cum), casi todo dentro de `concatstrings`, que es lo que el compilador pone detrás de un `+=` entre cadenas; y la mayor parte de ese tiempo, `memmove`, **copiar bytes** (18 %, flat alto: ahí se gasta de verdad). El culpable es una sola línea: `salida += r.String() + "\n"` copia todo lo acumulado en cada una de las 5.000 vueltas. Además, el recolector de basura (`gcBgMarkWorker`, en otra goroutine) ocupa otro 21 %, porque cada copia deja una cadena vieja de basura.

Un **gráfico de llamas** (*flame graph*) dibuja lo mismo: cada caja es una función, su **ancho** es el porcentaje de muestras, abajo está quien llama y arriba a quién llama. Se busca la caja **ancha en la cima**, no la más alta. `go tool pprof -http=localhost:8081 cpu.prof` abre una interfaz web local con el gráfico de llamas (es la vista por omisión desde Go 1.26) y el resto de las vistas.

*Diagrama: **Cómo leer un gráfico de llamas, con el perfil real de `TablaLenta`.** Cada caja es una función y su ancho es el porcentaje de las muestras. `TablaLenta` ocupa el 32 %; casi todo es `runtime.concatstrings` (28 %), que se reparte entre `runtime.memmove`, copiar los bytes (18 %), y `rawstringtmp`, reservar memoria (10 %). A un lado, el recolector de basura, en otras goroutines, ocupa otro 37 %. La caja ancha en la cima, `memmove`, es la que hay que atacar: pegar cadenas con `+=` copia todo lo acumulado en cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-diagrama-6))

Cambiar `+=` por `strings.Builder` (la función `Tabla`) quita `memmove` del primer plano: baja de 18 % a 3 %. Lo que queda es dar formato a las líneas con `fmt.Sprintf`, trabajo legítimo. Esa es la regla de la optimización: **mide antes de optimizar**. Nadie adivina bien dónde se va el tiempo; el perfil lo dice, y después se cambia una cosa y se vuelve a medir con el mismo benchmark. Y una confesión honesta sobre el verificador: casi todo su tiempo es **esperar a la red**, no usar el procesador, así que su perfil de CPU es casi plano. Por eso se perfila el informe de 5.000 filas y no la revisión de los cinco servicios.

En un **servicio** que ya está corriendo, no hay benchmark: se importa el paquete `net/http/pprof` (con un `import _`) y el servicio expone rutas bajo `/debug/pprof/` que `go tool pprof` puede consultar en vivo: `/debug/pprof/profile?seconds=30` para CPU, `/debug/pprof/heap` para memoria y `/debug/pprof/goroutine` para las goroutines. Esas rutas dan información interna del programa: nunca se publican a Internet.

> **Laboratorio interactivo: Gráfico de llamas: perfila el verificador y encuentra la función que consume el tiempo**
>
> Es el perfil real de `TablaLenta` (pegar cadenas con `+=`) con 5.000 filas, medido con `go test -cpuprofile` en esta máquina, dibujado como gráfico de llamas. Haz clic en las cajas para leer qué es cada una, y pulsa «Mostrar la ruta caliente» para ver el camino de la raíz a la caja más ancha. Después cambia al perfil «Después» (la versión con `strings.Builder`) y mira cómo `memmove` deja de dominar. Con la vista «go tool pprof -top -cum» ves el mismo perfil como texto. Los porcentajes son los de una corrida: cambian un poco en cada una.
>
> Se usa en la página: https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html#08-lab-2

### Práctica (en la terminal): Perfila el informe y encuentra la función que gasta el tiempo

Vas a generar un perfil de CPU del benchmark lento y a leerlo en texto y, si quieres, en el navegador. Desde la carpeta del proyecto (no necesita el simulador):

```
go test -run '^$' -bench TablaLenta/filas=5000 -benchtime 10x -cpuprofile cpu.prof ./cap08-pruebas-y-benchmarks
go tool pprof -top -cum -nodecount 15 cpu.prof
go tool pprof -http=localhost:8081 cpu.prof
```

1. Con el segundo comando, busca en la columna `cum%` dónde aparece `TablaLenta`, `concatstrings` y `memmove`, y en `flat%` qué función es la de mayor valor.
2. Detén el tercer comando con Ctrl+C cuando termines de mirar: abre una página local en `http://localhost:8081` (si no se abre sola, entra tú). Ve a **View → Flame Graph** si no es la vista inicial, y pasa el ratón sobre las cajas.
3. Perfila la versión buena: corre otra vez el primer comando con `-bench '^BenchmarkTabla$/filas=5000'` (las comillas importan: sin ellas, `Tabla` también coincidiría con `TablaLenta`) y lee de nuevo el perfil.
4. Borra `cpu.prof` y el archivo `.test` (o `.test.exe`) que `go test` dejó en la carpeta.

**Qué observar:** en el perfil de `TablaLenta`, `memmove` tiene el `flat%` más alto de todas las funciones del programa (alrededor del 18 %) y `concatstrings` y `TablaLenta` tienen `flat` 0 con `cum` alto: solo llaman a otras. En el gráfico de llamas, la caja de `memmove` es la más ancha de la cima. Con `Tabla` (`strings.Builder`, paso 3), `memmove` casi desaparece y domina `fmt.Sprintf`, el formato de cada línea. Los porcentajes cambian un poco de una corrida a otra; la forma del perfil, no. (Si `-http` no abre nada, la salida en texto de `-top` basta.)

> **En la práctica.** Los servicios de Go en producción suelen exponer los perfiles de `pprof` en un puerto interno, y la rutina es la de este capítulo: salta una alarma de lentitud, alguien baja un perfil de CPU de 30 segundos del servicio vivo, abre el gráfico de llamas y busca la caja ancha. Casi siempre es algo pequeño: una expresión regular que se compila en cada petición, un `+=` en un bucle, un mapa que se copia entero. Y el cambio de rendimiento se revisa con la medida, no con la intuición: el mismo benchmark antes y después, repetido con `-count`, y la diferencia comparada con `benchstat`. Las pruebas por tabla, las pruebas de HTTP con `httptest` y `go test -race` en la **integración continua** (*continuous integration*, CI: un servidor corre las pruebas en cada cambio) son, además, la forma habitual de cuidar un proyecto de Go; no hay que adoptar un marco distinto para cada equipo.

## Cobertura

La **cobertura** (*coverage*) dice qué porcentaje de las líneas del código ejecutaron las pruebas. Es una bandera más:

```
go test -cover ./cap08-pruebas-y-benchmarks
```

La salida:

```
ok  	git.tienda.ejemplo.com/plataforma/verificador/cap08-pruebas-y-benchmarks	1.496s	coverage: 98.1% of statements
```

El 98,1 % de las sentencias del paquete. Para ver **cuáles** faltan: `go test -coverprofile=cover.out` escribe un archivo y `go tool cover -func=cover.out` lista cada función con su porcentaje (en esta máquina, solo `ParsearLinea` queda en 91,7 %: falta el camino en que `url.Parse` mismo devuelve un error), y `go tool cover -html=cover.out -o cover.html` genera una página con el código coloreado: en verde lo que corrió, en rojo lo que no.

La cobertura **sirve para encontrar lo que no se probó**, no para demostrar que está bien probado. Una línea cubierta no es una línea comprobada: una prueba que llama a una función y no mira el resultado la cubre al 100 % y no comprueba nada. Por eso un número de cobertura como meta de un equipo («80 %») es útil como alarma y peligroso como objetivo. Sirve más la pregunta contraria: ¿qué línea roja es un camino de error que importa, y cuál es una rareza que da igual?

## Lo que te llevas

**Pruebas por tabla y medir antes de optimizar.** El problema era cambiar el verificador sin miedo y saber dónde se va el tiempo cuando algo va lento. Go trae todo incluido: un archivo `_test.go` y `go test` para las **pruebas**, la **tabla de casos** con `t.Run` para que agregar uno sea agregar una fila, una **interfaz** pequeña (`Revisor`) para sustituir el cliente real por un **doble**, `testing/synctest` para probar plazos sin esperar, `httptest` (`NewRecorder` para manejadores, `NewServer` para clientes) para el código HTTP, `b.Loop` para los **benchmarks** (ns/op, B/op, allocs/op, y repetir con `-count` porque el tiempo varía), el **fuzzing** para encontrar la entrada en la que nadie pensó (y que queda guardada como prueba), y **`pprof`** con su gráfico de llamas para saber **dónde** se va el tiempo antes de tocar una línea. La **cobertura** dice qué no se probó. En el capítulo siguiente, [Herramientas, módulos y binarios](https://aaramirez.github.io/go/09-herramientas.html), el verificador se convierte en un solo binario con su propia línea de comandos.

## Pruébate

### Pruébate

- **¿Qué tres reglas hacen que un archivo y una función sean una prueba en Go?**
  Respuesta: El archivo termina en `_test.go`, la función se llama `TestAlgo` (prefijo `Test` y mayúscula) y recibe un `*testing.T`. Se corre con `go test`, sin configurar nada.
- **¿Para qué sirve `t.Run` en una prueba por tabla?**
  Respuesta: Convierte cada caso en una subprueba con nombre propio: pasa o falla por separado, la salida dice cuál falló, un `t.Fatal` en un caso no detiene a los demás y se puede correr uno solo con `-run 'Prueba/caso'`.
- **¿Por qué `RevisarTodos` recibe un `Revisor` y no un cliente HTTP?**
  Respuesta: Porque la interfaz le deja a la prueba pasar un doble que no usa la red y responde lo que ella diga; la función no necesita saber quién hay detrás. La interfaz la define quien la usa y el tipo real la cumple sin declararlo.
- **¿Cuál es la diferencia entre `httptest.NewRecorder` y `httptest.NewServer`?**
  Respuesta: `NewRecorder` prueba un manejador llamando a `ServeHTTP` directamente, sin red; `NewServer` levanta un servidor real en `127.0.0.1` con un puerto libre para probar un cliente completo. Con `NewServer` se registra `t.Cleanup(srv.Close)`.
- **¿Qué miden `ns/op`, `B/op` y `allocs/op`, y por qué no se decide con una sola corrida?**
  Respuesta: Los nanosegundos, los bytes y las asignaciones de memoria por operación. El tiempo cambia mucho con la carga de la máquina, así que se repite con `-count` y se compara con `benchstat`; `B/op` y `allocs/op` son más estables.
- **¿Qué es una propiedad en un fuzz y cuál es el valor de la entrada que guarda?**
  Respuesta: Es lo que debe cumplirse siempre, sin saber la respuesta exacta («no hay pánico», «lo aceptado sirve», «ida y vuelta da lo mismo»). La entrada que rompe el código se guarda, minimizada, en `testdata/fuzz` y desde entonces `go test` la corre como prueba de regresión.
- **¿Qué es un ejemplo `ExampleAlgo` y qué comprueba `go test` en él?**
  Respuesta: Es una función con un comentario `// Output:`: `go test` la ejecuta y compara lo que imprime con el comentario; además aparece en `go doc` y en pkg.go.dev como documentación que se verifica sola.
- **En un perfil de CPU, ¿qué diferencia hay entre `flat` y `cum`, y qué caja se busca en el gráfico de llamas?**
  Respuesta: `flat` es el tiempo dentro de la función misma; `cum` incluye lo que ella llama. En el gráfico se busca la caja ancha en la cima (alto `flat`), que es donde de verdad se gasta el procesador.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace `t.Parallel()` en una subprueba y qué cuidado hay que tener con las variables del bucle (cambió en Go 1.22)?
   Pista: busca «t.Parallel table-driven tests Go 1.22 loopvar».
2. ¿Cómo se usa `benchstat` para comparar dos corridas de un benchmark y qué significa el «p-value» que reporta?
   Pista: busca «benchstat golang.org/x/perf».
3. ¿Qué hace la bandera `-shuffle=on` de `go test` y qué defecto de las pruebas ayuda a descubrir?
   Pista: busca «go test -shuffle».
4. ¿Qué muestra el perfil de bloqueo (*block*) y el de mutex frente al de CPU?
   Pista: busca «pprof block profile mutex profile Go».
5. ¿Cómo se mide con `b.RunParallel` el costo de una función que muchas goroutines llaman a la vez, y cuándo la cifra engaña?
   Pista: busca «testing.B RunParallel».

## Para saber más

### Para saber más

- [Package testing](https://pkg.go.dev/testing) · la documentación oficial de testing: pruebas, subpruebas, benchmarks con b.Loop y fuzzing, en inglés
- [Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests) · el artículo del blog de Go sobre t.Run y las pruebas por tabla, en inglés
- [Go Fuzzing](https://go.dev/doc/security/fuzz/) · la guía oficial de fuzzing: cómo escribir un fuzz, el corpus y los resultados, en inglés
- [Profiling Go Programs](https://go.dev/blog/pprof) · el artículo clásico del blog de Go sobre pprof y los gráficos de llamas, en inglés
- [Package httptest](https://pkg.go.dev/net/http/httptest) · el grabador de respuestas y el servidor de prueba, en inglés
- [Package testing/synctest](https://pkg.go.dev/testing/synctest) · la burbuja con reloj falso para probar código concurrente, en inglés
- [Notas de Go 1.24](https://go.dev/doc/go1.24) · donde llegó b.Loop, en inglés
