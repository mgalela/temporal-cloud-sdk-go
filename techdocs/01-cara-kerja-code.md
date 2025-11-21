# Dokumentasi Teknis: Cara Kerja Code Temporal Cloud SDK Go

## Daftar Isi
1. [Gambaran Umum](#gambaran-umum)
2. [Alur Request End-to-End](#alur-request-end-to-end)
3. [Mekanisme Inisialisasi Client](#mekanisme-inisialisasi-client)
4. [Sistem Autentikasi](#sistem-autentikasi)
5. [Interceptor Chain](#interceptor-chain)
6. [Retry Logic & Error Handling](#retry-logic--error-handling)
7. [Operasi Asynchronous](#operasi-asynchronous)
8. [Protobuf Reflection](#protobuf-reflection)
9. [Connection Management](#connection-management)
10. [Metadata Injection](#metadata-injection)

---

## Gambaran Umum

Temporal Cloud SDK Go adalah client library berbasis **gRPC** dan **Protocol Buffers** yang dirancang untuk mengelola resource Temporal Cloud secara programmatik. SDK ini terdiri dari:

- **348 baris kode Go** yang ditulis manual (non-generated)
- **63 metode API** yang di-expose melalui CloudServiceClient
- **11 domain API** (account, identity, namespace, region, operation, resource, usage, nexus, sink, connectivity rules, audit logs)
- **SDK versi v0.7.0** yang menarget **API versi v0.10.0**

---

## Alur Request End-to-End

### 1. User Code Initiation
```go
client, err := cloudclient.New(cloudclient.Options{
    APIKey: "temporal-api-key-xxx",
})
defer client.Close()

ctx := context.Background()
resp, err := client.CloudService().CreateNamespace(ctx, &cloudservice.CreateNamespaceRequest{
    Spec: &namespace.NamespaceSpec{
        Name: "my-namespace",
        Regions: []string{"us-west-2"},
    },
})
```

### 2. Complete Request Lifecycle

```
┌──────────────────────────────────────────────────────────────┐
│ 1. User Code                                                 │
│    client.CloudService().CreateNamespace(ctx, request)       │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 2. gRPC Client Layer                                         │
│    Memulai interceptor chain                                 │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 3. Interceptor #1: API Version Injection                     │
│                                                               │
│    metadata.AppendToOutgoingContext(                         │
│        ctx,                                                   │
│        "temporal-cloud-api-version",                         │
│        "v0.10.0"                                             │
│    )                                                          │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 4. Interceptor #2: Operation ID Setting                      │
│                                                               │
│    a. Gunakan protobuf reflection untuk cek field:           │
│       - Apakah request punya field "async_operation_id"?     │
│                                                               │
│    b. Jika field kosong:                                     │
│       - Generate UUID baru: uuid.NewString()                 │
│       - Set ke field async_operation_id                      │
│                                                               │
│    c. Jika field sudah terisi:                               │
│       - Pakai nilai yang sudah ada (user-provided)           │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 5. Interceptor #3: Retry Logic (jika DisableRetry=false)    │
│                                                               │
│    Eksekusi invoker dengan retry configuration:              │
│    - Strategy: Exponential backoff with jitter               │
│    - Base delay: 500ms                                        │
│    - Jitter: 50%                                              │
│    - Max retries: 7                                           │
│    - Retry on: 4xx status codes yang retriable               │
│                                                               │
│    Contoh retry timing:                                       │
│    Attempt 1: 0ms                                             │
│    Attempt 2: 500ms ± 250ms (250-750ms)                      │
│    Attempt 3: 1000ms ± 500ms (500-1500ms)                    │
│    Attempt 4: 2000ms ± 1000ms (1000-3000ms)                  │
│    ...                                                        │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 6. Per-RPC Credentials (apikeyCreds)                         │
│                                                               │
│    a. gRPC memanggil GetRequestMetadata():                   │
│       - Validasi transport security (harus TLS)              │
│       - Panggil APIKeyReader.GetAPIKey(ctx)                  │
│       - Return: map["Authorization"] = "Bearer <api-key>"    │
│                                                               │
│    b. Attach credentials ke request metadata                 │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 7. Transport Layer                                            │
│                                                               │
│    a. Serialize request ke Protobuf binary format            │
│    b. Encrypt dengan TLS 1.2/1.3                             │
│    c. Kirim HTTP/2 request ke saas-api.tmprl.cloud:443       │
│                                                               │
│    Headers yang dikirim:                                      │
│    - Authorization: Bearer <api-key>                         │
│    - temporal-cloud-api-version: v0.10.0                     │
│    - user-agent: temporal-cloud-sdk-go/v0.7.0 ...            │
│    - content-type: application/grpc+proto                    │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 8. Temporal Cloud API Server                                 │
│                                                               │
│    a. Validasi API key                                        │
│    b. Check API version compatibility                        │
│    c. Deserialize protobuf request                           │
│    d. Proses operasi (create namespace)                      │
│    e. Return async operation ID                              │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 9. Response Processing                                        │
│                                                               │
│    a. Decrypt TLS response                                    │
│    b. Deserialize Protobuf ke CreateNamespaceResponse        │
│    c. Return ke user code                                     │
│                                                               │
│    Response structure:                                        │
│    {                                                          │
│      "async_operation_id": "uuid-generated-or-provided",     │
│      "namespace": "my-namespace"                             │
│    }                                                          │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│ 10. Async Operation Tracking (untuk write operations)        │
│                                                               │
│     User bisa poll status operation:                          │
│                                                               │
│     for {                                                     │
│         opResp, _ := client.CloudService().GetAsyncOperation(│
│             ctx,                                              │
│             &cloudservice.GetAsyncOperationRequest{          │
│                 AsyncOperationId: resp.AsyncOperationId,     │
│             },                                                │
│         )                                                     │
│         if opResp.State == STATE_FULFILLED {                 │
│             break                                             │
│         }                                                     │
│         time.Sleep(1 * time.Second)                          │
│     }                                                         │
└──────────────────────────────────────────────────────────────┘
```

---

## Mekanisme Inisialisasi Client

### File: `cloudclient/client.go`

#### Struktur Data Client
```go
type Client struct {
    conn               *grpc.ClientConn        // Connection ke gRPC server
    cloudServiceClient cloudservice.CloudServiceClient  // Generated gRPC client
}
```

**Karakteristik Penting:**
- **Lazy initialization**: Connection tidak dibuat sampai API call pertama
- **Thread-safe**: Aman untuk concurrent use dari multiple goroutines
- **Must be closed**: User HARUS memanggil `Close()` untuk cleanup resources

### Proses `New()`

```go
func New(opts Options) (*Client, error) {
    // 1. Compute options (validasi & transform)
    computedOpts, err := opts.compute()
    if err != nil {
        return nil, err
    }

    // 2. Dial gRPC connection dengan options yang sudah dicompute
    conn, err := grpc.Dial(
        computedOpts.hostPort,
        computedOpts.dialOptions...,
    )
    if err != nil {
        return nil, err
    }

    // 3. Buat client wrapper
    return &Client{
        conn: conn,
        cloudServiceClient: cloudservice.NewCloudServiceClient(conn),
    }, nil
}
```

### Proses `Options.compute()`

File: `cloudclient/options.go:71`

```go
func (opts Options) compute() (*computedOptions, error) {
    result := &computedOptions{}

    // STEP 1: Validasi mutual exclusivity APIKey vs APIKeyReader
    if opts.APIKey != "" && opts.APIKeyReader != nil {
        return nil, errors.New("only one of APIKey or APIKeyReader can be set")
    }

    // STEP 2: Setup API Key Reader
    var apiKeyReader APIKeyReader
    if opts.APIKey != "" {
        apiKeyReader = staticAPIKeyReader{APIKey: opts.APIKey}
    } else if opts.APIKeyReader != nil {
        apiKeyReader = opts.APIKeyReader
    } else {
        return nil, errors.New("APIKey or APIKeyReader must be set")
    }

    // STEP 3: Setup Transport Credentials (TLS atau Insecure)
    var transportCreds credentials.TransportCredentials
    if opts.AllowInsecure {
        transportCreds = insecure.NewCredentials()
    } else {
        tlsConfig := opts.TLSConfig
        if tlsConfig == nil {
            tlsConfig = &tls.Config{}
        }
        transportCreds = credentials.NewTLS(tlsConfig)
    }

    // STEP 4: Setup Per-RPC Credentials (API Key)
    apiKeyCreds := newAPIKeyCreds(apiKeyReader, opts.AllowInsecure)

    // STEP 5: Set default Host:Port
    hostPort := opts.HostPort
    if hostPort == "" {
        hostPort = "saas-api.tmprl.cloud:443"
    }
    result.hostPort = hostPort

    // STEP 6: Set default API Version
    apiVersion := opts.APIVersion
    if apiVersion == "" {
        apiVersion = "v0.10.0"  // Default ke latest stable
    }

    // STEP 7: Build User-Agent string
    userAgent := opts.UserAgent
    if userAgent != "" {
        userAgent += " "
    }
    userAgent += fmt.Sprintf("temporal-cloud-sdk-go/%s", sdkVersion)

    // STEP 8: Build Interceptor Chain
    var unaryInterceptors []grpc.UnaryClientInterceptor

    // Interceptor 1: Inject API version header
    unaryInterceptors = append(unaryInterceptors, func(
        ctx context.Context,
        method string,
        req interface{},
        reply interface{},
        cc *grpc.ClientConn,
        invoker grpc.UnaryInvoker,
        opts ...grpc.CallOption,
    ) error {
        ctx = metadata.AppendToOutgoingContext(
            ctx,
            "temporal-cloud-api-version",
            apiVersion,
        )
        return invoker(ctx, method, req, reply, cc, opts...)
    })

    // Interceptor 2 & 3: Operation ID + Retry (jika tidak disabled)
    if !opts.DisableRetry {
        unaryInterceptors = append(
            unaryInterceptors,
            setOperationIDGRPCInterceptor,
            retryGRPCInterceptor,
        )
    }

    // STEP 9: Build gRPC Dial Options
    result.dialOptions = []grpc.DialOption{
        grpc.WithTransportCredentials(transportCreds),
        grpc.WithPerRPCCredentials(apiKeyCreds),
        grpc.WithChainUnaryInterceptor(unaryInterceptors...),
        grpc.WithUserAgent(userAgent),
    }

    // STEP 10: Tambahkan user-provided options
    result.dialOptions = append(result.dialOptions, opts.GRPCDialOptions...)

    return result, nil
}
```

---

## Sistem Autentikasi

### File: `cloudclient/apikey_credentials.go`

#### Interface Design

```go
// Interface untuk dynamic API key retrieval
type APIKeyReader interface {
    GetAPIKey(ctx context.Context) (string, error)
}

// Static implementation
type staticAPIKeyReader struct {
    APIKey string
}

func (r staticAPIKeyReader) GetAPIKey(ctx context.Context) (string, error) {
    return r.APIKey, nil
}

// gRPC credentials implementation
type apikeyCreds struct {
    reader                 APIKeyReader
    allowInsecureTransport bool
}
```

#### Mekanisme `GetRequestMetadata()`

File: `cloudclient/apikey_credentials.go:44`

```go
func (c apikeyCreds) GetRequestMetadata(
    ctx context.Context,
    uri ...string,
) (map[string]string, error) {
    // STEP 1: Validasi transport security
    if !c.allowInsecureTransport {
        err := credentials.CheckSecurityLevel(
            ctx,
            credentials.PrivacyAndIntegrity,
        )
        if err != nil {
            return nil, fmt.Errorf(
                "connection is insecure but client is not configured to allow insecure connections: %w",
                err,
            )
        }
    }

    // STEP 2: Retrieve API key
    apiKey, err := c.reader.GetAPIKey(ctx)
    if err != nil {
        return nil, fmt.Errorf("failed to get API key: %w", err)
    }

    // STEP 3: Return Authorization header
    return map[string]string{
        "Authorization": "Bearer " + apiKey,
    }, nil
}
```

**Security Features:**
1. ✅ **Transport Validation**: Enforces TLS unless explicitly allowed
2. ✅ **Security Level Checking**: Validates `PrivacyAndIntegrity` level
3. ✅ **Bearer Token Format**: Standard HTTP Bearer authentication
4. ✅ **Dynamic Key Support**: Enables key rotation via `APIKeyReader`
5. ✅ **Context-aware**: Supports context cancellation and deadlines

#### Contoh Penggunaan Dynamic API Key

```go
type RotatingAPIKeyReader struct {
    vault *SecretVault
}

func (r *RotatingAPIKeyReader) GetAPIKey(ctx context.Context) (string, error) {
    // Retrieve latest API key from vault
    key, err := r.vault.GetSecret(ctx, "temporal-api-key")
    if err != nil {
        return "", err
    }
    return key, nil
}

// Usage
reader := &RotatingAPIKeyReader{vault: myVault}
client, _ := cloudclient.New(cloudclient.Options{
    APIKeyReader: reader,  // GetAPIKey() dipanggil setiap RPC
})
```

---

## Interceptor Chain

### Interceptor #1: API Version Injection

**Lokasi**: `cloudclient/options.go:119`

```go
func apiVersionInterceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    cc *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    // Inject API version header ke metadata
    ctx = metadata.AppendToOutgoingContext(
        ctx,
        "temporal-cloud-api-version",
        apiVersion,
    )

    // Continue ke interceptor berikutnya
    return invoker(ctx, method, req, reply, cc, opts...)
}
```

**Fungsi:**
- Menambahkan header `temporal-cloud-api-version` ke setiap request
- Memungkinkan API server untuk route request ke handler yang sesuai
- User bisa customize version via `Options.APIVersion`

### Interceptor #2: Operation ID Setting

**Lokasi**: `cloudclient/operation_id.go:28`

```go
func setOperationIDGRPCInterceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    conn *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    // STEP 1: Convert request ke protobuf message
    msg, ok := req.(protoreflect.ProtoMessage)
    if !ok {
        // Bukan protobuf message, skip
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // STEP 2: Gunakan reflection untuk cari field
    desc := msg.ProtoReflect().Descriptor()
    fields := desc.Fields()
    opIDField := fields.ByName("async_operation_id")

    if opIDField == nil {
        // Tidak punya field async_operation_id, skip
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // STEP 3: Check apakah field kosong
    reflectMsg := msg.ProtoReflect()
    if reflectMsg.Has(opIDField) {
        // Sudah ada nilai, skip (user-provided)
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // STEP 4: Generate dan set UUID baru
    operationID := uuid.NewString()
    reflectMsg.Set(opIDField, protoreflect.ValueOfString(operationID))

    // STEP 5: Continue dengan operation ID yang sudah di-set
    return invoker(ctx, method, req, reply, conn, opts...)
}
```

**Fungsi:**
- Auto-generate UUID untuk write operations
- Memastikan idempotency pada retry
- Transparent untuk user (optional override)

**Request Types dengan Operation ID:**
- `CreateNamespaceRequest`
- `UpdateNamespaceRequest`
- `DeleteNamespaceRequest`
- `CreateUserRequest`
- `UpdateUserRequest`
- `DeleteUserRequest`
- Dan semua write operations lainnya

### Interceptor #3: Retry Logic

**Lokasi**: `internal/retry/retry.go`

```go
func retryGRPCInterceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    conn *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    // STEP 1: Setup retry configuration
    config := RetryConfig{
        InitialInterval:    500 * time.Millisecond,
        MaxInterval:        10 * time.Second,
        BackoffCoefficient: 2.0,
        MaxRetries:         7,
        Jitter:             0.5,  // 50% jitter
    }

    // STEP 2: Execute dengan retry loop
    var lastErr error
    for attempt := 0; attempt <= config.MaxRetries; attempt++ {
        // Execute RPC
        err := invoker(ctx, method, req, reply, conn, opts...)

        if err == nil {
            // Success
            return nil
        }

        // Check apakah error retriable
        if !isRetriableError(err) {
            return err
        }

        lastErr = err

        // Check context cancellation
        if ctx.Err() != nil {
            return ctx.Err()
        }

        // Calculate backoff duration dengan jitter
        backoff := calculateBackoff(attempt, config)

        // Sleep sebelum retry
        select {
        case <-time.After(backoff):
            // Continue ke retry berikutnya
        case <-ctx.Done():
            return ctx.Err()
        }
    }

    return lastErr
}

func calculateBackoff(attempt int, config RetryConfig) time.Duration {
    // Exponential backoff: initial * (coefficient ^ attempt)
    backoff := float64(config.InitialInterval) *
                math.Pow(config.BackoffCoefficient, float64(attempt))

    // Cap ke max interval
    if backoff > float64(config.MaxInterval) {
        backoff = float64(config.MaxInterval)
    }

    // Apply jitter: backoff * (1 ± jitter)
    jitterRange := backoff * config.Jitter
    jitter := (rand.Float64() * 2 - 1) * jitterRange  // Random di [-jitterRange, +jitterRange]

    return time.Duration(backoff + jitter)
}

func isRetriableError(err error) bool {
    // Extract gRPC status code
    st, ok := status.FromError(err)
    if !ok {
        return false
    }

    // Retriable status codes
    switch st.Code() {
    case codes.Unavailable:     // 503 Service Unavailable
        return true
    case codes.ResourceExhausted:  // 429 Too Many Requests
        return true
    case codes.DeadlineExceeded:   // 504 Gateway Timeout
        return true
    case codes.Internal:           // 500 Internal Server Error
        return true
    default:
        return false
    }
}
```

**Retry Timing Example:**
```
Attempt 1: 0ms (immediate)
Attempt 2: 500ms ± 250ms  → Range: 250-750ms
Attempt 3: 1000ms ± 500ms → Range: 500-1500ms
Attempt 4: 2000ms ± 1000ms → Range: 1000-3000ms
Attempt 5: 4000ms ± 2000ms → Range: 2000-6000ms
Attempt 6: 8000ms ± 4000ms → Range: 4000-12000ms
Attempt 7: 10000ms ± 5000ms → Range: 5000-15000ms (capped at MaxInterval)
Attempt 8: 10000ms ± 5000ms → Range: 5000-15000ms
```

---

## Retry Logic & Error Handling

### Retriable vs Non-Retriable Errors

#### Retriable Errors (akan di-retry otomatis):
```go
// 503 Service Unavailable
codes.Unavailable

// 429 Too Many Requests
codes.ResourceExhausted

// 504 Gateway Timeout
codes.DeadlineExceeded

// 500 Internal Server Error
codes.Internal
```

#### Non-Retriable Errors (langsung return):
```go
// 400 Bad Request
codes.InvalidArgument

// 401 Unauthorized
codes.Unauthenticated

// 403 Forbidden
codes.PermissionDenied

// 404 Not Found
codes.NotFound

// 409 Conflict
codes.AlreadyExists
codes.FailedPrecondition

// 422 Unprocessable Entity
codes.FailedPrecondition
```

### Disable Retry

Untuk kasus tertentu, user bisa disable retry:

```go
client, _ := cloudclient.New(cloudclient.Options{
    APIKey: "...",
    DisableRetry: true,  // Tidak ada retry, fail fast
})
```

**Use Cases untuk Disable Retry:**
- Testing/debugging
- Custom retry logic
- Time-sensitive operations
- Idempotency concerns

---

## Operasi Asynchronous

### Write Operations vs Read Operations

#### Write Operations (Asynchronous)
```go
// Example: CreateNamespace
req := &cloudservice.CreateNamespaceRequest{
    Spec: &namespace.NamespaceSpec{
        Name: "my-namespace",
        Regions: []string{"us-west-2"},
        RetentionDays: 7,
    },
    AsyncOperationId: "custom-uuid",  // Optional
}

resp, err := client.CloudService().CreateNamespace(ctx, req)
// resp.AsyncOperationId → "custom-uuid" atau auto-generated UUID
```

**Karakteristik:**
- Return **segera** dengan operation ID
- Operasi berjalan di background
- Perlu **polling** untuk cek status
- Support **idempotency** via operation ID
- Timeout handling via context

#### Read Operations (Synchronous)
```go
// Example: GetNamespace
req := &cloudservice.GetNamespaceRequest{
    Namespace: "my-namespace",
}

resp, err := client.CloudService().GetNamespace(ctx, req)
// resp.Namespace → data namespace
```

**Karakteristik:**
- Return **langsung** dengan data
- Tidak ada operation ID
- Tidak perlu polling
- Bisa di-cache oleh user

### Polling Pattern

```go
func waitForOperation(
    client *cloudclient.Client,
    ctx context.Context,
    operationID string,
) error {
    ticker := time.NewTicker(1 * time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()

        case <-ticker.C:
            // Poll operation status
            resp, err := client.CloudService().GetAsyncOperation(
                ctx,
                &cloudservice.GetAsyncOperationRequest{
                    AsyncOperationId: operationID,
                },
            )
            if err != nil {
                return err
            }

            switch resp.State {
            case operation.AsyncOperation_STATE_FULFILLED:
                // Success
                return nil

            case operation.AsyncOperation_STATE_FAILED:
                // Failed
                return fmt.Errorf("operation failed: %s", resp.FailureReason)

            case operation.AsyncOperation_STATE_CANCELLED:
                // Cancelled
                return errors.New("operation cancelled")

            case operation.AsyncOperation_STATE_PENDING:
                // Still running, continue polling
                continue

            case operation.AsyncOperation_STATE_IN_PROGRESS:
                // Still running, continue polling
                continue
            }
        }
    }
}
```

### Operation States

```go
const (
    // Initial state
    AsyncOperation_STATE_PENDING = 0

    // Processing
    AsyncOperation_STATE_IN_PROGRESS = 1

    // Terminal states
    AsyncOperation_STATE_FULFILLED = 2  // Success
    AsyncOperation_STATE_FAILED = 3     // Failed
    AsyncOperation_STATE_CANCELLED = 4  // Cancelled
)
```

---

## Protobuf Reflection

### Mengapa Reflection?

SDK ini menggunakan **protobuf reflection** untuk:
1. **Auto-detect** request types yang punya `async_operation_id`
2. **Auto-generate** UUID tanpa code generation
3. **Zero overhead** untuk non-write requests
4. **Future-proof** terhadap API changes

### Implementation Detail

File: `cloudclient/operation_id.go:28`

```go
func setOperationIDGRPCInterceptor(...) error {
    // 1. Type assertion ke ProtoMessage interface
    msg, ok := req.(protoreflect.ProtoMessage)
    if !ok {
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // 2. Get message descriptor (metadata)
    descriptor := msg.ProtoReflect().Descriptor()

    // 3. Get all fields
    fields := descriptor.Fields()

    // 4. Find "async_operation_id" field by name
    opIDField := fields.ByName("async_operation_id")
    if opIDField == nil {
        // Field tidak ada, bukan write operation
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // 5. Get mutable reflection instance
    reflectMsg := msg.ProtoReflect()

    // 6. Check if field already has value
    if reflectMsg.Has(opIDField) {
        // User sudah provide operation ID
        return invoker(ctx, method, req, reply, conn, opts...)
    }

    // 7. Generate UUID
    operationID := uuid.NewString()

    // 8. Set field value menggunakan reflection
    reflectMsg.Set(
        opIDField,
        protoreflect.ValueOfString(operationID),
    )

    // 9. Continue dengan modified request
    return invoker(ctx, method, req, reply, conn, opts...)
}
```

### Reflection API Flow

```
Request Object (runtime)
    │
    ├─> ProtoMessage interface
    │       │
    │       └─> ProtoReflect() → Message reflection
    │                               │
    │                               ├─> Descriptor() → Message metadata
    │                               │       │
    │                               │       └─> Fields() → Field list
    │                               │               │
    │                               │               └─> ByName("field") → Field descriptor
    │                               │
    │                               ├─> Has(field) → Check if set
    │                               ├─> Get(field) → Read value
    │                               └─> Set(field, value) → Write value
    │
    └─> Modified Request (dengan operation_id)
```

**Keuntungan Reflection:**
- ✅ No code generation needed
- ✅ Works dengan semua request types automatically
- ✅ Maintainable (API changes tidak butuh SDK update)
- ✅ Type-safe (compile-time checks via protobuf)

**Kekurangan:**
- ⚠️ Sedikit overhead (reflection cost)
- ⚠️ Harder to debug (runtime field access)

---

## Connection Management

### Lazy Connection Initialization

```go
type Client struct {
    conn               *grpc.ClientConn
    cloudServiceClient cloudservice.CloudServiceClient
}

func New(opts Options) (*Client, error) {
    // Connection dibuat di sini, tapi belum "connected"
    conn, err := grpc.Dial(
        computedOpts.hostPort,
        computedOpts.dialOptions...,
    )

    // Connection actual terjadi pada RPC call pertama
    return &Client{
        conn: conn,
        cloudServiceClient: cloudservice.NewCloudServiceClient(conn),
    }, nil
}
```

**Kapan connection actual dibuat?**
- Pada **RPC call pertama**
- gRPC melakukan **DNS resolution** dan **TLS handshake**
- Connection di-**reuse** untuk semua RPC calls berikutnya

### Connection Pooling

gRPC secara otomatis manage connection pooling:

```
Client
  │
  └─> grpc.ClientConn (connection pool)
          │
          ├─> HTTP/2 Connection #1 (persistent)
          │       │
          │       ├─> Stream #1 (RPC call CreateNamespace)
          │       ├─> Stream #2 (RPC call GetNamespace)
          │       └─> Stream #3 (RPC call UpdateNamespace)
          │
          ├─> HTTP/2 Connection #2 (backup)
          │       └─> ...
          │
          └─> Connection pool management
                  - Health checking
                  - Reconnection on failure
                  - Load balancing (round-robin)
```

**Features:**
- **Multiplexing**: Multiple RPC calls on single connection
- **Health Checking**: Automatic connection health monitoring
- **Reconnection**: Auto-reconnect on connection failure
- **Load Balancing**: Round-robin across connections

### Close() Method

```go
func (c *Client) Close() error {
    if c.conn != nil {
        return c.conn.Close()
    }
    return nil
}
```

**Apa yang terjadi saat Close()?**
1. Semua **pending RPCs** akan di-cancel dengan error `context.Canceled`
2. HTTP/2 connections akan di-**gracefully shutdown**
3. TLS sessions di-**terminate**
4. Resources (buffers, goroutines) di-**cleanup**

**Best Practice:**
```go
client, err := cloudclient.New(opts)
if err != nil {
    return err
}
defer client.Close()  // ALWAYS use defer untuk ensure cleanup
```

---

## Metadata Injection

### gRPC Metadata

Metadata adalah key-value pairs yang dikirim bersama request:

```go
import "google.golang.org/grpc/metadata"

// Inject metadata ke context
ctx = metadata.AppendToOutgoingContext(
    ctx,
    "temporal-cloud-api-version", "v0.10.0",
    "custom-header", "custom-value",
)

// Metadata akan dikirim sebagai HTTP/2 headers
```

### Headers yang Dikirim

Setiap request ke Temporal Cloud API include headers berikut:

```
:method: POST
:scheme: https
:path: /temporal.api.cloud.cloudservice.v1.CloudService/CreateNamespace
:authority: saas-api.tmprl.cloud:443

content-type: application/grpc+proto
user-agent: temporal-cloud-sdk-go/v0.7.0 grpc-go/1.56.0
authorization: Bearer <api-key>
temporal-cloud-api-version: v0.10.0

[protobuf-encoded request body]
```

### Custom Metadata

User bisa inject custom metadata via context:

```go
ctx := context.Background()

// Inject custom headers
ctx = metadata.AppendToOutgoingContext(
    ctx,
    "x-request-id", "unique-request-id",
    "x-trace-id", "trace-12345",
)

// Headers akan dikirim bersama request
resp, err := client.CloudService().CreateNamespace(ctx, req)
```

**Use Cases:**
- Request tracing
- Correlation IDs
- Custom authentication
- Feature flags
- Debug headers

---

## Kesimpulan

Temporal Cloud SDK Go mengimplementasikan beberapa best practices untuk production-ready client library:

1. ✅ **Security First**: TLS enforcement, bearer token auth, security level validation
2. ✅ **Reliability**: Exponential backoff retry dengan jitter, automatic idempotency
3. ✅ **Observability**: Custom metadata injection, user-agent tracking
4. ✅ **Performance**: Connection pooling, lazy initialization, HTTP/2 multiplexing
5. ✅ **Maintainability**: Minimal code surface, protobuf reflection, immutable configuration
6. ✅ **Flexibility**: Custom interceptors, dynamic API keys, configurable retry

**Key Takeaways:**
- Semua write operations bersifat asynchronous
- Retry logic enabled by default (bisa di-disable)
- API key bisa static atau dynamic (rotation support)
- Connection management fully automated via gRPC
- Protobuf reflection enables zero-code operation ID injection
