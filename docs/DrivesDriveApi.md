# msgraph_client.generated.DrivesDriveApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**drive_create_drive**](DrivesDriveApi.md#drive_create_drive) | **POST** /drives | Add new entity to drives
[**drive_delete_drive**](DrivesDriveApi.md#drive_delete_drive) | **DELETE** /drives/{drive-id} | Delete entity from drives
[**drive_get_drive**](DrivesDriveApi.md#drive_get_drive) | **GET** /drives/{drive-id} | Get entity from drives by key
[**drive_list_drive**](DrivesDriveApi.md#drive_list_drive) | **GET** /drives | Get entities from drives
[**drive_update_drive**](DrivesDriveApi.md#drive_update_drive) | **PATCH** /drives/{drive-id} | Update entity in drives


# **drive_create_drive**
> MicrosoftGraphDrive drive_create_drive(microsoft_graph_drive)

Add new entity to drives

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive import MicrosoftGraphDrive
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
    api_instance = msgraph_client.generated.DrivesDriveApi(api_client)
    microsoft_graph_drive = msgraph_client.generated.MicrosoftGraphDrive() # MicrosoftGraphDrive | New entity

    try:
        # Add new entity to drives
        api_response = api_instance.drive_create_drive(microsoft_graph_drive)
        print("The response of DrivesDriveApi->drive_create_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveApi->drive_create_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **microsoft_graph_drive** | [**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)| New entity | 

### Return type

[**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)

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

# **drive_delete_drive**
> drive_delete_drive(drive_id, if_match=if_match)

Delete entity from drives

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
    api_instance = msgraph_client.generated.DrivesDriveApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete entity from drives
        api_instance.drive_delete_drive(drive_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesDriveApi->drive_delete_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_get_drive**
> MicrosoftGraphDrive drive_get_drive(drive_id, select=select, expand=expand)

Get entity from drives by key

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive import MicrosoftGraphDrive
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
    api_instance = msgraph_client.generated.DrivesDriveApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get entity from drives by key
        api_response = api_instance.drive_get_drive(drive_id, select=select, expand=expand)
        print("The response of DrivesDriveApi->drive_get_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveApi->drive_get_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)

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

# **drive_list_drive**
> MicrosoftGraphDriveCollectionResponse drive_list_drive(top=top, skip=skip, search=search, filter=filter, orderby=orderby, select=select, expand=expand)

Get entities from drives

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_collection_response import MicrosoftGraphDriveCollectionResponse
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
    api_instance = msgraph_client.generated.DrivesDriveApi(api_client)
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get entities from drives
        api_response = api_instance.drive_list_drive(top=top, skip=skip, search=search, filter=filter, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesDriveApi->drive_list_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveApi->drive_list_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveCollectionResponse**](MicrosoftGraphDriveCollectionResponse.md)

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

# **drive_update_drive**
> MicrosoftGraphDrive drive_update_drive(drive_id, microsoft_graph_drive)

Update entity in drives

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive import MicrosoftGraphDrive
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
    api_instance = msgraph_client.generated.DrivesDriveApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_drive = msgraph_client.generated.MicrosoftGraphDrive() # MicrosoftGraphDrive | New property values

    try:
        # Update entity in drives
        api_response = api_instance.drive_update_drive(drive_id, microsoft_graph_drive)
        print("The response of DrivesDriveApi->drive_update_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesDriveApi->drive_update_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
 **microsoft_graph_drive** | [**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)| New property values | 

### Return type

[**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)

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

