# Amos::CreateProductInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **description** | **String** |  |  |
| **active** | **Boolean** | Ignored on create. Products are created active. | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::CreateProductInput.new(
  name: null,
  description: null,
  active: null,
  metadata: null
)
```

