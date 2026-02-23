
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

## Code-Based Initialization

```csharp
using Microsoft.Extensions.Logging;
using StaxFattMerchantApi.Standard;
using StaxFattMerchantApi.Standard.Authentication;

namespace ConsoleApp;

StaxFattMerchantApiClient client = new StaxFattMerchantApiClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(StaxFattMerchantApi.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

## Configuration-Based Initialization

```csharp
using StaxFattMerchantApi.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = StaxFattMerchantApiClient
    .FromConfiguration(configuration.GetSection("StaxFattMerchantApi"));
```

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## Stax (FattMerchant) APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| SelfApi | Gets SelfApi. |
| TeamApi | Gets TeamApi. |
| TeamUsersApi | Gets TeamUsersApi. |
| TeamApiKeysApi | Gets TeamApiKeysApi. |
| TeamOptionsApi | Gets TeamOptionsApi. |
| TeamRegistrationApi | Gets TeamRegistrationApi. |
| TeamFundingAccountsApi | Gets TeamFundingAccountsApi. |
| WebhookApi | Gets WebhookApi. |
| TransactionApi | Gets TransactionApi. |
| InvoiceApi | Gets InvoiceApi. |
| InvoiceScheduleApi | Gets InvoiceScheduleApi. |
| CustomerApi | Gets CustomerApi. |
| ItemApi | Gets ItemApi. |
| FileApi | Gets FileApi. |
| DisputeFileApi | Gets DisputeFileApi. |
| PaymentMethodApi | Gets PaymentMethodApi. |
| IntegrationApi | Gets IntegrationApi. |
| HelloSignApi | Gets HelloSignApi. |
| ReportingApi | Gets ReportingApi. |
| ChargeApi | Gets ChargeApi. |
| CreditApi | Gets CreditApi. |
| VerifyApi | Gets VerifyApi. |
| TerminalApi | Gets TerminalApi. |
| MerchantAdminApi | Gets MerchantAdminApi. |
| UserAdminApi | Gets UserAdminApi. |
| SandboxApi | Gets SandboxApi. |
| CacheApi | Gets CacheApi. |
| WebPaymentApi | Gets WebPaymentApi. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| BearerAuthCredentials | Gets the credentials to use with BearerAuth. | [`IBearerAuthCredentials`](auth/oauth-2-bearer-token.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Stax (FattMerchant) APIClient using the values provided for the builder. | `Builder` |

## Stax (FattMerchant) APIClient Builder Class

Class to build instances of Stax (FattMerchant) APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `BearerAuthCredentials(Action<BearerAuthModel.Builder> action)` | Sets credentials for BearerAuth. | `Builder` |

