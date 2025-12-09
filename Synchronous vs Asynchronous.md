# Synchronous vs Asynchronous

## Synchronous
- Caller sends a request and blocks
- Caller cannot execute other tasks until a response is received
- Caller and receiver are tightly coupled

### Example of OS Synchronous I/O
- Program asks the OS to read from disk
- Program main thread is taken off of the CPU
- Read completes, program can resume execution

## Asynchronous
- Caller sends a request and continues executing other tasks
- Caller either:
    - Checks if the response is ready (epoll)
    - Receiver calls back when it's done (io_uring)
    - Spins up a new thread that blocks
- Caller and receiver are loosely coupled