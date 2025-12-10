# MicrosoftGraphDevice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**deleted_date_time** | **datetime** | Date and time when this object was deleted. Always null when the object hasn&#39;t been deleted. | [optional] 
**account_enabled** | **bool** | true if the account is enabled; otherwise, false. Required. Default is true.  Supports $filter (eq, ne, not, in). Only callers with at least the Cloud Device Administrator role can set this property. | [optional] 
**alternative_security_ids** | [**List[MicrosoftGraphAlternativeSecurityId]**](MicrosoftGraphAlternativeSecurityId.md) | For internal use only. Not nullable. Supports $filter (eq, not, ge, le). | [optional] 
**approximate_last_sign_in_date_time** | **datetime** | The timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. Supports $filter (eq, ne, not, ge, le, and eq on null values) and $orderby. | [optional] 
**compliance_expiration_date_time** | **datetime** | The timestamp when the device is no longer deemed compliant. The timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**device_category** | **str** | User-defined property set by Intune to automatically add devices to groups and simplify managing devices. | [optional] 
**device_id** | **str** | Unique identifier set by Azure Device Registration Service at the time of registration. This alternate key can be used to reference the device object. Supports $filter (eq, ne, not, startsWith). | [optional] 
**device_metadata** | **str** | For internal use only. Set to null. | [optional] 
**device_ownership** | **str** | Ownership of the device. Intune sets this property. Possible values are: unknown, company, personal. | [optional] 
**device_version** | **float** | For internal use only. | [optional] 
**display_name** | **str** | The display name for the device. Maximum length is 256 characters. Required. Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby. | [optional] 
**enrollment_profile_name** | **str** | Enrollment profile applied to the device. For example, Apple Device Enrollment Profile, Device enrollment - Corporate device identifiers, or Windows Autopilot profile name. This property is set by Intune. | [optional] 
**enrollment_type** | **str** | Enrollment type of the device. Intune sets this property. Possible values are: unknown, userEnrollment, deviceEnrollmentManager, appleBulkWithUser, appleBulkWithoutUser, windowsAzureADJoin, windowsBulkUserless, windowsAutoEnrollment, windowsBulkAzureDomainJoin, windowsCoManagement, windowsAzureADJoinUsingDeviceAuth,appleUserEnrollment, appleUserEnrollmentWithServiceAccount. NOTE: This property might return other values apart from those listed. | [optional] 
**is_compliant** | **bool** | true if the device complies with Mobile Device Management (MDM) policies; otherwise, false. Read-only. This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices. Supports $filter (eq, ne, not). | [optional] 
**is_managed** | **bool** | true if the device is managed by a Mobile Device Management (MDM) app; otherwise, false. This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices. Supports $filter (eq, ne, not). | [optional] 
**is_management_restricted** | **bool** | Indicates whether the device is a member of a restricted management administrative unit. If not set, the default value is null and the default behavior is false. Read-only.  To manage a device that&#39;s a member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit. Returned only on $select. | [optional] 
**is_rooted** | **bool** | true if the device is rooted or jail-broken. This property can only be updated by Intune. | [optional] 
**management_type** | **str** | The management channel of the device. This property is set by Intune. Possible values are: eas, mdm, easMdm, intuneClient, easIntuneClient, configurationManagerClient, configurationManagerClientMdm, configurationManagerClientMdmEas, unknown, jamf, googleCloudDevicePolicyController. | [optional] 
**manufacturer** | **str** | Manufacturer of the device. Read-only. | [optional] 
**mdm_app_id** | **str** | Application identifier used to register device into MDM. Read-only. Supports $filter (eq, ne, not, startsWith). | [optional] 
**model** | **str** | Model of the device. Read-only. | [optional] 
**on_premises_last_sync_date_time** | **datetime** | The last time at which the object was synced with the on-premises directory. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z Read-only. Supports $filter (eq, ne, not, ge, le, in). | [optional] 
**on_premises_security_identifier** | **str** | The on-premises security identifier (SID) for the user who was synchronized from on-premises to the cloud. Read-only. Returned only on $select. Supports $filter (eq). | [optional] 
**on_premises_sync_enabled** | **bool** | true if this object is synced from an on-premises directory; false if this object was originally synced from an on-premises directory but is no longer synced; null if this object has never been synced from an on-premises directory (default). Read-only. Supports $filter (eq, ne, not, in, and eq on null values). | [optional] 
**operating_system** | **str** | The type of operating system on the device. Required. Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values). | [optional] 
**operating_system_version** | **str** | The version of the operating system on the device. Required. Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values). | [optional] 
**physical_ids** | **List[str]** | For internal use only. Not nullable. Supports $filter (eq, not, ge, le, startsWith,/$count eq 0, /$count ne 0). | [optional] 
**profile_type** | **str** | The profile type of the device. Possible values: RegisteredDevice (default), SecureVM, Printer, Shared, IoT. | [optional] 
**registration_date_time** | **datetime** | Date and time of when the device was registered. The timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**system_labels** | **List[str]** | List of labels applied to the device by the system. Supports $filter (/$count eq 0, /$count ne 0). | [optional] 
**trust_type** | **str** | Type of trust for the joined device. Read-only. Possible values:  Workplace (indicates bring your own personal devices), AzureAd (Cloud-only joined devices), ServerAd (on-premises domain joined devices joined to Microsoft Entra ID). For more information, see Introduction to device management in Microsoft Entra ID. Supports $filter (eq, ne, not, in). | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the device. Read-only. Nullable. | [optional] 
**member_of** | [**List[MicrosoftGraphDirectoryObject]**](MicrosoftGraphDirectoryObject.md) | Groups and administrative units that this device is a member of. Read-only. Nullable. Supports $expand. | [optional] 
**registered_owners** | [**List[MicrosoftGraphDirectoryObject]**](MicrosoftGraphDirectoryObject.md) | The user that cloud joined the device or registered their personal device. The registered owner is set at the time of registration. Read-only. Nullable. Supports $expand. | [optional] 
**registered_users** | [**List[MicrosoftGraphDirectoryObject]**](MicrosoftGraphDirectoryObject.md) | Collection of registered users of the device. For cloud joined devices and registered personal devices, registered users are set to the same value as registered owners at the time of registration. Read-only. Nullable. Supports $expand. | [optional] 
**transitive_member_of** | [**List[MicrosoftGraphDirectoryObject]**](MicrosoftGraphDirectoryObject.md) | Groups and administrative units that the device is a member of. This operation is transitive. Supports $expand. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device import MicrosoftGraphDevice

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDevice from a JSON string
microsoft_graph_device_instance = MicrosoftGraphDevice.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDevice.to_json())

# convert the object into a dict
microsoft_graph_device_dict = microsoft_graph_device_instance.to_dict()
# create an instance of MicrosoftGraphDevice from a dict
microsoft_graph_device_from_dict = MicrosoftGraphDevice.from_dict(microsoft_graph_device_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


