# MicrosoftGraphDateTimeColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_as** | **str** | How the value should be presented in the UX. Must be one of default, friendly, or standard. See below for more details. If unspecified, treated as default. | [optional] 
**format** | **str** | Indicates whether the value should be presented as a date only or a date and time. Must be one of dateOnly or dateTime | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_date_time_column import MicrosoftGraphDateTimeColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDateTimeColumn from a JSON string
microsoft_graph_date_time_column_instance = MicrosoftGraphDateTimeColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDateTimeColumn.to_json())

# convert the object into a dict
microsoft_graph_date_time_column_dict = microsoft_graph_date_time_column_instance.to_dict()
# create an instance of MicrosoftGraphDateTimeColumn from a dict
microsoft_graph_date_time_column_from_dict = MicrosoftGraphDateTimeColumn.from_dict(microsoft_graph_date_time_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


