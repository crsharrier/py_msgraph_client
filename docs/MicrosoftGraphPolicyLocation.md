# MicrosoftGraphPolicyLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | The actual value representing the location. Location value is specific for concretetype of the  policyLocation - policyLocationDomain, policyLocationUrl, or policyLocationApplication (for example, &#39;contoso.com&#39;, &#39;https://partner.contoso.com/upload&#39;, &#39;83ef198a-0396-4893-9d4f-d36efbffcaaa&#39;). | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_policy_location import MicrosoftGraphPolicyLocation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPolicyLocation from a JSON string
microsoft_graph_policy_location_instance = MicrosoftGraphPolicyLocation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPolicyLocation.to_json())

# convert the object into a dict
microsoft_graph_policy_location_dict = microsoft_graph_policy_location_instance.to_dict()
# create an instance of MicrosoftGraphPolicyLocation from a dict
microsoft_graph_policy_location_from_dict = MicrosoftGraphPolicyLocation.from_dict(microsoft_graph_policy_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


