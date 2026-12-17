# Amos::CreateLegalEntityApplicationInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **root** | **Boolean** | Set to true to apply for the organization&#39;s first root legal entity. When omitted or false, the draft is for a submerchant and the organization must already have a root legal entity. | [optional] |
| **legal_name** | **String** |  | [optional] |
| **entity_type** | [**LegalEntityEntityType**](LegalEntityEntityType.md) |  | [optional] |
| **ownership_type** | [**LegalEntityOwnershipType**](LegalEntityOwnershipType.md) |  | [optional] |
| **tax_id** | **String** |  | [optional] |
| **contact_email** | **String** |  | [optional] |
| **contact_phone** | **String** |  | [optional] |
| **business_address_line1** | **String** |  | [optional] |
| **business_address_line2** | **String** |  | [optional] |
| **business_city** | **String** |  | [optional] |
| **business_state** | **String** |  | [optional] |
| **business_postal_code** | **String** |  | [optional] |
| **business_country** | **String** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreateLegalEntityApplicationInput.new(
  root: null,
  legal_name: null,
  entity_type: null,
  ownership_type: null,
  tax_id: null,
  contact_email: null,
  contact_phone: null,
  business_address_line1: null,
  business_address_line2: null,
  business_city: null,
  business_state: null,
  business_postal_code: null,
  business_country: null
)
```

