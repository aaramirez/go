---
titulo: "Herramientas, módulos y binarios"
curso: "Go"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/go/09-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas, módulos y binarios

*El verificador de Gonzalo Zambrano ya revisa los cinco servicios de Tienda Ejemplo a la vez, con un plazo y con pruebas. Ahora falta lo que decide si un programa se queda en una sola máquina o llega a todo el equipo: que se compile igual en todas partes, que nadie discuta cómo se escribe, que las dependencias no cambien solas y que instalarlo sea copiar un archivo. Este capítulo recorre las herramientas que vienen con Go: los módulos y la selección de versión mínima, `go fmt` y `go vet`, la estructura de un proyecto con `cmd/` e `internal/`, `go build`, la compilación cruzada y las imágenes de contenedor mínimas. Al final, el verificador queda como un programa de línea de comandos de verdad: `cmd/verificador`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/09-herramientas.html.

## Módulos: `go.mod`, `go.sum` y la selección de versión mínima

Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, quiere dejar el verificador en el repositorio del equipo, y que cualquiera lo compile y obtenga exactamente lo mismo. Con Python eso exige un `requirements.txt` bien fijado, y con JavaScript un `package-lock.json` que nadie debe borrar. Go lo resuelve de otra manera, y lo primero que hay que mirar es el archivo que ya tiene el proyecto: `go.mod`.

> **Imagínalo así.** Piensa en dos amigos que van a la panadería. Uno anota «necesito al menos 2 kilos de harina» y el otro «necesito al menos 3». La panadería hoy tiene 10 kilos, pero nadie los pidió: se compran 3, la más alta de las cantidades **pedidas**. Si mañana la panadería recibe más harina, la compra de ustedes no cambia sola. Eso es la **selección de versión mínima** (*minimal version selection*, MVS) de Go: entre todas las versiones que piden tus dependencias, se usa la más alta de las pedidas, y nunca «la más nueva que exista hoy».

Un **módulo** (*module*) es un conjunto de paquetes que se versionan y se publican juntos, y el archivo `go.mod`, en su raíz, lo describe. El del verificador tiene tres líneas:

```
module git.tienda.ejemplo.com/plataforma/verificador

go 1.25
```

La primera línea es el **nombre del módulo**, que es también el prefijo con el que se importan sus paquetes (`git.tienda.ejemplo.com/plataforma/verificador/servicios`) y, por convención, la dirección donde vive el código. La segunda es la **versión mínima de Go** que el módulo necesita: desde Go 1.21 es un requisito de verdad, y si tu `go` es más viejo, descarga la herramienta adecuada (el comportamiento se llama *toolchain*, cadena de herramientas, y se controla con la variable `GOTOOLCHAIN`). Los módulos nacieron en Go 1.11 (2018) y son el modo por omisión desde Go 1.16.

Este proyecto no usa más que la biblioteca estándar, así que `go.mod` no tiene ninguna línea `require`. Si algún día el verificador usara dos bibliotecas, `go get` las agregaría. Imagina, con módulos inventados, que usara `ejemplo.com/reintentos` (reintenta una llamada que falla) y `ejemplo.com/metricas` (mide tiempos). Cada una, a su vez, depende de una tercera, `ejemplo.com/codec`. El grafo se ve así, y la regla de la analogía se aplica a cada módulo:

*Diagrama: **El grafo de módulos y la selección de versión mínima.** A la izquierda, tu módulo pide `reintentos` en la versión 1.2.0 y `metricas` en la 1.1.0. Cada una declara en su propio `go.mod` qué versión mínima de `codec` necesita: la 1.3.0 y la 1.2.0. A la derecha, Go elige para `codec` la más alta de las pedidas, la 1.3.0. Abajo, las versiones publicadas: la 1.4.0 existe pero nadie la pide, así que no se usa. La compilación no cambia sola porque salga una versión nueva.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-1))

Esta regla tiene una consecuencia que la distingue de otros ecosistemas. Un gestor como `pip` o `npm` suele elegir **la versión más nueva que cumple un rango** (`>=1.2`, `^1.2.0`), y por eso necesita un archivo de «bloqueo» aparte para que dos máquinas obtengan lo mismo. En Go no hay rangos: cada módulo declara un mínimo exacto, la elección es **determinista** (con los mismos `go.mod`, todos obtienen el mismo resultado) y el propio `go.mod` es el archivo de reproducibilidad. Para subir una dependencia hay que pedirlo: `go get ejemplo.com/codec@latest` o `go get -u` (sube lo que el módulo usa). Para ver qué quedó, `go list -m all` lista cada módulo con la versión elegida. Y una versión mayor, la v2, cambia el nombre del módulo (`ejemplo.com/codec/v2`), de modo que las dos mayores pueden convivir en el mismo programa.

