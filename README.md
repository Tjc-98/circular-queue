# circular-queue

A FIFO double linked circular queue implementation in Java.

---

## About

Written in Java, this project implements a generic circular queue backed by a doubly linked circular list. It supports enqueue and dequeue operations and prints the queue state after every operation. An error message is shown when attempting to dequeue from an empty queue.

## Usage

Run the program to execute the built-in test cases. The output shows the queue state after each operation in the format `[x],[y],[z]`.

## Getting Started

### Prerequisites

- Java 21 or later
- Maven

### Building

**Unix / Windows**
```
mvn compile
```

### Running

**Unix / Windows**
```
mvn exec:java -Dexec.mainClass="Main"
```

---

MIT License - see [LICENSE](LICENSE)
