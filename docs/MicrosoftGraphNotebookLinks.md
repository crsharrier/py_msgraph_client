# MicrosoftGraphNotebookLinks


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**one_note_client_url** | [**MicrosoftGraphExternalLink**](MicrosoftGraphExternalLink.md) |  | [optional] 
**one_note_web_url** | [**MicrosoftGraphExternalLink**](MicrosoftGraphExternalLink.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_notebook_links import MicrosoftGraphNotebookLinks

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphNotebookLinks from a JSON string
microsoft_graph_notebook_links_instance = MicrosoftGraphNotebookLinks.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphNotebookLinks.to_json())

# convert the object into a dict
microsoft_graph_notebook_links_dict = microsoft_graph_notebook_links_instance.to_dict()
# create an instance of MicrosoftGraphNotebookLinks from a dict
microsoft_graph_notebook_links_from_dict = MicrosoftGraphNotebookLinks.from_dict(microsoft_graph_notebook_links_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


