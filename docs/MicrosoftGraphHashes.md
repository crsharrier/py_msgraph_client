# MicrosoftGraphHashes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**crc32_hash** | **str** | The CRC32 value of the file (if available). Read-only. | [optional] 
**quick_xor_hash** | **str** | A proprietary hash of the file that can be used to determine if the contents of the file change (if available). Read-only. | [optional] 
**sha1_hash** | **str** | SHA1 hash for the contents of the file (if available). Read-only. | [optional] 
**sha256_hash** | **str** | This property isn&#39;t supported. Don&#39;t use. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_hashes import MicrosoftGraphHashes

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphHashes from a JSON string
microsoft_graph_hashes_instance = MicrosoftGraphHashes.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphHashes.to_json())

# convert the object into a dict
microsoft_graph_hashes_dict = microsoft_graph_hashes_instance.to_dict()
# create an instance of MicrosoftGraphHashes from a dict
microsoft_graph_hashes_from_dict = MicrosoftGraphHashes.from_dict(microsoft_graph_hashes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


