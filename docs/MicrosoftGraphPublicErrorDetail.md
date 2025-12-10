# MicrosoftGraphPublicErrorDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The error code. | [optional] 
**message** | **str** | The error message. | [optional] 
**target** | **str** | The target of the error. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_public_error_detail import MicrosoftGraphPublicErrorDetail

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPublicErrorDetail from a JSON string
microsoft_graph_public_error_detail_instance = MicrosoftGraphPublicErrorDetail.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPublicErrorDetail.to_json())

# convert the object into a dict
microsoft_graph_public_error_detail_dict = microsoft_graph_public_error_detail_instance.to_dict()
# create an instance of MicrosoftGraphPublicErrorDetail from a dict
microsoft_graph_public_error_detail_from_dict = MicrosoftGraphPublicErrorDetail.from_dict(microsoft_graph_public_error_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


