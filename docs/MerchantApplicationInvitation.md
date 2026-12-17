# Amos::MerchantApplicationInvitation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **legal_entity_application_id** | **String** |  |  |
| **merchant_application_id** | **String** | The merchant application submitted using this link, if any. | [optional] |
| **email** | **String** |  |  |
| **state** | **String** |  |  |
| **expires_at** | **Time** |  |  |
| **created_at** | **Time** |  |  |
| **updated_at** | **Time** |  |  |

## Example

```ruby
require 'amos'

instance = Amos::MerchantApplicationInvitation.new(
  id: null,
  legal_entity_application_id: null,
  merchant_application_id: null,
  email: null,
  state: null,
  expires_at: null,
  created_at: null,
  updated_at: null
)
```

