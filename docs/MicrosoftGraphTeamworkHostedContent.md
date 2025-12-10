# MicrosoftGraphTeamworkHostedContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_bytes** | **str** | Write only. Bytes for the hosted content (such as images). | [optional] 
**content_type** | **str** | Write only. Content type. such as image/png, image/jpg. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teamwork_hosted_content import MicrosoftGraphTeamworkHostedContent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamworkHostedContent from a JSON string
microsoft_graph_teamwork_hosted_content_instance = MicrosoftGraphTeamworkHostedContent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamworkHostedContent.to_json())

# convert the object into a dict
microsoft_graph_teamwork_hosted_content_dict = microsoft_graph_teamwork_hosted_content_instance.to_dict()
# create an instance of MicrosoftGraphTeamworkHostedContent from a dict
microsoft_graph_teamwork_hosted_content_from_dict = MicrosoftGraphTeamworkHostedContent.from_dict(microsoft_graph_teamwork_hosted_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


