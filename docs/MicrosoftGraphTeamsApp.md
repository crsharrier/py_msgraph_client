# MicrosoftGraphTeamsApp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the catalog app provided by the app developer in the Microsoft Teams zip app package. | [optional] 
**distribution_method** | [**MicrosoftGraphTeamsAppDistributionMethod**](MicrosoftGraphTeamsAppDistributionMethod.md) |  | [optional] 
**external_id** | **str** | The ID of the catalog provided by the app developer in the Microsoft Teams zip app package. | [optional] 
**app_definitions** | [**List[MicrosoftGraphTeamsAppDefinition]**](MicrosoftGraphTeamsAppDefinition.md) | The details for each version of the app. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app import MicrosoftGraphTeamsApp

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsApp from a JSON string
microsoft_graph_teams_app_instance = MicrosoftGraphTeamsApp.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsApp.to_json())

# convert the object into a dict
microsoft_graph_teams_app_dict = microsoft_graph_teams_app_instance.to_dict()
# create an instance of MicrosoftGraphTeamsApp from a dict
microsoft_graph_teams_app_from_dict = MicrosoftGraphTeamsApp.from_dict(microsoft_graph_teams_app_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


