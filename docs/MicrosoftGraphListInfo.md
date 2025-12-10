# MicrosoftGraphListInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_types_enabled** | **bool** | If true, indicates that content types are enabled for this list. | [optional] 
**hidden** | **bool** | If true, indicates that the list isn&#39;t normally visible in the SharePoint user experience. | [optional] 
**template** | **str** | An enumerated value that represents the base list template used in creating the list. Possible values include documentLibrary, genericList, task, survey, announcements, contacts, and more. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_list_info import MicrosoftGraphListInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphListInfo from a JSON string
microsoft_graph_list_info_instance = MicrosoftGraphListInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphListInfo.to_json())

# convert the object into a dict
microsoft_graph_list_info_dict = microsoft_graph_list_info_instance.to_dict()
# create an instance of MicrosoftGraphListInfo from a dict
microsoft_graph_list_info_from_dict = MicrosoftGraphListInfo.from_dict(microsoft_graph_list_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


