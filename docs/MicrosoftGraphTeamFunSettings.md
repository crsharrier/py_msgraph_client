# MicrosoftGraphTeamFunSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_custom_memes** | **bool** | If set to true, enables users to include custom memes. | [optional] 
**allow_giphy** | **bool** | If set to true, enables Giphy use. | [optional] 
**allow_stickers_and_memes** | **bool** | If set to true, enables users to include stickers and memes. | [optional] 
**giphy_content_rating** | [**MicrosoftGraphGiphyRatingType**](MicrosoftGraphGiphyRatingType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_fun_settings import MicrosoftGraphTeamFunSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamFunSettings from a JSON string
microsoft_graph_team_fun_settings_instance = MicrosoftGraphTeamFunSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamFunSettings.to_json())

# convert the object into a dict
microsoft_graph_team_fun_settings_dict = microsoft_graph_team_fun_settings_instance.to_dict()
# create an instance of MicrosoftGraphTeamFunSettings from a dict
microsoft_graph_team_fun_settings_from_dict = MicrosoftGraphTeamFunSettings.from_dict(microsoft_graph_team_fun_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


