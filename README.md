# 🚀 Building HTTP Servers in Go: A Boot.dev Journey 🚀

Welcome to the repository for my journey through [Boot.dev's "Learn HTTP Protocol (Golang)" course](https://www.boot.dev/courses/learn-http-protocol-golang)! This project serves as a hands-on learning environment where I'll be implementing and exploring the core concepts of the HTTP protocol using the Go programming language.

## 🌟 About This Project

This repository documents my progress and practical implementations as I delve into:
*   Understanding the **fundamentals of networking with raw TCP**.
*   Building up to the **HTTP protocol** from the ground up.
*   Implementing various **HTTP methods, headers, and status codes**.
*   Handling **requests, responses, and routing** effectively.
*   Exploring best practices for **web development with Go**.

Whether you're following the Boot.dev course yourself, looking to learn about HTTP in Go, or just curious, feel free to explore the code and concepts presented here!

## 🛠️ Getting Started

This project is set up with **DevContainers** to provide a consistent and isolated development environment, ensuring you have all the necessary tools (Go, etc.) without polluting your local machine.

### Prerequisites
*   **Docker:** Ensure Docker Desktop (or equivalent) is installed and running on your system.
*   **VS Code:** Visual Studio Code is recommended for the best DevContainer experience.
*   **Remote - Containers Extension:** Install the official `ms-vscode-remote.remote-containers` extension in VS Code.

### Setup
1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/rsorage/golang-http-protocol.git
    cd golang-http-protocol
    ```

2.  **Open in VS Code:**
    Open this project folder in VS Code.

3.  **Reopen in Container:**
    VS Code will prompt you to "Reopen in Container". Click this button. If you don't see the prompt, open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) and select "Remote-Containers: Reopen in Container".

4.  **Wait for Build:**
    The DevContainer will now build and start. This might take a few minutes the first time, as it downloads necessary images and sets up the Go environment.

### Running the Application

Once the DevContainer is ready, you can run the Go application directly within the integrated terminal:

```bash
# Run the application directly (useful for quick testing)
go run ./cmd/tcplistener/
```

The server will start a raw TCP listener on port `42069`. When it receives data, it will print the content line-by-line to its own console.

### Testing the TCP Server with `netcat`

Since this is a raw TCP server and not an HTTP server, you can't test it with a web browser. Instead, you can use a command-line tool like `netcat` (`nc`) to send data to it.

Open a **new terminal** (do not close the one where the server is running) and use one of the following commands:

```bash
# Send a single line of text
printf "Do you have what it takes to be an engineer at TheStartup?" | nc -w 1 127.0.0.1 42069

# Send the contents of a file
# First, create a sample file:
echo "Hello from line 1" > somefile.txt
echo "Hello from line 2" >> somefile.txt
# Now, send it:
cat somefile.txt | nc -w 1 127.0.0.1 42069
```
**Expected Output:** In the terminal where your Go application is running, you will see the text you sent printed to the screen.


## 📚 Course Progress & Key Learnings

This section will be updated as I progress through the Boot.dev course. Each major concept or project milestone will be highlighted here.

### Module 1: Raw TCP and Basic Networking
*   **Go's `net` package:** Using `net.Listen` to create a TCP server.
*   **Accepting Connections:** Understanding the `listener.Accept()` loop to handle incoming client connections.
*   **Reading from a Connection:** Working with the `io.Reader` interface (`net.Conn`) to process raw data streams.
*   **Concurrency with Goroutines:** Using a goroutine to read data from a connection without blocking the main loop.
*   **Channels:** Communicating data (lines of text) between goroutines.

*(More modules will be added as I advance in the course!)*

## 💡 Go for Developers (Coming from Java/Python/JS)

For those new to Go, here are some quick comparisons to languages you might be familiar with.

### Project Structure
*   `go.mod` - Analogous to `package.json` (Node.js), `requirements.txt` (Python), or `pom.xml` (Java). It defines your module path and manages dependencies.
*   `main.go` - The entry point for executable programs. It **must** be in `package main` and contain a `main()` function.

### Key Differences & Go Idioms

**Packages vs. Imports:**
*   Go organizes code into `packages` (similar to Java packages or Python modules).
*   Import paths are based on your module name (`go.mod`) plus the directory structure.
*   No traditional classes, but `structs` allow you to define custom types, and you can attach `methods` to these types.

**Error Handling:**
*   **No exceptions!** Errors are values returned by functions, conventionally as the last return value.
*   The common pattern: `result, err := someFunction()`
*   **Always check errors:** `if err != nil { /* handle the error */ }` – this explicit handling promotes robust code.

**Type System:**
*   **Statically Typed:** Like Java or TypeScript, types are checked at compile time.
*   **Type Inference:** The `:=` (short declaration) operator infers the type of a variable (similar to `var` in modern JS, or `auto` in C++ / modern Java).
    *   Explicit: `var name string = "Alice"`
    *   Short Declaration: `name := "Alice"`
*   Go prioritizes clarity; explicit types are common.

**Concurrency:**
*   **Goroutines:** Go's lightweight, independently executing functions (often called "green threads"). Start one with `go functionName()`.
*   **Channels:** Type-safe conduits for communication and synchronization between goroutines. Go's approach to concurrency is designed to be much simpler and safer than traditional threads and locks.

### Module Name Configuration

Remember to update the `module` name in your `go.mod` file to reflect your actual GitHub repository path (or wherever your module will live):

```go
// go.mod
module github.com/rsorage/golang-http-protocol
```

## 🌐 Resources & Further Learning

*   **Boot.dev Course:** [Learn HTTP Protocol (Golang)](https://www.boot.dev/courses/learn-http-protocol-golang) - The primary resource for this project.
*   **The Go Tour:** [https://go.dev/tour/](https://go.dev/tour/) - An interactive introduction to Go.
*   **Effective Go:** [https://go.dev/doc/effective_go](https://go.dev/doc/effective_go) - Guidelines for writing clear, idiomatic Go.
*   **Go by Example:** [https://gobyexample.com/](https://gobyexample.com/) - Practical, concise Go code examples.
*   **Go Standard Library Documentation:** [https://pkg.go.dev/std](https://pkg.go.dev/std) - In-depth documentation for all standard packages.

---

Happy coding! If you have any questions or feedback, feel free to open an issue or connect with me.
