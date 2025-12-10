# MicrosoftGraphWorkbookComment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content** | **str** | The content of the comment. | [optional] 
**content_type** | **str** | The content type of the comment. | [optional] 
**replies** | [**List[MicrosoftGraphWorkbookCommentReply]**](MicrosoftGraphWorkbookCommentReply.md) | The list of replies to the comment. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_comment import MicrosoftGraphWorkbookComment

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookComment from a JSON string
microsoft_graph_workbook_comment_instance = MicrosoftGraphWorkbookComment.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookComment.to_json())

# convert the object into a dict
microsoft_graph_workbook_comment_dict = microsoft_graph_workbook_comment_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookComment from a dict
microsoft_graph_workbook_comment_from_dict = MicrosoftGraphWorkbookComment.from_dict(microsoft_graph_workbook_comment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


