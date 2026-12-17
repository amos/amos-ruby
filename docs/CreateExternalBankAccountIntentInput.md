# Amos::CreateExternalBankAccountIntentInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **merchant_application_id** | **String** | Merchant application this connect settles. Omit it for a payout account that is not part of an application.  | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreateExternalBankAccountIntentInput.new(
  merchant_application_id: null,
  metadata: null
)
```

