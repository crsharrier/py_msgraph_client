# MicrosoftGraphContact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the item | [optional] 
**change_key** | **str** | Identifies the version of the item. Every time the item is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**assistant_name** | **str** | The name of the contact&#39;s assistant. | [optional] 
**birthday** | **datetime** | The contact&#39;s birthday. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**business_address** | [**MicrosoftGraphPhysicalAddress**](MicrosoftGraphPhysicalAddress.md) |  | [optional] 
**business_home_page** | **str** | The business home page of the contact. | [optional] 
**business_phones** | **List[Optional[str]]** | The contact&#39;s business phone numbers. | [optional] 
**children** | **List[Optional[str]]** | The names of the contact&#39;s children. | [optional] 
**company_name** | **str** | The name of the contact&#39;s company. | [optional] 
**department** | **str** | The contact&#39;s department. | [optional] 
**display_name** | **str** | The contact&#39;s display name. You can specify the display name in a create or update operation. Note that later updates to other properties may cause an automatically generated value to overwrite the displayName value you have specified. To preserve a pre-existing value, always include it as displayName in an update operation. | [optional] 
**email_addresses** | [**List[MicrosoftGraphEmailAddress]**](MicrosoftGraphEmailAddress.md) | The contact&#39;s email addresses. | [optional] 
**file_as** | **str** | The name the contact is filed under. | [optional] 
**generation** | **str** | The contact&#39;s suffix. | [optional] 
**given_name** | **str** | The contact&#39;s given name. | [optional] 
**home_address** | [**MicrosoftGraphPhysicalAddress**](MicrosoftGraphPhysicalAddress.md) |  | [optional] 
**home_phones** | **List[Optional[str]]** | The contact&#39;s home phone numbers. | [optional] 
**im_addresses** | **List[Optional[str]]** | The contact&#39;s instant messaging (IM) addresses. | [optional] 
**initials** | **str** | The contact&#39;s initials. | [optional] 
**job_title** | **str** | The contact’s job title. | [optional] 
**manager** | **str** | The name of the contact&#39;s manager. | [optional] 
**middle_name** | **str** | The contact&#39;s middle name. | [optional] 
**mobile_phone** | **str** | The contact&#39;s mobile phone number. | [optional] 
**nick_name** | **str** | The contact&#39;s nickname. | [optional] 
**office_location** | **str** | The location of the contact&#39;s office. | [optional] 
**other_address** | [**MicrosoftGraphPhysicalAddress**](MicrosoftGraphPhysicalAddress.md) |  | [optional] 
**parent_folder_id** | **str** | The ID of the contact&#39;s parent folder. | [optional] 
**personal_notes** | **str** | The user&#39;s notes about the contact. | [optional] 
**profession** | **str** | The contact&#39;s profession. | [optional] 
**spouse_name** | **str** | The name of the contact&#39;s spouse/partner. | [optional] 
**surname** | **str** | The contact&#39;s surname. | [optional] 
**title** | **str** | The contact&#39;s title. | [optional] 
**yomi_company_name** | **str** | The phonetic Japanese company name of the contact. | [optional] 
**yomi_given_name** | **str** | The phonetic Japanese given name (first name) of the contact. | [optional] 
**yomi_surname** | **str** | The phonetic Japanese surname (last name)  of the contact. | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the contact. Read-only. Nullable. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the contact. Read-only. Nullable. | [optional] 
**photo** | [**MicrosoftGraphProfilePhoto**](MicrosoftGraphProfilePhoto.md) |  | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the contact. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_contact import MicrosoftGraphContact

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContact from a JSON string
microsoft_graph_contact_instance = MicrosoftGraphContact.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContact.to_json())

# convert the object into a dict
microsoft_graph_contact_dict = microsoft_graph_contact_instance.to_dict()
# create an instance of MicrosoftGraphContact from a dict
microsoft_graph_contact_from_dict = MicrosoftGraphContact.from_dict(microsoft_graph_contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


