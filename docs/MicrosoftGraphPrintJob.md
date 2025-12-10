# MicrosoftGraphPrintJob


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**acknowledged_date_time** | **datetime** | The dateTimeOffset when the job was acknowledged. Read-only. | [optional] 
**configuration** | [**MicrosoftGraphPrintJobConfiguration**](MicrosoftGraphPrintJobConfiguration.md) |  | [optional] 
**created_by** | [**MicrosoftGraphUserIdentity**](MicrosoftGraphUserIdentity.md) |  | [optional] 
**created_date_time** | **datetime** | The DateTimeOffset when the job was created. Read-only. | [optional] 
**error_code** | **float** | The error code of the print job. Read-only. | [optional] 
**is_fetchable** | **bool** | If true, document can be fetched by printer. | [optional] 
**redirected_from** | **str** | Contains the source job URL, if the job has been redirected from another printer. | [optional] 
**redirected_to** | **str** | Contains the destination job URL, if the job has been redirected to another printer. | [optional] 
**status** | [**MicrosoftGraphPrintJobStatus**](MicrosoftGraphPrintJobStatus.md) |  | [optional] 
**documents** | [**List[MicrosoftGraphPrintDocument]**](MicrosoftGraphPrintDocument.md) |  | [optional] 
**tasks** | [**List[MicrosoftGraphPrintTask]**](MicrosoftGraphPrintTask.md) | A list of printTasks that were triggered by this print job. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_job import MicrosoftGraphPrintJob

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintJob from a JSON string
microsoft_graph_print_job_instance = MicrosoftGraphPrintJob.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintJob.to_json())

# convert the object into a dict
microsoft_graph_print_job_dict = microsoft_graph_print_job_instance.to_dict()
# create an instance of MicrosoftGraphPrintJob from a dict
microsoft_graph_print_job_from_dict = MicrosoftGraphPrintJob.from_dict(microsoft_graph_print_job_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


