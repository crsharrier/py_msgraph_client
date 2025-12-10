# MicrosoftGraphOutlookUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**master_categories** | [**List[MicrosoftGraphOutlookCategory]**](MicrosoftGraphOutlookCategory.md) | A list of categories defined for the user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_outlook_user import MicrosoftGraphOutlookUser

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOutlookUser from a JSON string
microsoft_graph_outlook_user_instance = MicrosoftGraphOutlookUser.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOutlookUser.to_json())

# convert the object into a dict
microsoft_graph_outlook_user_dict = microsoft_graph_outlook_user_instance.to_dict()
# create an instance of MicrosoftGraphOutlookUser from a dict
microsoft_graph_outlook_user_from_dict = MicrosoftGraphOutlookUser.from_dict(microsoft_graph_outlook_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


