# MicrosoftGraphAppIdentity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_id** | **str** | Refers to the unique ID representing application in Microsoft Entra ID. | [optional] 
**display_name** | **str** | Refers to the application name displayed in the Microsoft Entra admin center. | [optional] 
**service_principal_id** | **str** | Refers to the unique ID for the service principal in Microsoft Entra ID. | [optional] 
**service_principal_name** | **str** | Refers to the Service Principal Name is the Application name in the tenant. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_app_identity import MicrosoftGraphAppIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAppIdentity from a JSON string
microsoft_graph_app_identity_instance = MicrosoftGraphAppIdentity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAppIdentity.to_json())

# convert the object into a dict
microsoft_graph_app_identity_dict = microsoft_graph_app_identity_instance.to_dict()
# create an instance of MicrosoftGraphAppIdentity from a dict
microsoft_graph_app_identity_from_dict = MicrosoftGraphAppIdentity.from_dict(microsoft_graph_app_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


