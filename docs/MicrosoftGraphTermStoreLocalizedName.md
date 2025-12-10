# MicrosoftGraphTermStoreLocalizedName


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language_tag** | **str** | The language tag for the label. | [optional] 
**name** | **str** | The name in the localized language. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_localized_name import MicrosoftGraphTermStoreLocalizedName

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreLocalizedName from a JSON string
microsoft_graph_term_store_localized_name_instance = MicrosoftGraphTermStoreLocalizedName.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreLocalizedName.to_json())

# convert the object into a dict
microsoft_graph_term_store_localized_name_dict = microsoft_graph_term_store_localized_name_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreLocalizedName from a dict
microsoft_graph_term_store_localized_name_from_dict = MicrosoftGraphTermStoreLocalizedName.from_dict(microsoft_graph_term_store_localized_name_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


