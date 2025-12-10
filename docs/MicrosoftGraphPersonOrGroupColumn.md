# MicrosoftGraphPersonOrGroupColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_multiple_selection** | **bool** | Indicates whether multiple values can be selected from the source. | [optional] 
**choose_from_type** | **str** | Whether to allow selection of people only, or people and groups. Must be one of peopleAndGroups or peopleOnly. | [optional] 
**display_as** | **str** | How to display the information about the person or group chosen. See below. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_person_or_group_column import MicrosoftGraphPersonOrGroupColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPersonOrGroupColumn from a JSON string
microsoft_graph_person_or_group_column_instance = MicrosoftGraphPersonOrGroupColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPersonOrGroupColumn.to_json())

# convert the object into a dict
microsoft_graph_person_or_group_column_dict = microsoft_graph_person_or_group_column_instance.to_dict()
# create an instance of MicrosoftGraphPersonOrGroupColumn from a dict
microsoft_graph_person_or_group_column_from_dict = MicrosoftGraphPersonOrGroupColumn.from_dict(microsoft_graph_person_or_group_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


