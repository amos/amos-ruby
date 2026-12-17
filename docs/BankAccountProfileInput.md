# Amos::BankAccountProfileInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **account_holder_name** | **String** | Name of the account holder. A blank name is stored as ACCOUNT HOLDER. Digits and punctuation are allowed.  | [optional] |
| **account_holder_type** | **String** |  | [optional] |
| **account_type** | **String** |  | [optional] |
| **bank_name** | **String** |  | [optional] |
| **last4** | **String** | Last four digits of the account number. When omitted, they are taken from account_number. Must be four digits when sent.  | [optional] |
| **account_number** | **String** | Bank account number. Stored encrypted at rest and not returned in API responses.  | [optional] |
| **routing_number** | **String** | ABA routing number. A nine-digit value must pass the ABA checksum.  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::BankAccountProfileInput.new(
  account_holder_name: null,
  account_holder_type: null,
  account_type: null,
  bank_name: null,
  last4: null,
  account_number: null,
  routing_number: null
)
```

