# MicrosoftGraphTermStoreLocalizedLabel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_default** | **bool** | Indicates whether the label is the default label. | [optional] 
**language_tag** | **str** | The language tag for the label. | [optional] 
**name** | **str** | The name of the label. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_localized_label import MicrosoftGraphTermStoreLocalizedLabel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreLocalizedLabel from a JSON string
microsoft_graph_term_store_localized_label_instance = MicrosoftGraphTermStoreLocalizedLabel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreLocalizedLabel.to_json())

# convert the object into a dict
microsoft_graph_term_store_localized_label_dict = microsoft_graph_term_store_localized_label_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreLocalizedLabel from a dict
microsoft_graph_term_store_localized_label_from_dict = MicrosoftGraphTermStoreLocalizedLabel.from_dict(microsoft_graph_term_store_localized_label_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


