
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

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

## Stax (FattMerchant) APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getSelfApi()` | Provides access to Self controller. | `SelfApi` |
| `getTeamApi()` | Provides access to Team controller. | `TeamApi` |
| `getTeamUsersApi()` | Provides access to TeamUsers controller. | `TeamUsersApi` |
| `getTeamApiKeysApi()` | Provides access to TeamApiKeys controller. | `TeamApiKeysApi` |
| `getTeamOptionsApi()` | Provides access to TeamOptions controller. | `TeamOptionsApi` |
| `getTeamRegistrationApi()` | Provides access to TeamRegistration controller. | `TeamRegistrationApi` |
| `getTeamFundingAccountsApi()` | Provides access to TeamFundingAccounts controller. | `TeamFundingAccountsApi` |
| `getWebhookApi()` | Provides access to Webhook controller. | `WebhookApi` |
| `getTransactionApi()` | Provides access to Transaction controller. | `TransactionApi` |
| `getInvoiceApi()` | Provides access to Invoice controller. | `InvoiceApi` |
| `getInvoiceScheduleApi()` | Provides access to InvoiceSchedule controller. | `InvoiceScheduleApi` |
| `getCustomerApi()` | Provides access to Customer controller. | `CustomerApi` |
| `getItemApi()` | Provides access to Item controller. | `ItemApi` |
| `getFileApi()` | Provides access to File controller. | `FileApi` |
| `getDisputeFileApi()` | Provides access to DisputeFile controller. | `DisputeFileApi` |
| `getPaymentMethodApi()` | Provides access to PaymentMethod controller. | `PaymentMethodApi` |
| `getIntegrationApi()` | Provides access to Integration controller. | `IntegrationApi` |
| `getHelloSignApi()` | Provides access to HelloSign controller. | `HelloSignApi` |
| `getReportingApi()` | Provides access to Reporting controller. | `ReportingApi` |
| `getChargeApi()` | Provides access to Charge controller. | `ChargeApi` |
| `getCreditApi()` | Provides access to Credit controller. | `CreditApi` |
| `getVerifyApi()` | Provides access to Verify controller. | `VerifyApi` |
| `getTerminalApi()` | Provides access to Terminal controller. | `TerminalApi` |
| `getMerchantAdminApi()` | Provides access to MerchantAdmin controller. | `MerchantAdminApi` |
| `getUserAdminApi()` | Provides access to UserAdmin controller. | `UserAdminApi` |
| `getSandboxApi()` | Provides access to Sandbox controller. | `SandboxApi` |
| `getCacheApi()` | Provides access to Cache controller. | `CacheApi` |
| `getWebPaymentApi()` | Provides access to WebPayment controller. | `WebPaymentApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBearerAuthCredentials()` | The credentials to use with BearerAuth. | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

