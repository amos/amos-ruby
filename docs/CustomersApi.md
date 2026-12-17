# Amos::CustomersApi

All URIs are relative to *https://api-sandbox.amos.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_customer**](CustomersApi.md#create_customer) | **POST** /customers | Create or reuse a customer |
| [**get_customer**](CustomersApi.md#get_customer) | **GET** /customers/{id} | Retrieve a customer by ID |
| [**list_customers**](CustomersApi.md#list_customers) | **GET** /customers | List all customers |
| [**update_customer**](CustomersApi.md#update_customer) | **PUT** /customers/{id} | Update a customer by ID |


## create_customer

> <Customer> create_customer(create_customer_request)

Create or reuse a customer

Creates a registered customer in the authenticated organization. A new customer requires a name and at least one of email or phone. If an email is supplied, reuse is by email only; otherwise reuse is by phone. A phone already assigned to a different registered customer conflicts with a supplied email. Reuse returns the existing record unchanged; use PUT to update it. 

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

api_instance = Amos::CustomersApi.new
create_customer_request = Amos::CreateCustomerRequest.new({customer: Amos::CreateCustomerInput.new}) # CreateCustomerRequest | 

begin
  # Create or reuse a customer
  result = api_instance.create_customer(create_customer_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->create_customer: #{e}"
end
```

#### Using the create_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Customer>, Integer, Hash)> create_customer_with_http_info(create_customer_request)

```ruby
begin
  # Create or reuse a customer
  data, status_code, headers = api_instance.create_customer_with_http_info(create_customer_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Customer>
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->create_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_customer_request** | [**CreateCustomerRequest**](CreateCustomerRequest.md) |  |  |

### Return type

[**Customer**](Customer.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_customer

> <Customer> get_customer(id)

Retrieve a customer by ID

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

api_instance = Amos::CustomersApi.new
id = 'id_example' # String | 

begin
  # Retrieve a customer by ID
  result = api_instance.get_customer(id)
  p result
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->get_customer: #{e}"
end
```

#### Using the get_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Customer>, Integer, Hash)> get_customer_with_http_info(id)

```ruby
begin
  # Retrieve a customer by ID
  data, status_code, headers = api_instance.get_customer_with_http_info(id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Customer>
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->get_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |

### Return type

[**Customer**](Customer.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_customers

> <ListCustomers> list_customers(opts)

List all customers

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

api_instance = Amos::CustomersApi.new
opts = {
  page: 56, # Integer | The page of results to retrieve.
  per_page: 56, # Integer | Number of results per page.
  email: 'email_example', # String | Exact email match (case-insensitive). For substring search, use `q`.
  phone: 'phone_example', # String | Exact phone match (normalized to E.164 when possible). For substring search, use `q`.
  name: 'name_example', # String | Exact name match (case-insensitive). For substring search, use `q`.
  type: 'type_example', # String | Exact customer type match (e.g. RegisteredCustomer, GuestCustomer).
  q: 'q_example' # String | Substring search across name, email, and phone (case-insensitive).
}

begin
  # List all customers
  result = api_instance.list_customers(opts)
  p result
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->list_customers: #{e}"
end
```

#### Using the list_customers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListCustomers>, Integer, Hash)> list_customers_with_http_info(opts)

```ruby
begin
  # List all customers
  data, status_code, headers = api_instance.list_customers_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListCustomers>
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->list_customers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page of results to retrieve. | [optional] |
| **per_page** | **Integer** | Number of results per page. | [optional] |
| **email** | **String** | Exact email match (case-insensitive). For substring search, use &#x60;q&#x60;. | [optional] |
| **phone** | **String** | Exact phone match (normalized to E.164 when possible). For substring search, use &#x60;q&#x60;. | [optional] |
| **name** | **String** | Exact name match (case-insensitive). For substring search, use &#x60;q&#x60;. | [optional] |
| **type** | **String** | Exact customer type match (e.g. RegisteredCustomer, GuestCustomer). | [optional] |
| **q** | **String** | Substring search across name, email, and phone (case-insensitive). | [optional] |

### Return type

[**ListCustomers**](ListCustomers.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_customer

> <Customer> update_customer(id, update_customer_request)

Update a customer by ID

Updates the supplied fields and promotes a guest customer to registered. Omitted fields are left unchanged.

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

api_instance = Amos::CustomersApi.new
id = 'id_example' # String | 
update_customer_request = Amos::UpdateCustomerRequest.new({customer: Amos::UpdateCustomerInput.new}) # UpdateCustomerRequest | 

begin
  # Update a customer by ID
  result = api_instance.update_customer(id, update_customer_request)
  p result
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->update_customer: #{e}"
end
```

#### Using the update_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Customer>, Integer, Hash)> update_customer_with_http_info(id, update_customer_request)

```ruby
begin
  # Update a customer by ID
  data, status_code, headers = api_instance.update_customer_with_http_info(id, update_customer_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Customer>
rescue Amos::ApiError => e
  puts "Error when calling CustomersApi->update_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **update_customer_request** | [**UpdateCustomerRequest**](UpdateCustomerRequest.md) |  |  |

### Return type

[**Customer**](Customer.md)

### Authorization

[X-Api-Key](../README.md#X-Api-Key), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

