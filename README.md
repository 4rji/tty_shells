# TTY Shells

TTY Shells is a collection of five standalone Go programs that connect a Unix terminal to a TCP stream. Four start Bash inside a pseudoterminal (PTY), which lets Bash and its child processes interact with a terminal. The fifth, `ttyrecibe`, forwards keystrokes and displays the output of a single incoming connection.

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

## Programs

| Program | Connection | Behavior |
| --- | --- | --- |
| `bind` | Inbound | Starts a separate Bash PTY for each accepted connection. Multiple sessions can run concurrently. |
| `rev` | Outbound | Connects once to a destination supplied on the command line, then forwards data between the connection and a Bash PTY. |
| `rev2` | Outbound | Has the same implementation as `rev` apart from whitespace. |
| `tty` | Outbound | Uses a destination fixed in the source. A failed connection ends the program silently. |
| `ttyrecibe` | Inbound | Accepts one connection, switches the local terminal to raw mode, and relays standard input and output. It exits when the incoming stream ends. |

The listeners bind to wildcard addresses. Traffic, including keystrokes and command output, travels in plaintext. Neither side authenticates its peer. A shell runs with the operating-system privileges of the process that starts Bash.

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

## Terminal behavior

During a `ttyrecibe` session, Ctrl+C and Ctrl+\ travel through the TCP stream as control characters. The remote terminal determines how they affect its foreground process. Typing `exit` at the Bash prompt ends the shell. The TCP connection can remain open afterward because the shell-side relay can still be waiting for network input.

The receiver attempts to restore the local terminal settings on normal return. If an abrupt termination leaves keystrokes invisible or line editing disabled, type `stty sane` in the affected terminal and press Ctrl+J. The programs relay terminal data but do not synchronize window dimensions, so full-screen applications can use an incorrect row or column count after a resize.
