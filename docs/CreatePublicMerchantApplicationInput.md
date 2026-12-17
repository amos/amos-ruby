# Amos::CreatePublicMerchantApplicationInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **annual_transaction_volume** | [**AnnualTransactionVolume**](AnnualTransactionVolume.md) |  | [optional] |
| **average_transaction_amount** | [**AverageTransactionAmount**](AverageTransactionAmount.md) |  | [optional] |
| **allowed_payment_methods** | [**Array&lt;AllowedPaymentMethodInput&gt;**](AllowedPaymentMethodInput.md) |  | [optional] |
| **bank_account_number** | **String** |  | [optional] |
| **bank_routing_number** | **String** |  | [optional] |
| **business_category** | [**MerchantBusinessCategoryType**](MerchantBusinessCategoryType.md) |  | [optional] |
| **business_description** | **String** |  | [optional] |
| **city** | **String** |  | [optional] |
| **country_code** | **String** |  | [optional] |
| **customer_service_number** | **String** |  | [optional] |
| **dba_name** | **String** |  | [optional] |
| **legal_entity_application_id** | **String** |  | [optional] |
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
| **legal_entity_id** | **String** | Existing legal entity in the authenticated organization with an approved application. Takes precedence over legal_entity_application_id. | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreatePublicMerchantApplicationInput.new(
  annual_transaction_volume: null,
  average_transaction_amount: null,
  allowed_payment_methods: null,
  bank_account_number: null,
  bank_routing_number: null,
  business_category: null,
  business_description: null,
  city: null,
  country_code: null,
  customer_service_number: null,
  dba_name: null,
  legal_entity_application_id: null,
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
  website_url: null,
  legal_entity_id: null
)
```

