# MicrosoftGraphPersonType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_class** | **str** | The type of data source, such as Person. | [optional] 
**subclass** | **str** | The secondary type of data source, such as OrganizationUser. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_person_type import MicrosoftGraphPersonType

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPersonType from a JSON string
microsoft_graph_person_type_instance = MicrosoftGraphPersonType.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPersonType.to_json())

# convert the object into a dict
microsoft_graph_person_type_dict = microsoft_graph_person_type_instance.to_dict()
# create an instance of MicrosoftGraphPersonType from a dict
microsoft_graph_person_type_from_dict = MicrosoftGraphPersonType.from_dict(microsoft_graph_person_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


