# Sandbox Proto

Protocol buffer definitions for the Sandbox gRPC service. Published to the [Buf Schema Registry](https://buf.build/prodisco/sandbox) with auto-generated SDKs for multiple languages.

## Installation

### Go

```bash
go get buf.build/gen/go/prodisco/sandbox/protocolbuffers/go
```

```go
import sandboxv1 "buf.build/gen/go/prodisco/sandbox/protocolbuffers/go/proto"

client := sandboxv1.NewSandboxServiceClient(conn)
resp, _ := client.Execute(ctx, &sandboxv1.ExecuteRequest{
    Source: &sandboxv1.ExecuteRequest_Code{Code: `console.log("Hello")`},
})
```

### TypeScript/JavaScript

```bash
npm install @buf/prodisco_sandbox.bufbuild_es
```

```typescript
import { SandboxServiceClient } from '@buf/prodisco_sandbox.bufbuild_es';

const client = new SandboxServiceClient(transport);
const response = await client.execute({ code: 'console.log("Hello")' });
```

### Python

```bash
pip install prodisco-sandbox --extra-index-url https://buf.build/gen/python
```

```python
from buf.build.gen.prodisco.sandbox.v1 import sandbox_pb2, sandbox_pb2_grpc

stub = sandbox_pb2_grpc.SandboxServiceStub(channel)
response = stub.Execute(sandbox_pb2.ExecuteRequest(code='print("Hello")'))
```

### Java (Maven)

```xml
<repositories>
    <repository>
        <id>buf</id>
        <url>https://buf.build/gen/maven</url>
    </repository>
</repositories>

<dependency>
    <groupId>build.buf.gen</groupId>
    <artifactId>prodisco_sandbox_protocolbuffers_java</artifactId>
    <version><!-- check BSR for latest --></version>
</dependency>
```

### Rust

```bash
cargo add --registry buf prodisco-sandbox
```

## Overview

The `SandboxService` provides a gRPC interface for secure code execution in sandbox environments. It supports multiple execution modes and includes execution caching capabilities.

## Service Methods

| Method | Description |
|--------|-------------|
| `Execute` | Blocking code execution (waits for completion) |
| `ExecuteStream` | Real-time output streaming during execution |
| `ExecuteAsync` | Start execution and return immediately with tracking ID |
| `GetExecution` | Retrieve status and output of async execution |
| `CancelExecution` | Cancel a running execution |
| `ListExecutions` | List active and recent executions |
| `HealthCheck` | Verify server status |
| `ListCache` | List cached execution entries |
| `ClearCache` | Remove all cached entries |

## Execution States

```
PENDING -> RUNNING -> COMPLETED
                   -> FAILED
                   -> CANCELLED
                   -> TIMEOUT
```

## Repository Structure

```
sandbox-proto/
├── proto/
│   └── sandbox.proto    # Service definition
├── buf.yaml             # BSR module configuration
└── .github/workflows/   # CI/CD
```

## Development

### Prerequisites

- [Buf CLI](https://buf.build/docs/installation)

### Commands

```bash
# Lint proto files
buf lint

# Check for breaking changes
buf breaking --against .git#branch=main

# Push to BSR (requires BUF_TOKEN)
buf push
```

## CI/CD

### On Pull Request / Push to main
- Lints proto files with `buf lint`
- Checks for breaking changes against main branch

### On Release (tag `v*`)
Pushes to [Buf Schema Registry](https://buf.build/prodisco/sandbox), which automatically generates SDKs for all supported languages.

**Required secret:** `BUF_TOKEN`

### Creating a Release

```bash
git tag v0.1.0
git push origin v0.1.0
```

## License

MIT
