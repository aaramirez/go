---
titulo: "Por qué Google creó Go (2009)"
curso: "Go"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/go/01-por-que-go.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Por qué Google creó Go (2009)

*Go nació en una pizarra de Google en 2007. Según Rob Pike, mientras esperaba que compilara un programa grande de servidor, él, Robert Griesemer y Ken Thompson se pusieron a hablar de otro lenguaje. No quisieron un lenguaje con más ideas, sino uno con menos: que compilara en segundos, que cualquiera del equipo pudiera leer y que aprovechara los muchos núcleos de los servidores. Este capítulo cuenta de dónde salió, qué dejó fuera a propósito, qué prometió en 2012 y cómo se ve su primer programa. Lo vas a comprobar con el verificador de servicios de Tienda Ejemplo, en su primera versión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/01-por-que-go.html.

Gonzalo Zambrano, ingeniero de plataforma de Tienda Ejemplo, tiene un problema pequeño y molesto: quiere saber en un segundo si los cinco servicios de la tienda (pedidos, pagos, inventario, envíos y notificaciones) están en pie. Hoy abre cinco pestañas del navegador. Va a escribir un **verificador de servicios** que lo haga por él, y lo va a escribir en Go. En este capítulo vemos por qué ese lenguaje es una buena elección para un programa así y quedan escritas dos cosas: el primer programa de cualquier lenguaje, un «hola», y la primera versión del verificador, que revisa los servicios de uno en uno y tarda unos 1,55 s. En el curso, esa cifra baja a unos 0,9 s cuando el programa aprenda concurrencia.

Si ya programas en Python, JavaScript o Java, casi todo lo que vas a ver tiene un equivalente que conoces. Lo que cambia es la actitud: Go es un lenguaje que renuncia a cosas.

## El problema en Google: compilaciones lentas, código difícil de leer y servidores con muchos núcleos

En 2007 los servidores de Google se escribían sobre todo en C++, Java y Python. Rob Pike, uno de los creadores de Go, resumió los problemas en «Go at Google: Language Design in the Service of Software Engineering» (2012). Eran tres, y ninguno era «el lenguaje no puede hacer X»:

1. **Compilar tardaba demasiado.** Un programa de servidor de Google, del que los ingenieros midieron en 2007 cuánto trabajo recibía el compilador, tardaba 45 minutos en compilarse con el sistema de compilación distribuida de entonces. Pike cuenta en «Less is exponentially more» (2012) que fue esa espera la que lo llevó a hablar con Griesemer y Thompson. Un **compilador** (*compiler*) es el programa que traduce el código que escribes a un **binario** (*binary*), el archivo ejecutable que corre la máquina. Esperar 45 minutos para ver el efecto de un cambio es lo contrario de programar.
2. **El código era difícil de leer y de cambiar.** Los programas tenían decenas de millones de líneas, cientos o miles de personas los modificaban y se actualizaban todos los días. Cada lenguaje tenía muchas formas de hacer lo mismo, y entender el código de otro equipo costaba.
3. **Los servidores tenían muchos núcleos y estaban en red.** Los procesadores habían dejado de ser más rápidos para ser más numerosos. Un servidor atiende a miles de clientes a la vez, y C++ y Java no tenían suficiente soporte de concurrencia en el lenguaje mismo (Pike: *lack sufficient concurrency support at the language level*). **Concurrencia** (*concurrency*) es tener varias tareas en curso al mismo tiempo; el capítulo 5 la explica.

> **Imagínalo así.** Imagina un recetario donde cada receta empieza con «primero lee todas las recetas que menciona esta», y cada una de esas lecturas también manda a leer otras. Para preparar un solo plato lees decenas de veces la misma receta de la masa. Así compilaba C++: cada archivo de código copia, sin leerlo con atención, los **archivos de cabecera** (*header files*) que menciona, y esos copian otros, así que el mismo texto se procesa una y otra vez.

Pike da una medida: el programa de 2007 tenía unos dos mil archivos que, pegados, sumaban 4,2 MB de código. Cuando el compilador terminaba de expandir las cabeceras, le llegaban más de 8 GB: unos 2.000 bytes por cada byte escrito. Go atacó eso de raíz con tres decisiones.

