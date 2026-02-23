
# Getting Started with Stax (FattMerchant) API

## Introduction

API specification auto-generated from Laravel route definitions.
Base URL: https://apiprod.fattlabs.com
All routes require JWT authentication unless otherwise noted.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-stax-sdk</artifactId>
  <version>0.0.3</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-stax-sdk/0.0.3

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import com.fattlabs.apiprod.Environment;
import com.fattlabs.apiprod.StaxFattMerchantApiClient;
import com.fattlabs.apiprod.authentication.BearerAuthModel;
import com.fattlabs.apiprod.exceptions.ApiException;
import com.fattlabs.apiprod.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        StaxFattMerchantApiClient client = new StaxFattMerchantApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerAuthCredentials(new BearerAuthModel.Builder(
                    "AccessToken"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Production |
| ENVIRONMENT2 | Development |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Team Users](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team-users.md)
* [Team API Keys](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team-api-keys.md)
* [Team Options](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team-options.md)
* [Team Registration](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team-registration.md)
* [Team Funding Accounts](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team-funding-accounts.md)
* [Invoice Schedule](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/invoice-schedule.md)
* [Dispute File](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/dispute-file.md)
* [Payment Method](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/payment-method.md)
* [Merchant Admin](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/merchant-admin.md)
* [User Admin](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/user-admin.md)
* [Web Payment](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/web-payment.md)
* [Self](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/self.md)
* [Team](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/team.md)
* [Webhook](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/webhook.md)
* [Transaction](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/transaction.md)
* [Invoice](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/invoice.md)
* [Customer](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/customer.md)
* [Item](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/item.md)
* [File](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/file.md)
* [Integration](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/integration.md)
* [Hello Sign](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/hello-sign.md)
* [Reporting](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/reporting.md)
* [Charge](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/charge.md)
* [Credit](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/credit.md)
* [Verify](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/verify.md)
* [Terminal](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/terminal.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/sandbox.md)
* [Cache](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/controllers/cache.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-stax-java-sdk/tree/0.0.3/doc/date-time-helper.md)

