# MicrosoftGraphMailboxSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_folder** | **str** | Folder ID of an archive folder for the user. | [optional] 
**automatic_replies_setting** | [**MicrosoftGraphAutomaticRepliesSetting**](MicrosoftGraphAutomaticRepliesSetting.md) |  | [optional] 
**date_format** | **str** | The date format for the user&#39;s mailbox. | [optional] 
**delegate_meeting_message_delivery_options** | [**MicrosoftGraphDelegateMeetingMessageDeliveryOptions**](MicrosoftGraphDelegateMeetingMessageDeliveryOptions.md) |  | [optional] 
**language** | [**MicrosoftGraphLocaleInfo**](MicrosoftGraphLocaleInfo.md) |  | [optional] 
**time_format** | **str** | The time format for the user&#39;s mailbox. | [optional] 
**time_zone** | **str** | The default time zone for the user&#39;s mailbox. | [optional] 
**user_purpose** | [**MicrosoftGraphUserPurpose**](MicrosoftGraphUserPurpose.md) |  | [optional] 
**working_hours** | [**MicrosoftGraphWorkingHours**](MicrosoftGraphWorkingHours.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMailboxSettings from a JSON string
microsoft_graph_mailbox_settings_instance = MicrosoftGraphMailboxSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMailboxSettings.to_json())

# convert the object into a dict
microsoft_graph_mailbox_settings_dict = microsoft_graph_mailbox_settings_instance.to_dict()
# create an instance of MicrosoftGraphMailboxSettings from a dict
microsoft_graph_mailbox_settings_from_dict = MicrosoftGraphMailboxSettings.from_dict(microsoft_graph_mailbox_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


