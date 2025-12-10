# MicrosoftGraphPasswordAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time when this password was last updated. This property is currently not populated. Read-only. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**password** | **str** | For security, the password is always returned as null from a LIST or GET operation. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_password_authentication_method import MicrosoftGraphPasswordAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPasswordAuthenticationMethod from a JSON string
microsoft_graph_password_authentication_method_instance = MicrosoftGraphPasswordAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPasswordAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_password_authentication_method_dict = microsoft_graph_password_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphPasswordAuthenticationMethod from a dict
microsoft_graph_password_authentication_method_from_dict = MicrosoftGraphPasswordAuthenticationMethod.from_dict(microsoft_graph_password_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


