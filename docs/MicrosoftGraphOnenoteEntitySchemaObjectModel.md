# MicrosoftGraphOnenoteEntitySchemaObjectModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**var_self** | **str** | The endpoint where you can get details about the page. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time when the page was created. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_entity_schema_object_model import MicrosoftGraphOnenoteEntitySchemaObjectModel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteEntitySchemaObjectModel from a JSON string
microsoft_graph_onenote_entity_schema_object_model_instance = MicrosoftGraphOnenoteEntitySchemaObjectModel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteEntitySchemaObjectModel.to_json())

# convert the object into a dict
microsoft_graph_onenote_entity_schema_object_model_dict = microsoft_graph_onenote_entity_schema_object_model_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteEntitySchemaObjectModel from a dict
microsoft_graph_onenote_entity_schema_object_model_from_dict = MicrosoftGraphOnenoteEntitySchemaObjectModel.from_dict(microsoft_graph_onenote_entity_schema_object_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


