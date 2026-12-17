# Amos::MerchantApplicationsApi

All URIs are relative to *https://api-sandbox.amos.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_embed_merchant_application**](MerchantApplicationsApi.md#create_embed_merchant_application) | **POST** /embed/merchant_applications | Create a merchant application for the embedded application |
| [**create_merchant_application**](MerchantApplicationsApi.md#create_merchant_application) | **POST** /merchant_applications | Create a merchant application |
| [**create_merchant_application_invitation**](MerchantApplicationsApi.md#create_merchant_application_invitation) | **POST** /legal_entities/{legal_entity_id}/merchant_application_invitations | Email an invitation to complete an additional merchant application |
| [**get_embed_merchant_application**](MerchantApplicationsApi.md#get_embed_merchant_application) | **GET** /embed/merchant_applications/{id} | Retrieve a merchant application for the embedded application |
| [**get_merchant_application**](MerchantApplicationsApi.md#get_merchant_application) | **GET** /merchant_applications/{id} | Retrieve a merchant application by ID |
| [**list_embed_merchant_applications**](MerchantApplicationsApi.md#list_embed_merchant_applications) | **GET** /embed/merchant_applications | List merchant applications for the embedded application |
| [**patch_embed_merchant_application**](MerchantApplicationsApi.md#patch_embed_merchant_application) | **PATCH** /embed/merchant_applications/{id} | Update a merchant application for the embedded application (PATCH alias) |
| [**patch_merchant_application**](MerchantApplicationsApi.md#patch_merchant_application) | **PATCH** /merchant_applications/{id} | Update a pending merchant application |
| [**update_embed_merchant_application**](MerchantApplicationsApi.md#update_embed_merchant_application) | **PUT** /embed/merchant_applications/{id} | Update a merchant application for the embedded application |
| [**update_merchant_application**](MerchantApplicationsApi.md#update_merchant_application) | **PUT** /merchant_applications/{id} | Update a pending merchant application |


## create_embed_merchant_application

> <MerchantApplication> create_embed_merchant_application(create_merchant_application_request, opts)

Create a merchant application for the embedded application

Creates the merchant profile on the application in the embed token. Does not open an additional merchant on an already approved legal entity. The settlement account is linked separately, on the flat external bank account intent and external account routes, by sending merchant_application_id. Plaid marks the account verified. Account and routing numbers do not. 

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: Embed
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = Amos::MerchantApplicationsApi.new
create_merchant_application_request = Amos::CreateMerchantApplicationRequest.new({merchant_application: Amos::CreateMerchantApplicationInput.new}) # CreateMerchantApplicationRequest | 
opts = {
  x_idempotency_key: 'x_idempotency_key_example' # String | 
}

begin
  # Create a merchant application for the embedded application
  result = api_instance.create_embed_merchant_application(create_merchant_application_request, opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_embed_merchant_application: #{e}"
end
```

#### Using the create_embed_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> create_embed_merchant_application_with_http_info(create_merchant_application_request, opts)

```ruby
begin
  # Create a merchant application for the embedded application
  data, status_code, headers = api_instance.create_embed_merchant_application_with_http_info(create_merchant_application_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_embed_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_merchant_application_request** | [**CreateMerchantApplicationRequest**](CreateMerchantApplicationRequest.md) |  |  |
| **x_idempotency_key** | **String** |  | [optional] |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_merchant_application

> <MerchantApplication> create_merchant_application(create_public_merchant_application_request)

Create a merchant application

Use `legal_entity_application_id` to add a merchant application to onboarding. Use `legal_entity_id` to create an additional merchant under that entity's approved application. This also creates pending Worldpay and TRX accounts and emits `merchant.created` and one `account.created` per processor account. Additional merchants require a DBA name, business category and description, annual transaction volume, and business address. 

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

api_instance = Amos::MerchantApplicationsApi.new
create_public_merchant_application_request = Amos::CreatePublicMerchantApplicationRequest.new({merchant_application: Amos::CreatePublicMerchantApplicationInput.new}) # CreatePublicMerchantApplicationRequest | 

begin
  # Create a merchant application
  result = api_instance.create_merchant_application(create_public_merchant_application_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_merchant_application: #{e}"
end
```

#### Using the create_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> create_merchant_application_with_http_info(create_public_merchant_application_request)

```ruby
begin
  # Create a merchant application
  data, status_code, headers = api_instance.create_merchant_application_with_http_info(create_public_merchant_application_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_public_merchant_application_request** | [**CreatePublicMerchantApplicationRequest**](CreatePublicMerchantApplicationRequest.md) |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_merchant_application_invitation

> <MerchantApplicationInvitation> create_merchant_application_invitation(legal_entity_id, create_merchant_application_invitation_request, opts)

Email an invitation to complete an additional merchant application

Emails a single-use link that expires after 72 hours. The application will be submitted under the existing legal entity for Amos review. The legal entity must belong to the authenticated organization and have an approved legal entity application. No `X-Account-Id` header is needed. 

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

api_instance = Amos::MerchantApplicationsApi.new
legal_entity_id = '38400000-8cf0-11bd-b23e-10b96e4ef00d' # String | 
create_merchant_application_invitation_request = Amos::CreateMerchantApplicationInvitationRequest.new({merchant_application_invitation: Amos::CreateMerchantApplicationInvitationRequestMerchantApplicationInvitation.new({email: 'email_example'})}) # CreateMerchantApplicationInvitationRequest | 
opts = {
  x_idempotency_key: 'x_idempotency_key_example' # String | 
}

begin
  # Email an invitation to complete an additional merchant application
  result = api_instance.create_merchant_application_invitation(legal_entity_id, create_merchant_application_invitation_request, opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_merchant_application_invitation: #{e}"
end
```

#### Using the create_merchant_application_invitation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplicationInvitation>, Integer, Hash)> create_merchant_application_invitation_with_http_info(legal_entity_id, create_merchant_application_invitation_request, opts)

```ruby
begin
  # Email an invitation to complete an additional merchant application
  data, status_code, headers = api_instance.create_merchant_application_invitation_with_http_info(legal_entity_id, create_merchant_application_invitation_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplicationInvitation>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->create_merchant_application_invitation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **legal_entity_id** | **String** |  |  |
| **create_merchant_application_invitation_request** | [**CreateMerchantApplicationInvitationRequest**](CreateMerchantApplicationInvitationRequest.md) |  |  |
| **x_idempotency_key** | **String** |  | [optional] |

### Return type

[**MerchantApplicationInvitation**](MerchantApplicationInvitation.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_embed_merchant_application

> <MerchantApplication> get_embed_merchant_application(id)

Retrieve a merchant application for the embedded application

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: Embed
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | 

begin
  # Retrieve a merchant application for the embedded application
  result = api_instance.get_embed_merchant_application(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->get_embed_merchant_application: #{e}"
end
```

#### Using the get_embed_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> get_embed_merchant_application_with_http_info(id)

```ruby
begin
  # Retrieve a merchant application for the embedded application
  data, status_code, headers = api_instance.get_embed_merchant_application_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->get_embed_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_merchant_application

> <MerchantApplication> get_merchant_application(id)

Retrieve a merchant application by ID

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

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | The ID of the merchant application to retrieve

begin
  # Retrieve a merchant application by ID
  result = api_instance.get_merchant_application(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->get_merchant_application: #{e}"
end
```

#### Using the get_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> get_merchant_application_with_http_info(id)

```ruby
begin
  # Retrieve a merchant application by ID
  data, status_code, headers = api_instance.get_merchant_application_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->get_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the merchant application to retrieve |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_embed_merchant_applications

> <ListEmbedMerchantApplications> list_embed_merchant_applications(opts)

List merchant applications for the embedded application

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: Embed
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = Amos::MerchantApplicationsApi.new
opts = {
  page: 56, # Integer | The page of results to retrieve.
  per_page: 56 # Integer | Number of results per page.
}

begin
  # List merchant applications for the embedded application
  result = api_instance.list_embed_merchant_applications(opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->list_embed_merchant_applications: #{e}"
end
```

#### Using the list_embed_merchant_applications_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListEmbedMerchantApplications>, Integer, Hash)> list_embed_merchant_applications_with_http_info(opts)

```ruby
begin
  # List merchant applications for the embedded application
  data, status_code, headers = api_instance.list_embed_merchant_applications_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListEmbedMerchantApplications>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->list_embed_merchant_applications_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page of results to retrieve. | [optional] |
| **per_page** | **Integer** | Number of results per page. | [optional] |

### Return type

[**ListEmbedMerchantApplications**](ListEmbedMerchantApplications.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## patch_embed_merchant_application

> <MerchantApplication> patch_embed_merchant_application(id, update_merchant_application_request)

Update a merchant application for the embedded application (PATCH alias)

Same partial-update behavior and token checks as PUT.

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: Embed
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | 
update_merchant_application_request = Amos::UpdateMerchantApplicationRequest.new({merchant_application: Amos::UpdateMerchantApplicationInput.new}) # UpdateMerchantApplicationRequest | 

begin
  # Update a merchant application for the embedded application (PATCH alias)
  result = api_instance.patch_embed_merchant_application(id, update_merchant_application_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->patch_embed_merchant_application: #{e}"
end
```

#### Using the patch_embed_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> patch_embed_merchant_application_with_http_info(id, update_merchant_application_request)

```ruby
begin
  # Update a merchant application for the embedded application (PATCH alias)
  data, status_code, headers = api_instance.patch_embed_merchant_application_with_http_info(id, update_merchant_application_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->patch_embed_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_merchant_application_request** | [**UpdateMerchantApplicationRequest**](UpdateMerchantApplicationRequest.md) |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## patch_merchant_application

> <MerchantApplication> patch_merchant_application(id, update_merchant_application_request)

Update a pending merchant application

Compatibility alias for PUT on this path.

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

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | 
update_merchant_application_request = Amos::UpdateMerchantApplicationRequest.new({merchant_application: Amos::UpdateMerchantApplicationInput.new}) # UpdateMerchantApplicationRequest | 

begin
  # Update a pending merchant application
  result = api_instance.patch_merchant_application(id, update_merchant_application_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->patch_merchant_application: #{e}"
end
```

#### Using the patch_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> patch_merchant_application_with_http_info(id, update_merchant_application_request)

```ruby
begin
  # Update a pending merchant application
  data, status_code, headers = api_instance.patch_merchant_application_with_http_info(id, update_merchant_application_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->patch_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_merchant_application_request** | [**UpdateMerchantApplicationRequest**](UpdateMerchantApplicationRequest.md) |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_embed_merchant_application

> <MerchantApplication> update_embed_merchant_application(id, update_merchant_application_request)

Update a merchant application for the embedded application

### Examples

```ruby
require 'time'
require 'amos'
# setup authorization
Amos.configure do |config|
  # Configure API key authorization: Embed
  config.api_key['Authorization'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['Authorization'] = 'Bearer'
end

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | 
update_merchant_application_request = Amos::UpdateMerchantApplicationRequest.new({merchant_application: Amos::UpdateMerchantApplicationInput.new}) # UpdateMerchantApplicationRequest | 

begin
  # Update a merchant application for the embedded application
  result = api_instance.update_embed_merchant_application(id, update_merchant_application_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->update_embed_merchant_application: #{e}"
end
```

#### Using the update_embed_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> update_embed_merchant_application_with_http_info(id, update_merchant_application_request)

```ruby
begin
  # Update a merchant application for the embedded application
  data, status_code, headers = api_instance.update_embed_merchant_application_with_http_info(id, update_merchant_application_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->update_embed_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_merchant_application_request** | [**UpdateMerchantApplicationRequest**](UpdateMerchantApplicationRequest.md) |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_merchant_application

> <MerchantApplication> update_merchant_application(id, update_merchant_application_request)

Update a pending merchant application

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

api_instance = Amos::MerchantApplicationsApi.new
id = 'id_example' # String | The ID of the merchant application to update
update_merchant_application_request = Amos::UpdateMerchantApplicationRequest.new({merchant_application: Amos::UpdateMerchantApplicationInput.new}) # UpdateMerchantApplicationRequest | 

begin
  # Update a pending merchant application
  result = api_instance.update_merchant_application(id, update_merchant_application_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->update_merchant_application: #{e}"
end
```

#### Using the update_merchant_application_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MerchantApplication>, Integer, Hash)> update_merchant_application_with_http_info(id, update_merchant_application_request)

```ruby
begin
  # Update a pending merchant application
  data, status_code, headers = api_instance.update_merchant_application_with_http_info(id, update_merchant_application_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MerchantApplication>
rescue Amos::ApiError => e
  puts "Error when calling MerchantApplicationsApi->update_merchant_application_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | The ID of the merchant application to update |  |
| **update_merchant_application_request** | [**UpdateMerchantApplicationRequest**](UpdateMerchantApplicationRequest.md) |  |  |

### Return type

[**MerchantApplication**](MerchantApplication.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

