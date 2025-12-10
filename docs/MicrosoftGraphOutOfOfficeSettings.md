# MicrosoftGraphOutOfOfficeSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_out_of_office** | **bool** | If true, either of the following is met:The current time falls within the out-of-office window configured in Outlook or Teams.An event marked as &#39;Show as Out of Office&#39; appears on the user&#39;s calendar.Otherwise, false. | [optional] 
**message** | **str** | The out-of-office message configured by the user in the Outlook client (Automatic replies) or the Teams client (Schedule out of office). | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_out_of_office_settings import MicrosoftGraphOutOfOfficeSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOutOfOfficeSettings from a JSON string
microsoft_graph_out_of_office_settings_instance = MicrosoftGraphOutOfOfficeSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOutOfOfficeSettings.to_json())

# convert the object into a dict
microsoft_graph_out_of_office_settings_dict = microsoft_graph_out_of_office_settings_instance.to_dict()
# create an instance of MicrosoftGraphOutOfOfficeSettings from a dict
microsoft_graph_out_of_office_settings_from_dict = MicrosoftGraphOutOfOfficeSettings.from_dict(microsoft_graph_out_of_office_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


