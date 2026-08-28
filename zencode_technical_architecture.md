# Zencode: Technical Architecture & System Design Document

This document outlines the system architecture, code execution design, data models, and deployment configurations of the Zencode Online Judge platform. It details the actual implementation within the codebase alongside the AWS EC2/ECR deployment topology.

---

## 1. Core System Architecture

Zencode is architected as a decoupled multi-service system comprising a React frontend, an Express/Node.js API gateway backend, and a dedicated code execution compiler service.

```mermaid
graph TD
    User([User Browser]) <-->|HTTP / JSON| FE[React Frontend]
    FE <-->|API Calls / JWT| BE[Node.js Backend]
    BE <-->|Mongoose ODM| DB[(MongoDB Atlas)]
    FE -->|Direct Exec HTTP POST /compiler| Comp[Compiler Service]
    Comp -->|Disk/Virtual Write| FS[(Local Filesystem /tmp)]
    Comp -->|Spawn Compiler/Interpreter| Proc[Isolated Child Process]
```

### Component Roles & Services
1. **React Frontend**: Manages client interaction, code editing state (via Monaco Editor), and coordinates multi-step test-case execution.
2. **Node.js Backend**: Exposes endpoints for managing problems, users, profiles, and saving final execution results.
3. **Compiler Service**: Exposes single-responsibility endpoints (`/compiler` and `/ai-review`) to execute code against specific inputs and generate AI code analysis.

---

## 2. Code Execution & Sandboxing Pipeline

Code compilation and execution take place inside the dedicated `/compiler` service.

### 2.1 File Generation Cycle ([generateFile.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/generateFile.js))
* **Serverless Mode**: If the service detects serverless indicators (e.g. `VERCEL`, `AWS_LAMBDA_FUNCTION_NAME`), it uses in-memory/virtual files mapping to `/tmp` paths to bypass persistent disk dependencies.
* **Docker/EC2 Host Mode**: Generates a standard filesystem write under `compiler/codes/` using a unique UUID format: `codes/<uuid>.<extension>`.

### 2.2 Compilation & Execution Process per Language (`/compiler/runners/*`)
When a compilation request hits the `/compiler` endpoint, the following sequences are executed based on the target language:

* **C++** ([execute-cpp.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/runners/execute-cpp.js)):
  1. Checks for compiler availability (`g++` or `clang++`).
  2. Compiles: `g++ "<filePath>" -o "<outputPath>/<uuid>.out"`
  3. Spawns compiled binary using the resource limits wrapper.
  4. Cleans up source and binary files from disk in a `finally` block.
* **Python** ([execute-python.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/runners/execute-python.js)):
  1. Writes code to a temporary file.
  2. Directly spawns the interpreter: `python3 <tmpFilePath>` with stdin piped dynamically.
  3. Deletes temporary file.
* **JavaScript** ([execute-javascript.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/runners/execute-javascript.js)):
  1. Directly runs node process on the source file.

### 2.3 Resource Throttling and Monitoring ([resource-limits.js](file:///c:/Users/navne/CSE/DEV/MAJOR%20PROJECTS/Zencode/compiler/utils/resource-limits.js))
* **Time Limiter**: Implemented using a Node `setTimeout` set to **5000ms**. If execution exceeds this, it issues a `SIGKILL` signals to the child process and returns a `TIME_LIMIT_EXCEEDED` error status.
* **Memory Limiter (Critique & Bug)**:
  ```javascript
  // Line 65: compiler/utils/resource-limits.js
  memoryCheckInterval = setInterval(() => {
    const memoryUsage = process.memoryUsage();
    const processMemory = memoryUsage.rss;
  ```
  > [!WARNING]
  > **Sandbox Limitation**: The memory monitoring check queries `process.memoryUsage()`, which retrieves the memory footprint of the host compiler's Node server instead of the spawned execution child process. Thus, rogue student submissions utilizing high memory will bypass execution termination, while a high-load compiler service may trigger false-positive terminations.

---

