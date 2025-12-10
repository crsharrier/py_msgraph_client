# MicrosoftGraphUsageRightsIncluded


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**owner_email** | **str** | The email of owner label rights. | [optional] 
**user_email** | **str** | The email of user with label user rights. | [optional] 
**value** | [**MicrosoftGraphUsageRights**](MicrosoftGraphUsageRights.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_usage_rights_included import MicrosoftGraphUsageRightsIncluded

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUsageRightsIncluded from a JSON string
microsoft_graph_usage_rights_included_instance = MicrosoftGraphUsageRightsIncluded.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUsageRightsIncluded.to_json())

# convert the object into a dict
microsoft_graph_usage_rights_included_dict = microsoft_graph_usage_rights_included_instance.to_dict()
# create an instance of MicrosoftGraphUsageRightsIncluded from a dict
microsoft_graph_usage_rights_included_from_dict = MicrosoftGraphUsageRightsIncluded.from_dict(microsoft_graph_usage_rights_included_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


