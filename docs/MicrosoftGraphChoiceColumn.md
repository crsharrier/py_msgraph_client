# MicrosoftGraphChoiceColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_text_entry** | **bool** | If true, allows custom values that aren&#39;t in the configured choices. | [optional] 
**choices** | **List[Optional[str]]** | The list of values available for this column. | [optional] 
**display_as** | **str** | How the choices are to be presented in the UX. Must be one of checkBoxes, dropDownMenu, or radioButtons | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_choice_column import MicrosoftGraphChoiceColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChoiceColumn from a JSON string
microsoft_graph_choice_column_instance = MicrosoftGraphChoiceColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChoiceColumn.to_json())

# convert the object into a dict
microsoft_graph_choice_column_dict = microsoft_graph_choice_column_instance.to_dict()
# create an instance of MicrosoftGraphChoiceColumn from a dict
microsoft_graph_choice_column_from_dict = MicrosoftGraphChoiceColumn.from_dict(microsoft_graph_choice_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


