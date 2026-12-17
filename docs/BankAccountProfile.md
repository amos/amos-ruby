# Amos::BankAccountProfile

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **account_holder_name** | **String** | Name of the account holder. A blank name is stored as ACCOUNT HOLDER. Digits and punctuation are allowed.  | [optional] |
| **account_holder_type** | **String** |  | [optional] |
| **account_type** | **String** |  | [optional] |
| **bank_name** | **String** |  | [optional] |
| **fingerprint** | **String** |  | [optional] |
| **last4** | **String** |  | [optional] |
| **routing_number** | **String** | ABA routing number. A nine-digit value must pass the ABA checksum.  | [optional] |
| **state** | **String** |  | [optional] |
| **verified** | **Boolean** | True when the account has Plaid item and account ids. An account created from an account and routing number is false, including when the client sends Plaid ids.  | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::BankAccountProfile.new(
  account_holder_name: null,
  account_holder_type: null,
  account_type: null,
  bank_name: null,
  fingerprint: null,
  last4: null,
  routing_number: null,
  state: null,
  verified: null,
  created_at: null,
  updated_at: null
)
```