> **Laboratorio interactivo: Grafo de módulos: sube la versión de una dependencia y mira cuál elige Go**
>
> Cambia las versiones de `reintentos` y de `metricas` que pide tu `go.mod`, o pide `codec` directamente, y mira qué versión de `codec` elige la selección de versión mínima. Los resultados se comprobaron armando este mismo grafo con módulos locales y `go list -m all` con Go 1.27.5. Empieza con las versiones por omisión: nota que se elige la 1.3.0 aunque exista la 1.4.0. Después pulsa `go get ejemplo.com/codec@latest` y mira cómo, ahora sí, sube a la 1.4.0: la decisión fue tuya.
>
> Los módulos son inventados: el verificador real no usa ninguno, solo la biblioteca estándar.
>
> Se usa en la página: https://aaramirez.github.io/go/09-herramientas.html#09-lab-1

Junto a `go.mod` aparece, en cuanto hay dependencias, el archivo `go.sum`. No es un archivo de bloqueo: es una lista de **sumas de verificación** (*checksums*), huellas digitales de cada módulo y versión, que Go comprueba cada vez que los usa. Cada línea tiene la forma `módulo versión h1:huella`, dos por módulo (una para el contenido y otra para su `go.mod`). Se versiona junto con el código, y nunca se edita a mano: `go mod tidy` pone en `go.mod` y `go.sum` exactamente lo que el código importa, ni más ni menos.

## El proxy de módulos y la base de sumas de verificación

¿De dónde baja Go los módulos? Por omisión, no los pide al repositorio de cada autor, sino a un intermediario: el **proxy de módulos** (*module proxy*), `proxy.golang.org`, que guarda una copia de cada versión publicada. Eso tiene dos ventajas: las descargas son rápidas y estables, y si un autor borra su repositorio, el módulo sigue disponible. Así, un programa construido contra una versión que alguien retiró no se rompe de un día para otro.

La segunda pieza es la **base de sumas de verificación** (*checksum database*), `sum.golang.org`: un registro público, de solo agregar, con el **hash** (la huella digital: un número calculado a partir del contenido, que cambia si cambia un solo byte) de cada versión de cada módulo. Cuando Go descarga una versión por primera vez, calcula su hash, lo compara con el que la base le dice que «todo el mundo ve» y solo entonces lo anota en `go.sum`. Si el repositorio de origen cambia el contenido de una versión ya publicada (por error o por un ataque), tu `go` lo detecta y se detiene con un `SECURITY ERROR`.

*Diagrama: **Cómo Go descarga y comprueba un módulo.** Cuatro participantes: tu máquina, el proxy de módulos, la base de sumas y el repositorio de origen. ① `go get` pide la versión al proxy. ② El proxy responde con el archivo `.zip` del módulo. ③ Tu `go` calcula su hash y pregunta a la base cuál es el hash de esa versión. ④ La base responde con el que ve todo el mundo. ⑤ Si coinciden, se anota en `go.sum`; si no, `go` se detiene. Si el proxy no tiene el módulo, la opción `direct` baja al repositorio.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-2))

Los valores por omisión son `GOPROXY=https://proxy.golang.org,direct` y `GOSUMDB=sum.golang.org`. Hay un caso en que hay que cambiarlos, y el verificador lo ilustra: el módulo se llama `git.tienda.ejemplo.com/plataforma/verificador`, y vive en un servidor **privado**. Para que `go` no mande ese nombre a un proxy público (ni lo busque en la base de sumas), se declara privado con `GOPRIVATE=git.tienda.ejemplo.com`. Desde Go 1.24 también existe `GOAUTH`, para autenticar la descarga de módulos privados.

### Práctica (en el navegador): Lee un módulo en pkg.go.dev: versiones, dependencias y quién lo usa

Vas a mirar, sin instalar nada, la misma información que Go usa por dentro. Necesitas un navegador.

