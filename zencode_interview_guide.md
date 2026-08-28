# Zencode: Interview Preparation & Q&A Guide

This guide is designed to prepare you for an Application Engineer interview. It provides a structured 60-second project pitch, rapid-fire revision concepts, and deep-dive technical questions with answers tailored to the codebase.

---

## 1. The 60-Second Interview Pitch

> "Zencode is a MERN-stack Online Judge and compiler platform that evaluates user code against test cases in real-time. The core system decouples the frontend client, database backend, and code execution engine. Users write code inside an interactive Monaco Editor workspace, which compiles and executes within an isolated compiler service.
>
> To support scalable execution and security, I containerized the compiler engine using Docker and deployed it onto an AWS EC2 instance using images stored in Amazon ECR. The most challenging aspect of this project was balancing system execution safety with performance, handling language-specific compilation steps, and managing code compilation overhead under high resource limits."

---

## 2. Rapid-Fire Concepts Revision Sheet

| Concept | Codebase Reality & Interview Definition |
| :--- | :--- |
| **MERN** | MongoDB (Data Persistence) + Express (API Routing) + React (Frontend UI) + Node.js (Runtime). |
| **child_process** | Node.js native module used by the compiler to run execution commands (`spawn`/`exec`) in separate OS processes. |
| **Docker Image vs Container** | The **Image** is the read-only blueprint containing GCC, Python, and Node; the **Container** is the running isolated process instance. |
| **Amazon ECR** | Elastic Container Registry. A private registry used to store and pull the compiler service's Docker images. |
| **Amazon EC2** | Elastic Compute Cloud. The host virtual machine instance running the compiler server container. |
| **JWT** | Stateless auth token stored in client `localStorage` and sent via `Authorization: Bearer` headers. |
| **N+1 Query Issue** | Performance bug where code executes nested database queries inside a loop (seen in the Leaderboard page). |
| **Harness Code** | Driver/wrapper script code that imports and executes user-submitted solution functions against inputs. |

---

## 3. High-Probability Technical Interview Questions

### Q1. How does your system isolate untrusted user code?
**Answer**:
* "We isolate execution at two levels: container isolation and host-level resource constraints.
* The execution runtime is packaged in a Docker container, keeping untrusted execution away from the host OS system files.
* At the process level, we use a custom utility ([resource-limits.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/utils/resource-limits.js)) that tracks execution time (terminating processes using `SIGKILL` if they exceed 5 seconds) and tracks memory limits."

### Q2. How is your AWS ECR and EC2 deployment pipeline structured?
**Answer**:
* "I build the compiler service Docker image locally, containing all compilation runtimes (g++, Python, Node).
* The image is pushed to an Amazon ECR private repository.
* On the AWS EC2 instance, I pull the image from ECR and run the container, exposing the Express application on port `8000`.
* A Security Group controls access, allowing only authorized traffic to call the compiler service endpoints."

### Q3. If asked: "What is the biggest security vulnerability in your current code?", how would you respond?
**Answer**:
* "The biggest issue is **Client-Driven Evaluation**. Currently, the React frontend is responsible for requesting individual test-case execution, validating output correctness client-side, and posting the final verdict (`'Accepted'`) to the database.
* This exposes the system to unauthorized verdict manipulation, since a user could bypass the sandbox entirely and send a forged HTTP POST request directly to the backend.
* **The fix**: I would move the evaluation loop to the server backend. The client should only submit code, and the backend should securely pull test cases, query the compiler, verify results, and save the verdict."

### Q4. Explain the difference between `child_process.exec` and `child_process.spawn`. Which one is used where?
**Answer**:
* "`exec` runs a command inside a shell and buffers the entire stdout/stderr output in memory before returning. It is useful for short, simple tasks like compiling source files (`g++ file.cpp`).
* `spawn` launches a new process, streaming stdin/stdout/stderr via streams without buffering everything in memory. It is better for running user binaries with custom test inputs where we pipe input directly and monitor CPU/memory usage dynamically."

### Q5. How does Nodemailer authenticate with Gmail in your project?
**Answer**:
* "It is designed with two options: OAuth2 and App Passwords.
* In production, it uses OAuth2 with `google-auth-library` to exchange a client ID, secret, and refresh token for a short-lived access token. This avoids hardcoding passwords.
* In development, it can fall back to using standard GMail App Passwords over SMTP (port 465)."

### Q6. How would you solve the scalability bottleneck of synchronous code execution?
**Answer**:
* "Currently, code execution is synchronous and HTTP-driven. A burst of submissions (thundering herd) will exhaust the Express request thread pool.
* To scale, I would introduce an asynchronous queue using Redis and a library like BullMQ. The backend would put a job on the queue and return a `Submission ID` immediately. 
* Separate worker processes would consume jobs from the queue asynchronously, execute the sandboxed code, write results to the database, and notify the client using WebSockets or long polling."