- **Las dependencias se declaran con `import` y deben usarse.** Si un archivo importa un paquete y no lo usa, el programa no compila (un error, no una advertencia). Así el árbol de dependencias nunca tiene aristas de sobra.
- **No hay ciclos.** El paquete A no puede importar a B si B importa a A. Esa regla simplifica mucho el trabajo del compilador.
- **Cada paquete se compila una vez, a un archivo objeto que ya trae los tipos de lo que importa.** Cuando compila A, lee el objeto de B, que contiene todo lo que A necesita saber de B y de C: no vuelve a leer el código de B ni el de C. Pike midió un programa grande de Google escrito en Go: el compilador lee unas 40 veces el tamaño de la fuente, contra las 2.000 de C++. Son cincuenta veces menos trabajo, que en sus palabras convierte los minutos en segundos.

*Diagrama: **Dos formas de leer las dependencias.** A la izquierda, C++ en 2007: un archivo incluye cabeceras que incluyen otras, y las que se repiten (en naranja) se leen de nuevo en cada rama. Con 2.000 archivos y 4,2 MB de fuente, el compilador recibía más de 8 GB. A la derecha, Go: se compila C, después B (que guarda los tipos de C que sus clientes necesitan) y después A, que solo abre `B.o`. Las cifras son las de Pike; el dibujo no está a escala.* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-1))

Con cincuenta veces menos trabajo, una pausa para el café se vuelve una compilación interactiva. Para sentir la diferencia sin esperar 45 minutos, el primer laboratorio simula el mismo proyecto compilado en tres lenguajes. Es una simulación con cifras ilustrativas, no una medición.

> **Laboratorio interactivo: Cronómetro de compilación: el mismo proyecto en Go, C++ y Java (simulado)**
>
> Elige cuántas líneas tiene el proyecto, si compilas desde cero o tras cambiar un solo archivo, y la velocidad del reloj, y pulsa «Compilar». Las tres barras avanzan a la vez y cada una se detiene cuando su lenguaje termina. Las cifras son **simuladas** con proporciones inspiradas en lo que cuenta Pike (cada lenguaje tiene su costo por línea); lo que importa es ver la forma de la diferencia, no los segundos exactos.
>
> Se usa en la página: https://aaramirez.github.io/go/01-por-que-go.html#01-lab-1

## Robert Griesemer, Rob Pike y Ken Thompson: la herencia de C, Pascal y los procesos comunicantes (CSP)

**CSP** (*Communicating Sequential Processes*, procesos secuenciales comunicantes) es el modelo de concurrencia del que Go tomó sus canales; se explica más abajo en esta sección.

Según las preguntas frecuentes (**FAQ**, *Frequently Asked Questions*) oficiales del lenguaje, Robert Griesemer, Rob Pike y Ken Thompson empezaron a esbozar las metas de un lenguaje nuevo en una pizarra el **21 de septiembre de 2007**. En pocos días el plan estaba claro. El diseño siguió a tiempo parcial junto con otros trabajos; en enero de 2008 Thompson empezó un compilador para explorar las ideas (generaba código C) y a mitad de ese año el lenguaje ya era un proyecto de tiempo completo. Russ Cox se sumó a fines de 2008. Go se volvió un proyecto público de código abierto el **10 de noviembre de 2009**.

Los tres venían de mundos distintos. Thompson ayudó a crear Unix y, con Pike, **UTF-8** (*8-bit Unicode Transformation Format*, formato de transformación de Unicode de 8 bits), la forma de guardar texto en bytes que casi todo el mundo usa hoy. Pike trabajó en el sistema operativo Plan 9 y también en UTF-8. Griesemer trabajó en V8 (el motor de JavaScript de Chrome, que viste en el curso de JavaScript) y en la máquina virtual de Java HotSpot, y estudió con Niklaus Wirth, creador de Pascal. Es una mezcla poco común: gente que había construido sistemas operativos, motores de lenguajes y lenguajes, y que quería uno distinto de los que usaba.

*Diagrama: **De dónde viene Go.** Según la FAQ, Go está sobre todo en la familia de C (la sintaxis básica), con mucho de Pascal, Modula y Oberon (declaraciones y paquetes) y algunas ideas de lenguajes inspirados en CSP, el modelo de Tony Hoare para la concurrencia (Newsqueak y Limbo). A la derecha, los tres autores y su aporte previo. Las flechas punteadas dicen «lo diseñaron».* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-2))

