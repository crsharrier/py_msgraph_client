# MicrosoftGraphSpecialFolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The unique identifier for this item in the /drive/special collection | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_special_folder import MicrosoftGraphSpecialFolder

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSpecialFolder from a JSON string
microsoft_graph_special_folder_instance = MicrosoftGraphSpecialFolder.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSpecialFolder.to_json())

# convert the object into a dict
microsoft_graph_special_folder_dict = microsoft_graph_special_folder_instance.to_dict()
# create an instance of MicrosoftGraphSpecialFolder from a dict
microsoft_graph_special_folder_from_dict = MicrosoftGraphSpecialFolder.from_dict(microsoft_graph_special_folder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


