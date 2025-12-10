# MicrosoftGraphMultiValueLegacyExtendedProperty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**value** | **List[Optional[str]]** | A collection of property values. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_multi_value_legacy_extended_property import MicrosoftGraphMultiValueLegacyExtendedProperty

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMultiValueLegacyExtendedProperty from a JSON string
microsoft_graph_multi_value_legacy_extended_property_instance = MicrosoftGraphMultiValueLegacyExtendedProperty.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMultiValueLegacyExtendedProperty.to_json())

# convert the object into a dict
microsoft_graph_multi_value_legacy_extended_property_dict = microsoft_graph_multi_value_legacy_extended_property_instance.to_dict()
# create an instance of MicrosoftGraphMultiValueLegacyExtendedProperty from a dict
microsoft_graph_multi_value_legacy_extended_property_from_dict = MicrosoftGraphMultiValueLegacyExtendedProperty.from_dict(microsoft_graph_multi_value_legacy_extended_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


