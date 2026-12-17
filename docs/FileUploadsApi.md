# Amos::FileUploadsApi

All URIs are relative to *https://api-sandbox.amos.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**complete_embed_file_upload**](FileUploadsApi.md#complete_embed_file_upload) | **POST** /embed/file_uploads/{id}/complete | Complete an onboarding file upload |
| [**complete_file_upload**](FileUploadsApi.md#complete_file_upload) | **POST** /file_uploads/{id}/complete | Complete a file upload |
| [**create_embed_file_upload**](FileUploadsApi.md#create_embed_file_upload) | **POST** /embed/file_uploads | Create a file upload for the embedded application |
| [**create_file_upload**](FileUploadsApi.md#create_file_upload) | **POST** /file_uploads | Create a file upload |
| [**get_embed_file_upload**](FileUploadsApi.md#get_embed_file_upload) | **GET** /embed/file_uploads/{id} | Retrieve an onboarding file upload |
| [**get_file_upload**](FileUploadsApi.md#get_file_upload) | **GET** /file_uploads/{id} | Retrieve a file upload by ID |


## complete_embed_file_upload

> <FileDownload> complete_embed_file_upload(id, opts)

Complete an onboarding file upload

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

api_instance = Amos::FileUploadsApi.new
id = 'id_example' # String | 
opts = {
  x_idempotency_key: 'x_idempotency_key_example' # String | 
}

begin
  # Complete an onboarding file upload
  result = api_instance.complete_embed_file_upload(id, opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->complete_embed_file_upload: #{e}"
end
```

#### Using the complete_embed_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileDownload>, Integer, Hash)> complete_embed_file_upload_with_http_info(id, opts)

```ruby
begin
  # Complete an onboarding file upload
  data, status_code, headers = api_instance.complete_embed_file_upload_with_http_info(id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileDownload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->complete_embed_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **x_idempotency_key** | **String** |  | [optional] |

### Return type

[**FileDownload**](FileDownload.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## complete_file_upload

> <FileDownload> complete_file_upload(id)

Complete a file upload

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

api_instance = Amos::FileUploadsApi.new
id = 'id_example' # String | 

begin
  # Complete a file upload
  result = api_instance.complete_file_upload(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->complete_file_upload: #{e}"
end
```

#### Using the complete_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileDownload>, Integer, Hash)> complete_file_upload_with_http_info(id)

```ruby
begin
  # Complete a file upload
  data, status_code, headers = api_instance.complete_file_upload_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileDownload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->complete_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**FileDownload**](FileDownload.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_embed_file_upload

> <FileUpload> create_embed_file_upload(create_file_upload_request, opts)

Create a file upload for the embedded application

Purpose must be `identity` or `business`. Returns upload instructions for the iframe to PUT the file. 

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

api_instance = Amos::FileUploadsApi.new
create_file_upload_request = Amos::CreateFileUploadRequest.new({file: Amos::CreateFileUploadInput.new({content_type: 'content_type_example', file_name: 'file_name_example', purpose: 'purpose_example'})}) # CreateFileUploadRequest | 
opts = {
  x_idempotency_key: 'x_idempotency_key_example' # String | 
}

begin
  # Create a file upload for the embedded application
  result = api_instance.create_embed_file_upload(create_file_upload_request, opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->create_embed_file_upload: #{e}"
end
```

#### Using the create_embed_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileUpload>, Integer, Hash)> create_embed_file_upload_with_http_info(create_file_upload_request, opts)

```ruby
begin
  # Create a file upload for the embedded application
  data, status_code, headers = api_instance.create_embed_file_upload_with_http_info(create_file_upload_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileUpload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->create_embed_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_file_upload_request** | [**CreateFileUploadRequest**](CreateFileUploadRequest.md) |  |  |
| **x_idempotency_key** | **String** |  | [optional] |

### Return type

[**FileUpload**](FileUpload.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_file_upload

> <FileUpload> create_file_upload(create_file_upload_request)

Create a file upload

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

api_instance = Amos::FileUploadsApi.new
create_file_upload_request = Amos::CreateFileUploadRequest.new({file: Amos::CreateFileUploadInput.new({content_type: 'content_type_example', file_name: 'file_name_example', purpose: 'purpose_example'})}) # CreateFileUploadRequest | 

begin
  # Create a file upload
  result = api_instance.create_file_upload(create_file_upload_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->create_file_upload: #{e}"
end
```

#### Using the create_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileUpload>, Integer, Hash)> create_file_upload_with_http_info(create_file_upload_request)

```ruby
begin
  # Create a file upload
  data, status_code, headers = api_instance.create_file_upload_with_http_info(create_file_upload_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileUpload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->create_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_file_upload_request** | [**CreateFileUploadRequest**](CreateFileUploadRequest.md) |  |  |

### Return type

[**FileUpload**](FileUpload.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_embed_file_upload

> <FileDownload> get_embed_file_upload(id)

Retrieve an onboarding file upload

Returns download information only when the file upload is `available`.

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

api_instance = Amos::FileUploadsApi.new
id = 'id_example' # String | 

begin
  # Retrieve an onboarding file upload
  result = api_instance.get_embed_file_upload(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->get_embed_file_upload: #{e}"
end
```

#### Using the get_embed_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileDownload>, Integer, Hash)> get_embed_file_upload_with_http_info(id)

```ruby
begin
  # Retrieve an onboarding file upload
  data, status_code, headers = api_instance.get_embed_file_upload_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileDownload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->get_embed_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**FileDownload**](FileDownload.md)

### Authorization

[Embed](../README.md#Embed)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_file_upload

> <FileDownload> get_file_upload(id)

Retrieve a file upload by ID

Returns download information only when the file upload is `available`.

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

api_instance = Amos::FileUploadsApi.new
id = 'id_example' # String | 

begin
  # Retrieve a file upload by ID
  result = api_instance.get_file_upload(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->get_file_upload: #{e}"
end
```

#### Using the get_file_upload_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<FileDownload>, Integer, Hash)> get_file_upload_with_http_info(id)

```ruby
begin
  # Retrieve a file upload by ID
  data, status_code, headers = api_instance.get_file_upload_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <FileDownload>
rescue Amos::ApiError => e
  puts "Error when calling FileUploadsApi->get_file_upload_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**FileDownload**](FileDownload.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

