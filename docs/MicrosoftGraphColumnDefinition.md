# MicrosoftGraphColumnDefinition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**boolean** | **Dict[str, object]** |  | [optional] 
**calculated** | [**MicrosoftGraphCalculatedColumn**](MicrosoftGraphCalculatedColumn.md) |  | [optional] 
**choice** | [**MicrosoftGraphChoiceColumn**](MicrosoftGraphChoiceColumn.md) |  | [optional] 
**column_group** | **str** | For site columns, the name of the group this column belongs to. Helps organize related columns. | [optional] 
**content_approval_status** | **Dict[str, object]** |  | [optional] 
**currency** | [**MicrosoftGraphCurrencyColumn**](MicrosoftGraphCurrencyColumn.md) |  | [optional] 
**date_time** | [**MicrosoftGraphDateTimeColumn**](MicrosoftGraphDateTimeColumn.md) |  | [optional] 
**default_value** | [**MicrosoftGraphDefaultColumnValue**](MicrosoftGraphDefaultColumnValue.md) |  | [optional] 
**description** | **str** | The user-facing description of the column. | [optional] 
**display_name** | **str** | The user-facing name of the column. | [optional] 
**enforce_unique_values** | **bool** | If true, no two list items may have the same value for this column. | [optional] 
**geolocation** | **Dict[str, object]** |  | [optional] 
**hidden** | **bool** | Specifies whether the column is displayed in the user interface. | [optional] 
**hyperlink_or_picture** | [**MicrosoftGraphHyperlinkOrPictureColumn**](MicrosoftGraphHyperlinkOrPictureColumn.md) |  | [optional] 
**indexed** | **bool** | Specifies whether the column values can be used for sorting and searching. | [optional] 
**is_deletable** | **bool** | Indicates whether this column can be deleted. | [optional] 
**is_reorderable** | **bool** | Indicates whether values in the column can be reordered. Read-only. | [optional] 
**is_sealed** | **bool** | Specifies whether the column can be changed. | [optional] 
**lookup** | [**MicrosoftGraphLookupColumn**](MicrosoftGraphLookupColumn.md) |  | [optional] 
**name** | **str** | The API-facing name of the column as it appears in the fields on a listItem. For the user-facing name, see displayName. | [optional] 
**number** | [**MicrosoftGraphNumberColumn**](MicrosoftGraphNumberColumn.md) |  | [optional] 
**person_or_group** | [**MicrosoftGraphPersonOrGroupColumn**](MicrosoftGraphPersonOrGroupColumn.md) |  | [optional] 
**propagate_changes** | **bool** | If &#39;true&#39;, changes to this column will be propagated to lists that implement the column. | [optional] 
**read_only** | **bool** | Specifies whether the column values can be modified. | [optional] 
**required** | **bool** | Specifies whether the column value isn&#39;t optional. | [optional] 
**source_content_type** | [**MicrosoftGraphContentTypeInfo**](MicrosoftGraphContentTypeInfo.md) |  | [optional] 
**term** | [**MicrosoftGraphTermColumn**](MicrosoftGraphTermColumn.md) |  | [optional] 
**text** | [**MicrosoftGraphTextColumn**](MicrosoftGraphTextColumn.md) |  | [optional] 
**thumbnail** | **Dict[str, object]** |  | [optional] 
**type** | [**MicrosoftGraphColumnTypes**](MicrosoftGraphColumnTypes.md) |  | [optional] 
**validation** | [**MicrosoftGraphColumnValidation**](MicrosoftGraphColumnValidation.md) |  | [optional] 
**source_column** | [**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphColumnDefinition from a JSON string
microsoft_graph_column_definition_instance = MicrosoftGraphColumnDefinition.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphColumnDefinition.to_json())

# convert the object into a dict
microsoft_graph_column_definition_dict = microsoft_graph_column_definition_instance.to_dict()
# create an instance of MicrosoftGraphColumnDefinition from a dict
microsoft_graph_column_definition_from_dict = MicrosoftGraphColumnDefinition.from_dict(microsoft_graph_column_definition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


