# MicrosoftGraphResourceVisualization


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**container_display_name** | **str** | A string describing where the item is stored. For example, the name of a SharePoint site or the user name identifying the owner of the OneDrive storing the item. | [optional] 
**container_type** | **str** | Can be used for filtering by the type of container in which the file is stored. Such as Site or OneDriveBusiness. | [optional] 
**container_web_url** | **str** | A path leading to the folder in which the item is stored. | [optional] 
**media_type** | **str** | The item&#39;s media type. Can be used for filtering for a specific type of file based on supported IANA Media Mime Types. Not all Media Mime Types are supported. | [optional] 
**preview_image_url** | **str** | A URL leading to the preview image for the item. | [optional] 
**preview_text** | **str** | A preview text for the item. | [optional] 
**title** | **str** | The item&#39;s title text. | [optional] 
**type** | **str** | The item&#39;s media type. Can be used for filtering for a specific file based on a specific type. See the section Type property values for supported types. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_resource_visualization import MicrosoftGraphResourceVisualization

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphResourceVisualization from a JSON string
microsoft_graph_resource_visualization_instance = MicrosoftGraphResourceVisualization.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphResourceVisualization.to_json())

# convert the object into a dict
microsoft_graph_resource_visualization_dict = microsoft_graph_resource_visualization_instance.to_dict()
# create an instance of MicrosoftGraphResourceVisualization from a dict
microsoft_graph_resource_visualization_from_dict = MicrosoftGraphResourceVisualization.from_dict(microsoft_graph_resource_visualization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


