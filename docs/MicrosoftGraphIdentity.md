# MicrosoftGraphIdentity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | The display name of the identity.For drive items, the display name might not always be available or up to date. For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don&#39;t show up as changed when using delta. | [optional] 
**id** | **str** | Unique identifier for the identity or actor. For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that&#39;s subject to review. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_identity import MicrosoftGraphIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphIdentity from a JSON string
microsoft_graph_identity_instance = MicrosoftGraphIdentity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphIdentity.to_json())

# convert the object into a dict
microsoft_graph_identity_dict = microsoft_graph_identity_instance.to_dict()
# create an instance of MicrosoftGraphIdentity from a dict
microsoft_graph_identity_from_dict = MicrosoftGraphIdentity.from_dict(microsoft_graph_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


