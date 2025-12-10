# MicrosoftGraphEmailAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The email address of the person or entity. | [optional] 
**name** | **str** | The display name of the person or entity. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_email_address import MicrosoftGraphEmailAddress

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEmailAddress from a JSON string
microsoft_graph_email_address_instance = MicrosoftGraphEmailAddress.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEmailAddress.to_json())

# convert the object into a dict
microsoft_graph_email_address_dict = microsoft_graph_email_address_instance.to_dict()
# create an instance of MicrosoftGraphEmailAddress from a dict
microsoft_graph_email_address_from_dict = MicrosoftGraphEmailAddress.from_dict(microsoft_graph_email_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