CSP es un modelo de 1978 en el que tareas independientes no comparten datos: se mandan mensajes por canales. Pike explica en su artículo que lo eligieron en parte por conocerlo, pero también porque se puede agregar a un lenguaje procedimental (un lenguaje de funciones y variables, como C) casi sin cambiar el resto. Ese es el origen de las **goroutines** y los **canales** (*channels*) que ocupan los capítulos 5 y 6. La idea se resume en una frase que aparece en el artículo y que ya es un lema de Go: «No te comuniques compartiendo memoria; comparte memoria comunicándote».

El resultado, en palabras de la propia FAQ, fue un lenguaje nuevo en todos los aspectos: partió de lo que hacen los programadores y de cómo hacer más agradable ese tipo de programación.

## Lo que Go deja fuera a propósito: herencia, excepciones, sobrecarga y, durante años, genéricos

Lo más característico de Go es lo que no tiene. La especificación del lenguaje reserva solo 25 palabras clave (Python tiene unas 35, y Java más de 50), y hay un solo tipo de bucle, `for`, en lugar de `for`, `while`, `do-while` y `foreach`. Cada renuncia tiene una razón escrita en la FAQ, y conviene conocerlas porque el estilo de Go sale de ellas.

> **Imagínalo así.** Piensa en la cocina de una tienda de barrio: un cuchillo bueno, una olla grande, una sartén. Una cocina de restaurante de moda tiene un aparato para cada cosa. En la cocina chica cualquiera que entre sabe dónde está todo y cómo se usa. Go eligió la cocina chica: pocas herramientas, bien afiladas.

- **Herencia** (*inheritance*) de clases: Go no tiene jerarquía de tipos. Permite definir métodos sobre cualquier tipo y **embeber** (*embed*) un tipo dentro de otro, algo parecido pero no idéntico a una subclase. Los structs y la composición están en el capítulo 2, y las interfaces, en el 4.
- **Excepciones** (*exceptions*): la FAQ dice que atar las excepciones a una estructura de control (`try`/`catch`/`finally`) produce código enrevesado y anima a llamar «excepcional» a demasiadas cosas. En Go, una función que puede fallar devuelve el error como un valor más (capítulo 3). Para comparar con una línea: lo que en Python se escribe con `try`/`except`, en Go es `if err != nil`.
- **Sobrecarga** (*overloading*) de métodos y operadores: la FAQ explica que despachar un método es más simple si no hay que comparar tipos, y que tener varios métodos con el mismo nombre y distinta firma era a veces útil pero confuso y frágil en la práctica. En Go, un nombre es un método.
- **Genéricos** (*generics*), es decir, escribir una función o un tipo que sirva para varios tipos de datos: durante años no hubo. La FAQ cuenta que, al principio, la programación polimórfica no parecía esencial para las metas del lenguaje y se dejó fuera por simplicidad, porque cuestan complejidad en el sistema de tipos y en la ejecución. Tardaron en encontrar un diseño que valiera ese costo: llegaron en **Go 1.18** (marzo de 2022). El capítulo 4 los explica.

*Diagrama: **Lo que Go deja fuera y lo que ofrece en su lugar.** Cinco filas: a la izquierda, lo que otros lenguajes tienen; en el centro, la alternativa de Go; a la derecha, el capítulo donde se ve. La última fila: un solo bucle, `for`, con tres formas.* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-3))

Esta lista es lo contrario de una carencia. La idea es que, con pocas formas de hacer algo, el código de otro equipo se parece al tuyo y se lee sin esfuerzo. Pike lo dice a su manera en el artículo: la simplicidad no es un adorno, es lo que permite que miles de personas trabajen en el mismo código.

Hay una herramienta que lleva esa idea al extremo: **gofmt**. Desde el principio, el proyecto quiso que las máquinas dieran el formato al código, para acabar con la discusión sobre cómo se coloca un espacio o una llave. Casi todo el código en Go del mundo está escrito como gofmt lo deja, así que leer el de otra persona es leer el propio. Lo vas a usar en la práctica de este capítulo.

## Go 1.0 (2012) y la promesa de compatibilidad

