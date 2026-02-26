
# Buyer Fingerprint

Buyer fingerprint data.

*This model accepts additional fields of type unknown.*

## Structure

`BuyerFingerprint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deviceOs` | [`DeviceOs \| undefined`](../../doc/models/device-os.md) | Optional | The device operating system. |
| `cpu` | [`Cpu \| undefined`](../../doc/models/cpu.md) | Optional | Get type of CPU architecture from user-agent string. |
| `browserInfo` | [`BrowserInfo \| undefined`](../../doc/models/browser-info.md) | Optional | Information about the browser a buyer is using during their purchase. |
| `networkInfo` | [`NetworkInfo \| undefined`](../../doc/models/network-info.md) | Optional | Information about the users ip. |
| `fingerprints` | [`Fingerprint[] \| undefined`](../../doc/models/fingerprint.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "deviceOs": "IOS",
  "fingerprints": [
    {
      "fingerprint": "1234567890",
      "service": "Accertify",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "cpu": {
    "architecture": "architecture4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "browserInfo": {
    "cookieEnabled": false,
    "language": "language0",
    "screen": {
      "screenWidth": 38,
      "screenHeight": 58,
      "colorDepth": 32,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "userAgent": "userAgent4",
    "capabilities": {
      "supportsApplePay": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "networkInfo": {
    "ipAddress": "ipAddress2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

