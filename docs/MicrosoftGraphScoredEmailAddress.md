# MicrosoftGraphScoredEmailAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The email address. | [optional] 
**item_id** | **str** |  | [optional] 
**relevance_score** | **float** | The relevance score of the email address. A relevance score is used as a sort key, in relation to the other returned results. A higher relevance score value corresponds to a more relevant result. Relevance is determined by the user’s communication and collaboration patterns and business relationships. | [optional] 
**selection_likelihood** | [**MicrosoftGraphSelectionLikelihoodInfo**](MicrosoftGraphSelectionLikelihoodInfo.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_scored_email_address import MicrosoftGraphScoredEmailAddress

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphScoredEmailAddress from a JSON string
microsoft_graph_scored_email_address_instance = MicrosoftGraphScoredEmailAddress.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphScoredEmailAddress.to_json())

# convert the object into a dict
microsoft_graph_scored_email_address_dict = microsoft_graph_scored_email_address_instance.to_dict()
# create an instance of MicrosoftGraphScoredEmailAddress from a dict
microsoft_graph_scored_email_address_from_dict = MicrosoftGraphScoredEmailAddress.from_dict(microsoft_graph_scored_email_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


