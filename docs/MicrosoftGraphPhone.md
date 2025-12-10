# MicrosoftGraphPhone


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** |  | [optional] 
**number** | **str** | The phone number. | [optional] 
**region** | **str** |  | [optional] 
**type** | [**MicrosoftGraphPhoneType**](MicrosoftGraphPhoneType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_phone import MicrosoftGraphPhone

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPhone from a JSON string
microsoft_graph_phone_instance = MicrosoftGraphPhone.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPhone.to_json())

# convert the object into a dict
microsoft_graph_phone_dict = microsoft_graph_phone_instance.to_dict()
# create an instance of MicrosoftGraphPhone from a dict
microsoft_graph_phone_from_dict = MicrosoftGraphPhone.from_dict(microsoft_graph_phone_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


