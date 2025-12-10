# MicrosoftGraphSectionLinks


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**one_note_client_url** | [**MicrosoftGraphExternalLink**](MicrosoftGraphExternalLink.md) |  | [optional] 
**one_note_web_url** | [**MicrosoftGraphExternalLink**](MicrosoftGraphExternalLink.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_section_links import MicrosoftGraphSectionLinks

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSectionLinks from a JSON string
microsoft_graph_section_links_instance = MicrosoftGraphSectionLinks.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSectionLinks.to_json())

# convert the object into a dict
microsoft_graph_section_links_dict = microsoft_graph_section_links_instance.to_dict()
# create an instance of MicrosoftGraphSectionLinks from a dict
microsoft_graph_section_links_from_dict = MicrosoftGraphSectionLinks.from_dict(microsoft_graph_section_links_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


