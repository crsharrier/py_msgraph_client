# MicrosoftGraphNumberColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**decimal_places** | **str** | How many decimal places to display. See below for information about the possible values. | [optional] 
**display_as** | **str** | How the value should be presented in the UX. Must be one of number or percentage. If unspecified, treated as number. | [optional] 
**maximum** | **float** | The maximum permitted value. | [optional] 
**minimum** | **float** | The minimum permitted value. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_number_column import MicrosoftGraphNumberColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphNumberColumn from a JSON string
microsoft_graph_number_column_instance = MicrosoftGraphNumberColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphNumberColumn.to_json())

# convert the object into a dict
microsoft_graph_number_column_dict = microsoft_graph_number_column_instance.to_dict()
# create an instance of MicrosoftGraphNumberColumn from a dict
microsoft_graph_number_column_from_dict = MicrosoftGraphNumberColumn.from_dict(microsoft_graph_number_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


