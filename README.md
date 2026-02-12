# High-Performance Multithreaded Server in Java

A lightweight, multithreaded TCP server implementation capable of handling concurrent client connections using a high-performance Thread Pool architecture.

##  Features
- **Thread Pool Architecture:** Utilizes `java.util.concurrent.ExecutorService` to manage a fixed pool of worker threads, preventing resource exhaustion under load.
- **Concurrency:** Handles multiple client connections simultaneously without blocking the main server thread.
- **Scalability:** Decouples connection acceptance from request processing.

##  Technology Stack
- **Language:** Java (Core Networking & Concurrency APIs)
- **Testing:** Apache JMeter (TCP Sampler)
- **Architecture:** Client-Server Model

##  Performance & Load Testing
The server was stress-tested using **Apache JMeter** to verify thread safety and throughput.

**Test Configuration:**
- **Protocol:** TCP
- **Virtual Users:** 600,000 (Concurrent)
- **Ramp-up Period:** 60 seconds
- **Port:** 8010

**Results:**
The ThreadPool-based TCP server demonstrates significantly better performance, reducing average latency (103 ms → 60 ms) while increasing throughput (~164k/min → ~201k/min). Overall, ThreadPool improves scalability and efficiency compared to the multithreaded model, despite similar variability.


![Load Test Proof ThreadPool](assets/jmeter_results-threadpool.jpg)
![Load Test Proof MultiThreaded](assets/jmeter_results-multithreaded.jpg)


##  How to Run

### 1. Start the Server
Compile and run the server. It will listen on port `8010`.
```bash
javac src/Server.java
java -cp src Server
```
### 2. Run the Client
You can run the included single-threaded client for a quick check:
```bash
javac src/Client.java
java -cp src Client
```

### 3. Load Test with JMeter
1. Open load_tests/Thread Group.jmx in Apache JMeter.
2. Run the test plan.
3. Observe results in the "Graph Results" listener.