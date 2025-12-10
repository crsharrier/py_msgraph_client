# MicrosoftGraphOfficeGraphInsights


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**shared** | [**List[MicrosoftGraphSharedInsight]**](MicrosoftGraphSharedInsight.md) | Calculated relationship that identifies documents shared with or by the user. This includes URLs, file attachments, and reference attachments to OneDrive for work or school and SharePoint files found in Outlook messages and meetings. This also includes URLs and reference attachments to Teams conversations. Ordered by recency of share. | [optional] 
**trending** | [**List[MicrosoftGraphTrending]**](MicrosoftGraphTrending.md) | Calculated relationship that identifies documents trending around a user. Trending documents are calculated based on activity of the user&#39;s closest network of people and include files stored in OneDrive for work or school and SharePoint. Trending insights help the user to discover potentially useful content that the user has access to, but has never viewed before. | [optional] 
**used** | [**List[MicrosoftGraphUsedInsight]**](MicrosoftGraphUsedInsight.md) | Calculated relationship that identifies the latest documents viewed or modified by a user, including OneDrive for work or school and SharePoint documents, ranked by recency of use. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_office_graph_insights import MicrosoftGraphOfficeGraphInsights

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOfficeGraphInsights from a JSON string
microsoft_graph_office_graph_insights_instance = MicrosoftGraphOfficeGraphInsights.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOfficeGraphInsights.to_json())

# convert the object into a dict
microsoft_graph_office_graph_insights_dict = microsoft_graph_office_graph_insights_instance.to_dict()
# create an instance of MicrosoftGraphOfficeGraphInsights from a dict
microsoft_graph_office_graph_insights_from_dict = MicrosoftGraphOfficeGraphInsights.from_dict(microsoft_graph_office_graph_insights_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


