# Amos::ExternalBankAccountIntentsApi

All URIs are relative to *https://api-sandbox.amos.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**cancel_external_bank_account_intent**](ExternalBankAccountIntentsApi.md#cancel_external_bank_account_intent) | **POST** /external_bank_account_intents/{id}/cancel | Cancel an external bank account intent |
| [**create_external_bank_account_intent**](ExternalBankAccountIntentsApi.md#create_external_bank_account_intent) | **POST** /external_bank_account_intents | Create an external bank account intent |
| [**create_external_bank_account_intent_embed_token**](ExternalBankAccountIntentsApi.md#create_external_bank_account_intent_embed_token) | **POST** /external_bank_account_intents/{id}/embed_token | Mint an embed token for an external bank account intent |
| [**create_external_bank_account_intent_link_token**](ExternalBankAccountIntentsApi.md#create_external_bank_account_intent_link_token) | **POST** /external_bank_account_intents/{id}/link_token | Create a Plaid Link token for an external bank account intent |
| [**get_external_bank_account_intent**](ExternalBankAccountIntentsApi.md#get_external_bank_account_intent) | **GET** /external_bank_account_intents/{id} | Retrieve an external bank account intent by ID |
| [**list_external_bank_account_intents**](ExternalBankAccountIntentsApi.md#list_external_bank_account_intents) | **GET** /external_bank_account_intents | List external bank account intents |


## cancel_external_bank_account_intent

> <ExternalBankAccountIntent> cancel_external_bank_account_intent(id)

Cancel an external bank account intent

Cancels an intent in `requires_bank_account` or `requires_verification`. When it was waiting on micro-deposits, the linked bank connection is closed too. Responds 409 for an intent that is already `succeeded`, `failed` or `cancelled`. X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
id = 'id_example' # String | 

begin
  # Cancel an external bank account intent
  result = api_instance.cancel_external_bank_account_intent(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->cancel_external_bank_account_intent: #{e}"
end
```

#### Using the cancel_external_bank_account_intent_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExternalBankAccountIntent>, Integer, Hash)> cancel_external_bank_account_intent_with_http_info(id)

```ruby
begin
  # Cancel an external bank account intent
  data, status_code, headers = api_instance.cancel_external_bank_account_intent_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExternalBankAccountIntent>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->cancel_external_bank_account_intent_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**ExternalBankAccountIntent**](ExternalBankAccountIntent.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_external_bank_account_intent

> <ExternalBankAccountIntent> create_external_bank_account_intent(create_external_bank_account_intent_request)

Create an external bank account intent

Creates an organization-scoped external bank account intent, the container for connecting a bank account as an external account (a payout destination). X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
create_external_bank_account_intent_request = Amos::CreateExternalBankAccountIntentRequest.new({external_bank_account_intent: Amos::CreateExternalBankAccountIntentInput.new}) # CreateExternalBankAccountIntentRequest | 

begin
  # Create an external bank account intent
  result = api_instance.create_external_bank_account_intent(create_external_bank_account_intent_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent: #{e}"
end
```

#### Using the create_external_bank_account_intent_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExternalBankAccountIntent>, Integer, Hash)> create_external_bank_account_intent_with_http_info(create_external_bank_account_intent_request)

```ruby
begin
  # Create an external bank account intent
  data, status_code, headers = api_instance.create_external_bank_account_intent_with_http_info(create_external_bank_account_intent_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExternalBankAccountIntent>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_external_bank_account_intent_request** | [**CreateExternalBankAccountIntentRequest**](CreateExternalBankAccountIntentRequest.md) |  |  |

### Return type

[**ExternalBankAccountIntent**](ExternalBankAccountIntent.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_external_bank_account_intent_embed_token

> <EmbedToken> create_external_bank_account_intent_embed_token(id)

Mint an embed token for an external bank account intent

Mints an embed token for confirming the intent from the embedded iframe, scoped to this one intent. No request body. Embed tokens are short-lived, so call this right before the confirm request. An intent waiting on micro-deposits is finished days after it was created, so call it again then instead of keeping an earlier token. X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
id = 'id_example' # String | 

begin
  # Mint an embed token for an external bank account intent
  result = api_instance.create_external_bank_account_intent_embed_token(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent_embed_token: #{e}"
end
```

#### Using the create_external_bank_account_intent_embed_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<EmbedToken>, Integer, Hash)> create_external_bank_account_intent_embed_token_with_http_info(id)

```ruby
begin
  # Mint an embed token for an external bank account intent
  data, status_code, headers = api_instance.create_external_bank_account_intent_embed_token_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <EmbedToken>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent_embed_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**EmbedToken**](EmbedToken.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_external_bank_account_intent_link_token

> <ExternalBankAccountIntentLinkToken> create_external_bank_account_intent_link_token(id)

Create a Plaid Link token for an external bank account intent

Mints the Plaid Link token the intent needs next. No request body. For an intent in `requires_bank_account` it starts a new Link session (`mode` is `new`) that offers checking, savings and cash management accounts. For an intent in `requires_verification` whose `verification_status` is `pending_manual_verification` it opens Link in update mode (`mode` is `update`), so the account owner can enter the micro-deposit code, including on a later visit once the deposits have arrived. The `mode` tells the client how to open Link, so it does not need to work it out from the intent. Plaid is asked for the current status first, so a code entered elsewhere is noticed; if the verification has failed or expired the intent moves to `failed`. Responds 422 when there is nothing to do in Link: the bank is still verifying the account on its own, the account is already verified and the intent only needs to be confirmed, or the intent is `succeeded`, `failed` or `cancelled`. X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
id = 'id_example' # String | 

begin
  # Create a Plaid Link token for an external bank account intent
  result = api_instance.create_external_bank_account_intent_link_token(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent_link_token: #{e}"
end
```

#### Using the create_external_bank_account_intent_link_token_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExternalBankAccountIntentLinkToken>, Integer, Hash)> create_external_bank_account_intent_link_token_with_http_info(id)

```ruby
begin
  # Create a Plaid Link token for an external bank account intent
  data, status_code, headers = api_instance.create_external_bank_account_intent_link_token_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExternalBankAccountIntentLinkToken>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->create_external_bank_account_intent_link_token_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**ExternalBankAccountIntentLinkToken**](ExternalBankAccountIntentLinkToken.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_external_bank_account_intent

> <ExternalBankAccountIntent> get_external_bank_account_intent(id)

Retrieve an external bank account intent by ID

Retrieves an organization-scoped external bank account intent. An intent in `requires_verification` is first brought up to date with the bank, so a code entered elsewhere or a verification that has failed or expired is reflected; if the bank cannot be reached the last known status is returned. X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
id = 'id_example' # String | 

begin
  # Retrieve an external bank account intent by ID
  result = api_instance.get_external_bank_account_intent(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->get_external_bank_account_intent: #{e}"
end
```

#### Using the get_external_bank_account_intent_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ExternalBankAccountIntent>, Integer, Hash)> get_external_bank_account_intent_with_http_info(id)

```ruby
begin
  # Retrieve an external bank account intent by ID
  data, status_code, headers = api_instance.get_external_bank_account_intent_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ExternalBankAccountIntent>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->get_external_bank_account_intent_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**ExternalBankAccountIntent**](ExternalBankAccountIntent.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_external_bank_account_intents

> <ListExternalBankAccountIntents> list_external_bank_account_intents(opts)

List external bank account intents

Lists organization-scoped external bank account intents, newest first. Use `state=requires_verification` to find the intents still waiting on a bank's verification. The list does not ask Plaid for fresh statuses; retrieve an intent to refresh it. X-Account-Id is ignored if sent. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: X-Api-Key
  config.api_key['X-Api-Key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['X-Api-Key'] = 'Bearer'

  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Amos::ExternalBankAccountIntentsApi.new
opts = {
  page: 56, # Integer | The page of results to retrieve.
  per_page: 56, # Integer | Number of results per page.
  merchant_application_id: '38400000-8cf0-11bd-b23e-10b96e4ef00d', # String | The merchant application ID to filter by
  state: Amos::ExternalBankAccountIntentStateType::REQUIRES_BANK_ACCOUNT, # ExternalBankAccountIntentStateType | The external bank account intent state to filter by
  metadata: { key: { key: 'inner_example'}} # Hash<String, String> | Only intents whose metadata contains every given key and value, for example `metadata[ref]=abc`. 
}

begin
  # List external bank account intents
  result = api_instance.list_external_bank_account_intents(opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->list_external_bank_account_intents: #{e}"
end
```

#### Using the list_external_bank_account_intents_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListExternalBankAccountIntents>, Integer, Hash)> list_external_bank_account_intents_with_http_info(opts)

```ruby
begin
  # List external bank account intents
  data, status_code, headers = api_instance.list_external_bank_account_intents_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListExternalBankAccountIntents>
rescue Amos::ApiError => e
  puts "Error when calling ExternalBankAccountIntentsApi->list_external_bank_account_intents_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page of results to retrieve. | [optional] |
| **per_page** | **Integer** | Number of results per page. | [optional] |
| **merchant_application_id** | **String** | The merchant application ID to filter by | [optional] |
| **state** | [**ExternalBankAccountIntentStateType**](.md) | The external bank account intent state to filter by | [optional] |
| **metadata** | [**Hash&lt;String, String&gt;**](String.md) | Only intents whose metadata contains every given key and value, for example &#x60;metadata[ref]&#x3D;abc&#x60;.  | [optional] |

### Return type

[**ListExternalBankAccountIntents**](ListExternalBankAccountIntents.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

