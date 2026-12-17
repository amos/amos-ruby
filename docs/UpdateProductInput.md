# Amos::UpdateProductInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  | [optional] |
| **description** | **String** |  | [optional] |
| **active** | **Boolean** | Ignored on update. This operation does not change the active flag. | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::UpdateProductInput.new(
  name: null,
  description: null,
  active: null,
  metadata: null
)
```

