# MicrosoftGraphDriveRecipient


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alias** | **str** | The alias of the domain object, for cases where an email address is unavailable (for example, security groups). | [optional] 
**email** | **str** | The email address for the recipient, if the recipient has an associated email address. | [optional] 
**object_id** | **str** | The unique identifier for the recipient in the directory. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_drive_recipient import MicrosoftGraphDriveRecipient

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDriveRecipient from a JSON string
microsoft_graph_drive_recipient_instance = MicrosoftGraphDriveRecipient.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDriveRecipient.to_json())

# convert the object into a dict
microsoft_graph_drive_recipient_dict = microsoft_graph_drive_recipient_instance.to_dict()
# create an instance of MicrosoftGraphDriveRecipient from a dict
microsoft_graph_drive_recipient_from_dict = MicrosoftGraphDriveRecipient.from_dict(microsoft_graph_drive_recipient_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


