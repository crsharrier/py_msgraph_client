# MicrosoftGraphAlternativeSecurityId


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity_provider** | **str** | For internal use only. | [optional] 
**key** | **str** | For internal use only. | [optional] 
**type** | **float** | For internal use only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_alternative_security_id import MicrosoftGraphAlternativeSecurityId

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAlternativeSecurityId from a JSON string
microsoft_graph_alternative_security_id_instance = MicrosoftGraphAlternativeSecurityId.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAlternativeSecurityId.to_json())

# convert the object into a dict
microsoft_graph_alternative_security_id_dict = microsoft_graph_alternative_security_id_instance.to_dict()
# create an instance of MicrosoftGraphAlternativeSecurityId from a dict
microsoft_graph_alternative_security_id_from_dict = MicrosoftGraphAlternativeSecurityId.from_dict(microsoft_graph_alternative_security_id_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


