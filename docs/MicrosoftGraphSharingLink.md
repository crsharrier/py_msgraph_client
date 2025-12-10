# MicrosoftGraphSharingLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**prevents_download** | **bool** | If true then the user can only use this link to view the item on the web, and cannot use it to download the contents of the item. Only for OneDrive for Business and SharePoint. | [optional] 
**scope** | **str** | The scope of the link represented by this permission. Value anonymous indicates the link is usable by anyone, organization indicates the link is only usable for users signed into the same tenant. | [optional] 
**type** | **str** | The type of the link created. | [optional] 
**web_html** | **str** | For embed links, this property contains the HTML code for an &lt;iframe&gt; element that will embed the item in a webpage. | [optional] 
**web_url** | **str** | A URL that opens the item in the browser on the OneDrive website. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sharing_link import MicrosoftGraphSharingLink

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharingLink from a JSON string
microsoft_graph_sharing_link_instance = MicrosoftGraphSharingLink.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharingLink.to_json())

# convert the object into a dict
microsoft_graph_sharing_link_dict = microsoft_graph_sharing_link_instance.to_dict()
# create an instance of MicrosoftGraphSharingLink from a dict
microsoft_graph_sharing_link_from_dict = MicrosoftGraphSharingLink.from_dict(microsoft_graph_sharing_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


