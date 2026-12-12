# Go

> Go, el lenguaje que Google diseñó para servicios de red e infraestructura: simple a propósito, con errores como valores, interfaces implícitas y concurrencia con goroutines y canales, explicada con animaciones.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/go/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/temario.html.

## Parte 1 · Un lenguaje simple a propósito

Por qué Go dice que no a tantas cosas, y lo que queda: structs, errores que se devuelven, interfaces que nadie declara y genéricos tardíos.

### 01. Por qué Google creó Go (2009)

Compilaciones de 45 minutos, C++ y Java demasiado complejos, y tres ingenieros que diseñaron un lenguaje mientras esperaban.

- El problema en Google: compilaciones lentas, código difícil de leer y servidores con muchos núcleos
- Robert Griesemer, Rob Pike y Ken Thompson: la herencia de C, Pascal y los procesos comunicantes (CSP)
- Lo que Go deja fuera a propósito: herencia, excepciones, sobrecarga y, durante años, genéricos
- Go 1.0 (2012) y la promesa de compatibilidad
- El primer programa: `package main`, `func main` y `go run`
- El verificador de servicios: el programa que crece en todo el curso

**Laboratorios**

- Cronómetro de compilación: el mismo proyecto compilado en Go, C++ y Java (simulado), con el tiempo de cada uno
- Línea de tiempo de Go: versiones, lo que trajo cada una y los proyectos que nacieron con ellas

**Lo que te llevas:** La simplicidad como decisión de diseño: menos formas de hacer lo mismo, código que cualquiera del equipo puede leer.

### 02. El lenguaje: tipos, structs y colecciones

Variables con `:=`, structs con métodos, slices que comparten memoria y mapas, sin clases.

- Repaso de la sintaxis en Go: variables, constantes, `:=`, el valor cero y el control de flujo (lo común a todos los lenguajes está en Fundamentos de programación)
- Funciones con varios valores de retorno
- Structs y métodos: receptores por valor y por puntero
- Punteros sin aritmética y el análisis de escape (la pila y el montículo están en Arquitectura del computador, cap. 7 «Funciones, la pila y el montículo»; el recolector, en Compiladores, cap. 13 «Recolección de basura»)
- Arreglos y slices: longitud, capacidad y `append`
- Mapas y el recorrido con `range`
- Composición con structs embebidos en lugar de herencia
- Visibilidad por mayúscula: exportado o no

**Laboratorios**

- Visualizador de slices: haz `append` y mira cuándo el slice comparte el arreglo y cuándo se copia
- Receptor por valor frente a receptor por puntero: cambia uno y mira qué copia se modifica

**Lo que te llevas:** Datos simples (structs) con comportamiento adosado (métodos), compuestos en lugar de heredados.

### 03. Errores como valores

Sin excepciones: cada función devuelve su error y quien la llama decide qué hacer.

- `if err != nil`: el error como un valor más
- La interfaz `error` y los errores propios
- Envolver errores con `%w`, y revisarlos con `errors.Is` y `errors.As`
- `defer`: limpiar pase lo que pase
- `panic` y `recover`: solo para lo que no debería pasar
- Por qué Go eligió este camino. La comparación entre excepciones y el patrón Result está en Ingeniería de software

**Laboratorios**

- La cadena de errores: envuelve un error en tres capas y desenvuélvelo con `errors.Is` y `errors.As`
- El orden de los `defer`: apila llamadas y mira en qué orden se ejecutan al salir

**Lo que te llevas:** Tratar el error en el lugar donde ocurre, con contexto añadido en cada capa.

### 04. Interfaces implícitas y genéricos

Un tipo cumple una interfaz sin declararlo, y desde Go 1.18 las interfaces también restringen genéricos.

- Interfaces implícitas: si tiene los métodos, la cumple
- Interfaces pequeñas: `io.Reader`, `io.Writer` y `fmt.Stringer`
- «Acepta interfaces, devuelve structs»
- La interfaz vacía, `any`, y los *type switches*
- Genéricos (Go 1.18, 2022): parámetros de tipo y restricciones
- Las restricciones son interfaces: `comparable`, `cmp.Ordered` y las propias
- Cuándo usar genéricos y cuándo basta una interfaz

**Laboratorios**

- ¿Cumple la interfaz? Agrega o quita métodos a un tipo y mira el veredicto del compilador
- Tuberías con `io.Reader`: conecta un archivo, un compresor y la red, y mira pasar los bytes

**Lo que te llevas:** Interfaces pequeñas definidas por quien las usa, no por quien las implementa.

## Parte 2 · Concurrencia

La razón por la que Go existe: miles de tareas a la vez, que se comunican por canales en lugar de compartir memoria.

### 05. Goroutines: miles de tareas a la vez

Una goroutine cuesta unos pocos kilobytes, y el planificador de Go las reparte entre los hilos del sistema.

- Concurrencia no es paralelismo
- La palabra `go`: lanzar una tarea en una línea
- Goroutines frente a hilos del sistema: memoria y costo de cambio
- El planificador de Go: el modelo G, M y P
- Esperar a que terminen: `sync.WaitGroup`
- El verificador de servicios, ahora concurrente
- Cómo se compara con el event loop, los hilos y los actores: los modelos de concurrencia están en Backend y APIs

**Laboratorios**

- Planificador animado: lanza 10, 1000 o 100 000 goroutines y mira cómo se reparten entre los procesadores
- El verificador secuencial frente al concurrente: el mismo número de servicios, el tiempo total de cada uno

**Lo que te llevas:** Lanzar una goroutine por tarea independiente y esperar a todas con un WaitGroup.

### 06. Canales y select

«No te comuniques compartiendo memoria; comparte memoria comunicándote».

- El canal: enviar `<-` y recibir
- Canales sin búfer (cita) y con búfer (cola)
- Cerrar un canal y recorrerlo con `range`
- `select`: esperar varios canales a la vez
- Plazos con `time.After` y canales que nunca se cierran
- Bloqueos mutuos (*deadlocks*): cuando todos esperan
- Patrones: tubería, *fan-out* y *fan-in*, grupo de trabajadores (*worker pool*)

