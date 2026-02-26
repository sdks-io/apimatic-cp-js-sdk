
# Client Assertion

Defines the requested permissions for the client.

*This model accepts additional fields of type unknown.*

## Structure

`ClientAssertion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | `string \| undefined` | Optional | The type of grant requested. This must be `client_credentials`. |
| `clientAssertionType` | `string \| undefined` | Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `clientId` | `string \| undefined` | Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience \| undefined`](../../doc/models/audience.md) | Optional | The intended audience for the client assertion. |
| `scope` | `string \| undefined` | Optional | The requested permissions for the client. A space separated list of permissions. |
| `clientAssertion` | `string \| undefined` | Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "grant_type": "client_credentials",
  "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
  "client_id": "abc93563",
  "audience": "payments",
  "scope": "orders:read orders:write",
  "client_assertion": "jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

