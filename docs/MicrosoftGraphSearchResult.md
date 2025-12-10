# MicrosoftGraphSearchResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**on_click_telemetry_url** | **str** | A callback URL that can be used to record telemetry information. The application should issue a GET on this URL if the user interacts with this item to improve the quality of results. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_search_result import MicrosoftGraphSearchResult

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSearchResult from a JSON string
microsoft_graph_search_result_instance = MicrosoftGraphSearchResult.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSearchResult.to_json())

# convert the object into a dict
microsoft_graph_search_result_dict = microsoft_graph_search_result_instance.to_dict()
# create an instance of MicrosoftGraphSearchResult from a dict
microsoft_graph_search_result_from_dict = MicrosoftGraphSearchResult.from_dict(microsoft_graph_search_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


