# MicrosoftGraphAuthorizationInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate_user_ids** | **List[Optional[str]]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_authorization_info import MicrosoftGraphAuthorizationInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAuthorizationInfo from a JSON string
microsoft_graph_authorization_info_instance = MicrosoftGraphAuthorizationInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAuthorizationInfo.to_json())

# convert the object into a dict
microsoft_graph_authorization_info_dict = microsoft_graph_authorization_info_instance.to_dict()
# create an instance of MicrosoftGraphAuthorizationInfo from a dict
microsoft_graph_authorization_info_from_dict = MicrosoftGraphAuthorizationInfo.from_dict(microsoft_graph_authorization_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


