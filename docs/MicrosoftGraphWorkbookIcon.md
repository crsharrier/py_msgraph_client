# MicrosoftGraphWorkbookIcon


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **float** | The index of the icon in the given set. | [optional] 
**set** | **str** | The set that the icon is part of. The possible values are: Invalid, ThreeArrows, ThreeArrowsGray, ThreeFlags, ThreeTrafficLights1, ThreeTrafficLights2, ThreeSigns, ThreeSymbols, ThreeSymbols2, FourArrows, FourArrowsGray, FourRedToBlack, FourRating, FourTrafficLights, FiveArrows, FiveArrowsGray, FiveRating, FiveQuarters, ThreeStars, ThreeTriangles, FiveBoxes. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_icon import MicrosoftGraphWorkbookIcon

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookIcon from a JSON string
microsoft_graph_workbook_icon_instance = MicrosoftGraphWorkbookIcon.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookIcon.to_json())

# convert the object into a dict
microsoft_graph_workbook_icon_dict = microsoft_graph_workbook_icon_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookIcon from a dict
microsoft_graph_workbook_icon_from_dict = MicrosoftGraphWorkbookIcon.from_dict(microsoft_graph_workbook_icon_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


