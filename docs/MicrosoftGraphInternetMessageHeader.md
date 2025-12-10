# MicrosoftGraphInternetMessageHeader


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Represents the key in a key-value pair. | [optional] 
**value** | **str** | The value in a key-value pair. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_internet_message_header import MicrosoftGraphInternetMessageHeader

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphInternetMessageHeader from a JSON string
microsoft_graph_internet_message_header_instance = MicrosoftGraphInternetMessageHeader.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphInternetMessageHeader.to_json())

# convert the object into a dict
microsoft_graph_internet_message_header_dict = microsoft_graph_internet_message_header_instance.to_dict()
# create an instance of MicrosoftGraphInternetMessageHeader from a dict
microsoft_graph_internet_message_header_from_dict = MicrosoftGraphInternetMessageHeader.from_dict(microsoft_graph_internet_message_header_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


