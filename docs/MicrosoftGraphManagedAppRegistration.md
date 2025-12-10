# MicrosoftGraphManagedAppRegistration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**app_identifier** | **Dict[str, object]** | The identifier for a mobile app. | [optional] 
**application_version** | **str** | App version | [optional] 
**created_date_time** | **datetime** | Date and time of creation | [optional] 
**device_name** | **str** | Host device name | [optional] 
**device_tag** | **str** | App management SDK generated tag, which helps relate apps hosted on the same device. Not guaranteed to relate apps in all conditions. | [optional] 
**device_type** | **str** | Host device type | [optional] 
**flagged_reasons** | [**List[MicrosoftGraphManagedAppFlaggedReason]**](MicrosoftGraphManagedAppFlaggedReason.md) | Zero or more reasons an app registration is flagged. E.g. app running on rooted device | [optional] 
**last_sync_date_time** | **datetime** | Date and time of last the app synced with management service. | [optional] 
**management_sdk_version** | **str** | App management SDK version | [optional] 
**platform_version** | **str** | Operating System version | [optional] 
**user_id** | **str** | The user Id to who this app registration belongs. | [optional] 
**version** | **str** | Version of the entity. | [optional] 
**applied_policies** | [**List[MicrosoftGraphManagedAppPolicy]**](MicrosoftGraphManagedAppPolicy.md) | Zero or more policys already applied on the registered app when it last synchronized with managment service. | [optional] 
**intended_policies** | [**List[MicrosoftGraphManagedAppPolicy]**](MicrosoftGraphManagedAppPolicy.md) | Zero or more policies admin intended for the app as of now. | [optional] 
**operations** | [**List[MicrosoftGraphManagedAppOperation]**](MicrosoftGraphManagedAppOperation.md) | Zero or more long running operations triggered on the app registration. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_managed_app_registration import MicrosoftGraphManagedAppRegistration

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphManagedAppRegistration from a JSON string
microsoft_graph_managed_app_registration_instance = MicrosoftGraphManagedAppRegistration.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphManagedAppRegistration.to_json())

# convert the object into a dict
microsoft_graph_managed_app_registration_dict = microsoft_graph_managed_app_registration_instance.to_dict()
# create an instance of MicrosoftGraphManagedAppRegistration from a dict
microsoft_graph_managed_app_registration_from_dict = MicrosoftGraphManagedAppRegistration.from_dict(microsoft_graph_managed_app_registration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


