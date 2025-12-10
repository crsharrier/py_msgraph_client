# MicrosoftGraphSettingSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | Not yet documented | [optional] 
**id** | **str** | Not yet documented | [optional] 
**source_type** | [**MicrosoftGraphSettingSourceType**](MicrosoftGraphSettingSourceType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_setting_source import MicrosoftGraphSettingSource

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSettingSource from a JSON string
microsoft_graph_setting_source_instance = MicrosoftGraphSettingSource.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSettingSource.to_json())

# convert the object into a dict
microsoft_graph_setting_source_dict = microsoft_graph_setting_source_instance.to_dict()
# create an instance of MicrosoftGraphSettingSource from a dict
microsoft_graph_setting_source_from_dict = MicrosoftGraphSettingSource.from_dict(microsoft_graph_setting_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


