# MicrosoftGraphOperatingSystemSpecifications


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operating_system_platform** | **str** | The platform of the operating system (for example, &#39;Windows&#39;). | [optional] 
**operating_system_version** | **str** | The version string of the operating system. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_operating_system_specifications import MicrosoftGraphOperatingSystemSpecifications

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOperatingSystemSpecifications from a JSON string
microsoft_graph_operating_system_specifications_instance = MicrosoftGraphOperatingSystemSpecifications.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOperatingSystemSpecifications.to_json())

# convert the object into a dict
microsoft_graph_operating_system_specifications_dict = microsoft_graph_operating_system_specifications_instance.to_dict()
# create an instance of MicrosoftGraphOperatingSystemSpecifications from a dict
microsoft_graph_operating_system_specifications_from_dict = MicrosoftGraphOperatingSystemSpecifications.from_dict(microsoft_graph_operating_system_specifications_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


