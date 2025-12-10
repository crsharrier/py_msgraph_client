# msgraph_client.generated.SharesSiteApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_get_site**](SharesSiteApi.md#share_get_site) | **GET** /shares/{sharedDriveItem-id}/site | Get site from shares


# **share_get_site**
> MicrosoftGraphSite share_get_site(shared_drive_item_id, select=select, expand=expand)

Get site from shares

Used to access the underlying site

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_site import MicrosoftGraphSite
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
    api_instance = msgraph_client.generated.SharesSiteApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get site from shares
        api_response = api_instance.share_get_site(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesSiteApi->share_get_site:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesSiteApi->share_get_site: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphSite**](MicrosoftGraphSite.md)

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

