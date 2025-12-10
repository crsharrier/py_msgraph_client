# MicrosoftGraphItemReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**drive_id** | **str** | Unique identifier of the drive instance that contains the driveItem. Only returned if the item is located in a drive. Read-only. | [optional] 
**drive_type** | **str** | Identifies the type of drive. Only returned if the item is located in a drive. See drive resource for values. | [optional] 
**id** | **str** | Unique identifier of the driveItem in the drive or a listItem in a list. Read-only. | [optional] 
**name** | **str** | The name of the item being referenced. Read-only. | [optional] 
**path** | **str** | Percent-encoded path that can be used to navigate to the item. Read-only. | [optional] 
**share_id** | **str** | A unique identifier for a shared resource that can be accessed via the Shares API. | [optional] 
**sharepoint_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**site_id** | **str** | For OneDrive for Business and SharePoint, this property represents the ID of the site that contains the parent document library of the driveItem resource or the parent list of the listItem resource. The value is the same as the id property of that site resource. It is an opaque string that consists of three identifiers of the site. For OneDrive, this property is not populated. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_reference import MicrosoftGraphItemReference

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemReference from a JSON string
microsoft_graph_item_reference_instance = MicrosoftGraphItemReference.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemReference.to_json())

# convert the object into a dict
microsoft_graph_item_reference_dict = microsoft_graph_item_reference_instance.to_dict()
# create an instance of MicrosoftGraphItemReference from a dict
microsoft_graph_item_reference_from_dict = MicrosoftGraphItemReference.from_dict(microsoft_graph_item_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


