# MicrosoftGraphSoftwareOathAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**secret_key** | **str** | The secret key of the method. Always returns null. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_software_oath_authentication_method import MicrosoftGraphSoftwareOathAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSoftwareOathAuthenticationMethod from a JSON string
microsoft_graph_software_oath_authentication_method_instance = MicrosoftGraphSoftwareOathAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSoftwareOathAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_software_oath_authentication_method_dict = microsoft_graph_software_oath_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphSoftwareOathAuthenticationMethod from a dict
microsoft_graph_software_oath_authentication_method_from_dict = MicrosoftGraphSoftwareOathAuthenticationMethod.from_dict(microsoft_graph_software_oath_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


