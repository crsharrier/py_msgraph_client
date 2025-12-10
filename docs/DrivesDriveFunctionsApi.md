# msgraph_client.generated.DrivesDriveFunctionsApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**drive_recent**](DrivesDriveFunctionsApi.md#drive_recent) | **GET** /drives/{drive-id}/microsoft.graph.recent() | Invoke function recent
[**drive_search**](DrivesDriveFunctionsApi.md#drive_search) | **GET** /drives/{drive-id}/microsoft.graph.search(q&#x3D;&#39;{q}&#39;) | Invoke function search
[**drive_shared_graph_w_pre_me**](DrivesDriveFunctionsApi.md#drive_shared_graph_w_pre_me) | **GET** /drives/{drive-id}/microsoft.graph.sharedWithMe() | Invoke function sharedWithMe


# **drive_recent**
> CollectionOfDriveItem1 drive_recent(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function recent

List a set of items that have been recently used by the signed in user.
This collection includes items that are in the user's drive and items they have access to from other drives.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_drive_item1 import CollectionOfDriveItem1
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
    api_instance = msgraph_client.generated.DrivesDriveFunctionsApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function recent
        api_response = api_instance.drive_recent(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesDriveFunctionsApi->drive_recent:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveFunctionsApi->drive_recent: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfDriveItem1**](CollectionOfDriveItem1.md)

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

# **drive_search**
> CollectionOfDriveItem1 drive_search(drive_id, q, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function search

Search the hierarchy of items for items matching a query.
You can search within a folder hierarchy, a whole drive, or files shared with the current user.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_drive_item1 import CollectionOfDriveItem1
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
    api_instance = msgraph_client.generated.DrivesDriveFunctionsApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    q = 'q_example' # str | Usage: q='{q}'
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function search
        api_response = api_instance.drive_search(drive_id, q, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesDriveFunctionsApi->drive_search:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveFunctionsApi->drive_search: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
 **q** | **str**| Usage: q&#x3D;&#39;{q}&#39; | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfDriveItem1**](CollectionOfDriveItem1.md)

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

# **drive_shared_graph_w_pre_me**
> CollectionOfDriveItem1 drive_shared_graph_w_pre_me(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function sharedWithMe

Get a list of driveItem objects shared with the owner of a drive. The driveItems returned from the sharedWithMe method always include the remoteItem facet that indicates they are items from a different drive.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_drive_item1 import CollectionOfDriveItem1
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
    api_instance = msgraph_client.generated.DrivesDriveFunctionsApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function sharedWithMe
        api_response = api_instance.drive_shared_graph_w_pre_me(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesDriveFunctionsApi->drive_shared_graph_w_pre_me:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveFunctionsApi->drive_shared_graph_w_pre_me: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfDriveItem1**](CollectionOfDriveItem1.md)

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

