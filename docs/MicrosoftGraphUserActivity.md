# MicrosoftGraphUserActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**activation_url** | **str** | Required. URL used to launch the activity in the best native experience represented by the appId. Might launch a web-based app if no native app exists. | [optional] 
**activity_source_host** | **str** | Required. URL for the domain representing the cross-platform identity mapping for the app. Mapping is stored either as a JSON file hosted on the domain or configurable via Windows Dev Center. The JSON file is named cross-platform-app-identifiers and is hosted at root of your HTTPS domain, either at the top level domain or include a sub domain. For example: https://contoso.com or https://myapp.contoso.com but NOT https://myapp.contoso.com/somepath. You must have a unique file and domain (or sub domain) per cross-platform app identity. For example, a separate file and domain is needed for Word vs. PowerPoint. | [optional] 
**app_activity_id** | **str** | Required. The unique activity ID in the context of the app - supplied by caller and immutable thereafter. | [optional] 
**app_display_name** | **str** | Optional. Short text description of the app used to generate the activity for use in cases when the app is not installed on the user’s local device. | [optional] 
**content_info** | **Dict[str, object]** |  | [optional] 
**content_url** | **str** | Optional. Used in the event the content can be rendered outside of a native or web-based app experience (for example, a pointer to an item in an RSS feed). | [optional] 
**created_date_time** | **datetime** | Set by the server. DateTime in UTC when the object was created on the server. | [optional] 
**expiration_date_time** | **datetime** | Set by the server. DateTime in UTC when the object expired on the server. | [optional] 
**fallback_url** | **str** | Optional. URL used to launch the activity in a web-based app, if available. | [optional] 
**last_modified_date_time** | **datetime** | Set by the server. DateTime in UTC when the object was modified on the server. | [optional] 
**status** | [**MicrosoftGraphStatus**](MicrosoftGraphStatus.md) |  | [optional] 
**user_timezone** | **str** | Optional. The timezone in which the user&#39;s device used to generate the activity was located at activity creation time; values supplied as Olson IDs in order to support cross-platform representation. | [optional] 
**visual_elements** | [**MicrosoftGraphVisualInfo**](MicrosoftGraphVisualInfo.md) |  | [optional] 
**history_items** | [**List[MicrosoftGraphActivityHistoryItem]**](MicrosoftGraphActivityHistoryItem.md) | Optional. NavigationProperty/Containment; navigation property to the activity&#39;s historyItems. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_activity import MicrosoftGraphUserActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserActivity from a JSON string
microsoft_graph_user_activity_instance = MicrosoftGraphUserActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserActivity.to_json())

# convert the object into a dict
microsoft_graph_user_activity_dict = microsoft_graph_user_activity_instance.to_dict()
# create an instance of MicrosoftGraphUserActivity from a dict
microsoft_graph_user_activity_from_dict = MicrosoftGraphUserActivity.from_dict(microsoft_graph_user_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


