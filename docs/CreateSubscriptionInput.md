# Amos::CreateSubscriptionInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Integer** |  | [optional] |
| **currency** | **String** |  | [optional] |
| **customer_id** | **String** |  | [optional] |
| **cycles** | **Integer** |  | [optional] |
| **interval** | [**SubscriptionIntervalType**](SubscriptionIntervalType.md) |  | [optional] |
| **interval_count** | **Integer** |  | [optional] |
| **payment_method_id** | **String** | Active payment method that belongs to the customer. | [optional] |
| **subscription_plan_id** | **String** |  | [optional] |
| **start_at** | **Integer** | Unix timestamp in seconds for when billing starts. Defaults to the current time. Must be within 5 minutes in the past and 1 year in the future. | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreateSubscriptionInput.new(
  amount: null,
  currency: null,
  customer_id: null,
  cycles: null,
  interval: null,
  interval_count: null,
  payment_method_id: null,
  subscription_plan_id: null,
  start_at: null,
  metadata: null
)
```

