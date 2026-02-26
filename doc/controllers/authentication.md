# Authentication

CellPoint Digital's REST APIs use [OAuth 2.0](https://oauth.net/2/), via the [Private Key JWT flow](https://oauth.net/private-key-jwt/).

```ts
const authenticationApi = new AuthenticationApi(client);
```

## Class Name

`AuthenticationApi`


# Get-Access-Token

Retrieve an Access Token for desired scope using Private Key JWT Flow.

Prerequisites for Private Key JWT Flow:

1. CellPoint must be configured to use merchant's `jwks` (JSON Web Key Set) endpoint to validate Private JWT.

***Flow Diagram***

![diagram_001](media/diagram_001.png)

For more details, see Authorizations for this endpoint below:

```ts
async getAccessToken(
  grantType?: string,
  clientAssertionType?: string,
  clientId?: string,
  audience?: Audience,
  scope?: string,
  clientAssertion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TokenPost200Response>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | `string \| undefined` | Form, Optional | The type of grant requested. This must be `client_credentials`. |
| `clientAssertionType` | `string \| undefined` | Form, Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `clientId` | `string \| undefined` | Form, Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience \| undefined`](../../doc/models/audience.md) | Form, Optional | The intended audience for the client assertion. |
| `scope` | `string \| undefined` | Form, Optional | The requested permissions for the client. A space separated list of permissions. |
| `clientAssertion` | `string \| undefined` | Form, Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TokenPost200Response`](../../doc/models/token-post-200-response.md).

## Example Usage

```ts
const grantType = 'client_credentials';

const clientAssertionType = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer';

const clientId = 'abc93563';

const scope = 'orders:read orders:write';

const clientAssertion = 'jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4';

try {
  const response = await authenticationApi.getAccessToken(
    grantType,
    clientAssertionType,
    clientId,
    undefined,
    scope,
    clientAssertion
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 404 | Resource Not Found | `ApiError` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |

