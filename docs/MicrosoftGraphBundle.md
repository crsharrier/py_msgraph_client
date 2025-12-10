# MicrosoftGraphBundle


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album** | [**MicrosoftGraphAlbum**](MicrosoftGraphAlbum.md) |  | [optional] 
**child_count** | **float** | Number of children contained immediately within this container. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_bundle import MicrosoftGraphBundle

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphBundle from a JSON string
microsoft_graph_bundle_instance = MicrosoftGraphBundle.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphBundle.to_json())

# convert the object into a dict
microsoft_graph_bundle_dict = microsoft_graph_bundle_instance.to_dict()
# create an instance of MicrosoftGraphBundle from a dict
microsoft_graph_bundle_from_dict = MicrosoftGraphBundle.from_dict(microsoft_graph_bundle_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


