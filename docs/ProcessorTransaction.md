# Amos::ProcessorTransaction

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **account_id** | **String** | Account the transaction was processed under. Null for setup intent verifications, which are scoped to the organization. | [optional] |
| **organization_id** | **String** | Organization the transaction belongs to. | [optional] |
| **approved** | **Boolean** |  | [optional] |
| **avs_check** | **String** |  | [optional] |
| **avs_check_message** | **String** |  | [optional] |
| **cvc_check** | **String** |  | [optional] |
| **cvc_check_message** | **String** |  | [optional] |
| **external_reference** | **String** |  | [optional] |
| **merchant_advice_code** | **String** |  | [optional] |
| **metadata** | [**NullablePaymentMetadata**](NullablePaymentMetadata.md) |  | [optional] |
| **payment_method_id** | **String** |  | [optional] |
| **processor_id** | **String** |  | [optional] |
| **payment_transaction_id** | **String** |  | [optional] |
| **payment_transaction_type** | **String** |  | [optional] |
| **processor_reference** | **String** |  | [optional] |
| **network_transaction_id** | **String** |  | [optional] |
| **transaction_link_id** | **String** |  | [optional] |
| **transaction_type** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::ProcessorTransaction.new(
  id: null,
  account_id: null,
  organization_id: null,
  approved: null,
  avs_check: null,
  avs_check_message: null,
  cvc_check: null,
  cvc_check_message: null,
  external_reference: null,
  merchant_advice_code: null,
  metadata: null,
  payment_method_id: null,
  processor_id: null,
  payment_transaction_id: null,
  payment_transaction_type: null,
  processor_reference: null,
  network_transaction_id: null,
  transaction_link_id: null,
  transaction_type: null,
  created_at: null,
  updated_at: null
)
```

