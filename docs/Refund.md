# Amos::Refund

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **account_id** | **String** |  | [optional] |
| **adjustment_reason** | [**PaymentAdjustmentReasonType**](PaymentAdjustmentReasonType.md) |  | [optional] |
| **amount** | **Integer** |  | [optional] |
| **billing_agreement_version_id** | **String** |  | [optional] |
| **currency** | **String** |  | [optional] |
| **customer_id** | **String** |  | [optional] |
| **description** | **String** |  | [optional] |
| **failure** | [**PaymentFailure**](PaymentFailure.md) |  | [optional] |
| **metadata** | [**NullablePaymentMetadata**](NullablePaymentMetadata.md) |  | [optional] |
| **original_transaction_id** | **String** |  | [optional] |
| **parent_transaction_id** | **String** |  | [optional] |
| **payment_intent_id** | **String** |  | [optional] |
| **payment_method_id** | **String** |  | [optional] |
| **payment_link_id** | **String** | Payment link that started this payment, when the payment came from one. | [optional] |
| **platform_fee** | **Integer** |  | [optional] |
| **source** | [**NullablePaymentSourceType**](NullablePaymentSourceType.md) |  | [optional] |
| **state** | [**RefundStateType**](RefundStateType.md) |  | [optional] |
| **statement_descriptor** | **String** |  | [optional] |
| **subscription_id** | **String** |  | [optional] |
| **succeeded_at** | **Time** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |
| **allowed_reverse_action** | **String** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::Refund.new(
  id: null,
  account_id: null,
  adjustment_reason: null,
  amount: null,
  billing_agreement_version_id: null,
  currency: null,
  customer_id: null,
  description: null,
  failure: null,
  metadata: null,
  original_transaction_id: null,
  parent_transaction_id: null,
  payment_intent_id: null,
  payment_method_id: null,
  payment_link_id: null,
  platform_fee: null,
  source: null,
  state: null,
  statement_descriptor: null,
  subscription_id: null,
  succeeded_at: null,
  created_at: null,
  updated_at: null,
  allowed_reverse_action: null
)
```

