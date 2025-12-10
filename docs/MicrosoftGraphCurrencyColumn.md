# MicrosoftGraphCurrencyColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**locale** | **str** | Specifies the locale from which to infer the currency symbol. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_currency_column import MicrosoftGraphCurrencyColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCurrencyColumn from a JSON string
microsoft_graph_currency_column_instance = MicrosoftGraphCurrencyColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCurrencyColumn.to_json())

# convert the object into a dict
microsoft_graph_currency_column_dict = microsoft_graph_currency_column_instance.to_dict()
# create an instance of MicrosoftGraphCurrencyColumn from a dict
microsoft_graph_currency_column_from_dict = MicrosoftGraphCurrencyColumn.from_dict(microsoft_graph_currency_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


