# Amos::ExternalBankAccountIntentLinkToken

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **link_token** | **String** | Short-lived Plaid Link token used to open Link. |  |
| **mode** | **String** | How to open Link with this token. &#x60;new&#x60; is a new Link session, which can be Plaid&#39;s embedded Link. &#x60;update&#x60; re-opens the existing bank connection so the account owner can enter a micro-deposit code, and must be opened as a regular update-mode Link session, because Plaid&#39;s embedded Link does not support update mode.  |  |

## Example

```ruby
require 'amos'

instance = Amos::ExternalBankAccountIntentLinkToken.new(
  link_token: null,
  mode: null
)
```