Después del anuncio de 2009, Go todavía cambió mucho durante casi tres años: lo que escribías un año podía dejar de compilar el siguiente. El **28 de marzo de 2012** salió **Go 1.0**, con una declaración que define al lenguaje hasta hoy. Según el blog oficial, Go 1 fijaba un lenguaje y un conjunto de bibliotecas centrales «como base estable para crear productos, proyectos y publicaciones fiables».

La **promesa de compatibilidad** (*compatibility promise*), publicada con Go 1, dice que los programas escritos según la especificación de Go 1 deben seguir compilando y corriendo correctamente, sin cambios, durante toda la vida de esa especificación; los problemas de seguridad, los errores graves y algunas excepciones documentadas son lo único que puede romper esa regla. La compatibilidad es a nivel de código fuente, no de binarios compilados.

> **Imagínalo así.** Es como el enchufe de la pared. Los fabricantes de lámparas y los de cargadores no se ponen de acuerdo cada año: confían en que el enchufe de la casa seguirá siendo el mismo. Go 1 es el enchufe: si tu programa funcionaba con Go 1.0, la promesa es que sigue funcionando con la 1.27, y los equipos pueden actualizar el compilador sin rescribir el código.

Esa estabilidad no quiere decir que el lenguaje no cambie. Cambia sumando, no rompiendo: el compilador pasó a estar escrito en Go en la versión 1.5 (2015), que además usa por omisión todos los núcleos disponibles (`GOMAXPROCS`); los **módulos** (*modules*, la forma de declarar y descargar las dependencias de un proyecto) llegaron en la 1.11 (2018); `%w` y `errors.Is`/`errors.As` en la 1.13 (2019); los genéricos en la 1.18 (2022); `log/slog`, `min` y `max` en la 1.21 (2023); la variable de cada vuelta de `for` pasó a ser nueva en cada iteración en la 1.22 (2024); `b.Loop` en la 1.24 (2025) y `sync.WaitGroup.Go` en la 1.25 (2025). Cada una de esas piezas aparece en el capítulo que corresponde. Hoy, en diciembre de 2026, la versión vigente es **Go 1.27** y la anterior con soporte es **Go 1.26**: según la política oficial, cada versión mayor tiene soporte hasta que salen dos más nuevas.

El segundo laboratorio recorre esa historia a escala, con los proyectos que nacieron en el camino.

> **Laboratorio interactivo: Línea de tiempo de Go: versiones, lo que trajo cada una y los proyectos que nacieron con ellas**
>
> Elige una versión o un proyecto en la línea de tiempo (está a escala: mira los cinco años entre el diseño y Go 1.0 y la regularidad de una versión cada seis meses). El laboratorio muestra la fecha, lo que trajo y en qué capítulo del curso aparece. Con los botones «Anterior» y «Siguiente» recorres la historia en orden.
>
> Se usa en la página: https://aaramirez.github.io/go/01-por-que-go.html#01-lab-2

*Diagrama: **Línea de tiempo de Go, a escala.** Arriba, el lenguaje: la pizarra de 2007, el anuncio de 2009, Go 1.0 (2012), Go 1.5 (2015), los módulos de Go 1.11 (2018), los genéricos de Go 1.18 (2022) y Go 1.27 (agosto de 2026). Abajo, cuatro proyectos escritos en Go que se hicieron conocidos en esos años: Docker y etcd (2013), Kubernetes y Terraform (2014).* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-4))

Los proyectos de abajo no son casualidad: Docker (contenedores), Kubernetes (el orquestador que reparte contenedores entre servidores), etcd (una base de datos de configuración que Kubernetes usa) y Terraform (una herramienta para describir infraestructura) nacieron entre 2013 y 2014, justo cuando Go era lo bastante estable para apostar por él. El capítulo 10 vuelve a esto.

## El primer programa: `package main`, `func main` y `go run`

