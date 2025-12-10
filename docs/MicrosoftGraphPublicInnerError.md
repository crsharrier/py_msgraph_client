# MicrosoftGraphPublicInnerError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The error code. | [optional] 
**details** | [**List[MicrosoftGraphPublicErrorDetail]**](MicrosoftGraphPublicErrorDetail.md) | A collection of error details. | [optional] 
**message** | **str** | The error message. | [optional] 
**target** | **str** | The target of the error. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_public_inner_error import MicrosoftGraphPublicInnerError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPublicInnerError from a JSON string
microsoft_graph_public_inner_error_instance = MicrosoftGraphPublicInnerError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPublicInnerError.to_json())

# convert the object into a dict
microsoft_graph_public_inner_error_dict = microsoft_graph_public_inner_error_instance.to_dict()
# create an instance of MicrosoftGraphPublicInnerError from a dict
microsoft_graph_public_inner_error_from_dict = MicrosoftGraphPublicInnerError.from_dict(microsoft_graph_public_inner_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


