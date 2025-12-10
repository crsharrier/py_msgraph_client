# MicrosoftGraphDeviceHealthAttestationState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attestation_identity_key** | **str** | TWhen an Attestation Identity Key (AIK) is present on a device, it indicates that the device has an endorsement key (EK) certificate. | [optional] 
**bit_locker_status** | **str** | On or Off of BitLocker Drive Encryption | [optional] 
**boot_app_security_version** | **str** | The security version number of the Boot Application | [optional] 
**boot_debugging** | **str** | When bootDebugging is enabled, the device is used in development and testing | [optional] 
**boot_manager_security_version** | **str** | The security version number of the Boot Application | [optional] 
**boot_manager_version** | **str** | The version of the Boot Manager | [optional] 
**boot_revision_list_info** | **str** | The Boot Revision List that was loaded during initial boot on the attested device | [optional] 
**code_integrity** | **str** | When code integrity is enabled, code execution is restricted to integrity verified code | [optional] 
**code_integrity_check_version** | **str** | The version of the Boot Manager | [optional] 
**code_integrity_policy** | **str** | The Code Integrity policy that is controlling the security of the boot environment | [optional] 
**content_namespace_url** | **str** | The DHA report version. (Namespace version) | [optional] 
**content_version** | **str** | The HealthAttestation state schema version | [optional] 
**data_excution_policy** | **str** | DEP Policy defines a set of hardware and software technologies that perform additional checks on memory | [optional] 
**device_health_attestation_status** | **str** | The DHA report version. (Namespace version) | [optional] 
**early_launch_anti_malware_driver_protection** | **str** | ELAM provides protection for the computers in your network when they start up | [optional] 
**health_attestation_supported_status** | **str** | This attribute indicates if DHA is supported for the device | [optional] 
**health_status_mismatch_info** | **str** | This attribute appears if DHA-Service detects an integrity issue | [optional] 
**issued_date_time** | **datetime** | The DateTime when device was evaluated or issued to MDM | [optional] 
**last_update_date_time** | **str** | The Timestamp of the last update. | [optional] 
**operating_system_kernel_debugging** | **str** | When operatingSystemKernelDebugging is enabled, the device is used in development and testing | [optional] 
**operating_system_rev_list_info** | **str** | The Operating System Revision List that was loaded during initial boot on the attested device | [optional] 
**pcr0** | **str** | The measurement that is captured in PCR[0] | [optional] 
**pcr_hash_algorithm** | **str** | Informational attribute that identifies the HASH algorithm that was used by TPM | [optional] 
**reset_count** | **float** | The number of times a PC device has hibernated or resumed | [optional] 
**restart_count** | **float** | The number of times a PC device has rebooted | [optional] 
**safe_mode** | **str** | Safe mode is a troubleshooting option for Windows that starts your computer in a limited state | [optional] 
**secure_boot** | **str** | When Secure Boot is enabled, the core components must have the correct cryptographic signatures | [optional] 
**secure_boot_configuration_policy_finger_print** | **str** | Fingerprint of the Custom Secure Boot Configuration Policy | [optional] 
**test_signing** | **str** | When test signing is allowed, the device does not enforce signature validation during boot | [optional] 
**tpm_version** | **str** | The security version number of the Boot Application | [optional] 
**virtual_secure_mode** | **str** | VSM is a container that protects high value assets from a compromised kernel | [optional] 
**windows_pe** | **str** | Operating system running with limited services that is used to prepare a computer for Windows | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_health_attestation_state import MicrosoftGraphDeviceHealthAttestationState

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceHealthAttestationState from a JSON string
microsoft_graph_device_health_attestation_state_instance = MicrosoftGraphDeviceHealthAttestationState.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceHealthAttestationState.to_json())

# convert the object into a dict
microsoft_graph_device_health_attestation_state_dict = microsoft_graph_device_health_attestation_state_instance.to_dict()
# create an instance of MicrosoftGraphDeviceHealthAttestationState from a dict
microsoft_graph_device_health_attestation_state_from_dict = MicrosoftGraphDeviceHealthAttestationState.from_dict(microsoft_graph_device_health_attestation_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


