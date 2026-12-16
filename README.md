# Nexus Server 🚀

A lightweight HTTP/1.1 web server built from scratch in **C++20** with zero external dependencies, as a hands-on systems programming project. It later became the HTTP layer of my [C++ vector database engine](https://github.com/orelshushan556-stack/Vector_Database_Engine). The architecture leverages POSIX Sockets for networking, a fully integrated multi-threaded `WorkerThreadPool` for concurrent execution, and a hardened static file serving engine.

> 📄 **Technical Architecture & Benchmarking Whitepaper:**  
> For an exhaustive, deep-dive breakdown of socket lifecycles, RAII concurrency models, and load-test benchmarks, read the complete whitepaper:  
> **[English Version (21 Pages, PDF)](./docs/Nexus_Server_Architecture_Whitepaper_EN.pdf)** | **[Hebrew Version (23 Pages, PDF)](./docs/Nexus_Server_Architecture_Whitepaper_HE.pdf)**

---

## Demo / Preview 🎬
Here is a live demonstration of the frontend (MNIST application) running smoothly on the custom C++20 server backend:

![Nexus Server Demo](assets/test1.gif)

---

## Features
* **Core Network Engine**: `HttpServer` utilizing POSIX Sockets, `SO_REUSEADDR` optimization, and cross-platform socket handling (`_WIN32`/POSIX).
* **Concurrency Engine**: Multi-threaded `WorkerThreadPool` protecting the task queue via `std::mutex`, `std::condition_variable`, and RAII locking with safe graceful shutdown.
* **Protocol & Parsing**: A minimal HTTP/1.1 request parser for the request line and headers (`HttpRequestParser`) and response serialization (`HttpResponse`). One request per connection; the connection is closed after the response.
* **Routing & Static Delivery**: Declarative `Router` with automatic root-to-index mapping (`/` -> `/index.html`) and `StaticFileHandler` featuring absolute path isolation, strict MIME-type mapping, and optimized binary file reading (`std::ios::ate`).
* **Security**: Hardened **Path Traversal mitigation** using `std::filesystem::relative` to completely prevent directory traversal attacks (blocking `..` and absolute paths).
* **Load Testing**: Load-tested with **Grafana k6** (see [Performance Benchmarks](#performance-benchmarks-k6-load-testing)).

---

## Architecture & Engineering Core Concepts

### 1. Networking & POSIX Sockets
* **File Descriptors (fd)**: Treats network connections as standard I/O channels allowing uniform read/write operations across OS abstractions.
* **TCP Server Lifecycle**: Executes `socket()`, configures `setsockopt` with `SO_REUSEADDR` to bypass `TIME_WAIT` constraints, binds the port (`bind()`), queues connections (`listen()`), and accepts clients (`accept()`).
* **Socket Separation**: Strict separation between the dedicated listening descriptor (`server_fd_`) and dynamic client connection descriptors (`client_fd`) to ensure thread-safe I/O isolation.

### 2. HTTP/1.1 Protocol Under the Hood
* **Message Framing**: Follows the basic HTTP/1.1 message layout from RFC 9112: a request line, then header lines ending in CRLF (`\r\n`), then the body.
* **Stream Deserialization**: Reads up to 4 KB from the socket into a fixed, null-terminated buffer and parses it with `std::istringstream` into a structured request object.
* **Not yet supported**: keep-alive connections, chunked transfer encoding, and requests larger than one 4 KB read.
* **Content Management**: Strict MIME type classification with fallback to `application/octet-stream` and explicit `Content-Length` accounting.

### 3. Concurrency & Multithreading
* **Fixed Thread Pool Model**: Pre-allocates a deterministic pool of worker threads, avoiding the memory starvation and context-switching tax of Thread-per-Client designs.
* **RAII Synchronization**: Guards shared task queues via `std::mutex` and `std::unique_lock`, paired with `std::condition_variable` for efficient sleeping and signaling (`cv_.notify_one()`).
* **Spurious Wakeup & Race Protection**: Employs predicate lambdas to protect against spurious wakeups and maintains atomic state visibility during termination.
* **Graceful Shutdown**: Coordinates a synchronized exit sequence, releasing blocked workers and joining threads cleanly to prevent `std::terminate` or abrupt connection cuts.

### 4. Security & Static Serving
* **Path Traversal Mitigation**: Validates resolved paths against the base directory using `std::filesystem::relative` and explicit checks for directory escape patterns (`..`), guaranteeing isolation within `public/`.
* **Binary-Safe I/O**: Reads static assets in binary mode (`std::ios::binary` and `std::ios::ate`) to prevent platform-specific line-ending translations from corrupting images, scripts, or WASM binaries.

---

## Performance Benchmarks (k6 Load Testing)

Run locally with [`load-test.js`](./load-test.js): k6 ramps from 0 to 50 virtual users (30 s), from 50 to 100 (1 min) and back to 0 (30 s). Each virtual user requests `/` and then waits 0.1 s before the next request.

| Metric | Result |
| :--- | :--- |
| **Total Requests** | **62,737** |
| **Success Rate** | **100%** (every request returned 200) |
| **Throughput** | **~522 requests/sec** |
| **Average Latency** | **6.86 ms** |
| **Median Latency** | **5.29 ms** |
| **p(95) Latency** | **17.24 ms** |

The throughput is set by the test script rather than by the server: with the 0.1 s wait, the virtual users can send only about this many requests per second, and the server answered all of them. A run without the wait would measure the server's maximum throughput.

---

## How to Build & Run

```bash
# 1. Build project
mkdir -p build && cd build
cmake ..
cmake --build .

# 2. Run the Web Server
./nexus_server

# 3. Run Test Suites
./test_server_basic
./test_static_files