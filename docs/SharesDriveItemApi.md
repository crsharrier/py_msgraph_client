# msgraph_client.generated.SharesDriveItemApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_delete_drive_item_content**](SharesDriveItemApi.md#share_delete_drive_item_content) | **DELETE** /shares/{sharedDriveItem-id}/driveItem/content | Delete content for the navigation property driveItem in shares
[**share_delete_items_content**](SharesDriveItemApi.md#share_delete_items_content) | **DELETE** /shares/{sharedDriveItem-id}/items/{driveItem-id}/content | Delete content for the navigation property items in shares
[**share_delete_root_content**](SharesDriveItemApi.md#share_delete_root_content) | **DELETE** /shares/{sharedDriveItem-id}/root/content | Delete content for the navigation property root in shares
[**share_get_drive_item**](SharesDriveItemApi.md#share_get_drive_item) | **GET** /shares/{sharedDriveItem-id}/driveItem | Accessing shared DriveItems
[**share_get_drive_item_content**](SharesDriveItemApi.md#share_get_drive_item_content) | **GET** /shares/{sharedDriveItem-id}/driveItem/content | Get content for the navigation property driveItem from shares
[**share_get_item**](SharesDriveItemApi.md#share_get_item) | **GET** /shares/{sharedDriveItem-id}/items/{driveItem-id} | Get items from shares
[**share_get_items_content**](SharesDriveItemApi.md#share_get_items_content) | **GET** /shares/{sharedDriveItem-id}/items/{driveItem-id}/content | Get content for the navigation property items from shares
[**share_get_root**](SharesDriveItemApi.md#share_get_root) | **GET** /shares/{sharedDriveItem-id}/root | Get root from shares
[**share_get_root_content**](SharesDriveItemApi.md#share_get_root_content) | **GET** /shares/{sharedDriveItem-id}/root/content | Get content for the navigation property root from shares
[**share_item_get_count**](SharesDriveItemApi.md#share_item_get_count) | **GET** /shares/{sharedDriveItem-id}/items/$count | Get the number of the resource
[**share_list_item**](SharesDriveItemApi.md#share_list_item) | **GET** /shares/{sharedDriveItem-id}/items | Get items from shares
[**share_set_drive_item_content**](SharesDriveItemApi.md#share_set_drive_item_content) | **PUT** /shares/{sharedDriveItem-id}/driveItem/content | Update content for the navigation property driveItem in shares
[**share_set_items_content**](SharesDriveItemApi.md#share_set_items_content) | **PUT** /shares/{sharedDriveItem-id}/items/{driveItem-id}/content | Update content for the navigation property items in shares
[**share_set_root_content**](SharesDriveItemApi.md#share_set_root_content) | **PUT** /shares/{sharedDriveItem-id}/root/content | Update content for the navigation property root in shares


# **share_delete_drive_item_content**
> share_delete_drive_item_content(shared_drive_item_id, if_match=if_match)

Delete content for the navigation property driveItem in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property driveItem in shares
        api_instance.share_delete_drive_item_content(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_delete_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_delete_items_content**
> share_delete_items_content(shared_drive_item_id, drive_item_id, if_match=if_match)

Delete content for the navigation property items in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_id = 'drive_item_id_example' # str | The unique identifier of driveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property items in shares
        api_instance.share_delete_items_content(shared_drive_item_id, drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_delete_items_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_id** | **str**| The unique identifier of driveItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_delete_root_content**
> share_delete_root_content(shared_drive_item_id, if_match=if_match)

Delete content for the navigation property root in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property root in shares
        api_instance.share_delete_root_content(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_delete_root_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_drive_item**
> MicrosoftGraphDriveItem share_get_drive_item(shared_drive_item_id, select=select, expand=expand)

Accessing shared DriveItems

Access a shared DriveItem or a collection of shared items by using a shareId or sharing URL. To use a sharing URL with this API, your app needs to transform the URL into a sharing token.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Accessing shared DriveItems
        api_response = api_instance.share_get_drive_item(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesDriveItemApi->share_get_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_drive_item_content**
> bytearray share_get_drive_item_content(shared_drive_item_id, format=format)

Get content for the navigation property driveItem from shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property driveItem from shares
        api_response = api_instance.share_get_drive_item_content(shared_drive_item_id, format=format)
        print("The response of SharesDriveItemApi->share_get_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **format** | **str**| Format of the content | [optional] 

### Return type

**bytearray**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved media content |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_item**
> MicrosoftGraphDriveItem share_get_item(shared_drive_item_id, drive_item_id, select=select, expand=expand)

Get items from shares

All driveItems contained in the sharing root. This collection cannot be enumerated.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_id = 'drive_item_id_example' # str | The unique identifier of driveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from shares
        api_response = api_instance.share_get_item(shared_drive_item_id, drive_item_id, select=select, expand=expand)
        print("The response of SharesDriveItemApi->share_get_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_id** | **str**| The unique identifier of driveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_items_content**
> bytearray share_get_items_content(shared_drive_item_id, drive_item_id, format=format)

Get content for the navigation property items from shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_id = 'drive_item_id_example' # str | The unique identifier of driveItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property items from shares
        api_response = api_instance.share_get_items_content(shared_drive_item_id, drive_item_id, format=format)
        print("The response of SharesDriveItemApi->share_get_items_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_items_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_id** | **str**| The unique identifier of driveItem | 
 **format** | **str**| Format of the content | [optional] 

### Return type

**bytearray**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved media content |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_root**
> MicrosoftGraphDriveItem share_get_root(shared_drive_item_id, select=select, expand=expand)

Get root from shares

Used to access the underlying driveItem. Deprecated -- use driveItem instead.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get root from shares
        api_response = api_instance.share_get_root(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesDriveItemApi->share_get_root:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_root: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_root_content**
> bytearray share_get_root_content(shared_drive_item_id, format=format)

Get content for the navigation property root from shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property root from shares
        api_response = api_instance.share_get_root_content(shared_drive_item_id, format=format)
        print("The response of SharesDriveItemApi->share_get_root_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_get_root_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **format** | **str**| Format of the content | [optional] 

### Return type

**bytearray**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved media content |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_item_get_count**
> int share_item_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_item_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesDriveItemApi->share_item_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_item_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item**
> MicrosoftGraphDriveItemCollectionResponse share_list_item(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get items from shares

All driveItems contained in the sharing root. This collection cannot be enumerated.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item_collection_response import MicrosoftGraphDriveItemCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from shares
        api_response = api_instance.share_list_item(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesDriveItemApi->share_list_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_list_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveItemCollectionResponse**](MicrosoftGraphDriveItemCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_set_drive_item_content**
> MicrosoftGraphDriveItem share_set_drive_item_content(shared_drive_item_id, body)

Update content for the navigation property driveItem in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property driveItem in shares
        api_response = api_instance.share_set_drive_item_content(shared_drive_item_id, body)
        print("The response of SharesDriveItemApi->share_set_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_set_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **body** | **bytearray**| New media content. | 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_set_items_content**
> MicrosoftGraphDriveItem share_set_items_content(shared_drive_item_id, drive_item_id, body)

Update content for the navigation property items in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_id = 'drive_item_id_example' # str | The unique identifier of driveItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property items in shares
        api_response = api_instance.share_set_items_content(shared_drive_item_id, drive_item_id, body)
        print("The response of SharesDriveItemApi->share_set_items_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_set_items_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_id** | **str**| The unique identifier of driveItem | 
 **body** | **bytearray**| New media content. | 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_set_root_content**
> MicrosoftGraphDriveItem share_set_root_content(shared_drive_item_id, body)

Update content for the navigation property root in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property root in shares
        api_response = api_instance.share_set_root_content(shared_drive_item_id, body)
        print("The response of SharesDriveItemApi->share_set_root_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesDriveItemApi->share_set_root_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **body** | **bytearray**| New media content. | 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

