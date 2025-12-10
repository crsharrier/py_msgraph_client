# MicrosoftGraphContentType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**associated_hubs_urls** | **List[Optional[str]]** | List of canonical URLs for hub sites with which this content type is associated to. This will contain all hub sites where this content type is queued to be enforced or is already enforced. Enforcing a content type means that the content type is applied to the lists in the enforced sites. | [optional] 
**description** | **str** | The descriptive text for the item. | [optional] 
**document_set** | [**MicrosoftGraphDocumentSet**](MicrosoftGraphDocumentSet.md) |  | [optional] 
**document_template** | [**MicrosoftGraphDocumentSetContent**](MicrosoftGraphDocumentSetContent.md) |  | [optional] 
**group** | **str** | The name of the group this content type belongs to. Helps organize related content types. | [optional] 
**hidden** | **bool** | Indicates whether the content type is hidden in the list&#39;s &#39;New&#39; menu. | [optional] 
**inherited_from** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**is_built_in** | **bool** | Specifies if a content type is a built-in content type. | [optional] 
**name** | **str** | The name of the content type. | [optional] 
**order** | [**MicrosoftGraphContentTypeOrder**](MicrosoftGraphContentTypeOrder.md) |  | [optional] 
**parent_id** | **str** | The unique identifier of the content type. | [optional] 
**propagate_changes** | **bool** | If true, any changes made to the content type are pushed to inherited content types and lists that implement the content type. | [optional] 
**read_only** | **bool** | If true, the content type can&#39;t be modified unless this value is first set to false. | [optional] 
**sealed** | **bool** | If true, the content type can&#39;t be modified by users or through push-down operations. Only site collection administrators can seal or unseal content types. | [optional] 
**base** | [**MicrosoftGraphContentType**](MicrosoftGraphContentType.md) |  | [optional] 
**base_types** | [**List[MicrosoftGraphContentType]**](MicrosoftGraphContentType.md) | The collection of content types that are ancestors of this content type. | [optional] 
**column_links** | [**List[MicrosoftGraphColumnLink]**](MicrosoftGraphColumnLink.md) | The collection of columns that are required by this content type. | [optional] 
**column_positions** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) | Column order information in a content type. | [optional] 
**columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) | The collection of column definitions for this content type. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphContentType from a JSON string
microsoft_graph_content_type_instance = MicrosoftGraphContentType.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphContentType.to_json())

# convert the object into a dict
microsoft_graph_content_type_dict = microsoft_graph_content_type_instance.to_dict()
# create an instance of MicrosoftGraphContentType from a dict
microsoft_graph_content_type_from_dict = MicrosoftGraphContentType.from_dict(microsoft_graph_content_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


