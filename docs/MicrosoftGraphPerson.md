# MicrosoftGraphPerson


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**birthday** | **str** | The person&#39;s birthday. | [optional] 
**company_name** | **str** | The name of the person&#39;s company. | [optional] 
**department** | **str** | The person&#39;s department. | [optional] 
**display_name** | **str** | The person&#39;s display name. | [optional] 
**given_name** | **str** | The person&#39;s given name. | [optional] 
**im_address** | **str** | The instant message voice over IP (VOIP) session initiation protocol (SIP) address for the user. Read-only. | [optional] 
**is_favorite** | **bool** | True if the user has flagged this person as a favorite. | [optional] 
**job_title** | **str** | The person&#39;s job title. | [optional] 
**office_location** | **str** | The location of the person&#39;s office. | [optional] 
**person_notes** | **str** | Free-form notes that the user has taken about this person. | [optional] 
**person_type** | [**MicrosoftGraphPersonType**](MicrosoftGraphPersonType.md) |  | [optional] 
**phones** | [**List[MicrosoftGraphPhone]**](MicrosoftGraphPhone.md) | The person&#39;s phone numbers. | [optional] 
**postal_addresses** | [**List[MicrosoftGraphLocation]**](MicrosoftGraphLocation.md) | The person&#39;s addresses. | [optional] 
**profession** | **str** | The person&#39;s profession. | [optional] 
**scored_email_addresses** | [**List[MicrosoftGraphScoredEmailAddress]**](MicrosoftGraphScoredEmailAddress.md) | The person&#39;s email addresses. | [optional] 
**surname** | **str** | The person&#39;s surname. | [optional] 
**user_principal_name** | **str** | The user principal name (UPN) of the person. The UPN is an Internet-style login name for the person based on the Internet standard RFC 822. By convention, this should map to the person&#39;s email name. The general format is alias@domain. | [optional] 
**websites** | [**List[MicrosoftGraphWebsite]**](MicrosoftGraphWebsite.md) | The person&#39;s websites. | [optional] 
**yomi_company** | **str** | The phonetic Japanese name of the person&#39;s company. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_person import MicrosoftGraphPerson

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPerson from a JSON string
microsoft_graph_person_instance = MicrosoftGraphPerson.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPerson.to_json())

# convert the object into a dict
microsoft_graph_person_dict = microsoft_graph_person_instance.to_dict()
# create an instance of MicrosoftGraphPerson from a dict
microsoft_graph_person_from_dict = MicrosoftGraphPerson.from_dict(microsoft_graph_person_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