**Laboratorios**

- Canales animados: productores y consumidores con y sin búfer, con cada mensaje viajando por el canal
- Arma un *worker pool*: cambia el número de trabajadores y mira el rendimiento y la cola
- Provoca un *deadlock* y mira dónde quedó bloqueada cada goroutine

**Lo que te llevas:** Comunicar por canales y coordinar con `select`: tubería, *fan-out*, *fan-in* y *worker pool*.

### 07. Context, cancelación y sincronización

Cancelar el trabajo que ya no hace falta, fijar plazos y proteger la memoria compartida cuando no hay otra opción.

- El problema: goroutines que siguen trabajando cuando nadie espera su resultado
- `context.Context`: cancelación, plazos y valores por petición
- Pasar el contexto por toda la cadena de llamadas
- Fugas de goroutines y cómo detectarlas
- Memoria compartida: `sync.Mutex`, `RWMutex` y `sync.Once`
- Operaciones atómicas
- Carreras de datos y el detector `-race`
- `errgroup`: un grupo de tareas que se cancela si una falla

**Laboratorios**

- Árbol de contextos: cancela un nodo y mira qué goroutines se detienen
- Una carrera de datos en cámara lenta: dos goroutines suman al mismo contador, con y sin mutex
- El verificador con plazo: baja el tiempo límite y mira qué servicios alcanzan a responder

**Lo que te llevas:** Toda operación que puede tardar recibe un `context` y respeta su cancelación.

## Parte 3 · En producción

Las herramientas que vienen con el lenguaje y los lugares donde Go es la elección natural.

### 08. Pruebas, benchmarks y perfiles

`go test` viene incluido: pruebas por tabla, benchmarks, fuzzing y perfiles con pprof.

- Archivos `_test.go` y `go test`
- Pruebas por tabla y subpruebas
- Dobles de prueba con interfaces. La pirámide de pruebas y TDD están en Ingeniería de software
- Probar código HTTP con `httptest`
- Benchmarks y `b.Loop`
- Fuzzing: entradas generadas al azar
- Perfiles con `pprof`: CPU, memoria y goroutines
- Cobertura

**Laboratorios**

- Pruebas por tabla: agrega casos y mira cuáles pasan y cuáles fallan
- Gráfico de llamas: perfila el verificador y encuentra la función que consume el tiempo

**Lo que te llevas:** Pruebas por tabla y medir antes de optimizar.

### 09. Herramientas, módulos y binarios

`go fmt` acabó con las discusiones de estilo, los módulos con las de dependencias y un solo binario con las de instalación.

- Módulos: `go.mod`, `go.sum` y la selección de versión mínima
- El proxy de módulos y la base de sumas de verificación
- `go fmt`, `go vet` y `staticcheck`
- La estructura de un proyecto: `cmd/`, `internal/` y paquetes
- `go build`: un binario estático, sin dependencias
- Compilación cruzada con `GOOS` y `GOARCH`
- Imágenes de contenedor mínimas. Los contenedores a fondo están en DevOps
- `go generate`, `go doc` y `gopls` en el editor

**Laboratorios**

- Compilación cruzada: elige el sistema operativo y la arquitectura y mira el binario que sale y su tamaño
- El grafo de módulos: sube la versión de una dependencia y mira cuál elige la selección de versión mínima

**Lo que te llevas:** Un formato único y un binario autocontenido: menos cosas que discutir y menos cosas que instalar.

### 10. Dónde brilla Go

Servicios de red, herramientas de línea de comandos e infraestructura, y los casos en que conviene otro lenguaje.

- Servicios de red con la biblioteca estándar: `net/http`, `encoding/json` y `log/slog`
- El verificador de servicios convertido en un servicio HTTP
- Herramientas de línea de comandos: `flag` y Cobra
- Infraestructura: Docker, Kubernetes, Terraform y Prometheus están escritos en Go
- Los frameworks web (Gin, Echo) y la comparación con otros lenguajes están en Backend y APIs
- Cuándo no elegir Go: interfaces gráficas, ciencia de datos, sistemas sin recolector de basura (para eso está Rust)
- Prompts para generar un servicio en Go de producción: errores con contexto, `context` en cada llamada, cierre ordenado, registros estructurados y pruebas

**Laboratorios**

- El verificador como servicio: envíale peticiones desde la página y mira las respuestas y la latencia
- Mapa de la infraestructura en Go: elige un proyecto conocido y mira sus partes y su lenguaje

**Lo que te llevas:** Elegir Go cuando el problema es red, concurrencia y despliegue simple.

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

---

# Dónde brilla Go

*El verificador de Gonzalo Zambrano es ahora un binario de línea de comandos que se copia y corre. Falta el último paso del curso: que los demás equipos de Tienda Ejemplo puedan preguntarle a cualquier hora, por la red, cómo están los cinco servicios. Este capítulo lo convierte en un servicio HTTP de unas doscientas líneas, con la biblioteca estándar, registros estructurados y un cierre ordenado, y después mira el panorama: por qué Docker, Kubernetes, Terraform y Prometheus están escritos en Go, cuándo conviene una herramienta de línea de comandos con Cobra, cuándo no conviene Go, y cómo pedirle a una herramienta de IA un servicio en Go que se pueda llevar a producción.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/go/10-donde-brilla.html.

## Servicios de red con la biblioteca estándar: `net/http`, `encoding/json` y `log/slog`

Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, ya tiene su verificador: lo corre cuando quiere saber si los cinco servicios están en pie. Pero el equipo de soporte quiere ver lo mismo en un tablero, y el sistema de monitoreo quiere preguntarlo cada minuto. Ninguno va a abrir una terminal. Lo que necesitan es una dirección web que responda, y escribirla en Go casi no requiere nada más que el propio lenguaje.

