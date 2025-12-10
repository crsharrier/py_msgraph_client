# MicrosoftGraphCalculatedColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **str** | For dateTime output types, the format of the value. Possible values are: dateOnly or dateTime. | [optional] 
**formula** | **str** | The formula used to compute the value for this column. | [optional] 
**output_type** | **str** | The output type used to format values in this column. Possible values are: boolean, currency, dateTime, number, or text. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_calculated_column import MicrosoftGraphCalculatedColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCalculatedColumn from a JSON string
microsoft_graph_calculated_column_instance = MicrosoftGraphCalculatedColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCalculatedColumn.to_json())

# convert the object into a dict
microsoft_graph_calculated_column_dict = microsoft_graph_calculated_column_instance.to_dict()
# create an instance of MicrosoftGraphCalculatedColumn from a dict
microsoft_graph_calculated_column_from_dict = MicrosoftGraphCalculatedColumn.from_dict(microsoft_graph_calculated_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


