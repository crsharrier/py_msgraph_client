# msgraph_client.generated.SharesListItemApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_delete_list_item**](SharesListItemApi.md#share_delete_list_item) | **DELETE** /shares/{sharedDriveItem-id}/listItem | Delete navigation property listItem for shares
[**share_get_list_item**](SharesListItemApi.md#share_get_list_item) | **GET** /shares/{sharedDriveItem-id}/listItem | Get listItem from shares
[**share_list_item_create_document_set_version**](SharesListItemApi.md#share_list_item_create_document_set_version) | **POST** /shares/{sharedDriveItem-id}/listItem/documentSetVersions | Create new navigation property to documentSetVersions for shares
[**share_list_item_create_link**](SharesListItemApi.md#share_list_item_create_link) | **POST** /shares/{sharedDriveItem-id}/listItem/microsoft.graph.createLink | Invoke action createLink
[**share_list_item_create_version**](SharesListItemApi.md#share_list_item_create_version) | **POST** /shares/{sharedDriveItem-id}/listItem/versions | Create new navigation property to versions for shares
[**share_list_item_created_graph_b_pre_user_get_mailbox_setting**](SharesListItemApi.md#share_list_item_created_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/listItem/createdByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_item_created_graph_b_pre_user_list_service_provisioning_error**](SharesListItemApi.md#share_list_item_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/listItem/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**](SharesListItemApi.md#share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/listItem/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_item_created_graph_b_pre_user_update_mailbox_setting**](SharesListItemApi.md#share_list_item_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/listItem/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_item_delete_document_set_version**](SharesListItemApi.md#share_list_item_delete_document_set_version) | **DELETE** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id} | Delete navigation property documentSetVersions for shares
[**share_list_item_delete_drive_item_content**](SharesListItemApi.md#share_list_item_delete_drive_item_content) | **DELETE** /shares/{sharedDriveItem-id}/listItem/driveItem/content | Delete content for the navigation property driveItem in shares
[**share_list_item_delete_field**](SharesListItemApi.md#share_list_item_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/listItem/fields | Delete navigation property fields for shares
[**share_list_item_delete_version**](SharesListItemApi.md#share_list_item_delete_version) | **DELETE** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id} | Delete navigation property versions for shares
[**share_list_item_document_set_version_delete_field**](SharesListItemApi.md#share_list_item_document_set_version_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id}/fields | Delete navigation property fields for shares
[**share_list_item_document_set_version_get_count**](SharesListItemApi.md#share_list_item_document_set_version_get_count) | **GET** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/$count | Get the number of the resource
[**share_list_item_document_set_version_get_field**](SharesListItemApi.md#share_list_item_document_set_version_get_field) | **GET** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id}/fields | Get fields from shares
[**share_list_item_document_set_version_restore**](SharesListItemApi.md#share_list_item_document_set_version_restore) | **POST** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id}/microsoft.graph.restore | Invoke action restore
[**share_list_item_document_set_version_update_field**](SharesListItemApi.md#share_list_item_document_set_version_update_field) | **PATCH** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id}/fields | Update the navigation property fields in shares
[**share_list_item_get_activities_graph_b_pre_interval1**](SharesListItemApi.md#share_list_item_get_activities_graph_b_pre_interval1) | **GET** /shares/{sharedDriveItem-id}/listItem/microsoft.graph.getActivitiesByInterval() | Invoke function getActivitiesByInterval
[**share_list_item_get_activities_graph_b_pre_interval2**](SharesListItemApi.md#share_list_item_get_activities_graph_b_pre_interval2) | **GET** /shares/{sharedDriveItem-id}/listItem/microsoft.graph.getActivitiesByInterval(startDateTime&#x3D;&#39;{startDateTime}&#39;,endDateTime&#x3D;&#39;{endDateTime}&#39;,interval&#x3D;&#39;{interval}&#39;) | Invoke function getActivitiesByInterval
[**share_list_item_get_analytic**](SharesListItemApi.md#share_list_item_get_analytic) | **GET** /shares/{sharedDriveItem-id}/listItem/analytics | Get analytics from shares
[**share_list_item_get_created_graph_b_pre_user**](SharesListItemApi.md#share_list_item_get_created_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/listItem/createdByUser | Get createdByUser from shares
[**share_list_item_get_document_set_version**](SharesListItemApi.md#share_list_item_get_document_set_version) | **GET** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id} | Get documentSetVersions from shares
[**share_list_item_get_drive_item**](SharesListItemApi.md#share_list_item_get_drive_item) | **GET** /shares/{sharedDriveItem-id}/listItem/driveItem | Get driveItem from shares
[**share_list_item_get_drive_item_content**](SharesListItemApi.md#share_list_item_get_drive_item_content) | **GET** /shares/{sharedDriveItem-id}/listItem/driveItem/content | Get content for the navigation property driveItem from shares
[**share_list_item_get_field**](SharesListItemApi.md#share_list_item_get_field) | **GET** /shares/{sharedDriveItem-id}/listItem/fields | Get fields from shares
[**share_list_item_get_last_modified_graph_b_pre_user**](SharesListItemApi.md#share_list_item_get_last_modified_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/listItem/lastModifiedByUser | Get lastModifiedByUser from shares
[**share_list_item_get_version**](SharesListItemApi.md#share_list_item_get_version) | **GET** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id} | Get versions from shares
[**share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**](SharesListItemApi.md#share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/listItem/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**](SharesListItemApi.md#share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/listItem/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](SharesListItemApi.md#share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/listItem/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**](SharesListItemApi.md#share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/listItem/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_item_list_document_set_version**](SharesListItemApi.md#share_list_item_list_document_set_version) | **GET** /shares/{sharedDriveItem-id}/listItem/documentSetVersions | Get documentSetVersions from shares
[**share_list_item_list_version**](SharesListItemApi.md#share_list_item_list_version) | **GET** /shares/{sharedDriveItem-id}/listItem/versions | Get versions from shares
[**share_list_item_set_drive_item_content**](SharesListItemApi.md#share_list_item_set_drive_item_content) | **PUT** /shares/{sharedDriveItem-id}/listItem/driveItem/content | Update content for the navigation property driveItem in shares
[**share_list_item_update_document_set_version**](SharesListItemApi.md#share_list_item_update_document_set_version) | **PATCH** /shares/{sharedDriveItem-id}/listItem/documentSetVersions/{documentSetVersion-id} | Update the navigation property documentSetVersions in shares
[**share_list_item_update_field**](SharesListItemApi.md#share_list_item_update_field) | **PATCH** /shares/{sharedDriveItem-id}/listItem/fields | Update the navigation property fields in shares
[**share_list_item_update_version**](SharesListItemApi.md#share_list_item_update_version) | **PATCH** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id} | Update the navigation property versions in shares
[**share_list_item_version_delete_field**](SharesListItemApi.md#share_list_item_version_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id}/fields | Delete navigation property fields for shares
[**share_list_item_version_get_count**](SharesListItemApi.md#share_list_item_version_get_count) | **GET** /shares/{sharedDriveItem-id}/listItem/versions/$count | Get the number of the resource
[**share_list_item_version_get_field**](SharesListItemApi.md#share_list_item_version_get_field) | **GET** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id}/fields | Get fields from shares
[**share_list_item_version_restore_version**](SharesListItemApi.md#share_list_item_version_restore_version) | **POST** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id}/microsoft.graph.restoreVersion | Invoke action restoreVersion
[**share_list_item_version_update_field**](SharesListItemApi.md#share_list_item_version_update_field) | **PATCH** /shares/{sharedDriveItem-id}/listItem/versions/{listItemVersion-id}/fields | Update the navigation property fields in shares
[**share_update_list_item**](SharesListItemApi.md#share_update_list_item) | **PATCH** /shares/{sharedDriveItem-id}/listItem | Update the navigation property listItem in shares


# **share_delete_list_item**
> share_delete_list_item(shared_drive_item_id, if_match=if_match)

Delete navigation property listItem for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property listItem for shares
        api_instance.share_delete_list_item(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_delete_list_item: %s\n" % e)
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

# **share_get_list_item**
> MicrosoftGraphListItem share_get_list_item(shared_drive_item_id, select=select, expand=expand)

Get listItem from shares

Used to access the underlying listItem

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item import MicrosoftGraphListItem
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get listItem from shares
        api_response = api_instance.share_get_list_item(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_get_list_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_get_list_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)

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

# **share_list_item_create_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_create_document_set_version(shared_drive_item_id, microsoft_graph_document_set_version)

Create new navigation property to documentSetVersions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property

    try:
        # Create new navigation property to documentSetVersions for shares
        api_response = api_instance.share_list_item_create_document_set_version(shared_drive_item_id, microsoft_graph_document_set_version)
        print("The response of SharesListItemApi->share_list_item_create_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_create_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_document_set_version** | [**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)| New navigation property | 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_create_link**
> MicrosoftGraphPermission share_list_item_create_link(shared_drive_item_id, drive_item_list_item_create_link_request)

Invoke action createLink

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_item_list_item_create_link_request import DriveItemListItemCreateLinkRequest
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_item_list_item_create_link_request = msgraph_client.generated.DriveItemListItemCreateLinkRequest() # DriveItemListItemCreateLinkRequest | Action parameters

    try:
        # Invoke action createLink
        api_response = api_instance.share_list_item_create_link(shared_drive_item_id, drive_item_list_item_create_link_request)
        print("The response of SharesListItemApi->share_list_item_create_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_create_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_item_list_item_create_link_request** | [**DriveItemListItemCreateLinkRequest**](DriveItemListItemCreateLinkRequest.md)| Action parameters | 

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

# **share_list_item_create_version**
> MicrosoftGraphListItemVersion share_list_item_create_version(shared_drive_item_id, microsoft_graph_list_item_version)

Create new navigation property to versions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property

    try:
        # Create new navigation property to versions for shares
        api_response = api_instance.share_list_item_create_version(shared_drive_item_id, microsoft_graph_list_item_version)
        print("The response of SharesListItemApi->share_list_item_create_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_create_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_list_item_version** | [**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)| New navigation property | 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_item_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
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

# **share_list_item_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_item_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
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
        api_response = api_instance.share_list_item_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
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

# **share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListItemApi->share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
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

# **share_list_item_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_item_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListItemApi->share_list_item_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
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

# **share_list_item_delete_document_set_version**
> share_list_item_delete_document_set_version(shared_drive_item_id, document_set_version_id, if_match=if_match)

Delete navigation property documentSetVersions for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property documentSetVersions for shares
        api_instance.share_list_item_delete_document_set_version(shared_drive_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_delete_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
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

# **share_list_item_delete_drive_item_content**
> share_list_item_delete_drive_item_content(shared_drive_item_id, if_match=if_match)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property driveItem in shares
        api_instance.share_list_item_delete_drive_item_content(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_delete_drive_item_content: %s\n" % e)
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

# **share_list_item_delete_field**
> share_list_item_delete_field(shared_drive_item_id, if_match=if_match)

Delete navigation property fields for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_delete_field(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_delete_field: %s\n" % e)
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

# **share_list_item_delete_version**
> share_list_item_delete_version(shared_drive_item_id, list_item_version_id, if_match=if_match)

Delete navigation property versions for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property versions for shares
        api_instance.share_list_item_delete_version(shared_drive_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_delete_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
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

# **share_list_item_document_set_version_delete_field**
> share_list_item_document_set_version_delete_field(shared_drive_item_id, document_set_version_id, if_match=if_match)

Delete navigation property fields for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_document_set_version_delete_field(shared_drive_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_document_set_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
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

# **share_list_item_document_set_version_get_count**
> int share_list_item_document_set_version_get_count(shared_drive_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_document_set_version_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListItemApi->share_list_item_document_set_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_document_set_version_get_count: %s\n" % e)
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

# **share_list_item_document_set_version_get_field**
> MicrosoftGraphFieldValueSet share_list_item_document_set_version_get_field(shared_drive_item_id, document_set_version_id, select=select, expand=expand)

Get fields from shares

A collection of the fields and values for this version of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_document_set_version_get_field(shared_drive_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_document_set_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_document_set_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_list_item_document_set_version_restore**
> share_list_item_document_set_version_restore(shared_drive_item_id, document_set_version_id)

Invoke action restore

Restore a document set version.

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion

    try:
        # Invoke action restore
        api_instance.share_list_item_document_set_version_restore(shared_drive_item_id, document_set_version_id)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_document_set_version_restore: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 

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

# **share_list_item_document_set_version_update_field**
> MicrosoftGraphFieldValueSet share_list_item_document_set_version_update_field(shared_drive_item_id, document_set_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_document_set_version_update_field(shared_drive_item_id, document_set_version_id, microsoft_graph_field_value_set)
        print("The response of SharesListItemApi->share_list_item_document_set_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_document_set_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_list_item_get_activities_graph_b_pre_interval1**
> CollectionOfItemActivityStat share_list_item_get_activities_graph_b_pre_interval1(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function getActivitiesByInterval

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_item_activity_stat import CollectionOfItemActivityStat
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function getActivitiesByInterval
        api_response = api_instance.share_list_item_get_activities_graph_b_pre_interval1(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_activities_graph_b_pre_interval1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_activities_graph_b_pre_interval1: %s\n" % e)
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
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfItemActivityStat**](CollectionOfItemActivityStat.md)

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

# **share_list_item_get_activities_graph_b_pre_interval2**
> CollectionOfItemActivityStat share_list_item_get_activities_graph_b_pre_interval2(shared_drive_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function getActivitiesByInterval

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_item_activity_stat import CollectionOfItemActivityStat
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    start_date_time = 'start_date_time_example' # str | Usage: startDateTime='{startDateTime}'
    end_date_time = 'end_date_time_example' # str | Usage: endDateTime='{endDateTime}'
    interval = 'interval_example' # str | Usage: interval='{interval}'
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function getActivitiesByInterval
        api_response = api_instance.share_list_item_get_activities_graph_b_pre_interval2(shared_drive_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_activities_graph_b_pre_interval2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_activities_graph_b_pre_interval2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **start_date_time** | **str**| Usage: startDateTime&#x3D;&#39;{startDateTime}&#39; | 
 **end_date_time** | **str**| Usage: endDateTime&#x3D;&#39;{endDateTime}&#39; | 
 **interval** | **str**| Usage: interval&#x3D;&#39;{interval}&#39; | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfItemActivityStat**](CollectionOfItemActivityStat.md)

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

# **share_list_item_get_analytic**
> MicrosoftGraphItemAnalytics share_list_item_get_analytic(shared_drive_item_id, select=select, expand=expand)

Get analytics from shares

Analytics about the view activities that took place on this item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_item_analytics import MicrosoftGraphItemAnalytics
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get analytics from shares
        api_response = api_instance.share_list_item_get_analytic(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_analytic:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_analytic: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphItemAnalytics**](MicrosoftGraphItemAnalytics.md)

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

# **share_list_item_get_created_graph_b_pre_user**
> MicrosoftGraphUser share_list_item_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from shares
        api_response = api_instance.share_list_item_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_created_graph_b_pre_user: %s\n" % e)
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

# **share_list_item_get_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_get_document_set_version(shared_drive_item_id, document_set_version_id, select=select, expand=expand)

Get documentSetVersions from shares

Version information for a document set version created by a user.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get documentSetVersions from shares
        api_response = api_instance.share_list_item_get_document_set_version(shared_drive_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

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

# **share_list_item_get_drive_item**
> MicrosoftGraphDriveItem share_list_item_get_drive_item(shared_drive_item_id, select=select, expand=expand)

Get driveItem from shares

For document libraries, the driveItem relationship exposes the listItem as a driveItem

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get driveItem from shares
        api_response = api_instance.share_list_item_get_drive_item(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_drive_item: %s\n" % e)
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

# **share_list_item_get_drive_item_content**
> bytearray share_list_item_get_drive_item_content(shared_drive_item_id, format=format)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property driveItem from shares
        api_response = api_instance.share_list_item_get_drive_item_content(shared_drive_item_id, format=format)
        print("The response of SharesListItemApi->share_list_item_get_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_drive_item_content: %s\n" % e)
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

# **share_list_item_get_field**
> MicrosoftGraphFieldValueSet share_list_item_get_field(shared_drive_item_id, select=select, expand=expand)

Get fields from shares

The values of the columns set on this list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_get_field(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_list_item_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser share_list_item_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from shares
        api_response = api_instance.share_list_item_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_last_modified_graph_b_pre_user: %s\n" % e)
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

# **share_list_item_get_version**
> MicrosoftGraphListItemVersion share_list_item_get_version(shared_drive_item_id, list_item_version_id, select=select, expand=expand)

Get versions from shares

The list of previous versions of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get versions from shares
        api_response = api_instance.share_list_item_get_version(shared_drive_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_get_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_get_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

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

# **share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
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

# **share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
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
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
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

# **share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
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

# **share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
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

# **share_list_item_list_document_set_version**
> MicrosoftGraphDocumentSetVersionCollectionResponse share_list_item_list_document_set_version(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get documentSetVersions from shares

Version information for a document set version created by a user.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version_collection_response import MicrosoftGraphDocumentSetVersionCollectionResponse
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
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
        # Get documentSetVersions from shares
        api_response = api_instance.share_list_item_list_document_set_version(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_list_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_list_document_set_version: %s\n" % e)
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

[**MicrosoftGraphDocumentSetVersionCollectionResponse**](MicrosoftGraphDocumentSetVersionCollectionResponse.md)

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

# **share_list_item_list_version**
> MicrosoftGraphListItemVersionCollectionResponse share_list_item_list_version(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get versions from shares

The list of previous versions of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version_collection_response import MicrosoftGraphListItemVersionCollectionResponse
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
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
        # Get versions from shares
        api_response = api_instance.share_list_item_list_version(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_list_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_list_version: %s\n" % e)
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

[**MicrosoftGraphListItemVersionCollectionResponse**](MicrosoftGraphListItemVersionCollectionResponse.md)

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

# **share_list_item_set_drive_item_content**
> MicrosoftGraphDriveItem share_list_item_set_drive_item_content(shared_drive_item_id, body)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property driveItem in shares
        api_response = api_instance.share_list_item_set_drive_item_content(shared_drive_item_id, body)
        print("The response of SharesListItemApi->share_list_item_set_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_set_drive_item_content: %s\n" % e)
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

# **share_list_item_update_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_update_document_set_version(shared_drive_item_id, document_set_version_id, microsoft_graph_document_set_version)

Update the navigation property documentSetVersions in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property values

    try:
        # Update the navigation property documentSetVersions in shares
        api_response = api_instance.share_list_item_update_document_set_version(shared_drive_item_id, document_set_version_id, microsoft_graph_document_set_version)
        print("The response of SharesListItemApi->share_list_item_update_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_update_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **microsoft_graph_document_set_version** | [**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)| New navigation property values | 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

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

# **share_list_item_update_field**
> MicrosoftGraphFieldValueSet share_list_item_update_field(shared_drive_item_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_update_field(shared_drive_item_id, microsoft_graph_field_value_set)
        print("The response of SharesListItemApi->share_list_item_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_list_item_update_version**
> MicrosoftGraphListItemVersion share_list_item_update_version(shared_drive_item_id, list_item_version_id, microsoft_graph_list_item_version)

Update the navigation property versions in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property values

    try:
        # Update the navigation property versions in shares
        api_response = api_instance.share_list_item_update_version(shared_drive_item_id, list_item_version_id, microsoft_graph_list_item_version)
        print("The response of SharesListItemApi->share_list_item_update_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_update_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **microsoft_graph_list_item_version** | [**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)| New navigation property values | 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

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

# **share_list_item_version_delete_field**
> share_list_item_version_delete_field(shared_drive_item_id, list_item_version_id, if_match=if_match)

Delete navigation property fields for shares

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_version_delete_field(shared_drive_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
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

# **share_list_item_version_get_count**
> int share_list_item_version_get_count(shared_drive_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_version_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListItemApi->share_list_item_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_version_get_count: %s\n" % e)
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

# **share_list_item_version_get_field**
> MicrosoftGraphFieldValueSet share_list_item_version_get_field(shared_drive_item_id, list_item_version_id, select=select, expand=expand)

Get fields from shares

A collection of the fields and values for this version of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_version_get_field(shared_drive_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of SharesListItemApi->share_list_item_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_list_item_version_restore_version**
> share_list_item_version_restore_version(shared_drive_item_id, list_item_version_id)

Invoke action restoreVersion

Restore a previous version of a ListItem to be the current version. This will create a new version with the contents of the previous version, but preserves all existing versions of the item.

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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion

    try:
        # Invoke action restoreVersion
        api_instance.share_list_item_version_restore_version(shared_drive_item_id, list_item_version_id)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_version_restore_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 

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

# **share_list_item_version_update_field**
> MicrosoftGraphFieldValueSet share_list_item_version_update_field(shared_drive_item_id, list_item_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_version_update_field(shared_drive_item_id, list_item_version_id, microsoft_graph_field_value_set)
        print("The response of SharesListItemApi->share_list_item_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_list_item_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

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

# **share_update_list_item**
> MicrosoftGraphListItem share_update_list_item(shared_drive_item_id, microsoft_graph_list_item)

Update the navigation property listItem in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item import MicrosoftGraphListItem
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
    api_instance = msgraph_client.generated.SharesListItemApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_list_item = msgraph_client.generated.MicrosoftGraphListItem() # MicrosoftGraphListItem | New navigation property values

    try:
        # Update the navigation property listItem in shares
        api_response = api_instance.share_update_list_item(shared_drive_item_id, microsoft_graph_list_item)
        print("The response of SharesListItemApi->share_update_list_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListItemApi->share_update_list_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_list_item** | [**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)| New navigation property values | 

### Return type

[**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)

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

