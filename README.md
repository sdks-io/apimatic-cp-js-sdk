
# Getting Started with CellPoint API

## Introduction

Service for interacting with CellPoint Digital's Payment Orchestration Platform (POP).

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install apimatic-cp-sdk@0.0.1
```

For additional package details, see the [Npm page for the apimatic-cp-sdk@0.0.1 npm](https://www.npmjs.com/package/apimatic-cp-sdk/v/0.0.1).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| cpdIssuedJwtCredentials | [`CpdIssuedJwtCredentials`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md) | The credential object for cpdIssuedJwt |
| merchantIssuedJwtCredentials | [`MerchantIssuedJwtCredentials`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The credential object for merchantIssuedJwt |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import {
  Client,
  Environment,
  LogLevel,
  OauthScopeCpdIssuedJwt,
} from 'apimatic-cp-sdk';

const client = new Client({
  cpdIssuedJwtCredentials: {
    oauthClientId: 'OAuthClientId',
    oauthClientSecret: 'OAuthClientSecret',
    oauthScopes: [
      OauthScopeCpdIssuedJwt.Buyer,
      OauthScopeCpdIssuedJwt.Dashboardsview
    ]
  },
  merchantIssuedJwtCredentials: {
    accessToken: 'AccessToken'
  },
  timeout: 30000,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-cp-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-cp-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`cpdIssuedJWT (OAuth 2 Client Credentials Grant)`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md)
* [`merchantIssuedJWT (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Apple Pay](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/apple-pay.md)
* [Payment Methods](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/payment-methods.md)
* [Authentication](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/authentication.md)
* [Bulk](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/bulk.md)
* [Cards](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/cards.md)
* [Notes](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/notes.md)
* [Orders](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/orders.md)
* [Proxy](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/proxy.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Wallet](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/controllers/wallet.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/apimatic-cp-js-sdk/tree/0.0.1/doc/api-error.md)

