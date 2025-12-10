# MicrosoftGraphTeamsTabConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_url** | **str** | Url used for rendering tab contents in Teams. Required. | [optional] 
**entity_id** | **str** | Identifier for the entity hosted by the tab provider. | [optional] 
**remove_url** | **str** | Url called by Teams client when a Tab is removed using the Teams Client. | [optional] 
**website_url** | **str** | Url for showing tab contents outside of Teams. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_tab_configuration import MicrosoftGraphTeamsTabConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsTabConfiguration from a JSON string
microsoft_graph_teams_tab_configuration_instance = MicrosoftGraphTeamsTabConfiguration.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsTabConfiguration.to_json())

# convert the object into a dict
microsoft_graph_teams_tab_configuration_dict = microsoft_graph_teams_tab_configuration_instance.to_dict()
# create an instance of MicrosoftGraphTeamsTabConfiguration from a dict
microsoft_graph_teams_tab_configuration_from_dict = MicrosoftGraphTeamsTabConfiguration.from_dict(microsoft_graph_teams_tab_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