1. Abre [pkg.go.dev/github.com/spf13/cobra](https://pkg.go.dev/github.com/spf13/cobra) (Cobra, una biblioteca de línea de comandos que verás en el capítulo 10).
2. En la pestaña **Versions** mira cuántas versiones publicó y cómo se llaman (`v1.x.y`).
3. En **Imports** y **Imported By**, mira de qué paquetes depende y cuántos paquetes la usan.
4. En la cabecera de la página, busca la licencia y el enlace al repositorio.
5. Abre [pkg.go.dev/flag#Duration](https://pkg.go.dev/flag#Duration) y compara lo que lees con lo que imprime `go doc flag.Duration` en tu terminal.

**Qué observar:** pkg.go.dev se alimenta del proxy de módulos: lo que ves allí es lo que `go get` bajaría. Las versiones siguen el esquema `vMAYOR.MENOR.PARCHE`, y cada módulo declara de qué depende (en la pestaña «go.mod» o «Imports»), que es lo que la selección de versión mínima combina. La documentación de la página es la misma que la de `go doc`: sale de los comentarios del código.

## `go fmt`, `go vet` y `staticcheck`

Un equipo de seis personas puede gastar horas en discutir si la llave va en la misma línea, si se sangra con espacios o tabuladores, si se alinean los comentarios. Go cortó esa discusión de raíz: existe **una sola forma** de escribir el código, y la impone una herramienta que viene con el lenguaje. `gofmt` reescribe el archivo con el formato oficial, sin opciones que configurar. Rob Pike lo dijo en un refrán de Go: «el estilo de gofmt no es el favorito de nadie, pero gofmt es el favorito de todos». En Python existe `black` y en JavaScript `prettier`, que son opcionales y configurables; en Go todos usan la misma, y por eso leer código ajeno se parece tanto a leer el propio.

Se usa de tres maneras, todas desde la raíz del proyecto: `gofmt -l .` lista los archivos que no cumplen (no escribe nada), `gofmt -d .` muestra las diferencias y `go fmt ./...` los reescribe. Los editores lo corren al guardar. Antes de compartir un cambio, `gofmt -l .` no debe imprimir nada.

`go vet` hace otro trabajo: **revisa el significado**, no el formato. Busca construcciones que compilan pero casi seguro son un error: un `fmt.Printf("%d", "texto")` con el verbo equivocado, un candado (`sync.Mutex`) que se copia, código que nunca se ejecuta, un `WaitGroup.Add` en el lugar equivocado (una revisión que llegó en Go 1.25). No encuentra todos los errores, pero los que encuentra casi nunca son falsos. Además, `go test` corre un subconjunto de estas revisiones por su cuenta: por eso un error de formato en un `Printf` puede aparecer en medio de las pruebas del [capítulo 8](https://aaramirez.github.io/go/08-pruebas-y-benchmarks.html).

Más allá de lo que trae el lenguaje está **staticcheck** (`honnef.co/go/tools`), un analizador de la comunidad, muy usado, que encuentra asignaciones que nunca se usan, comparaciones que no pueden ser verdaderas o el uso de funciones marcadas como obsoletas. **No viene con Go ni está en el proyecto del curso**; se instala aparte, y su versión más reciente hoy es la 2026.2.2 (octubre de 2026):

```
# Solo para leer: el curso no pide instalar staticcheck
go install honnef.co/go/tools/cmd/staticcheck@latest
staticcheck ./...
```

Desde Go 1.24, un proyecto puede declarar sus herramientas en el propio `go.mod` con una línea `tool` (`go get -tool honnef.co/go/tools/cmd/staticcheck`) y correrlas con `go tool staticcheck`, de modo que todo el equipo use la misma versión. Y desde Go 1.26, `go fix` volvió a ser útil: ahora ejecuta *modernizadores*, reescrituras automáticas que llevan el código a las formas más nuevas del lenguaje y de la biblioteca (por ejemplo, reemplazar un bucle por una función de `slices`). Otros equipos agrupan varios analizadores en una sola herramienta, `golangci-lint`; el curso solo nombra la idea.

### Práctica (en la terminal): Rompe el formato y un `Printf` a propósito, y mira qué dicen `gofmt` y `go vet`

Vas a estropear a propósito un archivo del verificador y a ver cómo lo detectan las herramientas. Necesitas Go y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip)). Todo desde la carpeta del proyecto. Cuando termines, deja el archivo como estaba (la última orden lo arregla).

```
gofmt -l .
go vet ./cmd/verificador
```

1. Corre las dos órdenes de arriba: las dos deben terminar sin imprimir nada.
2. Abre `cmd/verificador/main.go` en un editor, quita la sangría de una línea cualquiera dentro de `ejecutar` y guarda.
3. Corre `gofmt -l .`: ahora el archivo aparece en la lista. Corre `gofmt -d cmd/verificador/main.go` para ver la diferencia.
4. Arregla el archivo con `go fmt ./cmd/verificador`.
5. En el mismo archivo, agrega dentro de `ejecutar` la línea `fmt.Printf("%d\n", "texto")`, guarda y corre `go vet ./cmd/verificador`.
6. Borra esa línea y vuelve a correr `go vet ./cmd/verificador`.

**Qué observar:** en el paso 3 `gofmt -l` solo imprime el nombre del archivo; `gofmt -d` muestra con `-` y `+` exactamente qué línea cambia. Después del paso 4 la lista vuelve a quedar vacía. En el paso 5 `go vet` no habla de formato, sino de sentido: dice algo como `fmt.Printf format %d has arg "texto" of wrong type string`, con el archivo, la línea y la columna, y el programa compilaba sin quejarse. En el paso 6 vuelve a terminar sin imprimir nada.

## La estructura de un proyecto: `cmd/`, `internal/` y paquetes

En Go, un **paquete** (*package*) es una carpeta: todos los archivos `.go` de una misma carpeta forman un paquete, y su nombre suele coincidir con el de la carpeta, por convención (el del capítulo 8 está en `cap08-pruebas-y-benchmarks/` y se llama `pruebas`). Quien importa, escribe la ruta del módulo más la carpeta: `import "git.tienda.ejemplo.com/plataforma/verificador/servicios"`. Un paquete no puede importarse a sí mismo, ni dos paquetes uno al otro: el compilador rechaza los ciclos (`import cycle not allowed`), y eso obliga a que las dependencias formen un árbol ordenado. Una carpeta cuyo paquete se llama `main` y tiene una función `main` es un **programa**; todas las demás son bibliotecas.

La comunidad usa dos convenciones, que el equipo de Go documenta en su guía de organización de módulos: los programas viven en `cmd/`, una subcarpeta por programa (`cmd/simulador`, `cmd/verificador`), y el código que no debe usarse desde fuera vive en carpetas llamadas `internal/`. La segunda no es una convención: **la impone la herramienta**. Un paquete dentro de `internal/` solo puede importarse desde el código que cuelga del directorio padre de esa carpeta `internal`.

*Diagrama: **La estructura del proyecto del curso.** A la izquierda, el árbol de carpetas: `go.mod` y `servicios.txt` en la raíz, el paquete compartido `servicios/`, y `cmd/` con un programa por subcarpeta. Dentro de `cmd/verificador/` hay una carpeta `internal/` con los paquetes `revisar` y `tabla`. A la derecha, quién importa a quién: `cmd/verificador` usa `revisar`, `tabla` y `servicios`; el programa `servicio` del capítulo 10 usa `servicios`, pero no puede importar `revisar`, porque está fuera del árbol que `internal` protege. El compilador responde `use of internal package … not allowed`.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-3))

