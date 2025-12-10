# MicrosoftGraphUserTeamwork


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**locale** | **str** | Represents the location that a user selected in Microsoft Teams and doesn&#39;t follow the Office&#39;s locale setting. A user&#39;s locale is represented by their preferred language and country or region. For example, en-us. The language component follows two-letter codes as defined in ISO 639-1, and the country component follows two-letter codes as defined in ISO 3166-1 alpha-2. | [optional] 
**region** | **str** | Represents the region of the organization or the user. For users with multigeo licenses, the property contains the user&#39;s region (if available). For users without multigeo licenses, the property contains the organization&#39;s region.The region value can be any region supported by the Teams payload. The possible values are: Americas, Europe and MiddleEast, Asia Pacific, UAE, Australia, Brazil, Canada, Switzerland, Germany, France, India, Japan, South Korea, Norway, Singapore, United Kingdom, South Africa, Sweden, Qatar, Poland, Italy, Israel, Spain, Mexico, USGov Community Cloud, USGov Community Cloud High, USGov Department of Defense, and China. | [optional] 
**associated_teams** | [**List[MicrosoftGraphAssociatedTeamInfo]**](MicrosoftGraphAssociatedTeamInfo.md) | The list of associatedTeamInfo objects that a user is associated with. | [optional] 
**installed_apps** | [**List[MicrosoftGraphUserScopeTeamsAppInstallation]**](MicrosoftGraphUserScopeTeamsAppInstallation.md) | The apps installed in the personal scope of this user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_teamwork import MicrosoftGraphUserTeamwork

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserTeamwork from a JSON string
microsoft_graph_user_teamwork_instance = MicrosoftGraphUserTeamwork.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserTeamwork.to_json())

# convert the object into a dict
microsoft_graph_user_teamwork_dict = microsoft_graph_user_teamwork_instance.to_dict()
# create an instance of MicrosoftGraphUserTeamwork from a dict
microsoft_graph_user_teamwork_from_dict = MicrosoftGraphUserTeamwork.from_dict(microsoft_graph_user_teamwork_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


