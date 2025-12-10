# MicrosoftGraphWatermarkProtectionValues


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_enabled_for_content_sharing** | **bool** | Indicates whether to apply a watermark to any shared content. | [optional] 
**is_enabled_for_video** | **bool** | Indicates whether to apply a watermark to everyone&#39;s video feed. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_watermark_protection_values import MicrosoftGraphWatermarkProtectionValues

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWatermarkProtectionValues from a JSON string
microsoft_graph_watermark_protection_values_instance = MicrosoftGraphWatermarkProtectionValues.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWatermarkProtectionValues.to_json())

# convert the object into a dict
microsoft_graph_watermark_protection_values_dict = microsoft_graph_watermark_protection_values_instance.to_dict()
# create an instance of MicrosoftGraphWatermarkProtectionValues from a dict
microsoft_graph_watermark_protection_values_from_dict = MicrosoftGraphWatermarkProtectionValues.from_dict(microsoft_graph_watermark_protection_values_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


