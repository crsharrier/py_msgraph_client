# msgraph_client.generated.SharesPermissionApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_delete_permission**](SharesPermissionApi.md#share_delete_permission) | **DELETE** /shares/{sharedDriveItem-id}/permission | Delete navigation property permission for shares
[**share_get_permission**](SharesPermissionApi.md#share_get_permission) | **GET** /shares/{sharedDriveItem-id}/permission | Get permission from shares
[**share_permission_grant**](SharesPermissionApi.md#share_permission_grant) | **POST** /shares/{sharedDriveItem-id}/permission/microsoft.graph.grant | Invoke action grant
[**share_update_permission**](SharesPermissionApi.md#share_update_permission) | **PATCH** /shares/{sharedDriveItem-id}/permission | Update the navigation property permission in shares


# **share_delete_permission**
> share_delete_permission(shared_drive_item_id, if_match=if_match)

Delete navigation property permission for shares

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
    api_instance = msgraph_client.generated.SharesPermissionApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property permission for shares
        api_instance.share_delete_permission(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesPermissionApi->share_delete_permission: %s\n" % e)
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

# **share_get_permission**
> MicrosoftGraphPermission share_get_permission(shared_drive_item_id, select=select, expand=expand)

Get permission from shares

Used to access the permission representing the underlying sharing link

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_permission import MicrosoftGraphPermission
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
    api_instance = msgraph_client.generated.SharesPermissionApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get permission from shares
        api_response = api_instance.share_get_permission(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesPermissionApi->share_get_permission:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesPermissionApi->share_get_permission: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphPermission**](MicrosoftGraphPermission.md)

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

# **share_permission_grant**
> CollectionOfPermission share_permission_grant(shared_drive_item_id, drive_item_permission_grant_request)

Invoke action grant

Grant users access to a link represented by a permission.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_permission import CollectionOfPermission
from msgraph_client.generated.models.drive_item_permission_grant_request import DriveItemPermissionGrantRequest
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
    api_instance = msgraph_client.generated.SharesPermissionApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_permission_grant_request = msgraph_client.generated.DriveItemPermissionGrantRequest() # DriveItemPermissionGrantRequest | Action parameters

    try:
        # Invoke action grant
        api_response = api_instance.share_permission_grant(shared_drive_item_id, drive_item_permission_grant_request)
        print("The response of SharesPermissionApi->share_permission_grant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesPermissionApi->share_permission_grant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_permission_grant_request** | [**DriveItemPermissionGrantRequest**](DriveItemPermissionGrantRequest.md)| Action parameters | 

### Return type

[**CollectionOfPermission**](CollectionOfPermission.md)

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

# **share_update_permission**
> MicrosoftGraphPermission share_update_permission(shared_drive_item_id, microsoft_graph_permission)

Update the navigation property permission in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_permission import MicrosoftGraphPermission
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
    api_instance = msgraph_client.generated.SharesPermissionApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_permission = msgraph_client.generated.MicrosoftGraphPermission() # MicrosoftGraphPermission | New navigation property values

    try:
        # Update the navigation property permission in shares
        api_response = api_instance.share_update_permission(shared_drive_item_id, microsoft_graph_permission)
        print("The response of SharesPermissionApi->share_update_permission:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesPermissionApi->share_update_permission: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_permission** | [**MicrosoftGraphPermission**](MicrosoftGraphPermission.md)| New navigation property values | 

### Return type

[**MicrosoftGraphPermission**](MicrosoftGraphPermission.md)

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

