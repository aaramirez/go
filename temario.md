---
titulo: "Tabla de contenido"
curso: "Go"
url: https://aaramirez.github.io/go/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
