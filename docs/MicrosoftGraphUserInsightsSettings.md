# MicrosoftGraphUserInsightsSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**is_enabled** | **bool** | True if the user&#39;s itemInsights and meeting hours insights are enabled; false if the user&#39;s itemInsights and meeting hours insights are disabled. The default value is true. Optional. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_insights_settings import MicrosoftGraphUserInsightsSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserInsightsSettings from a JSON string
microsoft_graph_user_insights_settings_instance = MicrosoftGraphUserInsightsSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserInsightsSettings.to_json())

# convert the object into a dict
microsoft_graph_user_insights_settings_dict = microsoft_graph_user_insights_settings_instance.to_dict()
# create an instance of MicrosoftGraphUserInsightsSettings from a dict
microsoft_graph_user_insights_settings_from_dict = MicrosoftGraphUserInsightsSettings.from_dict(microsoft_graph_user_insights_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


