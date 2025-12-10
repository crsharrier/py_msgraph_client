# MicrosoftGraphTeamsAppDefinition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**authorization** | [**MicrosoftGraphTeamsAppAuthorization**](MicrosoftGraphTeamsAppAuthorization.md) |  | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**description** | **str** | Verbose description of the application. | [optional] 
**display_name** | **str** | The name of the app provided by the app developer. | [optional] 
**last_modified_date_time** | **datetime** |  | [optional] 
**publishing_state** | [**MicrosoftGraphTeamsAppPublishingState**](MicrosoftGraphTeamsAppPublishingState.md) |  | [optional] 
**short_description** | **str** | Short description of the application. | [optional] 
**teams_app_id** | **str** | The ID from the Teams app manifest. | [optional] 
**version** | **str** | The version number of the application. | [optional] 
**bot** | [**MicrosoftGraphTeamworkBot**](MicrosoftGraphTeamworkBot.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app_definition import MicrosoftGraphTeamsAppDefinition

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAppDefinition from a JSON string
microsoft_graph_teams_app_definition_instance = MicrosoftGraphTeamsAppDefinition.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAppDefinition.to_json())

# convert the object into a dict
microsoft_graph_teams_app_definition_dict = microsoft_graph_teams_app_definition_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAppDefinition from a dict
microsoft_graph_teams_app_definition_from_dict = MicrosoftGraphTeamsAppDefinition.from_dict(microsoft_graph_teams_app_definition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


