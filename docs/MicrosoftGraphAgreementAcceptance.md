# MicrosoftGraphAgreementAcceptance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**agreement_file_id** | **str** | The identifier of the agreement file accepted by the user. | [optional] 
**agreement_id** | **str** | The identifier of the agreement. | [optional] 
**device_display_name** | **str** | The display name of the device used for accepting the agreement. | [optional] 
**device_id** | **str** | The unique identifier of the device used for accepting the agreement. Supports $filter (eq) and eq for null values. | [optional] 
**device_os_type** | **str** | The operating system used to accept the agreement. | [optional] 
**device_os_version** | **str** | The operating system version of the device used to accept the agreement. | [optional] 
**expiration_date_time** | **datetime** | The expiration date time of the acceptance. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Supports $filter (eq, ge, le) and eq for null values. | [optional] 
**recorded_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**state** | [**MicrosoftGraphAgreementAcceptanceState**](MicrosoftGraphAgreementAcceptanceState.md) |  | [optional] 
**user_display_name** | **str** | Display name of the user when the acceptance was recorded. | [optional] 
**user_email** | **str** | Email of the user when the acceptance was recorded. | [optional] 
**user_id** | **str** | The identifier of the user who accepted the agreement. Supports $filter (eq). | [optional] 
**user_principal_name** | **str** | UPN of the user when the acceptance was recorded. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_agreement_acceptance import MicrosoftGraphAgreementAcceptance

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAgreementAcceptance from a JSON string
microsoft_graph_agreement_acceptance_instance = MicrosoftGraphAgreementAcceptance.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAgreementAcceptance.to_json())

# convert the object into a dict
microsoft_graph_agreement_acceptance_dict = microsoft_graph_agreement_acceptance_instance.to_dict()
# create an instance of MicrosoftGraphAgreementAcceptance from a dict
microsoft_graph_agreement_acceptance_from_dict = MicrosoftGraphAgreementAcceptance.from_dict(microsoft_graph_agreement_acceptance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


