# MicrosoftGraphHyperlinkOrPictureColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_picture** | **bool** | Specifies whether the display format used for URL columns is an image or a hyperlink. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_hyperlink_or_picture_column import MicrosoftGraphHyperlinkOrPictureColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphHyperlinkOrPictureColumn from a JSON string
microsoft_graph_hyperlink_or_picture_column_instance = MicrosoftGraphHyperlinkOrPictureColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphHyperlinkOrPictureColumn.to_json())

# convert the object into a dict
microsoft_graph_hyperlink_or_picture_column_dict = microsoft_graph_hyperlink_or_picture_column_instance.to_dict()
# create an instance of MicrosoftGraphHyperlinkOrPictureColumn from a dict
microsoft_graph_hyperlink_or_picture_column_from_dict = MicrosoftGraphHyperlinkOrPictureColumn.from_dict(microsoft_graph_hyperlink_or_picture_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


