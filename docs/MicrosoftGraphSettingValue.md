# MicrosoftGraphSettingValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the setting (as defined by the groupSettingTemplate). | [optional] 
**value** | **str** | Value of the setting. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_setting_value import MicrosoftGraphSettingValue

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSettingValue from a JSON string
microsoft_graph_setting_value_instance = MicrosoftGraphSettingValue.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSettingValue.to_json())

# convert the object into a dict
microsoft_graph_setting_value_dict = microsoft_graph_setting_value_instance.to_dict()
# create an instance of MicrosoftGraphSettingValue from a dict
microsoft_graph_setting_value_from_dict = MicrosoftGraphSettingValue.from_dict(microsoft_graph_setting_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