> **Imagínalo así.** Piensa en la ventanilla de un banco. Detrás hay muchos empleados atendiendo, pero a ti te atiende uno solo, de principio a fin, mientras otro empleado atiende a la persona de al lado. Y cuando el banco cierra, no echa a los clientes que ya están dentro: cierra la puerta a los nuevos y deja terminar a los que ya estaban en ventanilla. Un servidor HTTP (*HyperText Transfer Protocol*, el protocolo de la web) de Go funciona así. El **servidor** (*server*) es la puerta, cada **conexión** (y, en HTTP/2, cada **petición**, *request*) recibe su propia goroutine (el empleado que la atiende de principio a fin) y el **cierre ordenado** (*graceful shutdown*) es la hora de cierre del banco.

En muchos lenguajes, un servicio web empieza por elegir un *framework* (Flask, Express, Spring). En Go, la biblioteca estándar ya trae lo necesario y se usa en producción tal cual. Tres paquetes bastan para el servicio del capítulo:

- **`net/http`** es el servidor y el cliente HTTP. `http.Server` atiende cada conexión (y, en HTTP/2, cada petición) en su propia goroutine, sin que tengas que programar nada de concurrencia: es el [planificador del capítulo 5](https://aaramirez.github.io/go/05-goroutines.html) el que reparte el trabajo. Desde Go 1.22, su **enrutador** (*router*: decide qué código atiende cada ruta; es `http.ServeMux`) entiende **patrones con método y comodines**: `"GET /estado"` solo atiende ese método, y `"GET /pedidos/{id}"` captura la parte variable con `r.PathValue("id")`.
- **`encoding/json`** convierte structs en JSON (*JavaScript Object Notation*, un formato de texto para intercambiar datos) y al revés. Los campos del struct llevan una etiqueta que dice cómo se llaman en el JSON (`json:"duracionMs"`).
- **`log/slog`** (desde Go 1.21) escribe **registros estructurados** (*structured logs*): en lugar de una frase suelta, cada línea es un mensaje con pares clave-valor (`metodo=GET ruta=/estado estado=200`) que otra herramienta puede filtrar y contar.

Este es el servicio más pequeño posible que responde JSON, y la forma de leer su estructura: un enrutador, un patrón y un **manejador** (*handler*: la función que recibe la petición y escribe la respuesta).

```
mux := http.NewServeMux()
mux.HandleFunc("GET /estado", func(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]any{"data": datos})
})
http.ListenAndServe("127.0.0.1:8300", mux)
```

El manejador recibe dos cosas: `w`, donde escribe la respuesta, y `r`, la petición que llegó. Todo lo demás (estado, cabeceras, cuerpo) se escribe en `w`. En una línea para comparar: es lo que en Python hace `@app.get("/estado")` de Flask, y en JavaScript `app.get("/estado", …)` de Express, solo que aquí el «framework» es la biblioteca estándar, y el servidor no es un proceso aparte (Gunicorn, Node): es el mismo binario.

### Práctica (en el navegador): Un manejador, su enrutador y su registro, en el Go Playground

Vas a probar el enrutador de Go 1.22 y `slog` sin instalar nada. Necesitas un navegador. El Playground (https://go.dev/play/) es público, gratuito y sin registro, y no deja abrir puertos de red, así que el código usa `httptest.NewRecorder`, que hace de cliente dentro del mismo programa.

1. Abre https://go.dev/play/ y borra el programa de ejemplo.
2. Pega este código y pulsa **Run**:

```
package main

import (
	"encoding/json"
	"fmt"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
)

func main() {
	// Registro estructurado en la salida estándar, sin la hora: así la salida es siempre la misma.
	registro := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		ReplaceAttr: func(grupos []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				return slog.Attr{}
			}
			return a
		},
	}))

	// Un enrutador con un solo patrón: el método y la ruta van juntos.
	mux := http.NewServeMux()
	mux.HandleFunc("GET /estado", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]any{"data": []map[string]any{
			{"servicio": "pedidos", "estado": 200, "ok": true},
			{"servicio": "envios", "estado": 503, "ok": false},
		}})
	})

	// httptest.NewRecorder hace de cliente sin abrir ningún puerto: por eso corre en el Playground.
	for _, linea := range []string{"GET /estado", "GET /nada", "POST /estado"} {
		metodo, ruta, _ := strings.Cut(linea, " ")
		peticion := httptest.NewRequest(metodo, ruta, nil)
		grabador := httptest.NewRecorder()
		mux.ServeHTTP(grabador, peticion)
		registro.Info("peticion", "metodo", metodo, "ruta", ruta, "estado", grabador.Code)
		if grabador.Code == http.StatusOK {
			fmt.Print(grabador.Body.String())
		}
	}
}
```

3. Lee las cuatro líneas de salida.
4. Cambia el patrón `"GET /estado"` por `"/estado"` (sin método) y vuelve a ejecutar.
5. Cambia `slog.NewTextHandler` por `slog.NewJSONHandler` y vuelve a ejecutar.

**Qué observar:** con el patrón original, `GET /estado` responde 200 (con el JSON), `GET /nada` responde 404 y `POST /estado` responde 405: el enrutador distingue la ruta y el método, y cada petición deja una línea `level=INFO msg=peticion metodo=… ruta=… estado=…`. En el paso 4, `POST /estado` pasa a dar 200: sin método, el patrón acepta cualquiera. En el paso 5, cada línea se vuelve un objeto JSON, que es lo que prefieren las herramientas que recogen registros. El JSON del cuerpo sale con las claves ordenadas alfabéticamente (`estado`, `ok`, `servicio`), porque Go ordena las claves de un `map`.

## El verificador de servicios convertido en un servicio HTTP

El servicio del curso está en `cap10-donde-brilla/servicio/main.go`. Escucha en `127.0.0.1:8300` y tiene una sola ruta, `GET /estado`: revisa a la vez los cinco servicios de `servicios.txt` y responde el resultado en JSON dentro del sobre `{"data": […]}` que usan los cursos. Cada petición recorre este camino:

*Diagrama: **Una petición a `GET /estado` por dentro.** El cliente pide `/estado` al servidor de `net/http`, que atiende cada conexión (y, en HTTP/2, cada petición) en su propia goroutine. El enrutador reconoce el patrón `"GET /estado"`, y un *middleware* (una capa intermedia que envuelve a cada manejador) de registro (`registrar`) anota con `log/slog` el método, la ruta, el estado y la duración de cada petición. El manejador crea un contexto con plazo a partir del de la petición y lanza cinco goroutines, una por servicio, que consultan a la vez a pedidos, pagos, inventario, envios y notificaciones. Cuando terminan todas, responde 200 con el JSON. El plazo es de 2 s, o el que diga `?plazo=500ms`.* ([ver el diagrama](https://aaramirez.github.io/go/10-donde-brilla.html#10-diagrama-1))

El manejador reúne casi todo lo que el curso enseñó. Valida el parámetro opcional `plazo`, crea un contexto con plazo a partir del de la petición (el [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html): si quien pregunta se va, las cinco revisiones se cancelan), lanza una goroutine por servicio con un `WaitGroup` (el [capítulo 5](https://aaramirez.github.io/go/05-goroutines.html)) y escribe el resultado:

```
ctx, cancelar := context.WithTimeout(r.Context(), plazo)
defer cancelar()

resultados := revisarTodos(ctx, cliente, lista)
salida := make([]estado, len(resultados))
for i, res := range resultados {
	salida[i] = aEstado(res)
}
escribirJSON(registro, w, http.StatusOK, map[string]any{"data": salida})
```

`estado` es el struct que se convierte en JSON, con sus etiquetas, y `aEstado` lo arma a partir del `Resultado` del paquete `servicios`:

```
type estado struct {
	Servicio   string `json:"servicio"`
	Estado     int    `json:"estado"`
	DuracionMs int64  `json:"duracionMs"`
	OK         bool   `json:"ok"`
	Error      string `json:"error,omitempty"`
}
```

Con el simulador corriendo, `GET /estado` responde (la duración exacta varía unos milisegundos):

```
{"data":[{"servicio":"pedidos","estado":200,"duracionMs":125,"ok":true},
         {"servicio":"pagos","estado":200,"duracionMs":253,"ok":true},
         {"servicio":"inventario","estado":200,"duracionMs":82,"ok":true},
         {"servicio":"envios","estado":503,"duracionMs":211,"ok":false},
         {"servicio":"notificaciones","estado":200,"duracionMs":914,"ok":true}]}
```

(La respuesta real va en una sola línea; aquí se partió para leerla.) Fíjate en una decisión de diseño: el servicio responde **200 aunque `envios` esté caído**. El 200 dice que *la revisión se hizo*; si está bien o mal cada servicio lo dice `ok` en cada entrada. Otra opción es responder 503 cuando alguno falla, para que un monitor lo detecte con solo mirar el código; ninguna es «la correcta», pero hay que elegirla a conciencia y documentarla. Con `GET /estado?plazo=500ms`, `notificaciones` queda con `"estado":0,"ok":false` y el error `context deadline exceeded`, igual que en el [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html); con `?plazo=mucho`, responde 400 con el sobre de errores de los cursos, `{"error":{"codigo":"plazo-invalido","mensaje":"…"}}`.

El **registro de peticiones** es un *middleware* (capa intermedia): una función que recibe un manejador y devuelve otro que lo envuelve. Anota cada petición después de que el manejador responde, y lo hace con pares clave-valor:

```
func registrar(registro *slog.Logger, siguiente http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		inicio := time.Now()
		grabador := &grabadorDeEstado{ResponseWriter: w, estado: http.StatusOK}
		siguiente.ServeHTTP(grabador, r)
		registro.Info("peticion", "metodo", r.Method, "ruta", r.URL.Path,
			"estado", grabador.estado, "duracionMs", time.Since(inicio).Milliseconds())
	})
}
```

Cada línea que escribe el servicio es así (la hora, que `slog` pone al principio, se omite aquí):

```
level=INFO msg=peticion metodo=GET ruta=/estado estado=200 duracionMs=914
```

Falta lo que separa un ejemplo de un servicio que se puede dejar corriendo: **cerrarlo con orden** (*graceful shutdown*). Cuando el operador pulsa Ctrl+C, o cuando un **orquestador** (el programa que arranca, vigila y reinicia los servicios en muchos servidores; Kubernetes es el más conocido) manda la señal de terminar (`SIGTERM`), el servicio no debe cortar en seco las peticiones que están a medias. `signal.NotifyContext` convierte esas señales en la cancelación de un contexto, y `Server.Shutdown` hace el cierre: deja de aceptar conexiones nuevas, espera a que terminen las que están en curso (hasta un máximo, aquí 5 s) y recién entonces devuelve el control:

```
ctx, parar := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer parar()
// …
<-ctx.Done()                 // llegó la señal
cierre, cancelar := context.WithTimeout(context.Background(), 5*time.Second)
defer cancelar()
srv.Shutdown(cierre)         // sin conexiones nuevas; espera las que están en curso
```

*Diagrama: **El cierre ordenado.** Una línea de tiempo con tres carriles. El operador pulsa Ctrl+C (o el orquestador manda `SIGTERM`) y `NotifyContext` cancela el contexto. El servidor pasa de «atiende peticiones» a «cierre ordenado»: `Shutdown` no acepta conexiones nuevas y espera hasta 5 s. La petición A, que ya estaba en curso, termina con su 200. La petición B, que llega después de la señal, es rechazada: el servidor ya no acepta conexiones. Al final `ListenAndServe` devuelve `http.ErrServerClosed` y el servicio escribe «servicio detenido».* ([ver el diagrama](https://aaramirez.github.io/go/10-donde-brilla.html#10-diagrama-2))

Esto está comprobado: una petición a `/estado` que estaba en curso (tarda 0,9 s por `notificaciones`), con la señal de parada llegando 0,3 s después, terminó con su 200, y el servicio salió con código 0 escribiendo `cierre ordenado: se dejan terminar las peticiones en curso` y después `servicio detenido`. Y una prueba automática del proyecto (`go test ./cap10-donde-brilla/...`) lo verifica con un servicio lento.

> **Laboratorio interactivo: El verificador como servicio: envíale peticiones desde la página y mira las respuestas y la latencia**
>
> Elige una petición y pulsa Enviar. Verás las cinco revisiones correr a la vez, la respuesta (el código, el JSON o el texto), cuánto tardó y la línea de registro que escribiría `slog`. Empieza con `GET /estado`: la respuesta tarda lo que el más lento, unos 0,9 s, y no la suma. Después usa `GET /estado?plazo=…` y baja el plazo con el deslizador: mira cuáles vencen. Termina con `GET /nada`, `POST /estado` y un plazo inválido, y compara los tres códigos de error. Es una simulación con las demoras del simulador y las respuestas reales del servicio.
>
> Las cifras exactas de una corrida real varían unos milisegundos; con un plazo muy corto el borde puede cambiar, sobre todo en una máquina ocupada.
>
> Se usa en la página: https://aaramirez.github.io/go/10-donde-brilla.html#10-lab-1

### Práctica (en la terminal): Levanta el servicio, pregúntale con `curl` y ciérralo con Ctrl+C

Vas a correr el simulador y el servicio, y a preguntarle por la red. Necesitas Go y el proyecto `verificador-go` ([verificador-go.zip](https://aaramirez.github.io/go/verificador-go.zip)), y **tres terminales** abiertas en la raíz del proyecto. En la primera:

```
go run ./cmd/simulador
```

En la segunda, el servicio (se queda corriendo, y se detiene con Ctrl+C):

```
go run ./cap10-donde-brilla/servicio
```

En la tercera, las preguntas:

```
# Windows (PowerShell)
curl.exe http://127.0.0.1:8300/estado
curl.exe "http://127.0.0.1:8300/estado?plazo=500ms"
curl.exe -i "http://127.0.0.1:8300/estado?plazo=mucho"
curl.exe -i http://127.0.0.1:8300/nada
curl.exe -i -X POST http://127.0.0.1:8300/estado

# macOS y Linux
curl http://127.0.0.1:8300/estado
curl "http://127.0.0.1:8300/estado?plazo=500ms"
curl -i "http://127.0.0.1:8300/estado?plazo=mucho"
curl -i http://127.0.0.1:8300/nada
curl -i -X POST http://127.0.0.1:8300/estado
```

1. Después de cada orden, mira la segunda terminal: el servicio escribió una línea por petición.
2. Compara el JSON de `/estado` con el de `?plazo=500ms`: busca `notificaciones`.
3. Mira los códigos de las tres últimas órdenes (`-i` los muestra).
4. En la segunda terminal, pulsa Ctrl+C y lee lo que escribe el servicio al cerrar. Para ver el cierre ordenado de verdad, pide `/estado` en la tercera y, sin esperar, pulsa Ctrl+C en la segunda.

**Qué observar:** el primer JSON trae las cinco entradas, con `envios` en `"estado":503,"ok":false`; la respuesta tarda unos 0,9 s. Con `plazo=500ms`, `notificaciones` trae `"ok":false` y `context deadline exceeded`, y las otras cuatro no cambian. Los tres errores dan 400 (el plazo inválido, en JSON), 404 (la ruta que no existe, en texto) y 405 (el método que no se acepta, con `Allow: GET, HEAD`). Al pulsar Ctrl+C, el servicio escribe `cierre ordenado: se dejan terminar las peticiones en curso` y después `servicio detenido`; si había una petición en curso, termina con su 200 antes del cierre.

## Herramientas de línea de comandos: `flag` y Cobra

La segunda gran especialidad de Go son las **herramientas de línea de comandos** (*command-line interface*, CLI): programas que se corren desde una terminal. Las razones son las del [capítulo 9](https://aaramirez.github.io/go/09-herramientas.html): un binario único, que se copia a cualquier máquina; compilación cruzada, que genera el de cada sistema desde una sola; arranque instantáneo (no hay una máquina virtual que levantar). El verificador ya es una: `cmd/verificador`, con sus opciones `-lista`, `-plazo` y `-secuencial`, escrito con el paquete `flag` de la biblioteca estándar, sin ninguna dependencia.

`flag` alcanza mientras el programa hace **una cosa**. Cuando tiene verbos, como `git commit` o `kubectl get pods`, hace falta algo más: subcomandos, opciones propias de cada subcomando, ayuda para cada uno y autocompletado en la terminal. Para eso existe **Cobra** (`github.com/spf13/cobra`), la biblioteca de la comunidad más usada para esto: según su propio README la usan Kubernetes (`kubectl`), Hugo y la herramienta de GitHub (`gh`). Es una dependencia de terceros, se agrega con `go get`, y **no está en el proyecto del curso** (que usa solo la biblioteca estándar); aquí se ve solo su forma:

```
// Fragmento ilustrativo: Cobra no está en el proyecto del curso.
var plazo time.Duration

var raiz = &cobra.Command{Use: "verificador", Short: "Revisa los servicios de Tienda Ejemplo"}

var revisar = &cobra.Command{
	Use:   "revisar",
	Short: "Revisa todos los servicios a la vez",
	RunE: func(cmd *cobra.Command, args []string) error {
		return ejecutarRevision(cmd.Context(), plazo)
	},
}

func init() {
	revisar.Flags().DurationVar(&plazo, "plazo", 2*time.Second, "tiempo máximo")
	raiz.AddCommand(revisar)
}
```

Con ese esqueleto, `verificador revisar --plazo 500ms` hace lo que hoy hace `verificador -plazo 500ms`, y `verificador --help` y `verificador revisar --help` salen solas. Un subcomando nuevo (`verificador listar`) es un `cobra.Command` más.

*Diagrama: **Dos formas de armar una herramienta de línea de comandos.** A la izquierda, `flag`, de la biblioteca estándar: un solo comando con opciones planas, como `verificador -plazo 500ms -secuencial`; sin dependencias, la ayuda sale sola con `-h`; basta cuando el programa hace una sola cosa. A la derecha, Cobra, una biblioteca de terceros: un comando raíz con subcomandos y opciones en cada nivel, como `kubectl get pods -n tienda`; genera la ayuda de cada uno y el autocompletado; conviene cuando el programa tiene verbos.* ([ver el diagrama](https://aaramirez.github.io/go/10-donde-brilla.html#10-diagrama-3))

## Infraestructura: Docker, Kubernetes, Terraform y Prometheus están escritos en Go

Si miras los programas que mueven la infraestructura de las empresas modernas, aparece un patrón: **Docker**, **Kubernetes**, **Terraform** y **Prometheus** están escritos en Go. Primero, qué hace cada uno:

- **Docker** empaqueta un programa con lo que necesita y lo corre aislado, en un contenedor.
- **Kubernetes** reparte esos contenedores entre muchos servidores y los reinicia si fallan.
- **Terraform** describe en archivos la infraestructura (servidores, redes) y la crea o la cambia por ti.
- **Prometheus** recoge cada pocos segundos medidas de los servicios y avisa cuando algo se sale de lo normal.

Que los cuatro estén en Go no es una coincidencia, y tampoco quiere decir que Go sea «el mejor lenguaje»: es que estos programas comparten el problema para el que Go se diseñó.

- Son **servicios de red** que atienden miles de conexiones a la vez (goroutines y `net/http`).
- Se distribuyen como **un binario por componente** que se copia a servidores Linux de cualquier arquitectura (`go build`, compilación cruzada).
- Los escriben **equipos grandes y cambiantes**, y un lenguaje pequeño con un solo formato (`gofmt`) y pocas formas de hacer lo mismo facilita que un colaborador nuevo lea y cambie el código.

*Diagrama: **Cuatro proyectos de infraestructura y sus partes.** Docker: el cliente `docker`, el demonio `dockerd`, `containerd` y `runc`. Kubernetes: `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `kubelet`, `kube-proxy` y `kubectl`, con `etcd` como base de datos aparte. Terraform: el programa principal, que calcula el plan, y los proveedores, programas aparte con los que habla por gRPC. Prometheus: el servidor, `alertmanager`, los exportadores como `node_exporter` y una interfaz web en TypeScript incrustada en el binario. Los porcentajes son los de GitHub (11 de diciembre de 2026).* ([ver el diagrama](https://aaramirez.github.io/go/10-donde-brilla.html#10-diagrama-4))

Los números lo confirman, con un matiz importante. Según GitHub el 11 de diciembre de 2026, el repositorio de Kubernetes es 98,0 % Go, el de Moby (el demonio de Docker) 97,4 % y el de Terraform 99,7 %. El de Prometheus es 88,4 % Go y 9,5 % TypeScript: su interfaz web está escrita en TypeScript y se incrusta en el binario al compilar. `runc`, el programa que crea cada contenedor, es 67,9 % Go, porque usa también scripts de shell y un poco de C para tocar el núcleo de Linux. Y Grafana, que dibuja los tableros, es 47,7 % Go y 47,2 % TypeScript. Así que la lección no es «todo se escribe en Go»: es que **la parte de servicio y de herramienta** se escribe en Go, y lo demás (una interfaz web, una pieza que habla con el núcleo) usa lo que le conviene.

Estas herramientas tienen sus propios cursos: los contenedores y Kubernetes están en [DevOps, capítulos 4 y 5](https://aaramirez.github.io/devops/04-contenedores.html), y la observabilidad con Prometheus, en el [capítulo 9](https://aaramirez.github.io/devops/09-observabilidad.html). Aquí solo importa que **no son un truco**: un servicio como el que acabas de escribir es del mismo tipo que los que mueven una nube.

> **Laboratorio interactivo: Mapa de la infraestructura en Go: elige un proyecto conocido y mira sus partes y su lenguaje**
>
> Elige uno de seis proyectos y mira su repositorio con los lenguajes que lo componen. Después toca cada parte para ver qué hace y si está en Go o en otro lenguaje. Empieza con Kubernetes (todas sus piezas son Go) y compara con Prometheus y Grafana: ahí hay partes en otro lenguaje. Los porcentajes son los de GitHub del 11 de diciembre de 2026.
>
> La lista de partes sale de las carpetas y la documentación públicas de cada proyecto; puede cambiar con el tiempo. «Go» en una parte quiere decir que su código principal es Go.
>
> Se usa en la página: https://aaramirez.github.io/go/10-donde-brilla.html#10-lab-2

> **En la práctica.** La página de casos de uso de Go (`go.dev/solutions/use-cases`) agrupa para qué se usa el lenguaje en cuatro áreas: servicios de nube y de red, herramientas de línea de comandos, desarrollo web, y operaciones (DevOps e ingeniería de confiabilidad de sistemas, SRE, *Site Reliability Engineering*). Si en tu empresa hay un programa que hace de agente en cada servidor, un recolector de métricas, un cliente de una API (*Application Programming Interface*, la interfaz que un programa ofrece a otros) o un pequeño servicio que otros equipos consultan, es probable que esté escrito en Go. Y si algún día te piden revisar uno, ahora sabes qué buscar: el módulo, `cmd/` e `internal/`, el `Dockerfile` de varias etapas y un `main.go` corto.

## Los frameworks web (Gin, Echo) y la comparación con otros lenguajes

Este capítulo usó solo la biblioteca estándar, y es una elección que muchos equipos de Go hacen. Existen *frameworks* populares, como **Gin** y **Echo**, que añaden un enrutador más rico, validación de entradas y ayudantes para el JSON, y desde Go 1.22 la diferencia con `http.ServeMux` es menor que antes. La comparación entre ellos, y con los frameworks de otros lenguajes, está en [Backend y APIs, capítulo 8](https://aaramirez.github.io/backend/08-frameworks.html) y no se repite aquí.

## Cuándo no elegir Go

Un lenguaje bueno para algunas cosas es peor para otras, y decirlo con claridad es parte de conocerlo. Hay tres casos donde Go no es la elección natural.

**Interfaces gráficas.** Existen bibliotecas, como Fyne y Gio, que dibujan ventanas con Go, pero el ecosistema de interfaces de escritorio y móviles está en los lenguajes y las bibliotecas que cada plataforma trae (en la web, JavaScript y TypeScript). Prometheus y Grafana lo muestran: su interfaz es TypeScript.

**Ciencia de datos y aprendizaje automático.** Las bibliotecas que se usan a diario (tablas de datos, gráficas, modelos) viven en Python y en R, y Go tiene pocas piezas equivalentes. Lo habitual es entrenar en Python y, si hace falta, servir el modelo con un servicio en Go. Ese terreno está en [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/).

**Sistemas sin recolector de basura.** Go administra la memoria con un recolector de basura (explicado en [Compiladores, capítulo 13](https://aaramirez.github.io/compiladores/13-recoleccion-de-basura.html)), con pausas muy breves pero no inexistentes. Cuando hace falta control total de la memoria, latencias que no admiten ninguna pausa, o un programa que corre en un microcontrolador diminuto, se usa C, C++ o Rust (en preparación: [Rust](https://aaramirez.github.io/rust/temario.html) es el curso dueño de la memoria sin recolector). Existe TinyGo, una variante pensada para microcontroladores, pero es otra implementación con límites propios.

*Diagrama: **Cuándo elegir Go y cuándo otro lenguaje.** Un árbol de preguntas. Si el programa es un servicio de red, una herramienta de línea de comandos o infraestructura, Go brilla: concurrencia, un solo binario, compilación rápida y red en la biblioteca estándar. Si no, hay tres desvíos: ciencia de datos y aprendizaje automático (Python y R), memoria sin recolector (Rust) e interfaces gráficas de escritorio o móviles (la plataforma o la web).* ([ver el diagrama](https://aaramirez.github.io/go/10-donde-brilla.html#10-diagrama-5))

Hay un cuarto caso, más sutil: **un equipo que ya domina otro lenguaje** y un problema que ese lenguaje resuelve bien. Cambiar por moda cuesta más de lo que ahorra. Go ganó su lugar por servicios de red, concurrencia y despliegue simple; fuera de ese terreno, la pregunta es qué problema se resuelve mejor, y no qué lenguaje se prefiere.

## Prompts para generar un servicio en Go de producción

Hoy muchos programadores le piden a una herramienta de inteligencia artificial (IA, *artificial intelligence*) el primer borrador de un servicio. Con Go funciona bien porque el lenguaje es pequeño y su biblioteca estándar, estable; pero un borrador que compila no es un servicio listo para producción. La diferencia está en cinco cosas que el curso enseñó, y que un buen *prompt* debe pedir de forma explícita, porque si no, una herramienta de IA suele omitirlas:

1. **Errores con contexto**: cada error que sube se envuelve con `fmt.Errorf("…: %w", err)` y se compara con `errors.Is` y `errors.As` (capítulo 3), nunca se descarta con `_`.
2. **`context` en cada llamada que puede tardar**, con el plazo que nace de `r.Context()` (capítulo 7).
3. **Cierre ordenado** con `signal.NotifyContext` y `Shutdown` (este capítulo).
4. **Registros estructurados** con `log/slog`, un par clave-valor por dato, sin `fmt.Println`.
5. **Pruebas**: por tabla cuando hay varios casos, con `httptest` y sin depender de servicios ajenos (capítulo 8).

Este es un ejemplo de *prompt* que las pide todas (puedes adaptarlo). El servicio de este capítulo cumple las cuatro primeras en el código: envuelve los errores, no descarta ninguno (si `escribirJSON` no logra escribir la respuesta, lo registra con `slog`), usa `context`, cierra con orden y registra con `slog`. Sus pruebas son más sencillas que lo que pide el *prompt*: usan `httptest.NewServer` (un servidor real en un puerto libre de tu máquina, sin servicios ajenos) y, salvo la del plazo inválido, que recorre una lista de tres plazos, no son por tabla:

```
Escribe un servicio HTTP en Go 1.25 usando solo la biblioteca estándar.

Qué hace: GET /estado revisa varios servicios a la vez (una goroutine por
servicio, con sync.WaitGroup) y responde un JSON {"data": [...]} con el
nombre, el código HTTP, la duración en milisegundos y si respondió 200.

Requisitos de producción:
- Errores: envuelve cada error con fmt.Errorf y %w; no ignores ningún error.
- Context: cada llamada de red recibe un context con plazo, derivado de
  r.Context(); un parámetro ?plazo= opcional, validado, entre 1 ms y 10 s.
- http.Server con ReadHeaderTimeout; cierre ordenado con
  signal.NotifyContext y Server.Shutdown con un máximo de 5 segundos.
- Registros: log/slog con pares clave-valor; un registro por petición con
  método, ruta, estado y duración, en un middleware.
- Respuestas de error en JSON: {"error": {"codigo", "mensaje"}}.
- Pruebas: por tabla cuando haya varios casos, con httptest y sin depender
  de servicios externos; una prueba del cierre.
- Nada de dependencias externas ni variables globales mutables.
Dame primero la estructura de carpetas y después cada archivo.
```

Un prompt bueno no reemplaza la revisión. Lo que sale se trata como el código de una persona nueva en el equipo: se **compila**, se pasa por `gofmt -l .`, `go vet ./...` y `go test ./...` (y `-race`, del [capítulo 7](https://aaramirez.github.io/go/07-context-y-sincronizacion.html)), y se **verifica que cada función y cada opción exista** con `go doc`: las herramientas de IA a veces inventan un método que parece plausible. Y se pregunta de cada pieza lo que se preguntó en este curso: ¿qué pasa si el servicio de abajo se demora?, ¿qué pasa si llega una señal de parada a mitad de una petición?, ¿quién cancela esta goroutine?

## Lo que te llevas

**Elegir Go cuando el problema es red, concurrencia y despliegue simple.** El problema era que el verificador de Gonzalo respondiera a cualquiera, por la red y a cualquier hora, y ahora lo hace: un servicio con la biblioteca estándar (`net/http`, `encoding/json`, `log/slog`), un `context` con plazo en cada petición, cinco goroutines por consulta y un cierre ordenado que deja terminar lo que está en curso. Es el mismo tipo de programa que Docker, Kubernetes, Terraform y Prometheus: servicios de red concurrentes, entregados como binarios. Con `flag`, o con Cobra cuando hay subcomandos, se hacen herramientas de línea de comandos que se copian a cualquier máquina. Y Go no es la respuesta a todo: para una interfaz gráfica, para ciencia de datos o para memoria sin recolector, hay mejores elecciones. Lo que se aprendió en el curso (errores como valores, interfaces pequeñas, goroutines y canales, `context`, pruebas, un solo binario) sirve para decidir con criterio cuándo usarlo.

## Pruébate

### Pruébate

- **¿Qué tres paquetes de la biblioteca estándar bastan para un servicio JSON con registros?**
  Respuesta: `net/http` (servidor y enrutador), `encoding/json` (struct a JSON y al revés) y `log/slog` (registros estructurados). El servicio del capítulo no usa ninguna dependencia externa.
- **¿Qué diferencia hay entre el patrón `"/estado"` y `"GET /estado"` en `http.ServeMux`?**
  Respuesta: Desde Go 1.22, un patrón con método solo atiende ese método (los demás reciben 405 con la cabecera `Allow`); sin método, atiende cualquiera.
- **¿Por qué el servicio responde 200 aunque `envios` esté caído?**
  Respuesta: Porque el 200 dice que la revisión se hizo; el estado de cada servicio va en cada entrada de `data` (`ok`). Es una decisión de diseño: otra opción es responder 503 si alguno falla, para que un monitor lo vea solo con el código.
- **¿Qué hace el cierre ordenado y por qué importa?**
  Respuesta: Con `signal.NotifyContext` la señal de parada cancela un contexto, y `Server.Shutdown` deja de aceptar conexiones nuevas y espera (hasta un máximo) a que terminen las peticiones en curso. Evita cortar a medias lo que se estaba atendiendo, por ejemplo en un despliegue.
- **¿Para qué sirve un *middleware* de registro y cómo se escribe?**
  Respuesta: Es una función que recibe un manejador y devuelve otro que lo envuelve: llama al original y, al terminar, anota con `slog` el método, la ruta, el estado y la duración. Se escribe una vez y vale para todas las rutas.
- **¿Cuándo basta `flag` y cuándo conviene Cobra?**
  Respuesta: `flag` basta cuando el programa hace una sola cosa, con opciones planas. Cobra (una dependencia de terceros) conviene cuando hay subcomandos, con opciones y ayuda propias de cada uno, como `kubectl get pods`.
- **¿Por qué Docker, Kubernetes, Terraform y Prometheus están escritos en Go, y qué parte no?**
  Respuesta: Son servicios de red concurrentes que se distribuyen como binarios y los escriben equipos grandes; Go se diseñó para eso. No todo es Go: la interfaz web de Prometheus es TypeScript, y `runc` usa shell y algo de C.
- **Menciona tres casos en que no elegirías Go y qué usarías.**
  Respuesta: Interfaces gráficas (la plataforma o la web); ciencia de datos y aprendizaje automático (Python y R); memoria sin recolector de basura, como empotrados o latencias muy estrictas (Rust, C o C++).
- **¿Qué cinco cosas pedirías en un *prompt* para un servicio de producción en Go?**
  Respuesta: Errores envueltos con contexto, `context` con plazo en cada llamada, cierre ordenado, registros estructurados y pruebas (por tabla, con `httptest`). Y después revisar el resultado: compilarlo, `go vet`, `go test` y comprobar con `go doc` que lo que usa exista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Para qué sirven los `ReadTimeout`, `WriteTimeout` e `IdleTimeout` de `http.Server`, además de `ReadHeaderTimeout`, y qué riesgo evitan?
   Pista: busca «Go http server timeouts» y «Slowloris».
2. ¿Cómo se agregan métricas al servicio para que Prometheus las recoja, y qué es un endpoint `/metrics`?
   Pista: busca «prometheus client_golang instrumenting HTTP».
3. ¿Qué es OpenTelemetry y cómo se agrega una traza a cada petición?
   Pista: busca «OpenTelemetry Go instrumentation» y relaciona con el traceId de los errores de los cursos.
4. ¿Qué es gRPC y por qué se usa tanto entre servicios escritos en Go?
   Pista: busca «gRPC Go quickstart» y «Protocol Buffers».
5. ¿Qué cambia entre un servicio que reinicia el orquestador y un `Shutdown` bien hecho cuando hay muchas réplicas y balanceadores delante?
   Pista: busca «Kubernetes graceful shutdown preStop SIGTERM».
6. ¿Qué es la limitación de tasa (*rate limiting*) y cómo se pondría un límite de peticiones por segundo al servicio con `golang.org/x/time/rate`?
   Pista: busca «Go rate limiting middleware x/time/rate».

## Para saber más

### Para saber más

- [Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements) · el blog de Go explica los patrones con método y comodines de http.ServeMux, en inglés
- [Structured Logging with slog](https://go.dev/blog/slog) · la presentación de log/slog en el blog de Go, en inglés
- [Go use cases](https://go.dev/solutions/use-cases) · las áreas donde se usa Go según su sitio oficial, en inglés
- [Go at Google: Language Design in the Service of Software Engineering](https://go.dev/talks/2012/splash.article) · el artículo de Rob Pike sobre por qué Go es como es, en inglés
- [Cobra](https://github.com/spf13/cobra) · la biblioteca para subcomandos, con su guía de uso, en inglés
- [Package http](https://pkg.go.dev/net/http) · la documentación de net/http, en inglés
- [Graceful shutdown de un servidor HTTP](https://pkg.go.dev/net/http#Server.Shutdown) · la documentación de Server.Shutdown, en inglés