El verificador final, `cmd/verificador`, usa las dos ideas. Su `main.go` solo lee los argumentos, llama a lo demás y decide el código de salida. La revisión concurrente (`revisar.Todos`, una goroutine por servicio con un `WaitGroup`, como en el [capítulo 5](https://aaramirez.github.io/go/05-goroutines.html)) y la impresión de la tabla viven en dos paquetes dentro de `cmd/verificador/internal/`, que nadie más del módulo puede importar:

```
resultados := correr(ctx, &http.Client{}, revisados)
enPie := tabla.Escribir(salida, resultados, time.Since(inicio))
```

Los argumentos de la línea de comandos los lee el paquete `flag` de la biblioteca estándar. Cada opción se declara con su nombre, su valor por omisión y una frase de ayuda; `-plazo` es una `time.Duration`, así que acepta `500ms` o `2s`:

```
lista := fs.String("lista", "servicios.txt", "archivo con los servicios: una línea «nombre dirección» por servicio")
plazo := fs.Duration("plazo", 2*time.Second, "tiempo máximo para toda la revisión (por ejemplo 500ms o 2s)")
secuencial := fs.Bool("secuencial", false, "revisar uno tras otro en lugar de todos a la vez")
ver := fs.Bool("version", false, "mostrar la versión del binario y salir")
```

El plazo, que ya conoces del [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html), se convierte en un `context.WithTimeout` que viaja a cada revisión. El programa termina con un código de salida que otras herramientas pueden leer: 0 si todos los servicios respondieron 200, 1 si alguno falló y 2 si los argumentos o la lista son malos. Con el simulador corriendo en otra terminal (`go run ./cmd/simulador`), `go run ./cmd/verificador` imprime esto (las milésimas varían de una corrida a otra):

```
servicio        HTTP    tiempo
pedidos         200     125 ms
pagos           200     255 ms
inventario      200      85 ms
envios          503     205 ms
notificaciones  200     905 ms
en pie: 4 de 5  (total 905 ms)
```

Hay cuatro de cinco en pie: `envios` responde 503 (llegó al servidor pero no a su base de datos) y el total es lo que tarda el más lento, unos 0,9 s, frente a los unos 1,55 s de revisarlos uno tras otro (`-secuencial`). Con `-plazo 500ms`, `notificaciones` queda como `error` con `context deadline exceeded`, y el resumen baja a tres de cinco.

## `go build`: un binario estático, sin dependencias

`go run` compila en una carpeta temporal y corre; sirve para probar. `go build` deja el resultado en el disco: un **binario** (*binary*), un único archivo ejecutable. Y ese archivo es lo que más sorprende de Go a quien llega de Python o de Java. Lleva dentro el código del programa, la parte de la biblioteca estándar que usa y el *runtime* de Go (el código de apoyo que Go incluye en todo programa: el planificador del [capítulo 5](https://aaramirez.github.io/go/05-goroutines.html) y el recolector de basura). No necesita un intérprete, ni una máquina virtual, ni una carpeta de bibliotecas: se copia a otra máquina del mismo sistema y corre. Es **estático** (*statically linked*): todo lo que necesita está adentro.

*Diagrama: **Qué lleva el binario de Go frente a otros modos de entrega.** Arriba: el código del verificador, la parte de la biblioteca estándar que usa y el runtime de Go (el planificador y el recolector de basura, *garbage collector*) entran a `go build`, que produce un único archivo de unos 9 MB, sin dependencias; en la máquina destino solo se copia y corre. Abajo: con un lenguaje interpretado o de máquina virtual, la máquina destino necesita tener instalados antes el intérprete o la JVM (*Java Virtual Machine*, máquina virtual de Java), en la versión adecuada, y además las bibliotecas de terceros que el código importa.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-4))

¿Cuánto pesa? Con Go 1.27.5, `cmd/verificador` compilado para Windows de 64 bits pesa unos 9,0 MB, y un «hola mundo» con `fmt`, unos 2,5 MB. Quitar la tabla de símbolos y la información de depuración con `-ldflags="-s -w"` lo baja a unos 6,2 MB (el verificador) o 1,7 MB (el «hola»). Esa es la contrapartida de un binario autocontenido: pesa más que un script de Python, pero no depende de nada.

Las opciones que más se usan en `go build` son pocas:

- `-o ruta` elige el nombre y el lugar del archivo que sale.
- `-trimpath` quita del binario las rutas de tu disco, para que dos personas obtengan el mismo archivo.
- `-ldflags "-s -w"` quita símbolos y datos de depuración.
- `-ldflags "-X main.version=1.0.0"` fija el valor de una variable de texto al compilar. Así el verificador sabe su versión: en `main.go` hay `var version = "desarrollo"`, y `verificador -version` imprime `verificador 1.0.0 (go1.27.5 windows/amd64)`. Desde Go 1.24, además, `go build` anota en el binario la versión del módulo a partir de la etiqueta o del *commit* de git.

Y hay una excepción a «sin dependencias». Go puede llamar a código en C a través de **cgo**; si el programa lo usa (o una biblioteca que importa), el binario puede quedar enlazado a la biblioteca de C del sistema. Incluso el paquete `net`, que usa el verificador, tiene en algunos sistemas un resolutor de nombres DNS (*Domain Name System*, el sistema que traduce nombres en direcciones) que pasa por la biblioteca de C cuando cgo está activo. Para garantizar un binario puramente de Go se escribe `CGO_ENABLED=0`. En esta máquina no hay compilador de C, y Go ya viene con cgo apagado; `go version -m verificador` lo muestra entre los datos de construcción:

```
	path	git.tienda.ejemplo.com/plataforma/verificador/cmd/verificador
	…
	build	-ldflags="-X main.version=1.0.0"
	build	DefaultGODEBUG=…
	build	CGO_ENABLED=0
	build	GOARCH=amd64
	build	GOOS=windows
	…
```

Los puntos suspensivos marcan líneas que se omitieron aquí (`mod`, otras opciones de `build` y, dentro de un repositorio git, los datos `vcs.*` de la revisión).

## Compilación cruzada con `GOOS` y `GOARCH`

El compilador de Go sabe generar código para otros sistemas **sin instalar nada más**. Dos variables de entorno eligen el destino: `GOOS` (el sistema operativo: `linux`, `windows`, `darwin` para macOS) y `GOARCH` (la arquitectura del procesador: `amd64`, `arm64`, `386`, `arm`, `riscv64`…). Con Go 1.27.5, `go tool dist list` muestra 47 combinaciones, incluidas `android`, `ios`, `freebsd` y hasta `js/wasm` (WebAssembly, para correr en el navegador). Es lo que hace que un portátil con Windows produzca el binario del servidor Linux de la nube, o el de una placa pequeña, en un segundo y sin máquinas virtuales.

*Diagrama: **Compilación cruzada.** Una máquina con Windows y el mismo código fuente entran a `go build`; cambiando solo `GOOS` y `GOARCH` salen cinco binarios: `linux/amd64` (un servidor en la nube, 8,8 MB), `linux/arm64` (un servidor con procesador ARM, *Advanced RISC Machine*, la familia de procesadores de los teléfonos y de muchos servidores, 8,2 MB), `darwin/arm64` (un Mac con procesador Apple, 8,4 MB), `windows/amd64` (9,0 MB) y `linux/arm` (una placa de 32 bits, 8,6 MB). Cada binario solo corre en el sistema para el que se compiló.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-5))

