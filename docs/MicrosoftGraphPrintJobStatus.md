# MicrosoftGraphPrintJobStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | A human-readable description of the print job&#39;s current processing state. Read-only. | [optional] 
**details** | [**List[MicrosoftGraphPrintJobStateDetail]**](MicrosoftGraphPrintJobStateDetail.md) | Additional details for print job state. Valid values are described in the following table. Read-only. | [optional] 
**is_acquired_by_printer** | **bool** | True if the job was acknowledged by a printer; false otherwise. Read-only. | [optional] 
**state** | [**MicrosoftGraphPrintJobProcessingState**](MicrosoftGraphPrintJobProcessingState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_job_status import MicrosoftGraphPrintJobStatus

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintJobStatus from a JSON string
microsoft_graph_print_job_status_instance = MicrosoftGraphPrintJobStatus.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintJobStatus.to_json())

# convert the object into a dict
microsoft_graph_print_job_status_dict = microsoft_graph_print_job_status_instance.to_dict()
# create an instance of MicrosoftGraphPrintJobStatus from a dict
microsoft_graph_print_job_status_from_dict = MicrosoftGraphPrintJobStatus.from_dict(microsoft_graph_print_job_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


