# MicrosoftGraphAutomaticRepliesSetting


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_audience** | [**MicrosoftGraphExternalAudienceScope**](MicrosoftGraphExternalAudienceScope.md) |  | [optional] 
**external_reply_message** | **str** | The automatic reply to send to the specified external audience, if Status is AlwaysEnabled or Scheduled. | [optional] 
**internal_reply_message** | **str** | The automatic reply to send to the audience internal to the signed-in user&#39;s organization, if Status is AlwaysEnabled or Scheduled. | [optional] 
**scheduled_end_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**scheduled_start_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**status** | [**MicrosoftGraphAutomaticRepliesStatus**](MicrosoftGraphAutomaticRepliesStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_automatic_replies_setting import MicrosoftGraphAutomaticRepliesSetting

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAutomaticRepliesSetting from a JSON string
microsoft_graph_automatic_replies_setting_instance = MicrosoftGraphAutomaticRepliesSetting.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAutomaticRepliesSetting.to_json())

# convert the object into a dict
microsoft_graph_automatic_replies_setting_dict = microsoft_graph_automatic_replies_setting_instance.to_dict()
# create an instance of MicrosoftGraphAutomaticRepliesSetting from a dict
microsoft_graph_automatic_replies_setting_from_dict = MicrosoftGraphAutomaticRepliesSetting.from_dict(microsoft_graph_automatic_replies_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