Para escribir Go necesitas el compilador y la terminal. El instalador oficial está en [go.dev/dl](https://go.dev/dl/); en Windows también sirve `winget install GoLang.Go`, y en macOS, `brew install go`. Si usas Linux, el sitio trae un archivo comprimido que se descomprime en `/usr/local/go`. Con `go version` compruebas que quedó instalado. El proyecto del curso, `verificador-go`, pide Go 1.25 o más nuevo.

Este es el programa completo, en el archivo `cap01-por-que-go/hola/main.go`:

```
package main

import "fmt"

func main() {
	fmt.Println("Hola, verificador de Tienda Ejemplo")
}
```

Línea por línea:

- `package main`: todo archivo de Go empieza diciendo a qué **paquete** (*package*) pertenece; un paquete es un grupo de archivos que se compilan juntos. El paquete llamado `main` es especial: produce un programa ejecutable, no una biblioteca.
- `import "fmt"`: trae el paquete `fmt` de la **biblioteca estándar** (*standard library*), la que viene con el lenguaje. `fmt` (de *format*) imprime y da formato al texto. Si importas algo y no lo usas, no compila.
- `func main() { … }`: la función `main` es el punto de entrada, el lugar donde el programa empieza.
- `fmt.Println(…)`: llama a la función `Println` del paquete `fmt`. Imprime el texto y salta de línea. La mayúscula inicial importa (el capítulo 2 explica por qué).

Por la misma regla de «nada de sobra», el compilador es estricto: una variable declarada y no usada también es un error. Lo vas a ver en la práctica del Go Playground, al final de esta sección.

*Diagrama: **Anatomía del primer programa y lo que hace `go run`.** Arriba, las cuatro líneas de interés de `main.go` con una nota al margen. Abajo, el camino de `go run hola`: el texto pasa por el compilador, queda un binario en una carpeta temporal y se ejecuta. `go build` hace el mismo recorrido pero deja el binario donde puedas verlo.* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-5))

Hay dos órdenes que debes distinguir. **`go run`** compila y ejecuta de una vez: es lo que usas mientras escribes, y se siente como un lenguaje de scripts como Python. **`go build`** compila y deja un binario: el archivo que le entregas a quien vaya a usar el programa. Ese binario es un solo archivo, sin intérprete ni biblioteca que instalar al lado. El `hola` compilado en Windows con Go 1.27.5 pesa unos 2,5 MB.

### Práctica (en la terminal): Instala Go, corre el primer programa y compáralo con su binario

