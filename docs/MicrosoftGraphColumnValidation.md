# MicrosoftGraphColumnValidation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**default_language** | **str** | Default BCP 47 language tag for the description. | [optional] 
**descriptions** | [**List[MicrosoftGraphDisplayNameLocalization]**](MicrosoftGraphDisplayNameLocalization.md) | Localized messages that explain what is needed for this column&#39;s value to be considered valid. User will be prompted with this message if validation fails. | [optional] 
**formula** | **str** | The formula to validate column value. For examples, see Examples of common formulas in lists. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_column_validation import MicrosoftGraphColumnValidation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphColumnValidation from a JSON string
microsoft_graph_column_validation_instance = MicrosoftGraphColumnValidation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphColumnValidation.to_json())

# convert the object into a dict
microsoft_graph_column_validation_dict = microsoft_graph_column_validation_instance.to_dict()
# create an instance of MicrosoftGraphColumnValidation from a dict
microsoft_graph_column_validation_from_dict = MicrosoftGraphColumnValidation.from_dict(microsoft_graph_column_validation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


