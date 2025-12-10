# MicrosoftGraphPublicError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Represents the error code. | [optional] 
**details** | [**List[MicrosoftGraphPublicErrorDetail]**](MicrosoftGraphPublicErrorDetail.md) | Details of the error. | [optional] 
**inner_error** | [**MicrosoftGraphPublicInnerError**](MicrosoftGraphPublicInnerError.md) |  | [optional] 
**message** | **str** | A non-localized message for the developer. | [optional] 
**target** | **str** | The target of the error. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_public_error import MicrosoftGraphPublicError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPublicError from a JSON string
microsoft_graph_public_error_instance = MicrosoftGraphPublicError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPublicError.to_json())

# convert the object into a dict
microsoft_graph_public_error_dict = microsoft_graph_public_error_instance.to_dict()
# create an instance of MicrosoftGraphPublicError from a dict
microsoft_graph_public_error_from_dict = MicrosoftGraphPublicError.from_dict(microsoft_graph_public_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


