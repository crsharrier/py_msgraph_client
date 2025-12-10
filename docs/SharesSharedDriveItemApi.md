# msgraph_client.generated.SharesSharedDriveItemApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_get_count**](SharesSharedDriveItemApi.md#share_get_count) | **GET** /shares/$count | Get the number of the resource
[**share_shared_drive_item_create_shared_drive_item**](SharesSharedDriveItemApi.md#share_shared_drive_item_create_shared_drive_item) | **POST** /shares | Add new entity to shares
[**share_shared_drive_item_delete_shared_drive_item**](SharesSharedDriveItemApi.md#share_shared_drive_item_delete_shared_drive_item) | **DELETE** /shares/{sharedDriveItem-id} | Delete entity from shares
[**share_shared_drive_item_get_shared_drive_item**](SharesSharedDriveItemApi.md#share_shared_drive_item_get_shared_drive_item) | **GET** /shares/{sharedDriveItem-id} | Accessing shared DriveItems
[**share_shared_drive_item_list_shared_drive_item**](SharesSharedDriveItemApi.md#share_shared_drive_item_list_shared_drive_item) | **GET** /shares | Accessing shared DriveItems
[**share_shared_drive_item_update_shared_drive_item**](SharesSharedDriveItemApi.md#share_shared_drive_item_update_shared_drive_item) | **PATCH** /shares/{sharedDriveItem-id} | Update entity in shares


# **share_get_count**
> int share_get_count(search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_get_count(search=search, filter=filter)
        print("The response of SharesSharedDriveItemApi->share_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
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

# **share_shared_drive_item_create_shared_drive_item**
> MicrosoftGraphSharedDriveItem share_shared_drive_item_create_shared_drive_item(microsoft_graph_shared_drive_item)

Add new entity to shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_shared_drive_item import MicrosoftGraphSharedDriveItem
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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    microsoft_graph_shared_drive_item = msgraph_client.generated.MicrosoftGraphSharedDriveItem() # MicrosoftGraphSharedDriveItem | New entity

    try:
        # Add new entity to shares
        api_response = api_instance.share_shared_drive_item_create_shared_drive_item(microsoft_graph_shared_drive_item)
        print("The response of SharesSharedDriveItemApi->share_shared_drive_item_create_shared_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_shared_drive_item_create_shared_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **microsoft_graph_shared_drive_item** | [**MicrosoftGraphSharedDriveItem**](MicrosoftGraphSharedDriveItem.md)| New entity | 

### Return type

[**MicrosoftGraphSharedDriveItem**](MicrosoftGraphSharedDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created entity |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_shared_drive_item_delete_shared_drive_item**
> share_shared_drive_item_delete_shared_drive_item(shared_drive_item_id, if_match=if_match)

Delete entity from shares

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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete entity from shares
        api_instance.share_shared_drive_item_delete_shared_drive_item(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_shared_drive_item_delete_shared_drive_item: %s\n" % e)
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

# **share_shared_drive_item_get_shared_drive_item**
> MicrosoftGraphSharedDriveItem share_shared_drive_item_get_shared_drive_item(shared_drive_item_id, select=select, expand=expand)

Accessing shared DriveItems

Access a shared DriveItem or a collection of shared items by using a shareId or sharing URL. To use a sharing URL with this API, your app needs to transform the URL into a sharing token.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_shared_drive_item import MicrosoftGraphSharedDriveItem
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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Accessing shared DriveItems
        api_response = api_instance.share_shared_drive_item_get_shared_drive_item(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesSharedDriveItemApi->share_shared_drive_item_get_shared_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_shared_drive_item_get_shared_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphSharedDriveItem**](MicrosoftGraphSharedDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved entity |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_shared_drive_item_list_shared_drive_item**
> MicrosoftGraphSharedDriveItemCollectionResponse share_shared_drive_item_list_shared_drive_item(top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Accessing shared DriveItems

Access a shared DriveItem or a collection of shared items by using a shareId or sharing URL. To use a sharing URL with this API, your app needs to transform the URL into a sharing token.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_shared_drive_item_collection_response import MicrosoftGraphSharedDriveItemCollectionResponse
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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Accessing shared DriveItems
        api_response = api_instance.share_shared_drive_item_list_shared_drive_item(top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesSharedDriveItemApi->share_shared_drive_item_list_shared_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_shared_drive_item_list_shared_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphSharedDriveItemCollectionResponse**](MicrosoftGraphSharedDriveItemCollectionResponse.md)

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

# **share_shared_drive_item_update_shared_drive_item**
> MicrosoftGraphSharedDriveItem share_shared_drive_item_update_shared_drive_item(shared_drive_item_id, microsoft_graph_shared_drive_item)

Update entity in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_shared_drive_item import MicrosoftGraphSharedDriveItem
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
    api_instance = msgraph_client.generated.SharesSharedDriveItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_shared_drive_item = msgraph_client.generated.MicrosoftGraphSharedDriveItem() # MicrosoftGraphSharedDriveItem | New property values

    try:
        # Update entity in shares
        api_response = api_instance.share_shared_drive_item_update_shared_drive_item(shared_drive_item_id, microsoft_graph_shared_drive_item)
        print("The response of SharesSharedDriveItemApi->share_shared_drive_item_update_shared_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSharedDriveItemApi->share_shared_drive_item_update_shared_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_shared_drive_item** | [**MicrosoftGraphSharedDriveItem**](MicrosoftGraphSharedDriveItem.md)| New property values | 

### Return type

[**MicrosoftGraphSharedDriveItem**](MicrosoftGraphSharedDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

