# MicrosoftGraphOnenote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**notebooks** | [**List[MicrosoftGraphNotebook]**](MicrosoftGraphNotebook.md) | The collection of OneNote notebooks that are owned by the user or group. Read-only. Nullable. | [optional] 
**operations** | [**List[MicrosoftGraphOnenoteOperation]**](MicrosoftGraphOnenoteOperation.md) | The status of OneNote operations. Getting an operations collection isn&#39;t supported, but you can get the status of long-running operations if the Operation-Location header is returned in the response. Read-only. Nullable. | [optional] 
**pages** | [**List[MicrosoftGraphOnenotePage]**](MicrosoftGraphOnenotePage.md) | The pages in all OneNote notebooks that are owned by the user or group.  Read-only. Nullable. | [optional] 
**resources** | [**List[MicrosoftGraphOnenoteResource]**](MicrosoftGraphOnenoteResource.md) | The image and other file resources in OneNote pages. Getting a resources collection isn&#39;t supported, but you can get the binary content of a specific resource. Read-only. Nullable. | [optional] 
**section_groups** | [**List[MicrosoftGraphSectionGroup]**](MicrosoftGraphSectionGroup.md) | The section groups in all OneNote notebooks that are owned by the user or group.  Read-only. Nullable. | [optional] 
**sections** | [**List[MicrosoftGraphOnenoteSection]**](MicrosoftGraphOnenoteSection.md) | The sections in all OneNote notebooks that are owned by the user or group.  Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote import MicrosoftGraphOnenote

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenote from a JSON string
microsoft_graph_onenote_instance = MicrosoftGraphOnenote.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenote.to_json())

# convert the object into a dict
microsoft_graph_onenote_dict = microsoft_graph_onenote_instance.to_dict()
# create an instance of MicrosoftGraphOnenote from a dict
microsoft_graph_onenote_from_dict = MicrosoftGraphOnenote.from_dict(microsoft_graph_onenote_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


