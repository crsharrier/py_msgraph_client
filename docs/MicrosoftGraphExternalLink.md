# MicrosoftGraphExternalLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The URL of the link. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_external_link import MicrosoftGraphExternalLink

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphExternalLink from a JSON string
microsoft_graph_external_link_instance = MicrosoftGraphExternalLink.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphExternalLink.to_json())

# convert the object into a dict
microsoft_graph_external_link_dict = microsoft_graph_external_link_instance.to_dict()
# create an instance of MicrosoftGraphExternalLink from a dict
microsoft_graph_external_link_from_dict = MicrosoftGraphExternalLink.from_dict(microsoft_graph_external_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


