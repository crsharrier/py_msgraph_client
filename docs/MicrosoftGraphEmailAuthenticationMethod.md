# MicrosoftGraphEmailAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**email_address** | **str** | The email address registered to this user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_email_authentication_method import MicrosoftGraphEmailAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEmailAuthenticationMethod from a JSON string
microsoft_graph_email_authentication_method_instance = MicrosoftGraphEmailAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEmailAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_email_authentication_method_dict = microsoft_graph_email_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphEmailAuthenticationMethod from a dict
microsoft_graph_email_authentication_method_from_dict = MicrosoftGraphEmailAuthenticationMethod.from_dict(microsoft_graph_email_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


