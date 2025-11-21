# Dokumentasi Arsitektur: Temporal Cloud SDK Go

## Daftar Isi
1. [Arsitektur Menggunakan C4 Model](#arsitektur-menggunakan-c4-model)
   - [Level 1: System Context](#level-1-system-context)
   - [Level 2: Container Diagram](#level-2-container-diagram)
   - [Level 3: Component Diagram](#level-3-component-diagram)
   - [Level 4: Code Diagram](#level-4-code-diagram)
2. [Design Patterns](#design-patterns)
3. [Critical Parts & Special Attention](#critical-parts--special-attention)
4. [Package Structure](#package-structure)
5. [Data Flow Architecture](#data-flow-architecture)
6. [Security Architecture](#security-architecture)
7. [Reliability Architecture](#reliability-architecture)
8. [API Version Management](#api-version-management)
9. [Protobuf Architecture](#protobuf-architecture)
10. [Testing Architecture](#testing-architecture)

---

## Arsitektur Menggunakan C4 Model

### Level 1: System Context

```
┌──────────────────────────────────────────────────────────────────────┐
│                        SYSTEM CONTEXT DIAGRAM                        │
└──────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │                     │
                    │  Go Application     │
                    │  (User's Code)      │
                    │                     │
                    └──────────┬──────────┘
                               │
                               │ Uses SDK
                               │
                               ▼
            ┌──────────────────────────────────────┐
            │                                      │
            │   Temporal Cloud SDK Go              │
            │   (Client Library)                   │
            │                                      │
            │   - Namespace Management             │
            │   - User/Identity Management         │
            │   - API Key Management               │
            │   - Service Account Management       │
            │   - Audit & Monitoring               │
            │                                      │
            └──────────────┬───────────────────────┘
                           │
                           │ gRPC/TLS
                           │ (saas-api.tmprl.cloud:443)
                           │
                           ▼
            ┌──────────────────────────────────────┐
            │                                      │
            │   Temporal Cloud API                 │
            │   (SaaS Platform)                    │
            │                                      │
            │   - Account Management               │
            │   - Resource Provisioning            │
            │   - Authentication & Authorization   │
            │   - Billing & Usage Tracking         │
            │                                      │
            └──────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│ KEY RELATIONSHIPS:                                                 │
│                                                                    │
│ 1. User Application → SDK:                                        │
│    - Import: go.temporal.io/cloud-sdk/cloudclient                 │
│    - Creates: Client instance dengan API key                      │
│    - Calls: CloudService methods (CRUD operations)                │
│                                                                    │
│ 2. SDK → Temporal Cloud API:                                      │
│    - Protocol: gRPC over TLS 1.2/1.3                              │
│    - Auth: Bearer token (API key)                                 │
│    - Format: Protocol Buffers (binary)                            │
│    - Endpoint: saas-api.tmprl.cloud:443                           │
│                                                                    │
│ 3. External Systems:                                               │
│    - Vault/AWS Secrets Manager: Dynamic API key retrieval         │
│    - Monitoring: Custom interceptors untuk metrics/tracing        │
│    - Logging: gRPC interceptors untuk audit trail                 │
└────────────────────────────────────────────────────────────────────┘
```

**System Context Explanation:**

1. **Go Application** (User's Code):
   - Developer's application yang menggunakan SDK
   - Bisa berupa: CLI tools, web services, automation scripts, CI/CD pipelines
   - Responsibility: Business logic, resource management

2. **Temporal Cloud SDK Go** (Our System):
   - Client library untuk interact dengan Temporal Cloud
   - Handles: Authentication, retry logic, connection management, API versioning
   - Abstraction: Wraps gRPC complexity dengan simple Go API

3. **Temporal Cloud API** (External System):
   - SaaS platform yang dikelola oleh Temporal
   - Manages: Namespaces, users, billing, infrastructure
   - Expose: gRPC API untuk management operations

---

### Level 2: Container Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          CONTAINER DIAGRAM                               │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                         User's Go Application                           │
└────────────────────────────┬────────────────────────────────────────────┘
                             │
                             │ import "go.temporal.io/cloud-sdk/cloudclient"
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    TEMPORAL CLOUD SDK GO                                │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │                 cloudclient Package                           │     │
│  │                 (Hand-written Go Code)                        │     │
│  │                                                               │     │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │     │
│  │  │   Client     │  │   Options    │  │  APIKey      │        │     │
│  │  │   (client.go)│  │(options.go)  │  │  Credentials │        │     │
│  │  │              │  │              │  │  (apikey_    │        │     │
│  │  │ - conn       │  │ - APIKey     │  │   creds.go)  │        │     │
│  │  │ - cloudSvc   │  │ - HostPort   │  │              │        │     │
│  │  │ - Close()    │  │ - TLSConfig  │  │ - GetMeta()  │        │     │
│  │  │              │  │ - compute()  │  │ - ReqTLS()   │        │     │
│  │  └──────────────┘  └──────────────┘  └──────────────┘        │     │
│  │                                                               │     │
│  │  ┌──────────────────────────────────────────────────┐        │     │
│  │  │          Interceptor Chain                        │        │     │
│  │  │                                                   │        │     │
│  │  │  1. API Version Injector                         │        │     │
│  │  │  2. Operation ID Setter (operation_id.go)        │        │     │
│  │  │  3. Retry Interceptor (internal/retry/)          │        │     │
│  │  └──────────────────────────────────────────────────┘        │     │
│  └───────────────────────────┬───────────────────────────────────┘     │
│                              │                                         │
│                              │ Uses                                    │
│                              │                                         │
│  ┌───────────────────────────▼───────────────────────────────────┐     │
│  │              api Package (Generated Code)                     │     │
│  │              (Protocol Buffer Generated Files)                │     │
│  │                                                               │     │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐  │     │
│  │  │ cloudservice/  │  │  namespace/    │  │   identity/    │  │     │
│  │  │      v1/       │  │      v1/       │  │      v1/       │  │     │
│  │  │                │  │                │  │                │  │     │
│  │  │ - service.pb   │  │ - message.pb   │  │ - message.pb   │  │     │
│  │  │ - service_grpc │  │                │  │                │  │     │
│  │  │ - request_resp │  │                │  │                │  │     │
│  │  └────────────────┘  └────────────────┘  └────────────────┘  │     │
│  │                                                               │     │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐  │     │
│  │  │   region/v1/   │  │  operation/v1/ │  │   nexus/v1/    │  │     │
│  │  │ - message.pb   │  │ - message.pb   │  │ - message.pb   │  │     │
│  │  └────────────────┘  └────────────────┘  └────────────────┘  │     │
│  │                                                               │     │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐  │     │
│  │  │   sink/v1/     │  │ connectivity/  │  │ auditlog/v1/   │  │     │
│  │  │ - message.pb   │  │     rule/v1/   │  │ - message.pb   │  │     │
│  │  └────────────────┘  │ - message.pb   │  └────────────────┘  │     │
│  │                      └────────────────┘                       │     │
│  └───────────────────────────┬───────────────────────────────────┘     │
│                              │                                         │
│  ┌───────────────────────────▼───────────────────────────────────┐     │
│  │              internal Package                                 │     │
│  │                                                               │     │
│  │  ┌────────────────────────────────────────────────────┐      │     │
│  │  │  retry/                                            │      │     │
│  │  │  - retry.go (Exponential backoff implementation)   │      │     │
│  │  │  - config.go (Retry configuration)                 │      │     │
│  │  └────────────────────────────────────────────────────┘      │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                              │                                         │
└──────────────────────────────┼─────────────────────────────────────────┘
                               │
                               │ gRPC Connection
                               │ google.golang.org/grpc
                               │
                               ▼
                    ┌──────────────────────┐
                    │   gRPC Transport     │
                    │   (TLS 1.2/1.3)      │
                    └──────────┬───────────┘
                               │
                               │ HTTPS/2
                               │ saas-api.tmprl.cloud:443
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Temporal Cloud API  │
                    │  (External Service)  │
                    └──────────────────────┘

┌────────────────────────────────────────────────────────────────────┐
│ CONTAINER RESPONSIBILITIES:                                        │
│                                                                    │
│ 1. cloudclient Package:                                           │
│    - Client lifecycle management (New, Close)                     │
│    - Configuration processing (Options.compute)                   │
│    - Authentication credential management                         │
│    - Interceptor chain setup                                      │
│                                                                    │
│ 2. api Package (Generated):                                       │
│    - gRPC service stubs                                           │
│    - Message type definitions                                     │
│    - Request/Response types                                       │
│    - Enum constants                                               │
│                                                                    │
│ 3. internal Package:                                              │
│    - Retry logic implementation                                   │
│    - Utility functions                                            │
│    - Internal helpers (not exposed to users)                      │
│                                                                    │
│ 4. gRPC Transport:                                                │
│    - HTTP/2 connection pooling                                    │
│    - TLS encryption                                               │
│    - Request multiplexing                                         │
│    - Health checking & reconnection                               │
└────────────────────────────────────────────────────────────────────┘
```

**Container-Level Dependencies:**

```
User Code
    │
    ├──> cloudclient.Client (creates)
    │        │
    │        ├──> Options (configuration)
    │        ├──> apikeyCreds (authentication)
    │        ├──> Interceptors (middleware)
    │        └──> grpc.ClientConn (connection)
    │
    └──> cloudservice.CloudServiceClient (uses)
             │
             ├──> Request types (api/cloudservice/v1)
             ├──> Response types (api/cloudservice/v1)
             └──> Domain types (api/{namespace,identity,etc.}/v1)
```

---

### Level 3: Component Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    COMPONENT DIAGRAM - cloudclient Package               │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                           CLIENT COMPONENT                              │
│                           (client.go:23)                                │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type Client struct {                                         │     │
│  │      conn               *grpc.ClientConn                      │     │
│  │      cloudServiceClient cloudservice.CloudServiceClient       │     │
│  │  }                                                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  Public Methods:                                                        │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func New(opts Options) (*Client, error)                    │       │
│  │      - Validates options                                    │       │
│  │      - Computes dial options                                │       │
│  │      - Creates gRPC connection                              │       │
│  │      - Returns client instance                              │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func (c *Client) CloudService() CloudServiceClient         │       │
│  │      - Returns wrapped gRPC client                          │       │
│  │      - Single access point to all API methods               │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func (c *Client) Close() error                             │       │
│  │      - Closes gRPC connection                               │       │
│  │      - Cleanup resources                                    │       │
│  └─────────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               │ Uses
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        OPTIONS COMPONENT                                │
│                        (options.go:15)                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type Options struct {                                        │     │
│  │      APIKey          string                                   │     │
│  │      APIKeyReader    APIKeyReader                             │     │
│  │      HostPort        string                                   │     │
│  │      AllowInsecure   bool                                     │     │
│  │      TLSConfig       *tls.Config                              │     │
│  │      APIVersion      string                                   │     │
│  │      DisableRetry    bool                                     │     │
│  │      UserAgent       string                                   │     │
│  │      GRPCDialOptions []grpc.DialOption                        │     │
│  │  }                                                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type computedOptions struct {                                │     │
│  │      hostPort    string                                       │     │
│  │      dialOptions []grpc.DialOption                            │     │
│  │  }                                                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  Private Methods:                                                       │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func (o Options) compute() (*computedOptions, error)       │       │
│  │                                                              │       │
│  │  Process Flow:                                              │       │
│  │  1. Validate APIKey XOR APIKeyReader                        │       │
│  │  2. Setup API Key Reader                                    │       │
│  │  3. Setup Transport Credentials (TLS/Insecure)              │       │
│  │  4. Setup Per-RPC Credentials (API Key)                     │       │
│  │  5. Set default HostPort                                    │       │
│  │  6. Set default API Version                                 │       │
│  │  7. Build User-Agent string                                 │       │
│  │  8. Build Interceptor Chain:                                │       │
│  │      a. API Version Metadata Injector                       │       │
│  │      b. Operation ID Setter (if !DisableRetry)              │       │
│  │      c. Retry Interceptor (if !DisableRetry)                │       │
│  │  9. Assemble gRPC Dial Options                              │       │
│  │  10. Return computed options                                │       │
│  └─────────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               │ Creates
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   CREDENTIALS COMPONENT                                 │
│                   (apikey_credentials.go)                               │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type APIKeyReader interface {                               │     │
│  │      GetAPIKey(ctx context.Context) (string, error)          │     │
│  │  }                                                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type staticAPIKeyReader struct {                            │     │
│  │      APIKey string                                           │     │
│  │  }                                                            │     │
│  │                                                              │     │
│  │  func (r staticAPIKeyReader) GetAPIKey(ctx) (string, error) │     │
│  │      return r.APIKey, nil                                    │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type apikeyCreds struct {                                   │     │
│  │      reader                 APIKeyReader                     │     │
│  │      allowInsecureTransport bool                             │     │
│  │  }                                                            │     │
│  │                                                              │     │
│  │  // Implements credentials.PerRPCCredentials                 │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func (c apikeyCreds) GetRequestMetadata(                   │       │
│  │      ctx context.Context,                                   │       │
│  │      uri ...string,                                         │       │
│  │  ) (map[string]string, error)                               │       │
│  │                                                              │       │
│  │  1. Validate transport security                             │       │
│  │  2. Call reader.GetAPIKey(ctx)                              │       │
│  │  3. Return map["Authorization"] = "Bearer <key>"            │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │  func (c apikeyCreds) RequireTransportSecurity() bool       │       │
│  │      return !c.allowInsecureTransport                       │       │
│  └─────────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
                               │
                               │ Used by
                               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    INTERCEPTOR COMPONENTS                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  INTERCEPTOR 1: API Version Metadata Injector                  │   │
│  │  (options.go:119)                                              │   │
│  │                                                                │   │
│  │  func apiVersionInterceptor(...) error {                      │   │
│  │      ctx = metadata.AppendToOutgoingContext(                  │   │
│  │          ctx,                                                  │   │
│  │          "temporal-cloud-api-version",                        │   │
│  │          apiVersion,                                          │   │
│  │      )                                                         │   │
│  │      return invoker(ctx, method, req, reply, cc, opts...)     │   │
│  │  }                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  INTERCEPTOR 2: Operation ID Setter                            │   │
│  │  (operation_id.go:28)                                          │   │
│  │                                                                │   │
│  │  func setOperationIDGRPCInterceptor(...) error {               │   │
│  │      // 1. Cast to ProtoMessage                               │   │
│  │      msg := req.(protoreflect.ProtoMessage)                   │   │
│  │                                                                │   │
│  │      // 2. Get message descriptor via reflection              │   │
│  │      desc := msg.ProtoReflect().Descriptor()                  │   │
│  │                                                                │   │
│  │      // 3. Find "async_operation_id" field                    │   │
│  │      opIDField := desc.Fields().ByName("async_operation_id")  │   │
│  │                                                                │   │
│  │      // 4. Check if field empty                               │   │
│  │      if !msg.ProtoReflect().Has(opIDField) {                  │   │
│  │          // 5. Generate UUID                                  │   │
│  │          opID := uuid.NewString()                             │   │
│  │                                                                │   │
│  │          // 6. Set field value                                │   │
│  │          msg.ProtoReflect().Set(                              │   │
│  │              opIDField,                                       │   │
│  │              protoreflect.ValueOfString(opID),                │   │
│  │          )                                                     │   │
│  │      }                                                         │   │
│  │                                                                │   │
│  │      return invoker(ctx, method, req, reply, cc, opts...)     │   │
│  │  }                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  INTERCEPTOR 3: Retry with Exponential Backoff                 │   │
│  │  (internal/retry/retry.go)                                     │   │
│  │                                                                │   │
│  │  func retryGRPCInterceptor(...) error {                       │   │
│  │      config := RetryConfig{                                   │   │
│  │          InitialInterval:    500ms,                           │   │
│  │          MaxInterval:        10s,                             │   │
│  │          BackoffCoefficient: 2.0,                             │   │
│  │          MaxRetries:         7,                               │   │
│  │          Jitter:             0.5,                             │   │
│  │      }                                                         │   │
│  │                                                                │   │
│  │      for attempt := 0; attempt <= config.MaxRetries; attempt++ { │
│  │          err := invoker(...)                                  │   │
│  │          if err == nil { return nil }                         │   │
│  │                                                                │   │
│  │          if !isRetriableError(err) { return err }             │   │
│  │                                                                │   │
│  │          backoff := calculateBackoff(attempt, config)         │   │
│  │          time.Sleep(backoff)                                  │   │
│  │      }                                                         │   │
│  │                                                                │   │
│  │      return lastErr                                           │   │
│  │  }                                                             │   │
│  │                                                                │   │
│  │  Retriable Errors:                                            │   │
│  │  - codes.Unavailable (503)                                    │   │
│  │  - codes.ResourceExhausted (429)                              │   │
│  │  - codes.DeadlineExceeded (504)                               │   │
│  │  - codes.Internal (500)                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

**Component Interaction Flow:**

```
User Code
    │
    └─> Client.New(Options)
            │
            ├─> Options.compute()
            │       │
            │       ├─> Create APIKeyReader
            │       ├─> Setup TLS Credentials
            │       ├─> Build Interceptor Chain
            │       └─> Return computedOptions
            │
            ├─> grpc.Dial(hostPort, dialOptions...)
            │       │
            │       └─> Establish connection (lazy)
            │
            └─> Return Client{conn, cloudServiceClient}

User Code
    │
    └─> client.CloudService().CreateNamespace(ctx, req)
            │
            └─> gRPC Interceptor Chain
                    │
                    ├─> [1] Inject API Version Header
                    │       ctx = metadata.Append(ctx, "temporal-cloud-api-version", "v0.10.0")
                    │
                    ├─> [2] Set Operation ID
                    │       if req.async_operation_id == "" {
                    │           req.async_operation_id = uuid.New()
                    │       }
                    │
                    ├─> [3] Retry Logic
                    │       for attempt in 0..7 {
                    │           err = invoke(...)
                    │           if err == nil { return }
                    │           if !retriable { return err }
                    │           sleep(backoff)
                    │       }
                    │
                    └─> Per-RPC Credentials
                            │
                            └─> apikeyCreds.GetRequestMetadata()
                                    │
                                    └─> Return {"Authorization": "Bearer <key>"}
                                            │
                                            └─> Send gRPC Request
```

---

### Level 4: Code Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     CODE DIAGRAM - Key Classes                           │
└──────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: cloudclient                                                   │
│  File: client.go                                                        │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type Client struct                                           │     │
│  │  ├─ conn: *grpc.ClientConn                                    │     │
│  │  └─ cloudServiceClient: cloudservice.CloudServiceClient       │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├── New(opts Options) (*Client, error)                        │
│          │   ├─ computedOpts := opts.compute()                         │
│          │   ├─ conn := grpc.Dial(hostPort, dialOptions...)            │
│          │   └─ return &Client{conn, NewCloudServiceClient(conn)}      │
│          │                                                              │
│          ├── CloudService() CloudServiceClient                         │
│          │   └─ return c.cloudServiceClient                            │
│          │                                                              │
│          └── Close() error                                             │
│              └─ return c.conn.Close()                                  │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: cloudclient                                                   │
│  File: options.go                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type Options struct                                          │     │
│  │  ├─ APIKey: string                                            │     │
│  │  ├─ APIKeyReader: APIKeyReader                                │     │
│  │  ├─ HostPort: string                                          │     │
│  │  ├─ AllowInsecure: bool                                       │     │
│  │  ├─ TLSConfig: *tls.Config                                    │     │
│  │  ├─ APIVersion: string                                        │     │
│  │  ├─ DisableRetry: bool                                        │     │
│  │  ├─ UserAgent: string                                         │     │
│  │  └─ GRPCDialOptions: []grpc.DialOption                        │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          └── compute() (*computedOptions, error)                       │
│              ├─ validate APIKey XOR APIKeyReader                       │
│              ├─ setup transport credentials                            │
│              ├─ setup per-RPC credentials                              │
│              ├─ build interceptor chain                                │
│              └─ return computedOptions                                 │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type computedOptions struct                                  │     │
│  │  ├─ hostPort: string                                          │     │
│  │  └─ dialOptions: []grpc.DialOption                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: cloudclient                                                   │
│  File: apikey_credentials.go                                            │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  <<interface>>                                                │     │
│  │  APIKeyReader                                                 │     │
│  │  └─ GetAPIKey(ctx context.Context) (string, error)           │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          ▲                                                              │
│          │ implements                                                  │
│          │                                                              │
│  ┌───────┴───────────────────────────────────────────────────────┐     │
│  │  type staticAPIKeyReader struct                               │     │
│  │  └─ APIKey: string                                            │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          └── GetAPIKey(ctx) (string, error)                            │
│              └─ return r.APIKey, nil                                   │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type apikeyCreds struct                                      │     │
│  │  ├─ reader: APIKeyReader                                      │     │
│  │  └─ allowInsecureTransport: bool                              │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├── GetRequestMetadata(ctx, uri) (map[string]string, error)   │
│          │   ├─ validate transport security                            │
│          │   ├─ apiKey := reader.GetAPIKey(ctx)                        │
│          │   └─ return map{"Authorization": "Bearer " + apiKey}        │
│          │                                                              │
│          └── RequireTransportSecurity() bool                           │
│              └─ return !c.allowInsecureTransport                       │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: cloudclient                                                   │
│  File: operation_id.go                                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  func setOperationIDGRPCInterceptor(                          │     │
│  │      ctx context.Context,                                     │     │
│  │      method string,                                           │     │
│  │      req interface{},                                         │     │
│  │      reply interface{},                                       │     │
│  │      conn *grpc.ClientConn,                                   │     │
│  │      invoker grpc.UnaryInvoker,                               │     │
│  │      opts ...grpc.CallOption,                                 │     │
│  │  ) error                                                       │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├─ msg := req.(protoreflect.ProtoMessage)                     │
│          ├─ desc := msg.ProtoReflect().Descriptor()                    │
│          ├─ opIDField := desc.Fields().ByName("async_operation_id")    │
│          ├─ if !msg.ProtoReflect().Has(opIDField) {                    │
│          │      msg.ProtoReflect().Set(                                │
│          │          opIDField,                                         │
│          │          protoreflect.ValueOfString(uuid.NewString()),      │
│          │      )                                                      │
│          │  }                                                          │
│          └─ return invoker(ctx, method, req, reply, conn, opts...)     │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: internal/retry                                                │
│  File: retry.go                                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type RetryConfig struct                                      │     │
│  │  ├─ InitialInterval: time.Duration                            │     │
│  │  ├─ MaxInterval: time.Duration                                │     │
│  │  ├─ BackoffCoefficient: float64                               │     │
│  │  ├─ MaxRetries: int                                           │     │
│  │  └─ Jitter: float64                                           │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          └── Used by retryGRPCInterceptor                              │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  func retryGRPCInterceptor(...) error                         │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├─ for attempt := 0; attempt <= maxRetries; attempt++ {       │
│          │      err := invoker(ctx, method, req, reply, cc, opts...)   │
│          │      if err == nil { return nil }                           │
│          │      if !isRetriableError(err) { return err }               │
│          │      backoff := calculateBackoff(attempt, config)           │
│          │      time.Sleep(backoff)                                    │
│          │  }                                                          │
│          └─ return lastErr                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  func isRetriableError(err error) bool                        │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          └─ return err.Code in {Unavailable, ResourceExhausted, ...}   │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  func calculateBackoff(attempt int, config) time.Duration     │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├─ backoff := initial * (coefficient ^ attempt)               │
│          ├─ backoff = min(backoff, maxInterval)                        │
│          ├─ jitter := rand(-jitterRange, +jitterRange)                 │
│          └─ return backoff + jitter                                    │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  Package: api/cloudservice/v1 (Generated)                              │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  <<interface>>                                                │     │
│  │  CloudServiceClient                                           │     │
│  └───────────────────────────────────────────────────────────────┘     │
│          │                                                              │
│          ├── CreateNamespace(ctx, *CreateNamespaceRequest)             │
│          ├── GetNamespace(ctx, *GetNamespaceRequest)                   │
│          ├── GetNamespaces(ctx, *GetNamespacesRequest)                 │
│          ├── UpdateNamespace(ctx, *UpdateNamespaceRequest)             │
│          ├── DeleteNamespace(ctx, *DeleteNamespaceRequest)             │
│          ├── CreateUser(ctx, *CreateUserRequest)                       │
│          ├── GetUser(ctx, *GetUserRequest)                             │
│          ├── ... (total 63 methods)                                    │
│          └── GetAsyncOperation(ctx, *GetAsyncOperationRequest)         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type CreateNamespaceRequest struct                           │     │
│  │  ├─ Spec: *NamespaceSpec                                      │     │
│  │  └─ AsyncOperationId: string                                  │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  type CreateNamespaceResponse struct                          │     │
│  │  ├─ Namespace: string                                         │     │
│  │  └─ AsyncOperationId: string                                  │     │
│  └───────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

**Class Relationship Diagram:**

```
┌──────────────┐
│    Client    │
└──────┬───────┘
       │ has-a
       ├────────────────────┐
       │                    │
       ▼                    ▼
┌────────────────┐   ┌────────────────────┐
│ grpc.ClientConn│   │ CloudServiceClient │
└────────────────┘   └────────────────────┘
       ▲
       │ configured by
       │
┌──────┴────────┐
│    Options    │
└───────────────┘
       │ contains
       ├────────────────────┐
       │                    │
       ▼                    ▼
┌──────────────┐    ┌─────────────────┐
│ APIKeyReader │    │ []grpc.DialOpt  │
└──────▲───────┘    └─────────┬───────┘
       │                      │
       │ implements           │ includes
       │                      │
┌──────┴────────────┐        ▼
│staticAPIKeyReader │  ┌──────────────────┐
└───────────────────┘  │  Interceptors    │
                       ├──────────────────┤
                       │ - apiVersion     │
                       │ - operationID    │
                       │ - retry          │
                       └──────────────────┘
```

---

## Design Patterns

### 1. Builder Pattern (Options Pattern)

```go
// Configuration built incrementally
opts := cloudclient.Options{
    APIKey: "...",
}

// Optional configurations
opts.APIVersion = "v0.10.0"
opts.DisableRetry = false
opts.UserAgent = "my-app/1.0"

client, _ := cloudclient.New(opts)
```

**Keuntungan:**
- Clear configuration
- Optional parameters tanpa function overloading
- Backward compatible saat add new options
- Immutable setelah compute

### 2. Strategy Pattern (APIKeyReader)

```go
// Interface untuk strategy
type APIKeyReader interface {
    GetAPIKey(ctx context.Context) (string, error)
}

// Concrete strategies
type staticAPIKeyReader struct { ... }
type vaultAPIKeyReader struct { ... }
type awsSecretsAPIKeyReader struct { ... }

// Client uses strategy tanpa tahu implementation
creds := newAPIKeyCreds(reader, allowInsecure)
```

**Keuntungan:**
- Pluggable API key sources
- Runtime selection
- Testability (mock readers)
- Zero changes to client code

### 3. Decorator Pattern (Interceptor Chain)

```go
// Each interceptor wraps the next
apiVersionInterceptor(
    operationIDInterceptor(
        retryInterceptor(
            actualGRPCCall()
        )
    )
)
```

**Keuntungan:**
- Separation of concerns
- Composable middleware
- Easy to add/remove interceptors
- Cross-cutting concerns (logging, retry, auth)

### 4. Proxy Pattern (Client Wrapping)

```go
// Client adalah proxy untuk gRPC client
type Client struct {
    cloudServiceClient cloudservice.CloudServiceClient
}

func (c *Client) CloudService() CloudServiceClient {
    return c.cloudServiceClient  // Delegate ke actual client
}
```

**Keuntungan:**
- Hide gRPC complexity
- Control access
- Add lifecycle management (Close)
- Consistent API surface

### 5. Factory Pattern (Client Creation)

```go
// Factory method
func New(opts Options) (*Client, error) {
    // Complex initialization logic
    computedOpts, _ := opts.compute()
    conn, _ := grpc.Dial(...)
    return &Client{...}
}
```

**Keuntungan:**
- Encapsulate construction complexity
- Validation before creation
- Single point of instantiation
- Error handling

### 6. Template Method Pattern (Interceptor)

```go
// Template: gRPC interceptor signature
type UnaryClientInterceptor func(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    cc *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error

// Implementations follow same structure
func myInterceptor(...) error {
    // Pre-processing
    // Call next interceptor
    err := invoker(...)
    // Post-processing
    return err
}
```

### 7. Chain of Responsibility (Interceptor Pipeline)

```go
Request
  → API Version Injector (handle: add header)
  → Operation ID Setter (handle: set UUID)
  → Retry Logic (handle: retry on error)
  → Per-RPC Credentials (handle: add auth)
  → gRPC Transport
```

**Keuntungan:**
- Decouple sender and receivers
- Dynamic chain construction
- Each handler has single responsibility

### 8. Lazy Initialization Pattern

```go
// Connection not established until first RPC
conn, _ := grpc.Dial(...)  // Returns immediately

// Actual connection happens here
client.CloudService().GetNamespace(...)  // Triggers dial
```

**Keuntungan:**
- Fast client creation
- Defer expensive operations
- Fail-fast only when actually needed

---

## Critical Parts & Special Attention

### ⚠️ Critical Part #1: Options.compute() Method

**Lokasi**: `cloudclient/options.go:71`

**Why Critical:**
- Single point of configuration validation
- Builds entire interceptor chain
- Sets security defaults
- Error di sini = client tidak bisa dibuat

**Potential Issues:**
```go
// ❌ WRONG: Both APIKey and APIKeyReader set
opts := Options{
    APIKey: "key",
    APIKeyReader: reader,  // ERROR!
}

// ✅ CORRECT: Only one
opts := Options{
    APIKey: "key",
}
```

**Testing Checklist:**
- [ ] Validate mutual exclusivity (APIKey XOR APIKeyReader)
- [ ] Test default values (HostPort, APIVersion)
- [ ] Test TLS config (MinVersion, CipherSuites)
- [ ] Test interceptor ordering
- [ ] Test with/without retry

---

### ⚠️ Critical Part #2: apikeyCreds.GetRequestMetadata()

**Lokasi**: `cloudclient/apikey_credentials.go:44`

**Why Critical:**
- Called on EVERY RPC request
- Security validation point
- Failure = all requests fail
- Performance impact (called frequently)

**Potential Issues:**
```go
// ❌ WRONG: Allow insecure without TLS
opts := Options{
    AllowInsecure: true,  // Only for testing!
    TLSConfig: nil,
}

// ⚠️ DANGER: Production with insecure transport
// Credentials sent in plaintext over network
```

**Security Checklist:**
- [ ] NEVER use AllowInsecure=true in production
- [ ] Validate TLS MinVersion >= TLS 1.2
- [ ] Ensure Bearer token not logged
- [ ] Context timeout in GetAPIKey() implementation
- [ ] Handle credential refresh errors gracefully

**Performance Considerations:**
- Cache API key jika possible (static reader)
- Use short timeout untuk dynamic readers
- Avoid network calls di GetAPIKey() jika bisa

---

### ⚠️ Critical Part #3: setOperationIDGRPCInterceptor

**Lokasi**: `cloudclient/operation_id.go:28`

**Why Critical:**
- Uses protobuf reflection (runtime overhead)
- Modifies request message (side effect)
- Determines idempotency behavior
- Wrong UUID generation = duplicate operations

**Potential Issues:**
```go
// Field modification via reflection
msg.ProtoReflect().Set(field, value)
// ⚠️ Can panic if field type mismatch
// ⚠️ Can cause race conditions if request reused
```

**Safety Checklist:**
- [ ] Never reuse request objects
- [ ] Validate field type before Set()
- [ ] Handle panic gracefully
- [ ] Test with all request types
- [ ] Verify UUID uniqueness

**Code Smell to Avoid:**
```go
// ❌ BAD: Reusing request
req := &CreateNamespaceRequest{...}
client.CreateNamespace(ctx, req)
client.CreateNamespace(ctx, req)  // ❌ async_operation_id already set!

// ✅ GOOD: New request each time
req1 := &CreateNamespaceRequest{...}
req2 := &CreateNamespaceRequest{...}
client.CreateNamespace(ctx, req1)
client.CreateNamespace(ctx, req2)
```

---

### ⚠️ Critical Part #4: Retry Interceptor

**Lokasi**: `internal/retry/retry.go`

**Why Critical:**
- Can amplify load on server (retry storm)
- Affects latency (backoff delays)
- Resource consumption (goroutines blocked)
- Determines system resilience

**Potential Issues:**

```go
// ❌ DANGER: Infinite retry loop
for {
    err := invoker(...)
    if err == nil { break }
    time.Sleep(1 * time.Second)  // Retry forever!
}

// ✅ SAFE: Max retries + exponential backoff
for attempt := 0; attempt <= maxRetries; attempt++ {
    err := invoker(...)
    if err == nil { return nil }
    backoff := calculateBackoff(attempt)
    time.Sleep(backoff)
}
```

**Retry Storm Prevention:**
```go
// Jitter prevents thundering herd
jitter := (rand.Float64() * 2 - 1) * jitterRange

// Each client retries at slightly different times
Client 1: retry at 500ms + 50ms  = 550ms
Client 2: retry at 500ms - 30ms  = 470ms
Client 3: retry at 500ms + 100ms = 600ms
```

**Configuration Tuning:**
```go
// Default: aggressive retry
MaxRetries: 7
InitialInterval: 500ms
MaxInterval: 10s

// For rate-limited APIs: back off more
MaxRetries: 3
InitialInterval: 1s
MaxInterval: 60s
Jitter: 0.8  // More randomness
```

**Testing Checklist:**
- [ ] Test max retries honored
- [ ] Test backoff calculation correct
- [ ] Test jitter distribution
- [ ] Test context cancellation during retry
- [ ] Test non-retriable errors fail immediately
- [ ] Load test with retry enabled

---

### ⚠️ Critical Part #5: Resource Version Conflicts

**Why Critical:**
- Optimistic concurrency control
- Race conditions dalam updates
- Data loss jika tidak handled properly

**Problem Scenario:**
```go
// Thread A
getResp, _ := client.GetNamespace(ctx, &GetNamespaceRequest{...})
// resourceVersion = "v1"

// Thread B (concurrent)
getResp2, _ := client.GetNamespace(ctx, &GetNamespaceRequest{...})
// resourceVersion = "v1"

// Thread A updates
client.UpdateNamespace(ctx, &UpdateNamespaceRequest{
    ResourceVersion: "v1",  // ✅ Success
})
// Server now has resourceVersion = "v2"

// Thread B updates
client.UpdateNamespace(ctx, &UpdateNamespaceRequest{
    ResourceVersion: "v1",  // ❌ CONFLICT! (stale version)
})
// Error: FailedPrecondition
```

**Solution Pattern:**
```go
func updateWithRetry(client, namespace, updateFn) error {
    for attempt := 0; attempt < 3; attempt++ {
        // Always get latest version
        getResp, _ := client.GetNamespace(ctx, &GetNamespaceRequest{...})

        // Apply update function
        updatedSpec := getResp.Namespace.Spec
        updateFn(updatedSpec)

        // Attempt update
        _, err := client.UpdateNamespace(ctx, &UpdateNamespaceRequest{
            Namespace: namespace,
            Spec: updatedSpec,
            ResourceVersion: getResp.Namespace.ResourceVersion,
        })

        if err == nil {
            return nil  // Success
        }

        // Check if conflict
        if isConflictError(err) {
            continue  // Retry
        }

        return err  // Other error
    }

    return errors.New("failed after retries")
}
```

---

### ⚠️ Critical Part #6: Connection Lifecycle

**Why Critical:**
- Resource leaks jika tidak di-close
- Connection pooling affects performance
- Health checking determines availability

**Resource Leak:**
```go
// ❌ BAD: No cleanup
func doWork() {
    client, _ := cloudclient.New(opts)
    client.CloudService().GetNamespace(...)
    // Connection leaked! goroutines leaked!
}

// ✅ GOOD: Always close
func doWork() {
    client, _ := cloudclient.New(opts)
    defer client.Close()
    client.CloudService().GetNamespace(...)
}
```

**Connection Pool Exhaustion:**
```go
// ❌ BAD: Create client per request
func handler(w http.ResponseWriter, r *http.Request) {
    client, _ := cloudclient.New(opts)
    defer client.Close()
    // Creates new connection each time!
}

// ✅ GOOD: Reuse client
var globalClient *cloudclient.Client

func init() {
    globalClient, _ = cloudclient.New(opts)
}

func handler(w http.ResponseWriter, r *http.Request) {
    // Reuse connection
    globalClient.CloudService().GetNamespace(...)
}
```

---

## Package Structure

```
temporal-cloud-sdk-go/
│
├── cloudclient/                 # Hand-written client library
│   ├── client.go               # Client struct & lifecycle (106 lines)
│   ├── options.go              # Configuration & compute (187 lines)
│   ├── apikey_credentials.go  # Authentication (79 lines)
│   ├── operation_id.go         # UUID injection (76 lines)
│   ├── client_test.go          # Unit tests
│   └── operation_id_test.go    # Operation ID tests
│
├── api/                        # Generated protobuf code
│   ├── cloudservice/v1/        # Main gRPC service
│   │   ├── service.pb.go       # Service definitions
│   │   ├── service_grpc.pb.go  # gRPC client/server
│   │   └── request_response.pb.go  # Request/Response types
│   │
│   ├── namespace/v1/           # Namespace domain
│   │   └── message.pb.go
│   │
│   ├── identity/v1/            # Users, Groups, Service Accounts
│   │   └── message.pb.go
│   │
│   ├── account/v1/             # Account management
│   │   └── message.pb.go
│   │
│   ├── region/v1/              # Region types
│   │   └── message.pb.go
│   │
│   ├── operation/v1/           # Async operation tracking
│   │   └── message.pb.go
│   │
│   ├── resource/v1/            # Common resource types
│   │   └── message.pb.go
│   │
│   ├── usage/v1/               # Billing & usage
│   │   └── message.pb.go
│   │
│   ├── nexus/v1/               # Nexus endpoints
│   │   └── message.pb.go
│   │
│   ├── sink/v1/                # Export sinks
│   │   └── message.pb.go
│   │
│   ├── connectivityrule/v1/    # Connectivity rules
│   │   └── message.pb.go
│   │
│   └── auditlog/v1/            # Audit log sinks
│       └── message.pb.go
│
├── internal/                   # Internal packages
│   └── retry/                  # Retry logic
│       ├── retry.go
│       └── config.go
│
├── proto/                      # Protobuf definitions (submodule)
│   └── cloud-api/              # github.com/temporalio/cloud-api
│
├── scripts/                    # Build scripts
│   └── update-protos.sh
│
├── buf.yaml                    # Buf configuration
├── buf.gen.yaml                # Code generation config
├── buf.lock                    # Dependency lock
├── go.mod                      # Go module
├── go.sum                      # Dependency checksums
└── README.md                   # Documentation
```

**Package Metrics:**

| Package | Files | Lines of Code | Purpose |
|---------|-------|---------------|---------|
| cloudclient | 4 | 348 | Client library core |
| api/cloudservice/v1 | 3 | ~500KB | gRPC service & types |
| api/*/v1 | 10 | ~1.2MB | Domain message types |
| internal/retry | 2 | ~150 | Retry logic |
| **Total (hand-written)** | 6 | ~500 | Non-generated code |

---

## Data Flow Architecture

### Request Flow (Write Operation)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        WRITE OPERATION FLOW                             │
│                   (Example: CreateNamespace)                            │
└─────────────────────────────────────────────────────────────────────────┘

1. User Code
   ↓
   req := &CreateNamespaceRequest{
       Spec: &NamespaceSpec{...},
       AsyncOperationId: "",  // Empty
   }

   resp, err := client.CloudService().CreateNamespace(ctx, req)

2. gRPC Client Invocation
   ↓
   invoke: "/temporal.api.cloud.cloudservice.v1.CloudService/CreateNamespace"

3. Interceptor Chain (Sequential)
   ↓
   ┌──────────────────────────────────────┐
   │ [1] API Version Metadata Injector   │
   │                                      │
   │ Input:  ctx                          │
   │ Output: ctx + metadata{             │
   │           "temporal-cloud-api-       │
   │            version": "v0.10.0"       │
   │         }                            │
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │ [2] Operation ID Setter              │
   │                                      │
   │ Input:  req.AsyncOperationId = ""    │
   │ Logic:  Protobuf reflection          │
   │         - Find field "async_op_id"   │
   │         - Check if empty             │
   │         - Generate UUID              │
   │ Output: req.AsyncOperationId =       │
   │         "550e8400-e29b-41d4-..."     │
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │ [3] Retry Interceptor                │
   │                                      │
   │ for attempt in 0..7 {                │
   │     err := invoker(...)              │
   │     if err == nil { return }         │
   │     if !retriable { return err }     │
   │     sleep(backoff)                   │
   │ }                                    │
   └──────────────┬───────────────────────┘
                  ↓

4. Per-RPC Credentials
   ↓
   ┌──────────────────────────────────────┐
   │ apikeyCreds.GetRequestMetadata()     │
   │                                      │
   │ - Validate TLS security              │
   │ - Call APIKeyReader.GetAPIKey(ctx)   │
   │ - Return: {"Authorization":          │
   │            "Bearer tcld.xxx..."}     │
   └──────────────┬───────────────────────┘
                  ↓

5. gRPC Transport Layer
   ↓
   ┌──────────────────────────────────────┐
   │ Serialization                        │
   │                                      │
   │ - Marshal request to Protobuf binary │
   │ - Attach headers:                    │
   │   :method: POST                      │
   │   :path: /temporal.api.cloud...      │
   │   authorization: Bearer xxx          │
   │   temporal-cloud-api-version: v0.10.0│
   │   content-type: application/grpc+proto│
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │ TLS Encryption                       │
   │                                      │
   │ - Establish TLS 1.2/1.3 connection   │
   │ - Encrypt HTTP/2 frame               │
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │ Network Transmission                 │
   │                                      │
   │ TCP → saas-api.tmprl.cloud:443       │
   └──────────────┬───────────────────────┘
                  ↓

6. Temporal Cloud API Server
   ↓
   ┌──────────────────────────────────────┐
   │ Request Processing                   │
   │                                      │
   │ - Validate API key                   │
   │ - Check API version                  │
   │ - Deserialize Protobuf               │
   │ - Validate request                   │
   │ - Create async operation             │
   │ - Enqueue background job             │
   │ - Return operation ID                │
   └──────────────┬───────────────────────┘
                  ↓

7. Response Path (Reverse)
   ↓
   ┌──────────────────────────────────────┐
   │ CreateNamespaceResponse              │
   │                                      │
   │ {                                    │
   │   "namespace": "my-namespace",       │
   │   "async_operation_id":              │
   │      "550e8400-e29b-41d4-..."        │
   │ }                                    │
   └──────────────┬───────────────────────┘
                  ↓
   Network → TLS Decrypt → Protobuf Unmarshal
                  ↓
   Return to User Code

8. User Code (Continuation)
   ↓
   // resp.AsyncOperationId available
   // Poll for completion
   for {
       opResp, _ := client.GetAsyncOperation(ctx, &GetAsyncOperationRequest{
           AsyncOperationId: resp.AsyncOperationId,
       })
       if opResp.State == STATE_FULFILLED { break }
       time.Sleep(1 * time.Second)
   }
```

### Response Flow (Read Operation)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        READ OPERATION FLOW                              │
│                     (Example: GetNamespace)                             │
└─────────────────────────────────────────────────────────────────────────┘

1. User Code
   ↓
   req := &GetNamespaceRequest{
       Namespace: "my-namespace",
   }

   resp, err := client.CloudService().GetNamespace(ctx, req)

2. gRPC Client → Interceptors (same as write)
   ↓
   - API Version Injector ✓
   - Operation ID Setter (skipped - no async_operation_id field)
   - Retry Interceptor ✓
   - Per-RPC Credentials ✓

3. Server Processing
   ↓
   - Validate API key
   - Check permissions
   - Fetch namespace from database
   - Return immediately (synchronous)

4. Response
   ↓
   GetNamespaceResponse{
       Namespace: {
           Namespace: "my-namespace",
           Spec: {...},
           State: "ACTIVE",
           ResourceVersion: "v42",
           CreatedTime: {...},
       }
   }

5. User Code
   ↓
   fmt.Printf("Namespace: %s\n", resp.Namespace.Namespace)
   // No polling needed - data available immediately
```

---

## Security Architecture

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      AUTHENTICATION ARCHITECTURE                        │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐
│ API Key Storage  │
├──────────────────┤
│ - Static String  │
│ - Vault          │
│ - AWS Secrets    │
│ - K8s Secret     │
└────────┬─────────┘
         │ read
         ▼
┌─────────────────────────┐
│   APIKeyReader          │
│   (Interface)           │
│                         │
│ GetAPIKey(ctx)          │
│   → string, error       │
└────────┬────────────────┘
         │ implemented by
         ▼
┌──────────────────────────────────┐
│ staticAPIKeyReader               │
│                                  │
│ - Stored in memory               │
│ - Fast access (no I/O)           │
│ - No rotation                    │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│ vaultAPIKeyReader                │
│                                  │
│ - Fetch from Vault on each call  │
│ - Supports rotation              │
│ - Network overhead               │
└──────────────────────────────────┘
         │ used by
         ▼
┌─────────────────────────────────────┐
│ apikeyCreds                         │
│ (credentials.PerRPCCredentials)     │
│                                     │
│ GetRequestMetadata(ctx):            │
│   1. CheckSecurityLevel(ctx)        │
│   2. reader.GetAPIKey(ctx)          │
│   3. Return {"Authorization":       │
│              "Bearer <key>"}        │
└────────┬────────────────────────────┘
         │ attached to
         ▼
┌──────────────────────────────┐
│ gRPC Request                 │
│                              │
│ Headers:                     │
│   authorization: Bearer xxx  │
│   ...                        │
└──────────────────────────────┘
```

### TLS Security

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         TLS SECURITY LAYERS                             │
└─────────────────────────────────────────────────────────────────────────┘

Layer 1: Transport Credentials
┌──────────────────────────────────────┐
│ TLS Configuration                    │
│                                      │
│ - MinVersion: TLS 1.2                │
│ - Preferred: TLS 1.3                 │
│ - CipherSuites: Strong only          │
│   - TLS_AES_128_GCM_SHA256           │
│   - TLS_AES_256_GCM_SHA384           │
│   - TLS_CHACHA20_POLY1305_SHA256     │
│ - ServerName: saas-api.tmprl.cloud   │
│ - Certificate Verification: Required │
└──────────────────────────────────────┘

Layer 2: Security Level Check
┌──────────────────────────────────────┐
│ credentials.CheckSecurityLevel()     │
│                                      │
│ Validates:                           │
│ - PrivacyAndIntegrity level          │
│ - Transport encryption active        │
│ - Prevents cleartext credentials     │
└──────────────────────────────────────┘

Layer 3: Certificate Pinning (Optional)
┌──────────────────────────────────────┐
│ Custom TLS Config                    │
│                                      │
│ tlsConfig := &tls.Config{            │
│     RootCAs: customCertPool,         │
│     VerifyPeerCertificate: func(...) │
│ }                                    │
└──────────────────────────────────────┘
```

### Authorization Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      AUTHORIZATION HIERARCHY                            │
└─────────────────────────────────────────────────────────────────────────┘

API Key
   │
   ├─ Belongs to: User or Service Account
   │
   ├─ Account-level Role:
   │     - admin     (full access)
   │     - developer (namespaces, limited users)
   │     - read      (read-only)
   │
   └─ Namespace-level Permissions:
         - admin  (full namespace control)
         - write  (workflow execution)
         - read   (view only)

Request Processing:
┌──────────────────────────────────────┐
│ 1. Validate API Key                  │
│    - Check expiry                    │
│    - Check disabled flag             │
│    - Lookup owner (user/SA)          │
└──────────────┬───────────────────────┘
               ▼
┌──────────────────────────────────────┐
│ 2. Check Account-level Permission    │
│    - Method requires: developer      │
│    - User has: admin ✓               │
└──────────────┬───────────────────────┘
               ▼
┌──────────────────────────────────────┐
│ 3. Check Namespace-level Permission  │
│    - Operation: UpdateNamespace      │
│    - Requires: write                 │
│    - User has: write ✓               │
└──────────────┬───────────────────────┘
               ▼
┌──────────────────────────────────────┐
│ 4. Execute Operation                 │
└──────────────────────────────────────┘
```

---

## Reliability Architecture

### Retry Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       RETRY STRATEGY DETAILS                            │
└─────────────────────────────────────────────────────────────────────────┘

Configuration:
┌──────────────────────────────────────┐
│ InitialInterval:    500ms            │
│ MaxInterval:        10s              │
│ BackoffCoefficient: 2.0              │
│ MaxRetries:         7                │
│ Jitter:             50%              │
└──────────────────────────────────────┘

Retry Timeline:
┌────────────────────────────────────────────────────────────────────────┐
│ Attempt │ Backoff Formula        │ Range (with jitter)   │ Cumulative │
├─────────┼────────────────────────┼───────────────────────┼────────────┤
│    1    │ 0ms                    │ 0ms                   │ 0ms        │
│    2    │ 500ms * 2^0 = 500ms    │ 250ms - 750ms         │ ~0.5s      │
│    3    │ 500ms * 2^1 = 1000ms   │ 500ms - 1500ms        │ ~1.5s      │
│    4    │ 500ms * 2^2 = 2000ms   │ 1000ms - 3000ms       │ ~3.5s      │
│    5    │ 500ms * 2^3 = 4000ms   │ 2000ms - 6000ms       │ ~7.5s      │
│    6    │ 500ms * 2^4 = 8000ms   │ 4000ms - 12000ms      │ ~15.5s     │
│    7    │ 500ms * 2^5 = 10000ms  │ 5000ms - 15000ms      │ ~25.5s     │
│         │ (capped at MaxInterval)│                       │            │
│    8    │ 10000ms                │ 5000ms - 15000ms      │ ~35.5s     │
└─────────┴────────────────────────┴───────────────────────┴────────────┘

Decision Tree:
┌──────────────────────────────────────┐
│ RPC Call                             │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Check Error Code                     │
└──────────────┬───────────────────────┘
               │
       ┌───────┴───────┐
       │               │
       ▼               ▼
┌──────────────┐  ┌──────────────┐
│ Retriable    │  │ Non-Retriable│
│              │  │              │
│ - 503        │  │ - 400        │
│ - 429        │  │ - 401        │
│ - 504        │  │ - 403        │
│ - 500        │  │ - 404        │
└──────┬───────┘  └──────┬───────┘
       │                 │
       ▼                 ▼
┌──────────────┐  ┌──────────────┐
│ Retry with   │  │ Return Error │
│ Backoff      │  │ Immediately  │
└──────────────┘  └──────────────┘
```

### Circuit Breaker (User Implementation)

```go
// SDK tidak include circuit breaker built-in
// Users harus implement sendiri via interceptor

type CircuitBreaker struct {
    maxFailures int
    resetTimeout time.Duration

    failures int
    lastFailTime time.Time
    state string  // "closed", "open", "half-open"
    mu sync.Mutex
}

func (cb *CircuitBreaker) Interceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    cc *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    cb.mu.Lock()

    // Check circuit state
    if cb.state == "open" {
        if time.Since(cb.lastFailTime) > cb.resetTimeout {
            cb.state = "half-open"
        } else {
            cb.mu.Unlock()
            return errors.New("circuit breaker open")
        }
    }

    cb.mu.Unlock()

    // Execute request
    err := invoker(ctx, method, req, reply, cc, opts...)

    cb.mu.Lock()
    defer cb.mu.Unlock()

    if err != nil {
        cb.failures++
        cb.lastFailTime = time.Now()

        if cb.failures >= cb.maxFailures {
            cb.state = "open"
        }
    } else {
        cb.failures = 0
        cb.state = "closed"
    }

    return err
}

// Usage
cb := &CircuitBreaker{
    maxFailures: 5,
    resetTimeout: 60 * time.Second,
}

client, _ := cloudclient.New(cloudclient.Options{
    APIKey: "...",
    GRPCDialOptions: []grpc.DialOption{
        grpc.WithUnaryInterceptor(cb.Interceptor),
    },
})
```

---

## API Version Management

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    API VERSIONING STRATEGY                              │
└─────────────────────────────────────────────────────────────────────────┘

SDK Version:  v0.7.0
API Version:  v0.10.0  (default)

Version Compatibility Matrix:
┌──────────────┬─────────────┬──────────────┬────────────────┐
│ SDK Version  │ API Version │ Compatible?  │ Notes          │
├──────────────┼─────────────┼──────────────┼────────────────┤
│ v0.7.0       │ v0.10.0     │ ✓ Yes        │ Default        │
│ v0.7.0       │ v0.9.0      │ ✓ Yes        │ Set APIVersion │
│ v0.7.0       │ v0.11.0     │ ⚠ Maybe      │ Forward compat │
│ v0.7.0       │ v1.0.0      │ ✗ No         │ Breaking       │
└──────────────┴─────────────┴──────────────┴────────────────┘

Version Negotiation:
┌──────────────────────────────────────┐
│ Client Request                       │
│                                      │
│ Headers:                             │
│   temporal-cloud-api-version: v0.10.0│
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ Server Version Check                 │
│                                      │
│ if requested_version not in supported:│
│     return 400 Bad Request           │
│ else:                                │
│     route to version handler         │
└──────────────────────────────────────┘

Custom API Version:
┌──────────────────────────────────────┐
│ client, _ := cloudclient.New(        │
│     cloudclient.Options{             │
│         APIKey: "...",               │
│         APIVersion: "v0.9.0",        │
│     },                               │
│ )                                    │
└──────────────────────────────────────┘
```

---

## Protobuf Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PROTOBUF GENERATION PIPELINE                         │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────┐
│ 1. Proto Definitions (Submodule)    │
│                                      │
│ .gitmodules                          │
│   └─ proto/cloud-api/                │
│       └─ github.com/temporalio/      │
│           cloud-api                  │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ 2. Buf Configuration                 │
│                                      │
│ buf.yaml:                            │
│   version: v1                        │
│   deps:                              │
│     - buf.build/googleapis/googleapis│
│     - buf.build/temporalio/api:v1.43.0│
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ 3. Code Generation                   │
│                                      │
│ buf.gen.yaml:                        │
│   plugins:                           │
│     - plugin: go                     │
│       out: .                         │
│       opt: paths=source_relative     │
│                                      │
│     - plugin: go-grpc                │
│       out: .                         │
│       opt: paths=source_relative     │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│ 4. Generated Files                   │
│                                      │
│ api/cloudservice/v1/                 │
│   ├─ service.pb.go       (111 KB)   │
│   ├─ service_grpc.pb.go  (120 KB)   │
│   └─ request_response.pb.go (364 KB)│
│                                      │
│ api/namespace/v1/                    │
│   └─ message.pb.go       (XX KB)    │
│                                      │
│ ... (11 domain packages)             │
└──────────────────────────────────────┘

Message Type Example:
┌──────────────────────────────────────────────────────────────┐
│ // Proto definition                                          │
│ message CreateNamespaceRequest {                             │
│   temporal.api.cloud.namespace.v1.NamespaceSpec spec = 1;    │
│   string async_operation_id = 2;                             │
│ }                                                             │
│                                                              │
│ // Generated Go code                                         │
│ type CreateNamespaceRequest struct {                         │
│     Spec             *namespace.NamespaceSpec `protobuf:"..."` │
│     AsyncOperationId string                   `protobuf:"..."` │
│ }                                                             │
│                                                              │
│ // Protobuf reflection methods (auto-generated)             │
│ func (x *CreateNamespaceRequest) ProtoReflect()              │
│     protoreflect.Message                                     │
│                                                              │
│ func (x *CreateNamespaceRequest) Descriptor()                │
│     protoreflect.MessageDescriptor                           │
└──────────────────────────────────────────────────────────────┘
```

---

## Testing Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          TESTING STRATEGY                               │
└─────────────────────────────────────────────────────────────────────────┘

Unit Tests:
┌──────────────────────────────────────┐
│ cloudclient/client_test.go           │
│                                      │
│ - Test client creation               │
│ - Test option validation             │
│ - Test mutual exclusivity            │
│ - Test default values                │
└──────────────────────────────────────┘

┌──────────────────────────────────────┐
│ cloudclient/operation_id_test.go     │
│                                      │
│ - Test UUID generation               │
│ - Test field reflection              │
│ - Test skip non-async requests       │
└──────────────────────────────────────┘

Mock Testing Pattern:
┌──────────────────────────────────────────────────────────────┐
│ type MockAPIKeyReader struct {                               │
│     apiKey string                                            │
│     err    error                                             │
│ }                                                             │
│                                                              │
│ func (m *MockAPIKeyReader) GetAPIKey(ctx) (string, error) { │
│     return m.apiKey, m.err                                   │
│ }                                                             │
│                                                              │
│ func TestWithMockReader(t *testing.T) {                      │
│     reader := &MockAPIKeyReader{                             │
│         apiKey: "test-key",                                  │
│     }                                                         │
│                                                              │
│     client, _ := cloudclient.New(cloudclient.Options{        │
│         APIKeyReader: reader,                                │
│         AllowInsecure: true,  // For testing                 │
│     })                                                        │
│                                                              │
│     // Test client behavior                                  │
│ }                                                             │
└──────────────────────────────────────────────────────────────┘

Integration Testing (User Responsibility):
┌──────────────────────────────────────┐
│ - Test against staging environment   │
│ - Test all CRUD operations           │
│ - Test pagination                    │
│ - Test error handling                │
│ - Test retry behavior                │
│ - Test async operation polling       │
│ - Test resource version conflicts    │
└──────────────────────────────────────┘
```

---

## Kesimpulan

Temporal Cloud SDK Go mengimplementasikan arsitektur yang:

1. ✅ **Modular**: Clear separation between client, API, dan internal packages
2. ✅ **Extensible**: Pluggable API key readers, custom interceptors
3. ✅ **Secure**: TLS enforcement, security level validation, bearer token auth
4. ✅ **Reliable**: Exponential backoff retry, jitter, idempotency
5. ✅ **Maintainable**: Minimal hand-written code (348 lines), generated protobuf
6. ✅ **Performance**: Connection pooling, lazy initialization, HTTP/2
7. ✅ **Observable**: Metadata injection, custom interceptors untuk tracing/logging

**Critical Points untuk Developers:**
- ALWAYS use `defer client.Close()`
- NEVER set `AllowInsecure=true` di production
- ALWAYS handle async operations dengan polling
- ALWAYS retry pada resource version conflicts
- NEVER reuse request objects (operation ID side effect)
- CONSIDER circuit breaker untuk production use
- MONITOR retry behavior untuk avoid retry storms
