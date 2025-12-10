# MicrosoftGraphPhysicalAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**city** | **str** | The city. | [optional] 
**country_or_region** | **str** | The country or region. It&#39;s a free-format string value, for example, &#39;United States&#39;. | [optional] 
**postal_code** | **str** | The postal code. | [optional] 
**state** | **str** | The state. | [optional] 
**street** | **str** | The street. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_physical_address import MicrosoftGraphPhysicalAddress

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPhysicalAddress from a JSON string
microsoft_graph_physical_address_instance = MicrosoftGraphPhysicalAddress.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPhysicalAddress.to_json())

# convert the object into a dict
microsoft_graph_physical_address_dict = microsoft_graph_physical_address_instance.to_dict()
# create an instance of MicrosoftGraphPhysicalAddress from a dict
microsoft_graph_physical_address_from_dict = MicrosoftGraphPhysicalAddress.from_dict(microsoft_graph_physical_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


