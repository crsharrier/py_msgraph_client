# MicrosoftGraphTermStoreLocalizedDescription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | The description in the localized language. | [optional] 
**language_tag** | **str** | The language tag for the label. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_localized_description import MicrosoftGraphTermStoreLocalizedDescription

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreLocalizedDescription from a JSON string
microsoft_graph_term_store_localized_description_instance = MicrosoftGraphTermStoreLocalizedDescription.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreLocalizedDescription.to_json())

# convert the object into a dict
microsoft_graph_term_store_localized_description_dict = microsoft_graph_term_store_localized_description_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreLocalizedDescription from a dict
microsoft_graph_term_store_localized_description_from_dict = MicrosoftGraphTermStoreLocalizedDescription.from_dict(microsoft_graph_term_store_localized_description_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


