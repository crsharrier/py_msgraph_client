# MicrosoftGraphTextColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_multiple_lines** | **bool** | Whether to allow multiple lines of text. | [optional] 
**append_changes_to_existing_text** | **bool** | Whether updates to this column should replace existing text, or append to it. | [optional] 
**lines_for_editing** | **float** | The size of the text box. | [optional] 
**max_length** | **float** | The maximum number of characters for the value. | [optional] 
**text_type** | **str** | The type of text being stored. Must be one of plain or richText | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_text_column import MicrosoftGraphTextColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTextColumn from a JSON string
microsoft_graph_text_column_instance = MicrosoftGraphTextColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTextColumn.to_json())

# convert the object into a dict
microsoft_graph_text_column_dict = microsoft_graph_text_column_instance.to_dict()
# create an instance of MicrosoftGraphTextColumn from a dict
microsoft_graph_text_column_from_dict = MicrosoftGraphTextColumn.from_dict(microsoft_graph_text_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


