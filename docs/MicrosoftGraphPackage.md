# MicrosoftGraphPackage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | A string indicating the type of package. While oneNote is the only currently defined value, you should expect other package types to be returned and handle them accordingly. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_package import MicrosoftGraphPackage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPackage from a JSON string
microsoft_graph_package_instance = MicrosoftGraphPackage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPackage.to_json())

# convert the object into a dict
microsoft_graph_package_dict = microsoft_graph_package_instance.to_dict()
# create an instance of MicrosoftGraphPackage from a dict
microsoft_graph_package_from_dict = MicrosoftGraphPackage.from_dict(microsoft_graph_package_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


