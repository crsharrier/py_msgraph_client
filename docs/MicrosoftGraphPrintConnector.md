# MicrosoftGraphPrintConnector


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**app_version** | **str** | The connector&#39;s version. | [optional] 
**display_name** | **str** | The name of the connector. | [optional] 
**fully_qualified_domain_name** | **str** | The connector machine&#39;s hostname. | [optional] 
**location** | [**MicrosoftGraphPrinterLocation**](MicrosoftGraphPrinterLocation.md) |  | [optional] 
**operating_system** | **str** | The connector machine&#39;s operating system version. | [optional] 
**registered_date_time** | **datetime** | The DateTimeOffset when the connector was registered. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_connector import MicrosoftGraphPrintConnector

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintConnector from a JSON string
microsoft_graph_print_connector_instance = MicrosoftGraphPrintConnector.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintConnector.to_json())

# convert the object into a dict
microsoft_graph_print_connector_dict = microsoft_graph_print_connector_instance.to_dict()
# create an instance of MicrosoftGraphPrintConnector from a dict
microsoft_graph_print_connector_from_dict = MicrosoftGraphPrintConnector.from_dict(microsoft_graph_print_connector_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


