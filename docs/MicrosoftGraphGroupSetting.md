# MicrosoftGraphGroupSetting


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | Display name of this group of settings, which comes from the associated template. | [optional] 
**template_id** | **str** | Unique identifier for the tenant-level groupSettingTemplates object that&#39;s been customized for this group-level settings object. Read-only. | [optional] 
**values** | [**List[MicrosoftGraphSettingValue]**](MicrosoftGraphSettingValue.md) | Collection of name-value pairs corresponding to the name and defaultValue properties in the referenced groupSettingTemplates object. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_group_setting import MicrosoftGraphGroupSetting

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphGroupSetting from a JSON string
microsoft_graph_group_setting_instance = MicrosoftGraphGroupSetting.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphGroupSetting.to_json())

# convert the object into a dict
microsoft_graph_group_setting_dict = microsoft_graph_group_setting_instance.to_dict()
# create an instance of MicrosoftGraphGroupSetting from a dict
microsoft_graph_group_setting_from_dict = MicrosoftGraphGroupSetting.from_dict(microsoft_graph_group_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


