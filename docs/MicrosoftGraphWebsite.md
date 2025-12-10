# MicrosoftGraphWebsite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The URL of the website. | [optional] 
**display_name** | **str** | The display name of the web site. | [optional] 
**type** | [**MicrosoftGraphWebsiteType**](MicrosoftGraphWebsiteType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_website import MicrosoftGraphWebsite

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWebsite from a JSON string
microsoft_graph_website_instance = MicrosoftGraphWebsite.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWebsite.to_json())

# convert the object into a dict
microsoft_graph_website_dict = microsoft_graph_website_instance.to_dict()
# create an instance of MicrosoftGraphWebsite from a dict
microsoft_graph_website_from_dict = MicrosoftGraphWebsite.from_dict(microsoft_graph_website_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


