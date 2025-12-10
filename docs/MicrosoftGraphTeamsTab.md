# MicrosoftGraphTeamsTab


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**configuration** | [**MicrosoftGraphTeamsTabConfiguration**](MicrosoftGraphTeamsTabConfiguration.md) |  | [optional] 
**display_name** | **str** | Name of the tab. | [optional] 
**web_url** | **str** | Deep link URL of the tab instance. Read-only. | [optional] 
**teams_app** | [**MicrosoftGraphTeamsApp**](MicrosoftGraphTeamsApp.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_tab import MicrosoftGraphTeamsTab

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsTab from a JSON string
microsoft_graph_teams_tab_instance = MicrosoftGraphTeamsTab.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsTab.to_json())

# convert the object into a dict
microsoft_graph_teams_tab_dict = microsoft_graph_teams_tab_instance.to_dict()
# create an instance of MicrosoftGraphTeamsTab from a dict
microsoft_graph_teams_tab_from_dict = MicrosoftGraphTeamsTab.from_dict(microsoft_graph_teams_tab_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


