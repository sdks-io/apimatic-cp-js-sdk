
# Hpp Data

HPP data for the order.

*This model accepts additional fields of type unknown.*

## Structure

`HppData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pageType` | [`PageType \| undefined`](../../doc/models/page-type.md) | Optional | Type of page to use for the Hosted Payment Page.<br><br>**Default**: `PageType.FullPageRedirect` |
| `completionRedirect` | [`CompletionRedirect`](../../doc/models/completion-redirect.md) | Required | - |
| `callbackUrl` | `string \| undefined` | Optional | Url that should receive callback api calls. |
| `taxesAndFeesBreakdownPage` | [`TaxesAndFeesBreakdownPage`](../../doc/models/taxes-and-fees-breakdown-page.md) | Required | Information to fill the taxes and fees breakdown page. |
| `breadcrumbs` | [`Breadcrumb[]`](../../doc/models/breadcrumb.md) | Required | Breadcrumbs to show at the top of the page, indicating the buyer's progress through the entire booking and payment process. |
| `onSitePaymentsRequired` | [`InformationalPriceSection[] \| undefined`](../../doc/models/informational-price-section.md) | Optional | Payments that will be required when the buyer is physically present on-site.<br><br>These are not processed as part of this order and<br>all information passed in this node is purely for display purposes. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pageType": "FULL_PAGE_REDIRECT",
  "completionRedirect": {
    "successUrl": "https://merchant-site.com/payments/success",
    "cancelUrl": "https://merchant-site.com/payments/cancel",
    "failureUrl": "https://merchant-site.com/payments/failure",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "callbackUrl": "https://api.merchant-site.com/payments/cpd/callback",
  "taxesAndFeesBreakdownPage": {
    "sections": [
      {
        "type": "AIR",
        "rows": [
          {
            "title": "US Transportation Tax",
            "amount": {
              "currency": "USD",
              "value": 101,
              "exampleAdditionalProperty": {
                "key1": "val1",
                "key2": "val2"
              }
            },
            "amountDescriptor": "x3 Passengers",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "totalRow": {
          "title": "Total Taxes and Fees",
          "amount": {
            "currency": "USD",
            "value": 101,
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
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "breadcrumbs": [
    {
      "title": "Payment",
      "status": "IN_PROGRESS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "onSitePaymentsRequired": [
    {
      "type": "type4",
      "rows": [
        {
          "title": "title6",
          "amount": {
            "currency": "currency2",
            "value": 110,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "amountDescriptor": "amountDescriptor0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "totalRow": {
        "title": "title4",
        "amount": {
          "currency": "currency2",
          "value": 110,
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
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "type4",
      "rows": [
        {
          "title": "title6",
          "amount": {
            "currency": "currency2",
            "value": 110,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "amountDescriptor": "amountDescriptor0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "totalRow": {
        "title": "title4",
        "amount": {
          "currency": "currency2",
          "value": 110,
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
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

