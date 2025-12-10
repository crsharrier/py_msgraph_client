# MicrosoftGraphUserSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**contribution_to_content_discovery_as_organization_disabled** | **bool** | Reflects the organization level setting controlling delegate access to the trending API. When set to true, the organization doesn&#39;t have access to Office Delve. The relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected for the whole organization. This setting is read-only and can only be changed by administrators in the SharePoint admin center. | [optional] 
**contribution_to_content_discovery_disabled** | **bool** | When set to true, the delegate access to the user&#39;s trending API is disabled. When set to true, documents in the user&#39;s Office Delve are disabled. When set to true, the relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected. Users can control this setting in Office Delve. | [optional] 
**item_insights** | [**MicrosoftGraphUserInsightsSettings**](MicrosoftGraphUserInsightsSettings.md) |  | [optional] 
**shift_preferences** | [**MicrosoftGraphShiftPreferences**](MicrosoftGraphShiftPreferences.md) |  | [optional] 
**storage** | [**MicrosoftGraphUserStorage**](MicrosoftGraphUserStorage.md) |  | [optional] 
**windows** | [**List[MicrosoftGraphWindowsSetting]**](MicrosoftGraphWindowsSetting.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_settings import MicrosoftGraphUserSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserSettings from a JSON string
microsoft_graph_user_settings_instance = MicrosoftGraphUserSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserSettings.to_json())

# convert the object into a dict
microsoft_graph_user_settings_dict = microsoft_graph_user_settings_instance.to_dict()
# create an instance of MicrosoftGraphUserSettings from a dict
microsoft_graph_user_settings_from_dict = MicrosoftGraphUserSettings.from_dict(microsoft_graph_user_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


