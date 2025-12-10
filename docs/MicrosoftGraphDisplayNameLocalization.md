# MicrosoftGraphDisplayNameLocalization


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | If present, the value of this field contains the displayName string that has been set for the language present in the languageTag field. | [optional] 
**language_tag** | **str** | Provides the language culture-code and friendly name of the language that the displayName field has been provided in. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_display_name_localization import MicrosoftGraphDisplayNameLocalization

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDisplayNameLocalization from a JSON string
microsoft_graph_display_name_localization_instance = MicrosoftGraphDisplayNameLocalization.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDisplayNameLocalization.to_json())

# convert the object into a dict
microsoft_graph_display_name_localization_dict = microsoft_graph_display_name_localization_instance.to_dict()
# create an instance of MicrosoftGraphDisplayNameLocalization from a dict
microsoft_graph_display_name_localization_from_dict = MicrosoftGraphDisplayNameLocalization.from_dict(microsoft_graph_display_name_localization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


