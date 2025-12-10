# MicrosoftGraphResourceReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The item&#39;s unique identifier. | [optional] 
**type** | **str** | A string value that can be used to classify the item, such as &#39;microsoft.graph.driveItem&#39; | [optional] 
**web_url** | **str** | A URL leading to the referenced item. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_resource_reference import MicrosoftGraphResourceReference

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphResourceReference from a JSON string
microsoft_graph_resource_reference_instance = MicrosoftGraphResourceReference.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphResourceReference.to_json())

# convert the object into a dict
microsoft_graph_resource_reference_dict = microsoft_graph_resource_reference_instance.to_dict()
# create an instance of MicrosoftGraphResourceReference from a dict
microsoft_graph_resource_reference_from_dict = MicrosoftGraphResourceReference.from_dict(microsoft_graph_resource_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


