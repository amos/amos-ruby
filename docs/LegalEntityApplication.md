# Amos::LegalEntityApplication

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **legal_name** | **String** |  | [optional] |
| **organization_id** | **String** |  | [optional] |
| **legal_entity_id** | **String** | Set when the application is provisionally approved or approved and the legal entity is created.  | [optional] |
| **entity_type** | [**LegalEntityApplicationEntityType**](LegalEntityApplicationEntityType.md) |  | [optional] |
| **ownership_type** | [**LegalEntityApplicationOwnershipType**](LegalEntityApplicationOwnershipType.md) |  | [optional] |
| **contact_email** | **String** |  | [optional] |
| **contact_phone** | **String** |  | [optional] |
| **business_address_line1** | **String** |  | [optional] |
| **business_address_line2** | **String** |  | [optional] |
| **business_city** | **String** |  | [optional] |
| **business_state** | **String** |  | [optional] |
| **business_postal_code** | **String** |  | [optional] |
| **business_country** | **String** |  | [optional] |
| **state** | [**LegalEntityApplicationStateType**](LegalEntityApplicationStateType.md) |  | [optional] |
| **tax_id_last4** | **String** |  | [optional] |
| **approved_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **denied_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **needs_information_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **provisionally_approved_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **provisional_expires_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **decision_reason** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |
| **requirements** | [**Array&lt;LegalEntityApplicationRequirement&gt;**](LegalEntityApplicationRequirement.md) |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::LegalEntityApplication.new(
  id: null,
  legal_name: null,
  organization_id: null,
  legal_entity_id: null,
  entity_type: null,
  ownership_type: null,
  contact_email: null,
  contact_phone: null,
  business_address_line1: null,
  business_address_line2: null,
  business_city: null,
  business_state: null,
  business_postal_code: null,
  business_country: null,
  state: null,
  tax_id_last4: null,
  approved_at: null,
  denied_at: null,
  needs_information_at: null,
  provisionally_approved_at: null,
  provisional_expires_at: null,
  decision_reason: null,
  created_at: null,
  updated_at: null,
  requirements: null
)
```

