# MicrosoftGraphFileSystemInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date_time** | **datetime** | The UTC date and time the file was created on a client. | [optional] 
**last_accessed_date_time** | **datetime** | The UTC date and time the file was last accessed. Available for the recent file list only. | [optional] 
**last_modified_date_time** | **datetime** | The UTC date and time the file was last modified on a client. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_file_system_info import MicrosoftGraphFileSystemInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFileSystemInfo from a JSON string
microsoft_graph_file_system_info_instance = MicrosoftGraphFileSystemInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFileSystemInfo.to_json())

# convert the object into a dict
microsoft_graph_file_system_info_dict = microsoft_graph_file_system_info_instance.to_dict()
# create an instance of MicrosoftGraphFileSystemInfo from a dict
microsoft_graph_file_system_info_from_dict = MicrosoftGraphFileSystemInfo.from_dict(microsoft_graph_file_system_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


