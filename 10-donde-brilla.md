---
titulo: "Dónde brilla Go"
curso: "Go"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/go/10-donde-brilla.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
