# MicrosoftGraphTeamSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**guests_count** | **float** | Count of guests in a team. | [optional] 
**members_count** | **float** | Count of members in a team. | [optional] 
**owners_count** | **float** | Count of owners in a team. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_summary import MicrosoftGraphTeamSummary

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamSummary from a JSON string
microsoft_graph_team_summary_instance = MicrosoftGraphTeamSummary.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamSummary.to_json())

# convert the object into a dict
microsoft_graph_team_summary_dict = microsoft_graph_team_summary_instance.to_dict()
# create an instance of MicrosoftGraphTeamSummary from a dict
microsoft_graph_team_summary_from_dict = MicrosoftGraphTeamSummary.from_dict(microsoft_graph_team_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


