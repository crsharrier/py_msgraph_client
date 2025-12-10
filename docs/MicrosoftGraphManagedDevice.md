# MicrosoftGraphManagedDevice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**activation_lock_bypass_code** | **str** | The code that allows the Activation Lock on managed device to be bypassed. Default, is Null (Non-Default property) for this property when returned as part of managedDevice entity in LIST call. To retrieve actual values GET call needs to be made, with device id and included in select parameter. Supports: $select. $Search is not supported. Read-only. This property is read-only. | [optional] [readonly] 
**android_security_patch_level** | **str** | Android security patch level. This property is read-only. | [optional] [readonly] 
**azure_ad_device_id** | **str** | The unique identifier for the Azure Active Directory device. Read only. This property is read-only. | [optional] [readonly] 
**azure_ad_registered** | **bool** | Whether the device is Azure Active Directory registered. This property is read-only. | [optional] [readonly] 
**compliance_grace_period_expiration_date_time** | **datetime** | The DateTime when device compliance grace period expires. This property is read-only. | [optional] [readonly] 
**compliance_state** | [**MicrosoftGraphComplianceState**](MicrosoftGraphComplianceState.md) |  | [optional] 
**configuration_manager_client_enabled_features** | [**MicrosoftGraphConfigurationManagerClientEnabledFeatures**](MicrosoftGraphConfigurationManagerClientEnabledFeatures.md) |  | [optional] 
**device_action_results** | [**List[MicrosoftGraphDeviceActionResult]**](MicrosoftGraphDeviceActionResult.md) | List of ComplexType deviceActionResult objects. This property is read-only. | [optional] [readonly] 
**device_category_display_name** | **str** | Device category display name. Default is an empty string. Supports $filter operator &#39;eq&#39; and &#39;or&#39;. This property is read-only. | [optional] [readonly] 
**device_enrollment_type** | [**MicrosoftGraphDeviceEnrollmentType**](MicrosoftGraphDeviceEnrollmentType.md) |  | [optional] 
**device_health_attestation_state** | [**MicrosoftGraphDeviceHealthAttestationState**](MicrosoftGraphDeviceHealthAttestationState.md) |  | [optional] 
**device_name** | **str** | Name of the device. This property is read-only. | [optional] [readonly] 
**device_registration_state** | [**MicrosoftGraphDeviceRegistrationState**](MicrosoftGraphDeviceRegistrationState.md) |  | [optional] 
**eas_activated** | **bool** | Whether the device is Exchange ActiveSync activated. This property is read-only. | [optional] [readonly] 
**eas_activation_date_time** | **datetime** | Exchange ActivationSync activation time of the device. This property is read-only. | [optional] [readonly] 
**eas_device_id** | **str** | Exchange ActiveSync Id of the device. This property is read-only. | [optional] [readonly] 
**email_address** | **str** | Email(s) for the user associated with the device. This property is read-only. | [optional] [readonly] 
**enrolled_date_time** | **datetime** | Enrollment time of the device. Supports $filter operator &#39;lt&#39; and &#39;gt&#39;. This property is read-only. | [optional] [readonly] 
**enrollment_profile_name** | **str** | Name of the enrollment profile assigned to the device. Default value is empty string, indicating no enrollment profile was assgined. This property is read-only. | [optional] [readonly] 
**ethernet_mac_address** | **str** | Indicates Ethernet MAC Address of the device. Default, is Null (Non-Default property) for this property when returned as part of managedDevice entity. Individual get call with select query options is needed to retrieve actual values. Example: deviceManagement/managedDevices({managedDeviceId})?$select&#x3D;ethernetMacAddress Supports: $select. $Search is not supported. Read-only. This property is read-only. | [optional] [readonly] 
**exchange_access_state** | [**MicrosoftGraphDeviceManagementExchangeAccessState**](MicrosoftGraphDeviceManagementExchangeAccessState.md) |  | [optional] 
**exchange_access_state_reason** | [**MicrosoftGraphDeviceManagementExchangeAccessStateReason**](MicrosoftGraphDeviceManagementExchangeAccessStateReason.md) |  | [optional] 
**exchange_last_successful_sync_date_time** | **datetime** | Last time the device contacted Exchange. This property is read-only. | [optional] [readonly] 
**free_storage_space_in_bytes** | **float** | Free Storage in Bytes. Default value is 0. Read-only. This property is read-only. | [optional] [readonly] 
**iccid** | **str** | Integrated Circuit Card Identifier, it is A SIM card&#39;s unique identification number. Default is an empty string. To retrieve actual values GET call needs to be made, with device id and included in select parameter. Supports: $select. $Search is not supported. Read-only. This property is read-only. | [optional] [readonly] 
**imei** | **str** | IMEI. This property is read-only. | [optional] [readonly] 
**is_encrypted** | **bool** | Device encryption status. This property is read-only. | [optional] [readonly] 
**is_supervised** | **bool** | Device supervised status. This property is read-only. | [optional] [readonly] 
**jail_broken** | **str** | Whether the device is jail broken or rooted. Default is an empty string. Supports $filter operator &#39;eq&#39; and &#39;or&#39;. This property is read-only. | [optional] [readonly] 
**last_sync_date_time** | **datetime** | The date and time that the device last completed a successful sync with Intune. Supports $filter operator &#39;lt&#39; and &#39;gt&#39;. This property is read-only. | [optional] [readonly] 
**managed_device_name** | **str** | Automatically generated name to identify a device. Can be overwritten to a user friendly name. | [optional] 
**managed_device_owner_type** | [**MicrosoftGraphManagedDeviceOwnerType**](MicrosoftGraphManagedDeviceOwnerType.md) |  | [optional] 
**management_agent** | [**MicrosoftGraphManagementAgentType**](MicrosoftGraphManagementAgentType.md) |  | [optional] 
**management_certificate_expiration_date** | **datetime** | Reports device management certificate expiration date. This property is read-only. | [optional] [readonly] 
**manufacturer** | **str** | Manufacturer of the device. This property is read-only. | [optional] [readonly] 
**meid** | **str** | MEID. This property is read-only. | [optional] [readonly] 
**model** | **str** | Model of the device. This property is read-only. | [optional] [readonly] 
**notes** | **str** | Notes on the device created by IT Admin. Default is null. To retrieve actual values GET call needs to be made, with device id and included in select parameter. Supports: $select. $Search is not supported. | [optional] 
**operating_system** | **str** | Operating system of the device. Windows, iOS, etc. This property is read-only. | [optional] [readonly] 
**os_version** | **str** | Operating system version of the device. This property is read-only. | [optional] [readonly] 
**partner_reported_threat_state** | [**MicrosoftGraphManagedDevicePartnerReportedHealthState**](MicrosoftGraphManagedDevicePartnerReportedHealthState.md) |  | [optional] 
**phone_number** | **str** | Phone number of the device. This property is read-only. | [optional] [readonly] 
**physical_memory_in_bytes** | **float** | Total Memory in Bytes. Default is 0. To retrieve actual values GET call needs to be made, with device id and included in select parameter. Supports: $select. Read-only. This property is read-only. | [optional] [readonly] 
**remote_assistance_session_error_details** | **str** | An error string that identifies issues when creating Remote Assistance session objects. This property is read-only. | [optional] [readonly] 
**remote_assistance_session_url** | **str** | Url that allows a Remote Assistance session to be established with the device. Default is an empty string. To retrieve actual values GET call needs to be made, with device id and included in select parameter. This property is read-only. | [optional] [readonly] 
**require_user_enrollment_approval** | **bool** | Reports if the managed iOS device is user approval enrollment. This property is read-only. | [optional] [readonly] 
**serial_number** | **str** | SerialNumber. This property is read-only. | [optional] [readonly] 
**subscriber_carrier** | **str** | Subscriber Carrier. This property is read-only. | [optional] [readonly] 
**total_storage_space_in_bytes** | **float** | Total Storage in Bytes. This property is read-only. | [optional] [readonly] 
**udid** | **str** | Unique Device Identifier for iOS and macOS devices. Default is an empty string. To retrieve actual values GET call needs to be made, with device id and included in select parameter. Supports: $select. $Search is not supported. Read-only. This property is read-only. | [optional] [readonly] 
**user_display_name** | **str** | User display name. This property is read-only. | [optional] [readonly] 
**user_id** | **str** | Unique Identifier for the user associated with the device. This property is read-only. | [optional] [readonly] 
**user_principal_name** | **str** | Device user principal name. This property is read-only. | [optional] [readonly] 
**wi_fi_mac_address** | **str** | Wi-Fi MAC. This property is read-only. | [optional] [readonly] 
**device_category** | [**MicrosoftGraphDeviceCategory**](MicrosoftGraphDeviceCategory.md) |  | [optional] 
**device_compliance_policy_states** | [**List[MicrosoftGraphDeviceCompliancePolicyState]**](MicrosoftGraphDeviceCompliancePolicyState.md) | Device compliance policy states for this device. | [optional] 
**device_configuration_states** | [**List[MicrosoftGraphDeviceConfigurationState]**](MicrosoftGraphDeviceConfigurationState.md) | Device configuration states for this device. | [optional] 
**log_collection_requests** | [**List[MicrosoftGraphDeviceLogCollectionResponse]**](MicrosoftGraphDeviceLogCollectionResponse.md) | List of log collection requests | [optional] 
**users** | [**List[MicrosoftGraphUser]**](MicrosoftGraphUser.md) | The primary users associated with the managed device. | [optional] 
**windows_protection_state** | [**MicrosoftGraphWindowsProtectionState**](MicrosoftGraphWindowsProtectionState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_managed_device import MicrosoftGraphManagedDevice

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphManagedDevice from a JSON string
microsoft_graph_managed_device_instance = MicrosoftGraphManagedDevice.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphManagedDevice.to_json())

# convert the object into a dict
microsoft_graph_managed_device_dict = microsoft_graph_managed_device_instance.to_dict()
# create an instance of MicrosoftGraphManagedDevice from a dict
microsoft_graph_managed_device_from_dict = MicrosoftGraphManagedDevice.from_dict(microsoft_graph_managed_device_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


