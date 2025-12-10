# MicrosoftGraphIncompleteData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**missing_data_before_date_time** | **datetime** | The service does not have source data before the specified time. | [optional] 
**was_throttled** | **bool** | Some data was not recorded due to excessive activity. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_incomplete_data import MicrosoftGraphIncompleteData

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphIncompleteData from a JSON string
microsoft_graph_incomplete_data_instance = MicrosoftGraphIncompleteData.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphIncompleteData.to_json())

# convert the object into a dict
microsoft_graph_incomplete_data_dict = microsoft_graph_incomplete_data_instance.to_dict()
# create an instance of MicrosoftGraphIncompleteData from a dict
microsoft_graph_incomplete_data_from_dict = MicrosoftGraphIncompleteData.from_dict(microsoft_graph_incomplete_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


