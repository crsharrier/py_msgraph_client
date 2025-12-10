# MicrosoftGraphSignInActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_non_interactive_sign_in_date_time** | **datetime** | The last non-interactive sign-in date for a specific user. You can use this field to calculate the last time a client attempted (either successfully or unsuccessfully) to sign in to the directory on behalf of a user. Because some users may use clients to access tenant resources rather than signing into your tenant directly, you can use the non-interactive sign-in date to along with lastSignInDateTime to identify inactive users. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Microsoft Entra ID maintains non-interactive sign-ins going back to May 2020. For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID. | [optional] 
**last_non_interactive_sign_in_request_id** | **str** | Request identifier of the last non-interactive sign-in performed by this user. | [optional] 
**last_sign_in_date_time** | **datetime** | The last interactive sign-in date and time for a specific user. This property records the last time a user attempted an interactive sign-in to the directory—whether the attempt was successful or not. Note: Since unsuccessful attempts are also logged, this value might not accurately reflect actual system usage. For tracking actual account access, please use the lastSuccessfulSignInDateTime property. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**last_sign_in_request_id** | **str** | Request identifier of the last interactive sign-in performed by this user. | [optional] 
**last_successful_sign_in_date_time** | **datetime** | The date and time of the user&#39;s most recent successful interactive or non-interactive sign-in. Use this property if you need to determine when the account was truly accessed. This field can be used to build reports, such as inactive users. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Microsoft Entra ID maintains interactive sign-ins going back to April 2020. For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID. | [optional] 
**last_successful_sign_in_request_id** | **str** | The request ID of the last successful sign-in. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sign_in_activity import MicrosoftGraphSignInActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSignInActivity from a JSON string
microsoft_graph_sign_in_activity_instance = MicrosoftGraphSignInActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSignInActivity.to_json())

# convert the object into a dict
microsoft_graph_sign_in_activity_dict = microsoft_graph_sign_in_activity_instance.to_dict()
# create an instance of MicrosoftGraphSignInActivity from a dict
microsoft_graph_sign_in_activity_from_dict = MicrosoftGraphSignInActivity.from_dict(microsoft_graph_sign_in_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