Cuando se compila para otro sistema, cgo viene apagado por omisión, así que el binario sale sin depender de bibliotecas del destino. La parte difícil de la compilación cruzada, en otros lenguajes, es justamente conseguir esa biblioteca de C para cada sistema; Go lo evita, y por eso los programas de línea de comandos escritos en Go se publican en una tabla de descargas con un archivo por sistema.

El comando cambia según la terminal, porque ponerle valor a una variable de entorno no se escribe igual en PowerShell que en la terminal de macOS o Linux:

```
# Windows (PowerShell)
$env:GOOS="linux"
$env:GOARCH="arm64"
go build -o bin/verificador-linux-arm64 ./cmd/verificador
Remove-Item Env:GOOS,Env:GOARCH

# macOS y Linux
GOOS=linux GOARCH=arm64 go build -o bin/verificador-linux-arm64 ./cmd/verificador
```

En PowerShell las variables quedan puestas en la sesión; la última línea (`Remove-Item`) las quita para que el siguiente `go build` vuelva a compilar para tu máquina. Un binario de Linux no corre en Windows (ni al revés), y compilarlo no lo prueba: para probar, hay que copiarlo a una máquina de ese sistema. Eso sí, `go version -m` lee dentro del archivo para qué fue compilado.

> **Laboratorio interactivo: Compilación cruzada: elige el sistema operativo y la arquitectura y mira el binario que sale**
>
> Elige dónde compilas y para dónde compilas, y mira el comando exacto para tu terminal, el nombre y el tamaño del archivo, y si corre en tu máquina. Los tamaños son los reales de `cmd/verificador`, medidos con Go 1.27.5. Prueba `linux/arm64` desde Windows: el comando solo cambia dos variables. Después marca la casilla de `-s -w` y compara el tamaño de las diez combinaciones.
>
> Que el binario «corra aquí» o no es la regla de cada sistema: en tu navegador no se ejecuta nada. Si cambias el compilador o el código, los tamaños cambian.
>
> Se usa en la página: https://aaramirez.github.io/go/09-herramientas.html#09-lab-2

