# MicrosoftGraphSingleValueLegacyExtendedProperty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**value** | **str** | A property value. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_single_value_legacy_extended_property import MicrosoftGraphSingleValueLegacyExtendedProperty

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSingleValueLegacyExtendedProperty from a JSON string
microsoft_graph_single_value_legacy_extended_property_instance = MicrosoftGraphSingleValueLegacyExtendedProperty.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSingleValueLegacyExtendedProperty.to_json())

# convert the object into a dict
microsoft_graph_single_value_legacy_extended_property_dict = microsoft_graph_single_value_legacy_extended_property_instance.to_dict()
# create an instance of MicrosoftGraphSingleValueLegacyExtendedProperty from a dict
microsoft_graph_single_value_legacy_extended_property_from_dict = MicrosoftGraphSingleValueLegacyExtendedProperty.from_dict(microsoft_graph_single_value_legacy_extended_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


