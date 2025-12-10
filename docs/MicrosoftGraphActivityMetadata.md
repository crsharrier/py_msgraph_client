# MicrosoftGraphActivityMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activity** | [**MicrosoftGraphUserActivityType**](MicrosoftGraphUserActivityType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_activity_metadata import MicrosoftGraphActivityMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphActivityMetadata from a JSON string
microsoft_graph_activity_metadata_instance = MicrosoftGraphActivityMetadata.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphActivityMetadata.to_json())

# convert the object into a dict
microsoft_graph_activity_metadata_dict = microsoft_graph_activity_metadata_instance.to_dict()
# create an instance of MicrosoftGraphActivityMetadata from a dict
microsoft_graph_activity_metadata_from_dict = MicrosoftGraphActivityMetadata.from_dict(microsoft_graph_activity_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