### Práctica (en la terminal): Compila el verificador, ponle versión y cruza al otro lado

Vas a compilar `cmd/verificador` tres veces: normal, con una versión fijada y para otro sistema, y a leer dentro del archivo para qué sirve cada uno. Necesitas Go y el proyecto `verificador-go`. Desde la raíz del proyecto:

```
# Windows (PowerShell)
go build -o bin/verificador.exe ./cmd/verificador
.\bin\verificador.exe -version
go build -ldflags "-X main.version=1.0.0" -o bin/verificador.exe ./cmd/verificador
.\bin\verificador.exe -version
$env:GOOS="linux"
$env:GOARCH="arm64"
go build -o bin/verificador-linux-arm64 ./cmd/verificador
Remove-Item Env:GOOS,Env:GOARCH
go version -m bin/verificador-linux-arm64
Get-ChildItem bin

# macOS y Linux
go build -o bin/verificador ./cmd/verificador
./bin/verificador -version
go build -ldflags "-X main.version=1.0.0" -o bin/verificador ./cmd/verificador
./bin/verificador -version
GOOS=windows GOARCH=amd64 go build -o bin/verificador.exe ./cmd/verificador
go version -m bin/verificador.exe
ls -l bin
```

1. Corre `-version` después de cada compilación y compara las dos líneas.
2. Mira el resultado de `go version -m` en el binario de otro sistema: busca `GOOS=` y `GOARCH=`.
3. Compara los tamaños de los archivos de `bin/`.
4. Vuelve a compilar el primero agregando `-trimpath -ldflags "-s -w"` y compara el tamaño.
5. Con el simulador corriendo (`go run ./cmd/simulador`, en otra terminal), corre el binario de tu sistema: `bin/verificador` o `.\bin\verificador.exe`.

**Qué observar:** `-version` dice `desarrollo` la primera vez y `1.0.0` la segunda: la variable se fijó al compilar, sin tocar el código. En el binario de otro sistema, `go version -m` muestra `GOOS=linux` y `GOARCH=arm64` (o `windows` y `amd64`), aunque lo hayas compilado en tu máquina; cada binario pesa entre 8 y 9 MB, y con `-s -w` baja a unos 6 MB. Y el binario de tu propio sistema corre sin instalar nada más: imprime la tabla del verificador (las milésimas varían de una corrida a otra).

## Imágenes de contenedor mínimas

Un **contenedor** (*container*) empaqueta un programa con lo que necesita para correr, y se ejecuta aislado en el servidor; cómo funcionan por dentro está en [DevOps, capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html). Un programa en Python pide, dentro de su imagen, el intérprete y todas sus bibliotecas; uno de Java, la JVM. Uno de Go, que ya es un archivo completo, puede viajar en una imagen que **solo contiene ese archivo**.

La receta se llama Dockerfile de **varias etapas** (*multi-stage build*): una primera etapa compila con todo el SDK (*Software Development Kit*, el paquete de herramientas) de Go, y una segunda, vacía, recibe solo el binario. Este es el que acompaña al capítulo (`cap09-herramientas/Dockerfile`); el curso **no pide construirlo**, es para leer:

```
FROM golang:1.27 AS construir
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=1.0.0" -o /verificador ./cmd/verificador

FROM scratch
COPY --from=construir /verificador /verificador
COPY servicios.txt /servicios.txt
ENTRYPOINT ["/verificador"]
```

