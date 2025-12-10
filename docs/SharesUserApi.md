# msgraph_client.generated.SharesUserApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_created_graph_b_pre_user_get_mailbox_setting**](SharesUserApi.md#share_created_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/createdByUser/mailboxSettings | Get mailboxSettings property value
[**share_created_graph_b_pre_user_list_service_provisioning_error**](SharesUserApi.md#share_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_created_graph_b_pre_user_service_provisioning_error_get_count**](SharesUserApi.md#share_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_created_graph_b_pre_user_update_mailbox_setting**](SharesUserApi.md#share_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**share_get_created_graph_b_pre_user**](SharesUserApi.md#share_get_created_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/createdByUser | Get createdByUser from shares
[**share_get_last_modified_graph_b_pre_user**](SharesUserApi.md#share_get_last_modified_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/lastModifiedByUser | Get lastModifiedByUser from shares
[**share_last_modified_graph_b_pre_user_get_mailbox_setting**](SharesUserApi.md#share_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**share_last_modified_graph_b_pre_user_list_service_provisioning_error**](SharesUserApi.md#share_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](SharesUserApi.md#share_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_last_modified_graph_b_pre_user_update_mailbox_setting**](SharesUserApi.md#share_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.


# **share_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesUserApi->share_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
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
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesUserApi->share_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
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

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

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

# **share_created_graph_b_pre_user_service_provisioning_error_get_count**
> int share_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, consistency_level=consistency_level, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    consistency_level = 'eventual' # str | Indicates the requested consistency level. Documentation URL: https://docs.microsoft.com/graph/aad-advanced-queries (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, consistency_level=consistency_level, search=search, filter=filter)
        print("The response of SharesUserApi->share_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **consistency_level** | **str**| Indicates the requested consistency level. Documentation URL: https://docs.microsoft.com/graph/aad-advanced-queries | [optional] 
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

# **share_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesUserApi->share_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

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

# **share_get_created_graph_b_pre_user**
> MicrosoftGraphUser share_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

Get createdByUser from shares

Identity of the user who created the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from shares
        api_response = api_instance.share_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesUserApi->share_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_get_created_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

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

# **share_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser share_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

Get lastModifiedByUser from shares

Identity of the user who last modified the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from shares
        api_response = api_instance.share_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesUserApi->share_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_get_last_modified_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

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

# **share_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesUserApi->share_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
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
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesUserApi->share_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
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

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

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

# **share_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int share_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesUserApi->share_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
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

# **share_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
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
    api_instance = msgraph_client.generated.SharesUserApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesUserApi->share_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesUserApi->share_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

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

