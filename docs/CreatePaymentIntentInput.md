# Amos::CreatePaymentIntentInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Integer** |  |  |
| **capture_method** | [**PaymentIntentCaptureMethodType**](PaymentIntentCaptureMethodType.md) |  | [optional] |
| **customer_id** | **String** |  | [optional] |
| **description** | **String** |  | [optional] |
| **statement_descriptor** | **String** |  | [optional] |
| **payment_link_id** | **String** | Active payment link on the account. Sets the payment source to payment_link. | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |
| **recurring_payment** | [**RecurringPayment**](RecurringPayment.md) |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreatePaymentIntentInput.new(
  amount: null,
  capture_method: null,
  customer_id: null,
  description: null,
  statement_descriptor: null,
  payment_link_id: null,
  metadata: null,
  recurring_payment: null
)
```