*Diagrama: **Un Dockerfile de varias etapas.** A la izquierda, la etapa `construir` parte de la imagen `golang:1.27`, con el compilador y todas las herramientas (cientos de megabytes): copia el código y compila con `CGO_ENABLED=0`. A la derecha, la etapa final parte de `scratch`, una imagen vacía sin shell, sin certificados y sin zona horaria, y recibe, con `COPY --from`, solo el binario (unos 6 MB con `-s -w`). El SDK y el código fuente se quedan en la primera etapa y no viajan a producción.* ([ver el diagrama](https://aaramirez.github.io/go/09-herramientas.html#09-diagrama-6))

`scratch` es la imagen más pequeña posible, y por eso no trae nada. Eso tiene dos precios que conviene conocer. El primero: sin certificados de autoridades, el programa no puede verificar conexiones HTTPS (*HyperText Transfer Protocol Secure*, HTTP con cifrado); si el verificador revisara servicios por `https://`, habría que copiar los certificados desde la primera etapa. El segundo: no hay shell ni herramientas, así que no se puede «entrar» al contenedor a investigar. Por eso muchos equipos prefieren un punto intermedio, como las imágenes «distroless», que añaden lo mínimo común. Y un detalle de Go 1.25: dentro de un contenedor con un límite de CPU (*Central Processing Unit*, el procesador), el runtime ahora **respeta ese límite** al decidir cuántos hilos usa (`GOMAXPROCS`), en lugar de contar todos los núcleos de la máquina.

> **En la práctica.** Compara dos números, medidos en este capítulo. La imagen oficial `golang:1.27` (la que trae el compilador) pesa unos 320 MB comprimidos en su variante de Linux para procesadores de 64 bits, según Docker Hub el 11 de diciembre de 2026. El binario del verificador, que es lo único que viaja en la etapa final, pesa unos 6 MB. Eso importa en un clúster, donde cada nodo debe bajar la imagen antes de arrancar el contenedor: cuanto más pequeña, más rápido escala un servicio y menos superficie tiene para vulnerabilidades. Y como es un binario único, actualizar es reemplazar un archivo.

## `go generate`, `go doc` y `gopls` en el editor

Tres herramientas más completan el equipo. **`go generate`** corre los comandos que un archivo `.go` pide en comentarios especiales, como `//go:generate go run ./gen`, y sirve para generar código a partir de datos: una tabla, un esquema, un archivo de definición. No se ejecuta al compilar: lo corres tú, y el resultado se guarda en el repositorio, para que quien compile no necesite el generador. El proyecto tiene un ejemplo mínimo, `cap09-herramientas/estados/`: un archivo de texto con los estados HTTP (*HyperText Transfer Protocol*, el protocolo de la web) que le importan al verificador, y un pequeño programa que escribe una función `Describir` a partir de él.

```
200 en pie
503 caído
504 sin respuesta a tiempo
```

Al correr `go generate ./cap09-herramientas/...`, el programa de `gen/` lee ese archivo y escribe `estados_gen.go`, que empieza con el comentario `// Code generated by gen from estados.txt; DO NOT EDIT.` (esa frase, exactamente, es la marca que reconocen `gofmt`, los analizadores y los editores para tratar el archivo como generado):

```
func Describir(codigo int) string {
	switch codigo {
	case 200:
		return "en pie"
	case 503:
		return "caído"
	case 504:
		return "sin respuesta a tiempo"
	}
	return "desconocido"
}
```

**`go doc`** muestra la documentación de cualquier paquete, tipo o función sin salir de la terminal, y sale de los mismos comentarios que usa pkg.go.dev: `go doc flag.Duration` imprime la firma y la descripción. Desde Go 1.25, `go doc -http` abre un servidor local de documentación en el navegador, y desde Go 1.27 acepta una versión (`go doc ejemplo.com/pkg@v1.2.3`). Por eso en Go los comentarios que empiezan con el nombre de lo que describen (`// Verificar pide la dirección…`) se escriben con cuidado: son la documentación.

**`gopls`** es el **servidor de lenguaje** (*language server*) oficial de Go: un programa que cualquier editor puede consultar para completar código, saltar a la definición de un nombre, renombrar un símbolo en todo el proyecto, mostrar errores mientras escribes y formatear al guardar, usando el protocolo estándar que comparten muchos lenguajes. El mantenimiento es del equipo de Go, y las extensiones de Go para los editores más usados lo instalan solos. Todo lo que muestran es lo mismo que dicen `go build`, `go vet` y `gofmt`, porque por debajo corren las mismas piezas.

## Lo que te llevas

**Un formato único y un binario autocontenido: menos cosas que discutir y menos cosas que instalar.** El problema era pasarle el verificador a todo el equipo sin que nadie discutiera ni instalara nada. Las herramientas que vienen con Go lo resuelven. `go.mod` y la selección de versión mínima hacen que las dependencias no cambien solas, con `go.sum`, el proxy y la base de sumas comprobando que lo que se baja es lo que todos ven. `gofmt` impone un solo formato y `go vet` revisa el sentido; `staticcheck` y `go fix` se suman desde fuera. `cmd/` e `internal/` ordenan el proyecto, con una regla que hace cumplir el compilador. `go build` entrega un único archivo estático, y con `GOOS` y `GOARCH` salen los de otros sistemas desde una sola máquina; una imagen de contenedor puede llevar solo ese archivo. En el [capítulo 10](https://aaramirez.github.io/go/10-donde-brilla.html), ese mismo verificador se convierte en un servicio HTTP, y se ve en qué otros lugares esto es lo que hace elegir Go.

## Pruébate

### Pruébate

- **Tu proyecto pide `reintentos` v1.2.0 y `metricas` v1.1.0; la primera necesita `codec` 1.3.0 como mínimo, la segunda 1.2.0, y existe la 1.4.0. ¿Qué versión de `codec` usa Go y por qué?**
  Respuesta: La 1.3.0: la selección de versión mínima toma la más alta de las versiones pedidas. La 1.4.0 existe, pero nadie la pide, así que no se usa hasta que alguien suba la dependencia.
- **¿Para qué sirve `go.sum` y por qué no es un archivo de bloqueo?**
  Respuesta: Guarda las sumas de verificación (hashes) de cada módulo y versión que se usó, para comprobar que no cambiaron. No elige versiones: eso lo hace `go.mod` con la selección de versión mínima.
- **¿Qué hacen el proxy de módulos y la base de sumas, y qué pasa si el hash no coincide?**
  Respuesta: El proxy guarda copias de cada versión publicada, para descargas rápidas y estables. La base de sumas es un registro público con el hash de cada versión. Si el hash que calcula tu `go` no coincide, se detiene con un error de seguridad.
- **¿Cuál es la diferencia entre `gofmt` y `go vet`?**
  Respuesta: `gofmt` cambia el formato del archivo, con un único estilo y sin opciones; `go vet` no toca nada: busca construcciones que compilan pero casi seguro son un error, como un `Printf` con el verbo equivocado.
- **¿Qué impide la carpeta `internal/` y quién lo hace cumplir?**
  Respuesta: Que un paquete dentro de ella se importe desde fuera del árbol que cuelga de su carpeta padre. Lo hace cumplir el compilador, con el error `use of internal package … not allowed`.
- **¿Qué lleva dentro un binario de Go y por qué se llama estático?**
  Respuesta: El código del programa, la parte de la biblioteca estándar que usa y el runtime de Go (planificador y recolector de basura). Es estático porque todo lo que necesita está dentro del archivo: no hay intérprete ni bibliotecas que instalar (siempre que no se use cgo).
- **Quieres el binario del verificador para un servidor Linux con procesador ARM, y tu máquina es Windows. ¿Qué haces?**
  Respuesta: Compilas con `GOOS=linux` y `GOARCH=arm64` (en PowerShell, `$env:GOOS="linux"` y `$env:GOARCH="arm64"`, y después `Remove-Item Env:GOOS,Env:GOARCH`) y `go build`. No hace falta instalar otro compilador, pero el binario resultante solo se puede probar en una máquina Linux ARM.
- **¿Por qué una imagen de contenedor para un programa en Go puede ser tan pequeña?**
  Respuesta: Porque el binario ya lo contiene todo, así que la imagen final (`scratch` o similar) solo necesita ese archivo. El SDK de Go y el código fuente se quedan en la primera etapa del Dockerfile.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «vendoring» (`go mod vendor`) y cuándo conviene tener una copia de las dependencias dentro del repositorio?
   Pista: busca «go mod vendor» en la referencia de módulos de go.dev.
2. ¿Para qué sirve `go.work` y cuándo se usa un espacio de trabajo con varios módulos a la vez?
   Pista: busca «Go workspaces tutorial».
3. ¿Qué hace la directiva `retract` en `go.mod` y cuándo la usa el autor de un módulo para avisar de una versión mala?
   Pista: busca «go.mod retract directive».
4. ¿Qué es un ataque de «confusión de dependencias» y qué parte del diseño de Go (proxy, base de sumas, `GOPRIVATE`) lo dificulta?
   Pista: busca «Go supply chain security blog».
5. ¿Qué hace `-race` al compilar y por qué necesita cgo? ¿Cambia el tamaño del binario?
   Pista: la herramienta aparece en el capítulo 7; busca «go build -race».
6. ¿Por qué una imagen `alpine` (que usa la biblioteca de C *musl*, no *glibc*) puede dar problemas a un binario con cgo y no a uno con `CGO_ENABLED=0`?
   Pista: busca «go alpine musl cgo».

## Para saber más

### Para saber más

- [Go Modules Reference](https://go.dev/ref/mod) · la referencia oficial de módulos: go.mod, go.sum, el proxy, la base de sumas y la selección de versión mínima, en inglés
- [Organizing a Go module](https://go.dev/doc/modules/layout) · la guía oficial para ordenar paquetes, cmd/ e internal/, en inglés
- [Minimal Version Selection](https://research.swtch.com/vgo-mvs) · el artículo de Russ Cox que describe la idea, en inglés
- [Module Mirror and Checksum Database Launched](https://go.dev/blog/module-mirror-launch) · el anuncio del proxy y de la base de sumas en el blog de Go, en inglés
- [Staticcheck: getting started](https://staticcheck.dev/docs/getting-started/) · cómo instalar y correr staticcheck, en inglés
- [Generating code](https://go.dev/blog/generate) · el artículo del blog de Go sobre go generate, en inglés
- [Go 1.26 Release Notes](https://go.dev/doc/go1.26) · las notas de la versión que renovó go fix, en inglés
