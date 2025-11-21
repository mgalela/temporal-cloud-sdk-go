# Panduan Penggunaan Temporal Cloud SDK Go

## Daftar Isi
1. [Instalasi](#instalasi)
2. [Konfigurasi Dasar](#konfigurasi-dasar)
3. [Autentikasi](#autentikasi)
4. [Operasi Namespace](#operasi-namespace)
5. [Operasi User Management](#operasi-user-management)
6. [Operasi API Key Management](#operasi-api-key-management)
7. [Operasi Service Account](#operasi-service-account)
8. [Operasi User Groups](#operasi-user-groups)
9. [Operasi Nexus Endpoints](#operasi-nexus-endpoints)
10. [Operasi Export Sinks](#operasi-export-sinks)
11. [Operasi Connectivity Rules](#operasi-connectivity-rules)
12. [Operasi Audit Log Sinks](#operasi-audit-log-sinks)
13. [Account & Usage Monitoring](#account--usage-monitoring)
14. [Error Handling & Best Practices](#error-handling--best-practices)
15. [Advanced Configuration](#advanced-configuration)

---

## Instalasi

### Requirements
- **Go version**: 1.19 atau lebih tinggi
- **Network**: Akses ke `saas-api.tmprl.cloud:443`
- **Credentials**: Temporal Cloud API Key

### Install via Go Modules

```bash
go get go.temporal.io/cloud-sdk
```

### Verify Installation

```go
package main

import (
    "fmt"
    "go.temporal.io/cloud-sdk/cloudclient"
)

func main() {
    fmt.Println("Temporal Cloud SDK imported successfully")
}
```

---

## Konfigurasi Dasar

### Minimal Configuration

```go
package main

import (
    "context"
    "fmt"
    "log"

    "go.temporal.io/cloud-sdk/cloudclient"
)

func main() {
    // Buat client dengan konfigurasi minimal
    client, err := cloudclient.New(cloudclient.Options{
        APIKey: "your-temporal-cloud-api-key",
    })
    if err != nil {
        log.Fatalf("Failed to create client: %v", err)
    }
    defer client.Close()

    // Client siap digunakan
    ctx := context.Background()

    // Example: Get account info
    resp, err := client.CloudService().GetAccount(ctx, &cloudservice.GetAccountRequest{})
    if err != nil {
        log.Fatalf("Failed to get account: %v", err)
    }

    fmt.Printf("Account ID: %s\n", resp.Account.Id)
}
```

### Full Configuration

```go
import (
    "crypto/tls"
    "time"

    "go.temporal.io/cloud-sdk/cloudclient"
    "google.golang.org/grpc"
    "google.golang.org/grpc/keepalive"
)

func createClient() (*cloudclient.Client, error) {
    return cloudclient.New(cloudclient.Options{
        // Authentication
        APIKey: "your-api-key",

        // Endpoint (default: saas-api.tmprl.cloud:443)
        HostPort: "saas-api.tmprl.cloud:443",

        // API Version (default: v0.10.0)
        APIVersion: "v0.10.0",

        // TLS Configuration
        TLSConfig: &tls.Config{
            MinVersion: tls.VersionTLS12,
        },

        // Custom User-Agent prefix
        UserAgent: "my-app/1.0.0",

        // Retry Configuration
        DisableRetry: false,  // Enable automatic retry

        // Advanced gRPC Options
        GRPCDialOptions: []grpc.DialOption{
            grpc.WithKeepaliveParams(keepalive.ClientParameters{
                Time:                10 * time.Second,
                Timeout:             3 * time.Second,
                PermitWithoutStream: true,
            }),
        },
    })
}
```

### Configuration dari Environment Variables

```go
import (
    "os"
    "go.temporal.io/cloud-sdk/cloudclient"
)

func createClientFromEnv() (*cloudclient.Client, error) {
    apiKey := os.Getenv("TEMPORAL_CLOUD_API_KEY")
    if apiKey == "" {
        return nil, errors.New("TEMPORAL_CLOUD_API_KEY not set")
    }

    opts := cloudclient.Options{
        APIKey: apiKey,
    }

    // Optional: Custom endpoint
    if endpoint := os.Getenv("TEMPORAL_CLOUD_ENDPOINT"); endpoint != "" {
        opts.HostPort = endpoint
    }

    // Optional: Custom API version
    if version := os.Getenv("TEMPORAL_CLOUD_API_VERSION"); version != "" {
        opts.APIVersion = version
    }

    return cloudclient.New(opts)
}
```

---

## Autentikasi

### Static API Key

```go
client, err := cloudclient.New(cloudclient.Options{
    APIKey: "tcld.xxxxx-xxxxx-xxxxx",
})
```

### Dynamic API Key (Key Rotation Support)

```go
// Implement APIKeyReader interface
type VaultAPIKeyReader struct {
    vaultClient *vault.Client
    secretPath  string
}

func (r *VaultAPIKeyReader) GetAPIKey(ctx context.Context) (string, error) {
    // Retrieve API key from Vault
    secret, err := r.vaultClient.Logical().Read(r.secretPath)
    if err != nil {
        return "", fmt.Errorf("failed to read vault secret: %w", err)
    }

    apiKey, ok := secret.Data["api_key"].(string)
    if !ok {
        return "", errors.New("api_key not found in vault secret")
    }

    return apiKey, nil
}

// Usage
reader := &VaultAPIKeyReader{
    vaultClient: vaultClient,
    secretPath:  "secret/temporal/api-key",
}

client, err := cloudclient.New(cloudclient.Options{
    APIKeyReader: reader,
})
```

### Custom Credential Provider

```go
// Example: AWS Secrets Manager
import (
    "github.com/aws/aws-sdk-go/aws/session"
    "github.com/aws/aws-sdk-go/service/secretsmanager"
)

type AWSSecretsAPIKeyReader struct {
    client    *secretsmanager.SecretsManager
    secretID  string
}

func (r *AWSSecretsAPIKeyReader) GetAPIKey(ctx context.Context) (string, error) {
    input := &secretsmanager.GetSecretValueInput{
        SecretId: aws.String(r.secretID),
    }

    result, err := r.client.GetSecretValueWithContext(ctx, input)
    if err != nil {
        return "", err
    }

    return *result.SecretString, nil
}

// Usage
sess := session.Must(session.NewSession())
smClient := secretsmanager.New(sess)

reader := &AWSSecretsAPIKeyReader{
    client:   smClient,
    secretID: "temporal-cloud-api-key",
}

client, _ := cloudclient.New(cloudclient.Options{
    APIKeyReader: reader,
})
```

---

## Operasi Namespace

### 1. Create Namespace

```go
import (
    "go.temporal.io/cloud-sdk/api/cloudservice/v1"
    "go.temporal.io/cloud-sdk/api/namespace/v1"
)

func createNamespace(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateNamespaceRequest{
        Spec: &namespace.NamespaceSpec{
            Name: "my-production-namespace",
            Regions: []string{
                "us-west-2",
                "us-east-1",
            },
            RetentionDays: 7,
            CertificateFilters: []*namespace.CertificateFilterSpec{
                {
                    CommonName: "*.mycompany.com",
                },
            },
            CustomSearchAttributes: map[string]*namespace.CustomSearchAttributeSpec{
                "CustomerId": {
                    Type: "Keyword",
                },
                "Priority": {
                    Type: "Int",
                },
            },
        },
    }

    resp, err := client.CloudService().CreateNamespace(ctx, req)
    if err != nil {
        return fmt.Errorf("failed to create namespace: %w", err)
    }

    fmt.Printf("Namespace creation initiated. Operation ID: %s\n",
        resp.AsyncOperationId)

    // Wait for operation to complete
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Get Namespace

```go
func getNamespace(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    req := &cloudservice.GetNamespaceRequest{
        Namespace: namespaceName,
    }

    resp, err := client.CloudService().GetNamespace(ctx, req)
    if err != nil {
        return err
    }

    ns := resp.Namespace
    fmt.Printf("Namespace: %s\n", ns.Namespace)
    fmt.Printf("State: %s\n", ns.State)
    fmt.Printf("Regions: %v\n", ns.Spec.Regions)
    fmt.Printf("Retention Days: %d\n", ns.Spec.RetentionDays)
    fmt.Printf("Created: %s\n", ns.CreatedTime.AsTime())

    return nil
}
```

### 3. List Namespaces

```go
func listNamespaces(client *cloudclient.Client) error {
    ctx := context.Background()

    var allNamespaces []*namespace.Namespace
    pageToken := ""

    for {
        req := &cloudservice.GetNamespacesRequest{
            PageSize:  100,
            PageToken: pageToken,
        }

        resp, err := client.CloudService().GetNamespaces(ctx, req)
        if err != nil {
            return err
        }

        allNamespaces = append(allNamespaces, resp.Namespaces...)

        if resp.NextPageToken == "" {
            break
        }
        pageToken = resp.NextPageToken
    }

    fmt.Printf("Total namespaces: %d\n", len(allNamespaces))
    for _, ns := range allNamespaces {
        fmt.Printf("- %s (State: %s)\n", ns.Namespace, ns.State)
    }

    return nil
}
```

### 4. Update Namespace

```go
func updateNamespace(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    // First, get current namespace to get resource version
    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{
            Namespace: namespaceName,
        })
    if err != nil {
        return err
    }

    // Update namespace spec
    updatedSpec := getResp.Namespace.Spec
    updatedSpec.RetentionDays = 14  // Change retention to 14 days

    req := &cloudservice.UpdateNamespaceRequest{
        Namespace:       namespaceName,
        Spec:            updatedSpec,
        ResourceVersion: getResp.Namespace.ResourceVersion,  // For optimistic locking
    }

    resp, err := client.CloudService().UpdateNamespace(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Update initiated. Operation ID: %s\n", resp.AsyncOperationId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 5. Update Namespace Tags

```go
func updateNamespaceTags(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    // Get current namespace
    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{Namespace: namespaceName})
    if err != nil {
        return err
    }

    // Update tags
    req := &cloudservice.UpdateNamespaceTagsRequest{
        Namespace: namespaceName,
        Tags: map[string]string{
            "Environment": "production",
            "Team":        "platform",
            "CostCenter":  "engineering",
        },
        ResourceVersion: getResp.Namespace.ResourceVersion,
    }

    resp, err := client.CloudService().UpdateNamespaceTags(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 6. Add Region to Namespace

```go
func addNamespaceRegion(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    // Get current namespace
    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{Namespace: namespaceName})
    if err != nil {
        return err
    }

    req := &cloudservice.AddNamespaceRegionRequest{
        Namespace:       namespaceName,
        Region:          "eu-west-1",
        ResourceVersion: getResp.Namespace.ResourceVersion,
    }

    resp, err := client.CloudService().AddNamespaceRegion(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 7. Failover Namespace Region

```go
func failoverNamespace(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{Namespace: namespaceName})
    if err != nil {
        return err
    }

    req := &cloudservice.FailoverNamespaceRegionRequest{
        Namespace:       namespaceName,
        Region:          "us-east-1",  // Failover to this region
        ResourceVersion: getResp.Namespace.ResourceVersion,
    }

    resp, err := client.CloudService().FailoverNamespaceRegion(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 8. Rename Custom Search Attribute

```go
func renameSearchAttribute(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{Namespace: namespaceName})
    if err != nil {
        return err
    }

    req := &cloudservice.RenameCustomSearchAttributeRequest{
        Namespace:                namespaceName,
        ExistingCustomSearchAttributeName: "OldFieldName",
        NewCustomSearchAttributeName:      "NewFieldName",
        ResourceVersion:          getResp.Namespace.ResourceVersion,
    }

    resp, err := client.CloudService().RenameCustomSearchAttribute(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 9. Delete Namespace

```go
func deleteNamespace(client *cloudclient.Client, namespaceName string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetNamespace(ctx,
        &cloudservice.GetNamespaceRequest{Namespace: namespaceName})
    if err != nil {
        return err
    }

    req := &cloudservice.DeleteNamespaceRequest{
        Namespace:       namespaceName,
        ResourceVersion: getResp.Namespace.ResourceVersion,
    }

    resp, err := client.CloudService().DeleteNamespace(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Namespace deletion initiated. Operation ID: %s\n",
        resp.AsyncOperationId)

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi User Management

### 1. Create User

```go
import "go.temporal.io/cloud-sdk/api/identity/v1"

func createUser(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateUserRequest{
        Spec: &identity.UserSpec{
            Email: "user@example.com",
            AccountAccess: &identity.AccountAccess{
                Role: "admin",  // admin, developer, read
            },
        },
    }

    resp, err := client.CloudService().CreateUser(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("User created. ID: %s\n", resp.UserId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Get User

```go
func getUser(client *cloudclient.Client, userID string) error {
    ctx := context.Background()

    req := &cloudservice.GetUserRequest{
        UserId: userID,
    }

    resp, err := client.CloudService().GetUser(ctx, req)
    if err != nil {
        return err
    }

    user := resp.User
    fmt.Printf("User ID: %s\n", user.Id)
    fmt.Printf("Email: %s\n", user.Spec.Email)
    fmt.Printf("Account Role: %s\n", user.Spec.AccountAccess.Role)
    fmt.Printf("State: %s\n", user.State)

    return nil
}
```

### 3. List Users

```go
func listUsers(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.GetUsersRequest{
        PageSize: 100,
    }

    resp, err := client.CloudService().GetUsers(ctx, req)
    if err != nil {
        return err
    }

    for _, user := range resp.Users {
        fmt.Printf("- %s (%s) - %s\n",
            user.Spec.Email,
            user.Id,
            user.Spec.AccountAccess.Role)
    }

    return nil
}
```

### 4. Update User

```go
func updateUser(client *cloudclient.Client, userID string) error {
    ctx := context.Background()

    // Get current user
    getResp, err := client.CloudService().GetUser(ctx,
        &cloudservice.GetUserRequest{UserId: userID})
    if err != nil {
        return err
    }

    // Update spec
    updatedSpec := getResp.User.Spec
    updatedSpec.AccountAccess.Role = "developer"

    req := &cloudservice.UpdateUserRequest{
        UserId:          userID,
        Spec:            updatedSpec,
        ResourceVersion: getResp.User.ResourceVersion,
    }

    resp, err := client.CloudService().UpdateUser(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 5. Set User Namespace Access

```go
func setUserNamespaceAccess(client *cloudclient.Client, userID, namespace string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetUser(ctx,
        &cloudservice.GetUserRequest{UserId: userID})
    if err != nil {
        return err
    }

    req := &cloudservice.SetUserNamespaceAccessRequest{
        Namespace: namespace,
        UserId:    userID,
        Access: &identity.NamespaceAccess{
            Permission: "write",  // admin, write, read
        },
        ResourceVersion: getResp.User.ResourceVersion,
    }

    resp, err := client.CloudService().SetUserNamespaceAccess(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 6. Delete User

```go
func deleteUser(client *cloudclient.Client, userID string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetUser(ctx,
        &cloudservice.GetUserRequest{UserId: userID})
    if err != nil {
        return err
    }

    req := &cloudservice.DeleteUserRequest{
        UserId:          userID,
        ResourceVersion: getResp.User.ResourceVersion,
    }

    resp, err := client.CloudService().DeleteUser(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi API Key Management

### 1. Create API Key

```go
func createAPIKey(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateApiKeyRequest{
        Spec: &identity.ApiKeySpec{
            DisplayName: "Production API Key",
            OwnerId:     "user-id-or-service-account-id",
            OwnerType:   "user",  // atau "service-account"
            ExpiryTime: timestamppb.New(
                time.Now().Add(365 * 24 * time.Hour),  // 1 year
            ),
            Disabled: false,
        },
    }

    resp, err := client.CloudService().CreateApiKey(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("API Key created. ID: %s\n", resp.KeyId)
    fmt.Printf("Secret Token: %s\n", resp.Token)
    fmt.Printf("⚠️  Save this token! It won't be shown again.\n")

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Get API Key

```go
func getAPIKey(client *cloudclient.Client, keyID string) error {
    ctx := context.Background()

    req := &cloudservice.GetApiKeyRequest{
        KeyId: keyID,
    }

    resp, err := client.CloudService().GetApiKey(ctx, req)
    if err != nil {
        return err
    }

    key := resp.ApiKey
    fmt.Printf("Key ID: %s\n", key.Id)
    fmt.Printf("Display Name: %s\n", key.Spec.DisplayName)
    fmt.Printf("Owner: %s (%s)\n", key.Spec.OwnerId, key.Spec.OwnerType)
    fmt.Printf("Expires: %s\n", key.Spec.ExpiryTime.AsTime())
    fmt.Printf("Disabled: %t\n", key.Spec.Disabled)

    return nil
}
```

### 3. List API Keys

```go
func listAPIKeys(client *cloudclient.Client, ownerID string) error {
    ctx := context.Background()

    req := &cloudservice.GetApiKeysRequest{
        PageSize: 100,
        OwnerId:  ownerID,
    }

    resp, err := client.CloudService().GetApiKeys(ctx, req)
    if err != nil {
        return err
    }

    for _, key := range resp.ApiKeys {
        fmt.Printf("- %s (ID: %s) - Expires: %s - Disabled: %t\n",
            key.Spec.DisplayName,
            key.Id,
            key.Spec.ExpiryTime.AsTime().Format("2006-01-02"),
            key.Spec.Disabled)
    }

    return nil
}
```

### 4. Update API Key (Disable/Enable)

```go
func disableAPIKey(client *cloudclient.Client, keyID string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetApiKey(ctx,
        &cloudservice.GetApiKeyRequest{KeyId: keyID})
    if err != nil {
        return err
    }

    updatedSpec := getResp.ApiKey.Spec
    updatedSpec.Disabled = true

    req := &cloudservice.UpdateApiKeyRequest{
        KeyId:           keyID,
        Spec:            updatedSpec,
        ResourceVersion: getResp.ApiKey.ResourceVersion,
    }

    resp, err := client.CloudService().UpdateApiKey(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 5. Delete API Key

```go
func deleteAPIKey(client *cloudclient.Client, keyID string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetApiKey(ctx,
        &cloudservice.GetApiKeyRequest{KeyId: keyID})
    if err != nil {
        return err
    }

    req := &cloudservice.DeleteApiKeyRequest{
        KeyId:           keyID,
        ResourceVersion: getResp.ApiKey.ResourceVersion,
    }

    resp, err := client.CloudService().DeleteApiKey(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi Service Account

### 1. Create Service Account

```go
func createServiceAccount(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateServiceAccountRequest{
        Spec: &identity.ServiceAccountSpec{
            Name: "ci-cd-service-account",
            AccountAccess: &identity.AccountAccess{
                Role: "developer",
            },
        },
    }

    resp, err := client.CloudService().CreateServiceAccount(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Service Account created. ID: %s\n", resp.ServiceAccountId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Get Service Account

```go
func getServiceAccount(client *cloudclient.Client, saID string) error {
    ctx := context.Background()

    req := &cloudservice.GetServiceAccountRequest{
        ServiceAccountId: saID,
    }

    resp, err := client.CloudService().GetServiceAccount(ctx, req)
    if err != nil {
        return err
    }

    sa := resp.ServiceAccount
    fmt.Printf("Service Account ID: %s\n", sa.Id)
    fmt.Printf("Name: %s\n", sa.Spec.Name)
    fmt.Printf("Account Role: %s\n", sa.Spec.AccountAccess.Role)

    return nil
}
```

### 3. Set Service Account Namespace Access

```go
func setServiceAccountNamespaceAccess(
    client *cloudclient.Client,
    saID, namespace string,
) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetServiceAccount(ctx,
        &cloudservice.GetServiceAccountRequest{ServiceAccountId: saID})
    if err != nil {
        return err
    }

    req := &cloudservice.SetServiceAccountNamespaceAccessRequest{
        Namespace:        namespace,
        ServiceAccountId: saID,
        Access: &identity.NamespaceAccess{
            Permission: "write",
        },
        ResourceVersion: getResp.ServiceAccount.ResourceVersion,
    }

    resp, err := client.CloudService().SetServiceAccountNamespaceAccess(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi User Groups

### 1. Create User Group

```go
func createUserGroup(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateUserGroupRequest{
        Spec: &identity.UserGroupSpec{
            Name: "engineering-team",
            AccountAccess: &identity.AccountAccess{
                Role: "developer",
            },
        },
    }

    resp, err := client.CloudService().CreateUserGroup(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("User Group created. ID: %s\n", resp.GroupId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Add Member to User Group

```go
func addUserGroupMember(client *cloudclient.Client, groupID, userID string) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetUserGroup(ctx,
        &cloudservice.GetUserGroupRequest{GroupId: groupID})
    if err != nil {
        return err
    }

    req := &cloudservice.AddUserGroupMemberRequest{
        GroupId:         groupID,
        UserId:          userID,
        ResourceVersion: getResp.Group.ResourceVersion,
    }

    resp, err := client.CloudService().AddUserGroupMember(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 3. Get User Group Members

```go
func getUserGroupMembers(client *cloudclient.Client, groupID string) error {
    ctx := context.Background()

    req := &cloudservice.GetUserGroupMembersRequest{
        GroupId:  groupID,
        PageSize: 100,
    }

    resp, err := client.CloudService().GetUserGroupMembers(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Group has %d members:\n", len(resp.Users))
    for _, user := range resp.Users {
        fmt.Printf("- %s (%s)\n", user.Spec.Email, user.Id)
    }

    return nil
}
```

### 4. Set User Group Namespace Access

```go
func setUserGroupNamespaceAccess(
    client *cloudclient.Client,
    groupID, namespace string,
) error {
    ctx := context.Background()

    getResp, err := client.CloudService().GetUserGroup(ctx,
        &cloudservice.GetUserGroupRequest{GroupId: groupID})
    if err != nil {
        return err
    }

    req := &cloudservice.SetUserGroupNamespaceAccessRequest{
        Namespace: namespace,
        GroupId:   groupID,
        Access: &identity.NamespaceAccess{
            Permission: "write",
        },
        ResourceVersion: getResp.Group.ResourceVersion,
    }

    resp, err := client.CloudService().SetUserGroupNamespaceAccess(ctx, req)
    if err != nil {
        return err
    }

    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi Nexus Endpoints

### 1. Create Nexus Endpoint

```go
import "go.temporal.io/cloud-sdk/api/nexus/v1"

func createNexusEndpoint(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateNexusEndpointRequest{
        Spec: &nexus.EndpointSpec{
            Name: "payment-service-endpoint",
            Description: &nexus.Description{
                Description: "Endpoint for payment processing service",
            },
            TargetNamespace: "payment-namespace",
            TargetTaskQueue: "payment-tasks",
        },
    }

    resp, err := client.CloudService().CreateNexusEndpoint(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Nexus Endpoint created. ID: %s\n", resp.EndpointId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Get Nexus Endpoint

```go
func getNexusEndpoint(client *cloudclient.Client, endpointID string) error {
    ctx := context.Background()

    req := &cloudservice.GetNexusEndpointRequest{
        EndpointId: endpointID,
    }

    resp, err := client.CloudService().GetNexusEndpoint(ctx, req)
    if err != nil {
        return err
    }

    endpoint := resp.Endpoint
    fmt.Printf("Endpoint ID: %s\n", endpoint.Id)
    fmt.Printf("Name: %s\n", endpoint.Spec.Name)
    fmt.Printf("Target Namespace: %s\n", endpoint.Spec.TargetNamespace)
    fmt.Printf("Target Task Queue: %s\n", endpoint.Spec.TargetTaskQueue)

    return nil
}
```

---

## Operasi Export Sinks

### 1. Create Export Sink

```go
import "go.temporal.io/cloud-sdk/api/sink/v1"

func createExportSink(client *cloudclient.Client, namespace string) error {
    ctx := context.Background()

    req := &cloudservice.CreateNamespaceExportSinkRequest{
        Namespace: namespace,
        Spec: &sink.ExportSinkSpec{
            Name:               "s3-export-sink",
            Enabled:            true,
            DestinationType:    "s3",
            S3Sink: &sink.S3SinkSpec{
                BucketName:      "my-temporal-exports",
                Region:          "us-west-2",
                RoleArn:         "arn:aws:iam::123456789012:role/TemporalExportRole",
                KmsArn:          "arn:aws:kms:us-west-2:123456789012:key/...",
            },
        },
    }

    resp, err := client.CloudService().CreateNamespaceExportSink(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Export Sink created. ID: %s\n", resp.SinkId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Validate Export Sink

```go
func validateExportSink(client *cloudclient.Client, namespace, sinkID string) error {
    ctx := context.Background()

    req := &cloudservice.ValidateNamespaceExportSinkRequest{
        Namespace: namespace,
        SinkId:    sinkID,
    }

    resp, err := client.CloudService().ValidateNamespaceExportSink(ctx, req)
    if err != nil {
        return err
    }

    if resp.Valid {
        fmt.Println("Export Sink is valid")
    } else {
        fmt.Printf("Export Sink validation failed: %s\n", resp.ErrorMessage)
    }

    return nil
}
```

---

## Operasi Connectivity Rules

### 1. Create Connectivity Rule

```go
import "go.temporal.io/cloud-sdk/api/connectivityrule/v1"

func createConnectivityRule(client *cloudclient.Client, namespace string) error {
    ctx := context.Background()

    req := &cloudservice.CreateConnectivityRuleRequest{
        Namespace: namespace,
        Spec: &connectivityrule.ConnectivityRuleSpec{
            Name: "allow-vpn-access",
            Type: "ip",
            IpRule: &connectivityrule.IPRule{
                CidrBlocks: []string{
                    "10.0.0.0/8",
                    "172.16.0.0/12",
                },
            },
        },
    }

    resp, err := client.CloudService().CreateConnectivityRule(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Connectivity Rule created. ID: %s\n", resp.RuleId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

---

## Operasi Audit Log Sinks

### 1. Create Audit Log Sink

```go
import "go.temporal.io/cloud-sdk/api/auditlog/v1"

func createAuditLogSink(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.CreateAccountAuditLogSinkRequest{
        Spec: &auditlog.AuditLogSinkSpec{
            Name:    "security-audit-logs",
            Enabled: true,
            DestinationType: "kinesis",
            KinesisSink: &auditlog.KinesisSinkSpec{
                AwsAccountId: "123456789012",
                Region:       "us-east-1",
                RoleArn:      "arn:aws:iam::123456789012:role/AuditLogRole",
                StreamArn:    "arn:aws:kinesis:us-east-1:123456789012:stream/audit-logs",
            },
        },
    }

    resp, err := client.CloudService().CreateAccountAuditLogSink(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Audit Log Sink created. ID: %s\n", resp.SinkId)
    return waitForAsyncOperation(client, ctx, resp.AsyncOperationId)
}
```

### 2. Validate Audit Log Sink

```go
func validateAuditLogSink(client *cloudclient.Client, sinkID string) error {
    ctx := context.Background()

    req := &cloudservice.ValidateAccountAuditLogSinkRequest{
        SinkId: sinkID,
    }

    resp, err := client.CloudService().ValidateAccountAuditLogSink(ctx, req)
    if err != nil {
        return err
    }

    if resp.Valid {
        fmt.Println("Audit Log Sink is valid")
    } else {
        fmt.Printf("Validation failed: %s\n", resp.ErrorMessage)
    }

    return nil
}
```

---

## Account & Usage Monitoring

### 1. Get Account Information

```go
func getAccount(client *cloudclient.Client) error {
    ctx := context.Background()

    req := &cloudservice.GetAccountRequest{}

    resp, err := client.CloudService().GetAccount(ctx, req)
    if err != nil {
        return err
    }

    account := resp.Account
    fmt.Printf("Account ID: %s\n", account.Id)
    fmt.Printf("Support Tier: %s\n", account.Spec.SupportTier)
    fmt.Printf("Created: %s\n", account.CreatedTime.AsTime())

    return nil
}
```

### 2. Get Usage Information

```go
func getUsage(client *cloudclient.Client) error {
    ctx := context.Background()

    startTime := time.Now().AddDate(0, -1, 0)  // Last month
    endTime := time.Now()

    req := &cloudservice.GetUsageRequest{
        StartTime: timestamppb.New(startTime),
        EndTime:   timestamppb.New(endTime),
    }

    resp, err := client.CloudService().GetUsage(ctx, req)
    if err != nil {
        return err
    }

    fmt.Printf("Usage Summary for %s to %s:\n",
        startTime.Format("2006-01-02"),
        endTime.Format("2006-01-02"))

    for namespace, usage := range resp.Summary.ByNamespace {
        fmt.Printf("\nNamespace: %s\n", namespace)
        fmt.Printf("  Actions: %d\n", usage.Actions)
        fmt.Printf("  Storage GB-hours: %.2f\n", usage.StorageGbHours)
    }

    return nil
}
```

---

## Error Handling & Best Practices

### 1. Wait for Async Operations

```go
import (
    "go.temporal.io/cloud-sdk/api/operation/v1"
    "time"
)

func waitForAsyncOperation(
    client *cloudclient.Client,
    ctx context.Context,
    operationID string,
) error {
    ticker := time.NewTicker(1 * time.Second)
    defer ticker.Stop()

    timeout := time.After(5 * time.Minute)

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()

        case <-timeout:
            return fmt.Errorf("operation timed out after 5 minutes")

        case <-ticker.C:
            resp, err := client.CloudService().GetAsyncOperation(ctx,
                &cloudservice.GetAsyncOperationRequest{
                    AsyncOperationId: operationID,
                })
            if err != nil {
                return fmt.Errorf("failed to get operation status: %w", err)
            }

            switch resp.State {
            case operation.AsyncOperation_STATE_FULFILLED:
                fmt.Println("Operation completed successfully")
                return nil

            case operation.AsyncOperation_STATE_FAILED:
                return fmt.Errorf("operation failed: %s", resp.FailureReason)

            case operation.AsyncOperation_STATE_CANCELLED:
                return errors.New("operation was cancelled")

            case operation.AsyncOperation_STATE_PENDING,
                 operation.AsyncOperation_STATE_IN_PROGRESS:
                // Continue polling
                fmt.Printf("Operation %s: %s\n", operationID, resp.State)
            }
        }
    }
}
```

### 2. Graceful Error Handling

```go
import (
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)

func handleGRPCError(err error) {
    if err == nil {
        return
    }

    st, ok := status.FromError(err)
    if !ok {
        // Not a gRPC error
        fmt.Printf("Non-gRPC error: %v\n", err)
        return
    }

    switch st.Code() {
    case codes.Unauthenticated:
        fmt.Println("Authentication failed. Check your API key.")

    case codes.PermissionDenied:
        fmt.Println("Permission denied. Check your access level.")

    case codes.NotFound:
        fmt.Println("Resource not found.")

    case codes.AlreadyExists:
        fmt.Println("Resource already exists.")

    case codes.FailedPrecondition:
        fmt.Println("Operation failed precondition check.")
        fmt.Printf("Details: %s\n", st.Message())

    case codes.ResourceExhausted:
        fmt.Println("Rate limit exceeded. Retry after some time.")

    case codes.Unavailable:
        fmt.Println("Service temporarily unavailable. Will retry automatically.")

    default:
        fmt.Printf("Error: %s (Code: %s)\n", st.Message(), st.Code())
    }
}
```

### 3. Context Management

```go
func createNamespaceWithTimeout(client *cloudclient.Client) error {
    // Create context with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    req := &cloudservice.CreateNamespaceRequest{
        Spec: &namespace.NamespaceSpec{
            Name:          "my-namespace",
            Regions:       []string{"us-west-2"},
            RetentionDays: 7,
        },
    }

    resp, err := client.CloudService().CreateNamespace(ctx, req)
    if err != nil {
        if ctx.Err() == context.DeadlineExceeded {
            return errors.New("request timed out after 30 seconds")
        }
        return err
    }

    // Wait for operation with separate timeout
    waitCtx, waitCancel := context.WithTimeout(
        context.Background(),
        5*time.Minute,
    )
    defer waitCancel()

    return waitForAsyncOperation(client, waitCtx, resp.AsyncOperationId)
}
```

### 4. Retry dengan Exponential Backoff (Manual)

```go
func retryOperation(operation func() error, maxRetries int) error {
    var err error
    backoff := 1 * time.Second

    for attempt := 0; attempt <= maxRetries; attempt++ {
        err = operation()
        if err == nil {
            return nil
        }

        // Check if error is retriable
        st, ok := status.FromError(err)
        if !ok {
            return err  // Not a gRPC error, don't retry
        }

        switch st.Code() {
        case codes.Unavailable, codes.ResourceExhausted, codes.DeadlineExceeded:
            // Retriable errors
            if attempt < maxRetries {
                fmt.Printf("Attempt %d failed, retrying in %s...\n",
                    attempt+1, backoff)
                time.Sleep(backoff)
                backoff *= 2  // Exponential backoff
                continue
            }
        default:
            // Non-retriable error
            return err
        }
    }

    return fmt.Errorf("operation failed after %d attempts: %w", maxRetries, err)
}

// Usage
err := retryOperation(func() error {
    resp, err := client.CloudService().GetNamespace(ctx, req)
    return err
}, 3)
```

### 5. Resource Version Conflict Handling

```go
func updateNamespaceWithRetry(
    client *cloudclient.Client,
    namespaceName string,
    updateFunc func(*namespace.NamespaceSpec),
) error {
    maxRetries := 3

    for attempt := 0; attempt < maxRetries; attempt++ {
        // Get latest version
        getResp, err := client.CloudService().GetNamespace(
            context.Background(),
            &cloudservice.GetNamespaceRequest{
                Namespace: namespaceName,
            },
        )
        if err != nil {
            return err
        }

        // Apply update
        updatedSpec := getResp.Namespace.Spec
        updateFunc(updatedSpec)

        // Attempt update
        updateResp, err := client.CloudService().UpdateNamespace(
            context.Background(),
            &cloudservice.UpdateNamespaceRequest{
                Namespace:       namespaceName,
                Spec:            updatedSpec,
                ResourceVersion: getResp.Namespace.ResourceVersion,
            },
        )

        if err != nil {
            st, ok := status.FromError(err)
            if ok && st.Code() == codes.FailedPrecondition {
                // Resource version conflict, retry
                fmt.Printf("Resource version conflict, retrying (attempt %d)...\n",
                    attempt+1)
                time.Sleep(100 * time.Millisecond)
                continue
            }
            return err
        }

        // Success
        return waitForAsyncOperation(
            client,
            context.Background(),
            updateResp.AsyncOperationId,
        )
    }

    return errors.New("failed to update namespace after multiple retries")
}

// Usage
err := updateNamespaceWithRetry(client, "my-namespace", func(spec *namespace.NamespaceSpec) {
    spec.RetentionDays = 14
})
```

---

## Advanced Configuration

### 1. Custom Interceptors

```go
import "google.golang.org/grpc"

func loggingInterceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    cc *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    start := time.Now()

    fmt.Printf("[Request] %s\n", method)

    err := invoker(ctx, method, req, reply, cc, opts...)

    duration := time.Since(start)
    if err != nil {
        fmt.Printf("[Error] %s - %v (took %s)\n", method, err, duration)
    } else {
        fmt.Printf("[Success] %s (took %s)\n", method, duration)
    }

    return err
}

// Usage
client, err := cloudclient.New(cloudclient.Options{
    APIKey: "...",
    GRPCDialOptions: []grpc.DialOption{
        grpc.WithUnaryInterceptor(loggingInterceptor),
    },
})
```

### 2. Request Tracing

```go
func tracingInterceptor(
    ctx context.Context,
    method string,
    req interface{},
    reply interface{},
    cc *grpc.ClientConn,
    invoker grpc.UnaryInvoker,
    opts ...grpc.CallOption,
) error {
    // Generate trace ID
    traceID := uuid.NewString()

    // Inject trace ID into metadata
    ctx = metadata.AppendToOutgoingContext(
        ctx,
        "x-trace-id", traceID,
        "x-request-id", uuid.NewString(),
    )

    fmt.Printf("Trace ID: %s - Method: %s\n", traceID, method)

    return invoker(ctx, method, req, reply, cc, opts...)
}
```

### 3. Connection Keepalive

```go
import "google.golang.org/grpc/keepalive"

client, err := cloudclient.New(cloudclient.Options{
    APIKey: "...",
    GRPCDialOptions: []grpc.DialOption{
        grpc.WithKeepaliveParams(keepalive.ClientParameters{
            Time:                10 * time.Second,  // Send ping every 10s
            Timeout:             3 * time.Second,   // Wait 3s for ping ack
            PermitWithoutStream: true,              // Allow pings without active streams
        }),
    },
})
```

### 4. Custom TLS Configuration

```go
import (
    "crypto/tls"
    "crypto/x509"
    "os"
)

func createClientWithCustomTLS() (*cloudclient.Client, error) {
    // Load CA cert pool
    caCert, err := os.ReadFile("/path/to/ca-cert.pem")
    if err != nil {
        return nil, err
    }

    caCertPool := x509.NewCertPool()
    caCertPool.AppendCertsFromPEM(caCert)

    // Configure TLS
    tlsConfig := &tls.Config{
        RootCAs:    caCertPool,
        MinVersion: tls.VersionTLS13,
        CipherSuites: []uint16{
            tls.TLS_AES_128_GCM_SHA256,
            tls.TLS_AES_256_GCM_SHA384,
        },
    }

    return cloudclient.New(cloudclient.Options{
        APIKey:    os.Getenv("TEMPORAL_CLOUD_API_KEY"),
        TLSConfig: tlsConfig,
    })
}
```

### 5. Connection Pool Configuration

```go
import "google.golang.org/grpc"

client, err := cloudclient.New(cloudclient.Options{
    APIKey: "...",
    GRPCDialOptions: []grpc.DialOption{
        grpc.WithInitialWindowSize(1 << 20),      // 1MB
        grpc.WithInitialConnWindowSize(1 << 20),  // 1MB
        grpc.WithMaxMsgSize(4 << 20),             // 4MB max message size
    },
})
```

---

## Kesimpulan

Temporal Cloud SDK Go menyediakan interface yang powerful dan mudah digunakan untuk mengelola resource Temporal Cloud. Key takeaways:

1. ✅ **Simple Setup**: Minimal configuration untuk mulai
2. ✅ **Async Operations**: Write operations bersifat async, perlu polling
3. ✅ **Automatic Retry**: Built-in retry dengan exponential backoff
4. ✅ **Resource Versioning**: Optimistic concurrency control via resource versions
5. ✅ **Flexible Auth**: Support static dan dynamic API keys
6. ✅ **Production Ready**: TLS enforcement, connection pooling, keepalive
7. ✅ **Extensible**: Custom interceptors, metadata, dan gRPC options

**Best Practices:**
- Selalu gunakan `defer client.Close()`
- Handle async operations dengan proper timeout
- Implementasi retry logic untuk resource version conflicts
- Gunakan context untuk timeout dan cancellation
- Monitor errors dengan proper error handling
- Gunakan dynamic API key untuk production (rotation support)
