# Amos::ExternalBankAccountIntent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **organization_id** | **String** | Organization that owns the external bank account intent. | [optional] |
| **external_account_id** | **String** | External account created from this intent, once it succeeds. | [optional] |
| **merchant_application_id** | **String** | Merchant application this connect was started for. Blank when the account was added outside an application.  | [optional] |
| **metadata** | **Hash&lt;String, String&gt;** | Additional metadata key-value pairs | [optional] |
| **source** | [**TransactionSourceType**](TransactionSourceType.md) |  | [optional] |
| **state** | [**ExternalBankAccountIntentStateType**](ExternalBankAccountIntentStateType.md) |  | [optional] |
| **verification_status** | **String** | Where the bank&#39;s verification of the linked account stands. Null until a bank account is linked. &#x60;pending_manual_verification&#x60; means the account owner has to enter the code from their micro-deposits. &#x60;pending_automatic_verification&#x60; means the bank is verifying the account on its own.  | [optional] |
| **institution_name** | **String** | Name of the bank the linked account belongs to. | [optional] |
| **mask** | **String** | Last digits of the linked bank account number. | [optional] |
| **created_at** | **Time** |  | [optional] |
| **updated_at** | **Time** |  | [optional] |

## Example

```ruby
require 'amos'

instance = Amos::ExternalBankAccountIntent.new(
  id: null,
  organization_id: null,
  external_account_id: null,
  merchant_application_id: null,
  metadata: null,
  source: null,
  state: null,
  verification_status: null,
  institution_name: null,
  mask: null,
  created_at: null,
  updated_at: null
)
```