## 3. Database Design & Mongoose Schemas

All schemas are housed in `/backend/models/*` and map directly to MongoDB collections:

```mermaid
erDiagram
    USER {
        ObjectId id PK
        String email UK
        String username UK
        String password
        Boolean emailVerified
        ObjectIdArray solvedProblems FK
    }
    PROBLEM {
        ObjectId id PK
        String name
        String statement
        String code
        String difficulty
    }
    PROBLEM_DETAILS {
        ObjectId id PK
        ObjectId problemId FK
        StringArray tags
        Object boilerplate
        Object harness
    }
    SUBMISSION {
        ObjectId id PK
        ObjectId problem FK
        ObjectId user FK
        String verdict
        String language
        String code
    }
    TEST_CASE {
        ObjectId id PK
        ObjectId problem FK
        String input
        String output
    }

    USER ||--o{ PROBLEM : "solvedProblems"
    PROBLEM_DETAILS ||--|| PROBLEM : "problemId"
    SUBMISSION ||--|| PROBLEM : "problem"
    SUBMISSION ||--|| USER : "user"
    TEST_CASE }|--|| PROBLEM : "problem"
```

1. **User Schema**: Handles identity, verification state, social linkages, and lists of solved problem IDs. Includes a pre-save hook to hash passwords using `bcrypt`.
2. **Problem Schema**: Exposes high-level metadata (difficulty, name, statement).
3. **ProblemDetails Schema**: Holds configuration parameters such as language-specific code wrappers (`harness`) and initial editor states (`boilerplate`).
4. **Submission Schema**: Stores historical records of code runs, referencing the user and problem.
5. **TestCase Schema**: Links input and output verification payloads to a target problem.

---

## 4. AWS ECR, EC2, and Docker Deployments

For high-load production and remote execution stability, the compiler engine is packaged and deployed onto AWS using Docker.

```mermaid
graph LR
    Dev[Developer Environment] -->|1. Docker Build| Img[Compiler Image]
    Img -->|2. Docker Push| ECR(AWS ECR)
    EC2(AWS EC2 Instance) -->|3. Docker Pull| ECR
    EC2 -->|4. Docker Run| Cont[Running Docker Container on Port 8000]
    FE[Vite Frontend] -->|5. HTTP POST /compiler| EC2
```

### 4.1 Containerization (Docker)
The compiler engine uses a lightweight base image featuring GCC/G++, Python, JDK, and Node.js.
* It isolates untrusted execution from the virtual machine host's core libraries.
* Guarantees that compilation and library environments remain consistent between development and AWS cloud environments.

### 4.2 Deployment Topology on AWS
1. **Amazon ECR (Elastic Container Registry)**: Stores built compiler Docker images securely.
2. **AWS EC2 (Elastic Compute Cloud)**: Hosts a running instance of the Docker compiler container.
3. **Network Configuration**: Security groups on EC2 expose port `8000` to accept incoming POST compiler execution payloads from the frontend.

---

## 5. System Gaps & Security Flaws

An honest review of Zencode's codebase highlights key differences between typical production engines and this implementation:

1. **Client-Driven Evaluation (Trust Boundary Violation)**:
   * *Implementation*: The client website pulls all test cases, coordinates HTTP execution calls sequentially to the compiler service, checks expected outputs inside the browser, and POSTs the final verdict (e.g. `"Accepted"`) to `/api/submission`.
   * *Risk*: High vulnerability. Users can manipulate frontend state or issue manual API payloads to update scores without compiling or running valid code.
2. **N+1 Query Bottleneck on Leaderboard**:
   * *Implementation*: The `/api/leaderboard` route iterates through all users and queries the database for each user's submissions and problem difficulties sequentially.
   * *Risk*: System timeouts and database lockups under high concurrency.
3. **Lack of Queued Processing**:
   * *Implementation*: Submissions are handled synchronously over HTTP.
   * *Risk*: High susceptibility to thundering herd problems. Heavy submissions block Express thread loops, causing execution timeouts.
