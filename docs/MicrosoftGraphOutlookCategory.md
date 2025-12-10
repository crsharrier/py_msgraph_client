# MicrosoftGraphOutlookCategory


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**color** | [**MicrosoftGraphCategoryColor**](MicrosoftGraphCategoryColor.md) |  | [optional] 
**display_name** | **str** | A unique name that identifies a category in the user&#39;s mailbox. After a category is created, the name cannot be changed. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_outlook_category import MicrosoftGraphOutlookCategory

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOutlookCategory from a JSON string
microsoft_graph_outlook_category_instance = MicrosoftGraphOutlookCategory.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOutlookCategory.to_json())

# convert the object into a dict
microsoft_graph_outlook_category_dict = microsoft_graph_outlook_category_instance.to_dict()
# create an instance of MicrosoftGraphOutlookCategory from a dict
microsoft_graph_outlook_category_from_dict = MicrosoftGraphOutlookCategory.from_dict(microsoft_graph_outlook_category_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


