# MicrosoftGraphResponseStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response** | [**MicrosoftGraphResponseType**](MicrosoftGraphResponseType.md) |  | [optional] 
**time** | **datetime** | The date and time when the response was returned. It uses ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_response_status import MicrosoftGraphResponseStatus

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphResponseStatus from a JSON string
microsoft_graph_response_status_instance = MicrosoftGraphResponseStatus.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphResponseStatus.to_json())

# convert the object into a dict
microsoft_graph_response_status_dict = microsoft_graph_response_status_instance.to_dict()
# create an instance of MicrosoftGraphResponseStatus from a dict
microsoft_graph_response_status_from_dict = MicrosoftGraphResponseStatus.from_dict(microsoft_graph_response_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


