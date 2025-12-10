# MicrosoftGraphWorkbookCommentReply


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content** | **str** | The content of the reply. | [optional] 
**content_type** | **str** | The content type for the reply. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_comment_reply import MicrosoftGraphWorkbookCommentReply

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookCommentReply from a JSON string
microsoft_graph_workbook_comment_reply_instance = MicrosoftGraphWorkbookCommentReply.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookCommentReply.to_json())

# convert the object into a dict
microsoft_graph_workbook_comment_reply_dict = microsoft_graph_workbook_comment_reply_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookCommentReply from a dict
microsoft_graph_workbook_comment_reply_from_dict = MicrosoftGraphWorkbookCommentReply.from_dict(microsoft_graph_workbook_comment_reply_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


