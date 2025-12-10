# MicrosoftGraphRecipient


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email_address** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_recipient import MicrosoftGraphRecipient

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphRecipient from a JSON string
microsoft_graph_recipient_instance = MicrosoftGraphRecipient.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphRecipient.to_json())

# convert the object into a dict
microsoft_graph_recipient_dict = microsoft_graph_recipient_instance.to_dict()
# create an instance of MicrosoftGraphRecipient from a dict
microsoft_graph_recipient_from_dict = MicrosoftGraphRecipient.from_dict(microsoft_graph_recipient_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


