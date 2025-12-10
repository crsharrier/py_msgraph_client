# MicrosoftGraphWindowsProtectionState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**anti_malware_version** | **str** | Current anti malware version | [optional] 
**device_state** | [**MicrosoftGraphWindowsDeviceHealthState**](MicrosoftGraphWindowsDeviceHealthState.md) |  | [optional] 
**engine_version** | **str** | Current endpoint protection engine&#39;s version | [optional] 
**full_scan_overdue** | **bool** | When TRUE indicates full scan is overdue, when FALSE indicates full scan is not overdue. Defaults to setting on client device. | [optional] 
**full_scan_required** | **bool** | When TRUE indicates full scan is required, when FALSE indicates full scan is not required. Defaults to setting on client device. | [optional] 
**is_virtual_machine** | **bool** | When TRUE indicates the device is a virtual machine, when FALSE indicates the device is not a virtual machine. Defaults to setting on client device. | [optional] 
**last_full_scan_date_time** | **datetime** | Last quick scan datetime | [optional] 
**last_full_scan_signature_version** | **str** | Last full scan signature version | [optional] 
**last_quick_scan_date_time** | **datetime** | Last quick scan datetime | [optional] 
**last_quick_scan_signature_version** | **str** | Last quick scan signature version | [optional] 
**last_reported_date_time** | **datetime** | Last device health status reported time | [optional] 
**malware_protection_enabled** | **bool** | When TRUE indicates anti malware is enabled when FALSE indicates anti malware is not enabled. | [optional] 
**network_inspection_system_enabled** | **bool** | When TRUE indicates network inspection system enabled, when FALSE indicates network inspection system is not enabled. Defaults to setting on client device. | [optional] 
**product_status** | [**MicrosoftGraphWindowsDefenderProductStatus**](MicrosoftGraphWindowsDefenderProductStatus.md) |  | [optional] 
**quick_scan_overdue** | **bool** | When TRUE indicates quick scan is overdue, when FALSE indicates quick scan is not overdue. Defaults to setting on client device. | [optional] 
**real_time_protection_enabled** | **bool** | When TRUE indicates real time protection is enabled, when FALSE indicates real time protection is not enabled. Defaults to setting on client device. | [optional] 
**reboot_required** | **bool** | When TRUE indicates reboot is required, when FALSE indicates when TRUE indicates reboot is not required. Defaults to setting on client device. | [optional] 
**signature_update_overdue** | **bool** | When TRUE indicates signature is out of date, when FALSE indicates signature is not out of date. Defaults to setting on client device. | [optional] 
**signature_version** | **str** | Current malware definitions version | [optional] 
**tamper_protection_enabled** | **bool** | When TRUE indicates the Windows Defender tamper protection feature is enabled, when FALSE indicates the Windows Defender tamper protection feature is not enabled. Defaults to setting on client device. | [optional] 
**detected_malware_state** | [**List[MicrosoftGraphWindowsDeviceMalwareState]**](MicrosoftGraphWindowsDeviceMalwareState.md) | Device malware list | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_windows_protection_state import MicrosoftGraphWindowsProtectionState

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWindowsProtectionState from a JSON string
microsoft_graph_windows_protection_state_instance = MicrosoftGraphWindowsProtectionState.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWindowsProtectionState.to_json())

# convert the object into a dict
microsoft_graph_windows_protection_state_dict = microsoft_graph_windows_protection_state_instance.to_dict()
# create an instance of MicrosoftGraphWindowsProtectionState from a dict
microsoft_graph_windows_protection_state_from_dict = MicrosoftGraphWindowsProtectionState.from_dict(microsoft_graph_windows_protection_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


