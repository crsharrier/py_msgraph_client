# MicrosoftGraphLocaleInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | A name representing the user&#39;s locale in natural language, for example, &#39;English (United States)&#39;. | [optional] 
**locale** | **str** | A locale representation for the user, which includes the user&#39;s preferred language and country/region. For example, &#39;en-us&#39;. The language component follows 2-letter codes as defined in ISO 639-1, and the country component follows 2-letter codes as defined in ISO 3166-1 alpha-2. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_locale_info import MicrosoftGraphLocaleInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLocaleInfo from a JSON string
microsoft_graph_locale_info_instance = MicrosoftGraphLocaleInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLocaleInfo.to_json())

# convert the object into a dict
microsoft_graph_locale_info_dict = microsoft_graph_locale_info_instance.to_dict()
# create an instance of MicrosoftGraphLocaleInfo from a dict
microsoft_graph_locale_info_from_dict = MicrosoftGraphLocaleInfo.from_dict(microsoft_graph_locale_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


