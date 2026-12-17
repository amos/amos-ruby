# Amos::PaymentIntent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **account_id** | **String** |  | [optional] |
| **amount** | **Integer** | Requested amount in the currency&#39;s minor units. | [optional] |
| **capture_method** | **String** | Null when a persisted capture method code is not recognized. | [optional] |
| **charge_id** | **String** |  | [optional] |
| **currency** | **String** |  | [optional] |
| **customer_id** | **String** |  | [optional] |
| **description** | **String** |  | [optional] |
| **metadata** | [**NullablePaymentMetadata**](NullablePaymentMetadata.md) |  | [optional] |
| **recurring_payment** | [**RecurringPaymentResponse**](RecurringPaymentResponse.md) |  | [optional] |
| **payment_method_id** | **String** |  | [optional] |
| **payment_link_id** | **String** |  | [optional] |
| **state** | **String** | A payment in &#x60;requires_review&#x60; is not confirmed as paid. A partial or conditional TRX approval, or an approval for a different amount, requires reconciliation before the payment can be treated as final. | [optional] |
| **retryable** | **Boolean** | Indicates whether the intent is eligible for retry based on its state and processor history. Use this value instead of inferring retryability from &#x60;state&#x60;. An uncertain processor outcome is not eligible for a new submission. | [optional] |
| **statement_descriptor** | **String** |  | [optional] |
| **subscription_id** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::PaymentIntent.new(
  id: null,
  account_id: null,
  amount: null,
  capture_method: null,
  charge_id: null,
  currency: null,
  customer_id: null,
  description: null,
  metadata: null,
  recurring_payment: null,
  payment_method_id: null,
  payment_link_id: null,
  state: null,
  retryable: null,
  statement_descriptor: null,
  subscription_id: null,
  created_at: null,
  updated_at: null
)
```

