# MicrosoftGraphLinkedResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**application_name** | **str** | The app name of the source that sends the linkedResource. | [optional] 
**display_name** | **str** | The title of the linkedResource. | [optional] 
**external_id** | **str** | ID of the object that is associated with this task on the third-party/partner system. | [optional] 
**web_url** | **str** | Deep link to the linkedResource. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_linked_resource import MicrosoftGraphLinkedResource

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLinkedResource from a JSON string
microsoft_graph_linked_resource_instance = MicrosoftGraphLinkedResource.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLinkedResource.to_json())

# convert the object into a dict
microsoft_graph_linked_resource_dict = microsoft_graph_linked_resource_instance.to_dict()
# create an instance of MicrosoftGraphLinkedResource from a dict
microsoft_graph_linked_resource_from_dict = MicrosoftGraphLinkedResource.from_dict(microsoft_graph_linked_resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


