# TTY Shells

TTY Shells is a collection of five standalone Go programs that connect a Unix terminal to a TCP stream. Four start Bash inside a pseudoterminal (PTY), which lets Bash and its child processes interact with a terminal. The fifth, `ttyrecibe`, forwards keystrokes and displays the output of a single incoming connection.

## Programs

| Program | Connection | Behavior |
| --- | --- | --- |
| `bind` | Inbound | Starts a separate Bash PTY for each accepted connection. Multiple sessions can run concurrently. |
| `rev` | Outbound | Connects once to a destination supplied on the command line, then forwards data between the connection and a Bash PTY. |
| `rev2` | Outbound | Has the same implementation as `rev` apart from whitespace. |
| `tty` | Outbound | Uses a destination fixed in the source. A failed connection ends the program silently. |
| `ttyrecibe` | Inbound | Accepts one connection, switches the local terminal to raw mode, and relays standard input and output. It exits when the incoming stream ends. |

## Quick start

Open two terminals on the same Mac or Linux machine. You need Go 1.24.1 or newer and Bash. The receiver listens on all network interfaces on TCP port 1234, so use an isolated machine for this example.

**1. Start the receiver in Terminal 1.** Run this command from the repository root.

```sh
go run ttyrecibe.go
```

Leave it running. A blank terminal is expected while it waits for the first connection.

**2. Send a message from Terminal 2.** Run this command from any directory.

```sh
bash -c 'printf "Hello from Terminal 2\r\n" > /dev/tcp/127.0.0.1/1234'
```

**3. Look at Terminal 1.** It prints the following line.

```text
Hello from Terminal 2
```

Both terminals return to their prompts. The sender closes its connection after writing the line, and the receiver exits when it reaches the end of the stream. To repeat, start the receiver again before sending another message.

If Terminal 2 reports `Connection refused`, check Terminal 1. If the Go command returned to the prompt immediately, another process may already be using port 1234.

## Working with the source

The module declares Go 1.24.1. Each source file defines its own `main` function, so package-wide builds encounter duplicate entry points. The shell programs depend on a Unix PTY and `/bin/bash`. The receiver expects its standard input to be an interactive terminal.

From the repository root, check all five programs individually with the Go toolchain. This performs static analysis without starting a shell or opening a socket.

```sh
(
    for source in *.go; do
        go vet "$source" || exit 1
    done
)
```

## Security

The listeners bind to wildcard addresses. Traffic, including keystrokes and command output, travels in plaintext. Neither side authenticates its peer. A shell runs with the operating-system privileges of the process that starts Bash. These are bind and reverse shells: use them only on machines and networks you own or are explicitly authorized to test.

## Terminal behavior

During a `ttyrecibe` session, Ctrl+C and Ctrl+\ travel through the TCP stream as control characters. The remote terminal determines how they affect its foreground process. Typing `exit` at the Bash prompt ends the shell. The TCP connection can remain open afterward because the shell-side relay can still be waiting for network input.

The receiver attempts to restore the local terminal settings on normal return. If an abrupt termination leaves keystrokes invisible or line editing disabled, type `stty sane` in the affected terminal and press Ctrl+J. The programs relay terminal data but do not synchronize window dimensions, so full-screen applications can use an incorrect row or column count after a resize.

---

# TTY Shells (Español)

TTY Shells es una colección de cinco programas Go independientes que conectan una terminal Unix a un flujo TCP. Cuatro arrancan Bash dentro de una pseudoterminal (PTY), lo que permite que Bash y sus procesos hijos interactúen con una terminal. El quinto, `ttyrecibe`, reenvía las teclas y muestra la salida de una única conexión entrante.

## Programas

| Programa | Conexión | Comportamiento |
| --- | --- | --- |
| `bind` | Entrante | Arranca una Bash PTY separada por cada conexión aceptada. Varias sesiones a la vez. |
| `rev` | Saliente | Conecta una vez a un destino pasado por línea de comandos, luego reenvía datos entre la conexión y una Bash PTY. |
| `rev2` | Saliente | Misma implementación que `rev` salvo por los espacios en blanco. |
| `tty` | Saliente | Usa un destino fijo en el código fuente. Una conexión fallida termina el programa sin avisar. |
| `ttyrecibe` | Entrante | Acepta una conexión, pone la terminal local en modo raw y transmite la entrada y salida estándar. Termina cuando el flujo entrante acaba. |

## Inicio rápido

Abre dos terminales en la misma máquina Mac o Linux. Necesitas Go 1.24.1 o más nuevo y Bash. El receptor escucha en todas las interfaces de red en el puerto TCP 1234, así que usa una máquina aislada para este ejemplo.

**1. Arranca el receptor en la Terminal 1.** Ejecuta este comando desde la raíz del repositorio.

```sh
go run ttyrecibe.go
```

Déjalo corriendo. Es normal ver la terminal en blanco mientras espera la primera conexión.

**2. Envía un mensaje desde la Terminal 2.** Ejecuta este comando desde cualquier directorio.

```sh
bash -c 'printf "Hola desde la Terminal 2\r\n" > /dev/tcp/127.0.0.1/1234'
```

**3. Mira la Terminal 1.** Imprime la siguiente línea.

```text
Hola desde la Terminal 2
```

Ambas terminales vuelven a su prompt. El emisor cierra su conexión tras escribir la línea, y el receptor termina cuando llega al final del flujo. Para repetir, arranca el receptor de nuevo antes de enviar otro mensaje.

Si la Terminal 2 informa `Connection refused`, revisa la Terminal 1. Si el comando de Go volvió al prompt de inmediato, otro proceso puede estar usando ya el puerto 1234.

## Trabajar con el código fuente

El módulo declara Go 1.24.1. Cada archivo fuente define su propia función `main`, así que las compilaciones de todo el paquete encuentran puntos de entrada duplicados. Los programas de shell dependen de una PTY Unix y de `/bin/bash`. El receptor espera que su entrada estándar sea una terminal interactiva.

Desde la raíz del repositorio, verifica los cinco programas uno por uno con las herramientas de Go. Esto hace análisis estático sin arrancar un shell ni abrir un socket.

```sh
(
    for source in *.go; do
        go vet "$source" || exit 1
    done
)
```

## Seguridad

Los listeners se enlazan a direcciones comodín. El tráfico, incluidas las teclas y la salida de comandos, viaja en texto plano. Ninguna parte autentica a su par. Un shell corre con los privilegios del sistema operativo del proceso que arranca Bash. Son bind y reverse shells: úsalos solo en máquinas y redes que poseas o que tengas autorización explícita para probar.

## Comportamiento de la terminal

Durante una sesión de `ttyrecibe`, Ctrl+C y Ctrl+\ viajan por el flujo TCP como caracteres de control. La terminal remota decide cómo afectan a su proceso en primer plano. Escribir `exit` en el prompt de Bash termina el shell. La conexión TCP puede quedar abierta después porque el relay del lado del shell puede seguir esperando entrada de red.

El receptor intenta restaurar la configuración de la terminal local al volver normalmente. Si una terminación abrupta deja las teclas invisibles o la edición de línea deshabilitada, escribe `stty sane` en la terminal afectada y pulsa Ctrl+J. Los programas transmiten datos de terminal pero no sincronizan las dimensiones de la ventana, así que las aplicaciones de pantalla completa pueden usar un número incorrecto de filas o columnas tras un cambio de tamaño.
