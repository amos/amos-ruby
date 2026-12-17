# Amos::LegalEntityApplicationRequirement

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **requirement_type** | **String** |  | [optional] |
| **state** | **String** |  | [optional] |
| **message** | **String** |  | [optional] |
| **reason_code** | **String** |  | [optional] |
| **satisfied_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **waived_at** | **String** | Legacy UTC timestamp with second precision. | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::LegalEntityApplicationRequirement.new(
  id: null,
  requirement_type: null,
  state: null,
  message: null,
  reason_code: null,
  satisfied_at: 2026-09-30 10:11:12 UTC,
  waived_at: 2026-10-01 14:15:00 UTC,
  created_at: null,
  updated_at: null
)
```

