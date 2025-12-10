# MicrosoftGraphTeamsTemplate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_template import MicrosoftGraphTeamsTemplate

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsTemplate from a JSON string
microsoft_graph_teams_template_instance = MicrosoftGraphTeamsTemplate.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsTemplate.to_json())

# convert the object into a dict
microsoft_graph_teams_template_dict = microsoft_graph_teams_template_instance.to_dict()
# create an instance of MicrosoftGraphTeamsTemplate from a dict
microsoft_graph_teams_template_from_dict = MicrosoftGraphTeamsTemplate.from_dict(microsoft_graph_teams_template_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


