# Amos::RecurringPaymentResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **initial** | **String** | Whether this is the first payment in the series, as a string. | [optional] |
| **network_transaction_id** | **String** |  | [optional] |
| **transaction_link_id** | **String** |  | [optional] |
| **original_amount** | **Integer** | Initial recurring charge amount in minor units. Null if the stored value cannot be read as an integer.  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::RecurringPaymentResponse.new(
  initial: null,
  network_transaction_id: null,
  transaction_link_id: null,
  original_amount: null
)
```

