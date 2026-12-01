# Amos::UpdateMerchantApplicationInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **annual_transaction_volume** | [**AnnualTransactionVolume**](AnnualTransactionVolume.md) |  | [optional] |
| **average_transaction_amount** | [**AverageTransactionAmount**](AverageTransactionAmount.md) |  | [optional] |
| **bank_account_number** | **String** |  | [optional] |
| **bank_routing_number** | **String** |  | [optional] |
| **business_category** | [**MerchantBusinessCategoryType**](MerchantBusinessCategoryType.md) |  | [optional] |
| **business_description** | **String** |  | [optional] |
| **city** | **String** |  | [optional] |
| **country_code** | **String** |  | [optional] |
| **customer_service_number** | **String** |  | [optional] |
| **dba_name** | **String** |  | [optional] |
| **max_transaction_amount** | **Integer** | Maximum single transaction amount in cents. Defaults to 1000000. | [optional] |
| **max_transaction_amount_reason** | **String** |  | [optional] |
| **postal_code** | **String** |  | [optional] |
| **primary_contact_email_address** | **String** |  | [optional] |
| **primary_contact_first_name** | **String** |  | [optional] |
| **primary_contact_last_name** | **String** |  | [optional] |
| **primary_contact_phone** | **String** |  | [optional] |
| **state_province** | **String** |  | [optional] |
| **street_address1** | **String** |  | [optional] |
| **street_address2** | **String** |  | [optional] |
| **support_email** | **String** |  | [optional] |
| **support_phone** | **String** |  | [optional] |
| **website_url** | **String** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::UpdateMerchantApplicationInput.new(
  annual_transaction_volume: null,
  average_transaction_amount: null,
  bank_account_number: null,
  bank_routing_number: null,
  business_category: null,
  business_description: null,
  city: null,
  country_code: null,
  customer_service_number: null,
  dba_name: null,
  max_transaction_amount: null,
  max_transaction_amount_reason: null,
  postal_code: null,
  primary_contact_email_address: null,
  primary_contact_first_name: null,
  primary_contact_last_name: null,
  primary_contact_phone: null,
  state_province: null,
  street_address1: null,
  street_address2: null,
  support_email: null,
  support_phone: null,
  website_url: null
)
```

