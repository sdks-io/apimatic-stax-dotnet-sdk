
# Getting Started with Stax (FattMerchant) API

## Introduction

API specification auto-generated from Laravel route definitions.
Base URL: https://apiprod.fattlabs.com
All routes require JWT authentication unless otherwise noted.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ApimaticStaxSDK --version 0.0.1
```

You can also view the package at:
https://www.nuget.org/packages/ApimaticStaxSDK/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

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

### Configuration-Based Initialization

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

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** Production |
| Environment2 | Development |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Team Users](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team-users.md)
* [Team API Keys](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team-api-keys.md)
* [Team Options](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team-options.md)
* [Team Registration](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team-registration.md)
* [Team Funding Accounts](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team-funding-accounts.md)
* [Invoice Schedule](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/invoice-schedule.md)
* [Dispute File](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/dispute-file.md)
* [Payment Method](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/payment-method.md)
* [Merchant Admin](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/merchant-admin.md)
* [User Admin](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/user-admin.md)
* [Web Payment](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/web-payment.md)
* [Self](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/self.md)
* [Team](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/team.md)
* [Webhook](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/webhook.md)
* [Transaction](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/transaction.md)
* [Invoice](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/invoice.md)
* [Customer](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/customer.md)
* [Item](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/item.md)
* [File](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/file.md)
* [Integration](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/integration.md)
* [Hello Sign](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/hello-sign.md)
* [Reporting](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/reporting.md)
* [Charge](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/charge.md)
* [Credit](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/credit.md)
* [Verify](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/verify.md)
* [Terminal](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/terminal.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/sandbox.md)
* [Cache](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/controllers/cache.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/apimatic-stax-dotnet-sdk/tree/0.0.1/doc/unix-date-time-converter.md)

