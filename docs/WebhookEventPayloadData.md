# Amos::WebhookEventPayloadData

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **account** | [**Account**](Account.md) |  | [optional] |
| **legal_entity_application_information_request** | [**LegalEntityApplicationInformationRequest**](LegalEntityApplicationInformationRequest.md) |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::WebhookEventPayloadData.new(
  account: null,
  legal_entity_application_information_request: null
)
```