Vas a descargar el proyecto `verificador-go` del curso (solo usa la biblioteca estándar: no descarga nada más), comprobar la versión de Go, correr el programa `hola` y compilarlo a un binario. Necesitas Go 1.25 o más nuevo: si `go version` no se reconoce, instálalo desde [go.dev/dl](https://go.dev/dl/) (o con `winget install GoLang.Go` en Windows, o `brew install go` en macOS) y abre una terminal nueva.

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o verificador-go.zip https://aaramirez.github.io/go/verificador-go.zip
Expand-Archive verificador-go.zip -DestinationPath .
cd verificador-go
go version
go run ./cap01-por-que-go/hola
go build -o hola.exe ./cap01-por-que-go/hola
.\hola.exe
dir hola.exe
gofmt -l .

# macOS y Linux
cd ~
curl -L -o verificador-go.zip https://aaramirez.github.io/go/verificador-go.zip
unzip verificador-go.zip
cd verificador-go
go version
go run ./cap01-por-que-go/hola
go build -o hola ./cap01-por-que-go/hola
./hola
ls -l hola
gofmt -l .
```

1. Mira la salida de `go version`: el número de versión de tu Go.
2. Compara lo que imprime `go run` con lo que imprime el binario.
3. Mira el tamaño del binario `hola` (o `hola.exe`).
4. `gofmt -l .` lista los archivos que no están formateados como gofmt los deja. Abre `cap01-por-que-go/hola/main.go`, agrega unos espacios de más antes de `fmt.Println`, guarda y vuelve a correr `gofmt -l .`.

**Qué observar:** `go run` y el binario imprimen lo mismo: `Hola, verificador de Tienda Ejemplo`. El binario pesa unos 2,5 MB con Go 1.27.5 en Windows (cambia con tu sistema y tu versión): un programa de una línea ya trae dentro su propio ejecutor, sin pedirle nada al sistema. Con el formato correcto, `gofmt -l .` no imprime nada; con los espacios de más imprime la ruta de ese `main.go`, y `gofmt -w .` lo arregla solo.

### Práctica (en el navegador): Mira cómo el compilador cuida el código, en el Go Playground

El [Go Playground](https://go.dev/play/) es una página pública y gratuita, sin registro, que compila y corre fragmentos cortos de Go en los servidores de Go. Sirve para probar una idea sin instalar nada. Ten en cuenta que su red está cerrada y su reloj es falso: no sirve para el verificador de la sección siguiente, pero sí para esto.

1. Abre [go.dev/play](https://go.dev/play/), borra el programa de ejemplo y pega este:

```
package main

import "fmt"

func main() {
	fmt.Println("Hola, verificador de Tienda Ejemplo")
}
```

2. Pulsa «Run».
3. Borra la línea `import "fmt"` y pulsa «Run» otra vez.
4. Vuelve a poner el `import` y agrega, antes del `Println`, la línea `x := 3`. Pulsa «Run».
5. Usa «Format» y mira qué cambia si antes pusiste espacios de más.

**Qué observar:** la primera corrida imprime el saludo. Sin el `import`, el compilador se niega a compilar y dice `undefined: fmt`. Con `x := 3` declarada y sin usar, dice `declared and not used: x`. En los dos casos no hay programa: Go prefiere detenerte antes de correr algo con una pieza de sobra o una pieza que falta. «Format» es `gofmt` dentro del navegador.

## El verificador de servicios: el programa que crece en todo el curso

Ahora sí, el problema de Gonzalo. Los cinco servicios de Tienda Ejemplo atienden una dirección de salud, `/salud/lista`, sobre **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto), el protocolo de la web. Para el curso, un **simulador** que viene en el proyecto (`go run ./cmd/simulador`) los levanta en tu propia máquina, cada uno con su demora fija y una respuesta fija:

| servicio | dirección | demora | responde |
|---|---|---|---|
| pedidos | `http://127.0.0.1:8000/salud/lista` | 120 ms | 200 |
| pagos | `http://127.0.0.1:8201/salud/lista` | 250 ms | 200 |
| inventario | `http://127.0.0.1:8202/salud/lista` | 80 ms | 200 |
| envios | `http://127.0.0.1:8203/salud/lista` | 200 ms | 503 |
| notificaciones | `http://127.0.0.1:8204/salud/lista` | 900 ms | 200 |

(`127.0.0.1` es la dirección de tu propia máquina. El verificador del curso solo revisa esas cinco direcciones, nunca servidores de otras personas.) Un código **200** quiere decir «estoy bien»; **503**, «el servicio no está disponible». Aquí `envios` responde 503: su mensaje dice que no alcanza su base de datos. Por eso el verificador tiene algo que contarle a Gonzalo.

Esta es la primera versión, `cap01-por-que-go/secuencial/main.go`, escrita con la biblioteca estándar y a mano, sin ninguna ayuda:

```
package main

import (
	"fmt"
	"net/http"
	"time"
)

type servicio struct {
	nombre string
	url    string
}

func main() {
	servicios := []servicio{
		{"pedidos", "http://127.0.0.1:8000/salud/lista"},
		{"pagos", "http://127.0.0.1:8201/salud/lista"},
		{"inventario", "http://127.0.0.1:8202/salud/lista"},
		{"envios", "http://127.0.0.1:8203/salud/lista"},
		{"notificaciones", "http://127.0.0.1:8204/salud/lista"},
	}

	inicio := time.Now()
	for _, s := range servicios {
		t0 := time.Now()
		resp, err := http.Get(s.url)
		ms := time.Since(t0).Round(time.Millisecond).Milliseconds()
		if err != nil {
			fmt.Printf("%-15s %-5s %5d ms  %v\n", s.nombre, "error", ms, err)
			continue
		}
		resp.Body.Close()
		fmt.Printf("%-15s %-5d %5d ms\n", s.nombre, resp.StatusCode, ms)
	}
	fmt.Printf("total: %.2f s\n", time.Since(inicio).Seconds())
}
```

No hace falta entender cada línea todavía: el capítulo 2 explica los structs y los slices, y el 3, el `if err != nil`. Lo que sí se ve es la forma:

- Hay una lista de cinco servicios y un solo `for` que los recorre uno tras otro.
- `http.Get` pide la dirección y **espera** a que el servicio conteste. Ese `http.Get` viene de la biblioteca estándar: para un cliente HTTP no hace falta instalar nada.
- Un `503` no es un error de red: hubo respuesta. Por eso el código revisa por un lado el error (la conexión falló) y por otro el código de estado.
- Cada línea imprime el nombre, el código y los milisegundos con el mismo formato que usará el resto del curso.

Con el simulador corriendo en otra terminal, la salida es esta (las milésimas cambian un poco de una corrida a otra):

```
pedidos         200     125 ms
pagos           200     251 ms
inventario      200      82 ms
envios          503     201 ms
notificaciones  200     902 ms
total: 1.56 s
```

La suma es el punto: 120 + 250 + 80 + 200 + 900 son 1.550 ms, **unos 1,55 s**. El verificador espera a que cada servicio responda antes de preguntar por el siguiente, de modo que si `notificaciones` tarda 900 ms, `pedidos` y los demás esperan su turno aunque no dependan de ella. Es el mismo problema de una caja con una sola fila: da igual que haya cinco cajeros libres.

*Diagrama: **El verificador secuencial en una línea de tiempo.** Cada barra empieza cuando termina la anterior: pedidos (120 ms), pagos (250), inventario (80), envios (200, y es el 503 en naranja) y notificaciones (900). El total es la suma, unos 1,55 s. Los cuatro servicios más rápidos esperan a que termine el más lento.* ([ver el diagrama](https://aaramirez.github.io/go/01-por-que-go.html#01-diagrama-6))

Aquí hay un detalle importante. Si el último servicio tarda mucho, Gonzalo espera igual; si el primero no responde nunca, `http.Get` **no tiene plazo** y se queda esperando. Esos dos problemas (la espera en fila y la espera sin plazo) son los que el curso va resolviendo: la espera en fila, con goroutines en el [capítulo 5](https://aaramirez.github.io/go/05-goroutines.html), donde el mismo programa baja a unos 0,9 s (lo que tarda el más lento); la espera sin plazo, con `context` en el [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html).

### Práctica (en la terminal): Corre el verificador secuencial y mide la suma

Necesitas **dos terminales** abiertas en la raíz del proyecto `verificador-go` (la carpeta de la práctica anterior). En la primera, el simulador; en la segunda, el verificador. El simulador se detiene con Ctrl+C.

```
go run ./cmd/simulador
```

En la segunda terminal:

```
go run ./cap01-por-que-go/secuencial
```

1. En la segunda terminal, mira las cinco líneas y la de `total`.
2. Corre el verificador dos o tres veces y compara los milisegundos de cada línea.
3. Suma a mano las cinco demoras de la tabla y compara con el `total`.
4. Detén el simulador con Ctrl+C y vuelve a correr el verificador: lee el mensaje de cada línea.

**Qué observar:** con el simulador en marcha, `pedidos`, `pagos`, `inventario` y `notificaciones` responden 200 y `envios` responde 503; el total ronda 1,55 s (en esta máquina salió 1,56 s) y es la suma de las demoras, porque las espera una tras otra. Las milésimas cambian entre corridas. Con el simulador detenido, cada línea dice `error`, tarda unos pocos milisegundos y trae el mensaje de red de tu sistema operativo: en Windows termina en `connectex: No connection could be made because the target machine actively refused it`, y en macOS y Linux, en `connect: connection refused`. El capítulo 3 explica ese error. Nota que el programa no se detuvo: siguió con el siguiente servicio y el total quedó en una centésima de segundo.

> **En la práctica.** **Cómo se elige y se fija la versión de Go en un proyecto.** Un equipo no usa «la última» sin pensar: elige entre las dos versiones con soporte. Hoy son Go 1.27 y Go 1.26; cuando salga la 1.28, la 1.26 queda sin soporte. El archivo `go.mod` del proyecto dice cuál es la versión mínima (el verificador de Gonzalo pide `go 1.25`), así que `go build` avisa si el compilador es más viejo. Y como Go promete compatibilidad, subir de 1.25 a 1.27 casi nunca obliga a cambiar el código: lo normal es actualizar, correr las pruebas (capítulo 8) y listo. Para ver las novedades de cada versión, el equipo lee las notas oficiales de [go.dev/doc/devel/release](https://go.dev/doc/devel/release).

## Lo que te llevas

**La simplicidad como decisión de diseño: menos formas de hacer lo mismo, código que cualquiera del equipo puede leer.** Go nació en Google en 2007 porque compilar tardaba 45 minutos, el código era difícil de leer y los servidores tenían muchos núcleos. Tres ingenieros (Griesemer, Pike y Thompson) tomaron de C la sintaxis, de Pascal y Modula las declaraciones y los paquetes, y de CSP la concurrencia, y renunciaron a la herencia, las excepciones, la sobrecarga y, hasta Go 1.18, los genéricos. Con Go 1.0 (2012) prometieron que los programas viejos seguirían compilando. El primer programa tiene un paquete `main` y una función `main`, y `go run` lo compila y lo corre. El verificador secuencial, con unos 1,55 s, es el punto de partida del curso: el [próximo capítulo](https://aaramirez.github.io/go/02-el-lenguaje.html) enseña los tipos, structs y colecciones con los que se va a estructurar.

## Pruébate

### Pruébate

- **¿Cuáles eran los tres problemas que Go quería resolver en Google?**
  Respuesta: Las compilaciones lentas (45 minutos en 2007 para un programa grande), el código difícil de leer y de cambiar a gran escala, y la dificultad de aprovechar servidores con muchos núcleos conectados en red.
- **¿Por qué compila tan rápido Go comparado con C++?**
  Respuesta: Porque las dependencias son explícitas y no tienen ciclos, porque importar algo sin usarlo es un error, y porque cada paquete se compila una vez a un objeto que ya trae los tipos de sus dependencias: el compilador no vuelve a leer su código.
- **¿Qué decidió Go dejar fuera y qué ofrece en su lugar?**
  Respuesta: La herencia (composición e interfaces), las excepciones (errores como valores), la sobrecarga de métodos (un nombre, un método), los genéricos hasta Go 1.18 y los bucles `while` y `foreach` (solo `for`).
- **¿Qué promete la compatibilidad de Go 1?**
  Respuesta: Que un programa escrito según la especificación de Go 1 siga compilando y corriendo, sin cambios, durante toda la vida de esa especificación. Es compatibilidad de código fuente, no de binarios.
- **¿Qué diferencia hay entre `go run` y `go build`?**
  Respuesta: `go run` compila y ejecuta de una vez, dejando el binario en una carpeta temporal; `go build` compila y deja el binario en tu carpeta para que lo entregues.
- **¿Por qué el verificador secuencial tarda unos 1,55 s?**
  Respuesta: Porque revisa los servicios uno tras otro y espera la respuesta de cada uno antes de pasar al siguiente: el total es la suma de las demoras (120 + 250 + 80 + 200 + 900 ms).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el sistema operativo Plan 9 y qué ideas suyas llegaron a Go?
   Pista: busca «Plan 9 from Bell Labs» y «Go Plan 9 influence».
2. ¿Qué es UTF-8, por qué lo diseñaron Thompson y Pike y qué problema resolvía?
   Pista: busca «UTF-8 history Pike Thompson».
3. ¿Qué quiere decir que el compilador de Go está «escrito en Go», y cómo se compila la primera vez?
   Pista: busca «bootstrap compiler Go 1.4».
4. ¿Qué fue el lenguaje Limbo, de dónde sacó Go sus canales y qué diferencias tienen?
   Pista: busca «Limbo language Inferno channels».
5. ¿Cuándo es una excepción a la promesa de compatibilidad de Go 1?
   Pista: lee la sección «Expectations» de la página de compatibilidad.

## Para saber más

### Para saber más

- [Go at Google: Language Design in the Service of Software Engineering](https://go.dev/talks/2012/splash.article) · el artículo de Rob Pike (2012) con las cifras de compilación, en inglés
- [Less is exponentially more](https://commandcenter.blogspot.com/2012/06/less-is-exponentially-more.html) · Rob Pike, 2012: la espera de una compilación de 45 minutos que dio origen a Go y lo que dejó fuera, en inglés
- [Preguntas frecuentes sobre Go](https://go.dev/doc/faq) · la historia del proyecto y por qué no hay herencia, excepciones ni sobrecarga, en inglés
- [Go version 1 is released](https://go.dev/blog/go1) · el anuncio de Go 1.0 (28 de marzo de 2012), en inglés
- [Go 1 and the Future of Go Programs](https://go.dev/doc/go1compat) · la promesa de compatibilidad completa, en inglés
- [Versiones de Go](https://go.dev/doc/devel/release) · la política de soporte y las notas de cada versión, en inglés
- [Una gira por Go](https://go.dev/tour/) · el tutorial interactivo oficial, que corre en el navegador
