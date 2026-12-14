# ConnectionTestBody

Connection to test.  Either only ``connection_id``, to test the stored connection as it is, or a complete connection, tested exactly as given. A stored connection's secrets are never combined with a connection supplied in the request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conn_type** | **str** |  | [optional] 
**connection_id** | **str** |  | 
**description** | **str** |  | [optional] 
**extra** | **str** |  | [optional] 
**host** | **str** |  | [optional] 
**login** | **str** |  | [optional] 
**password** | **str** |  | [optional] 
**port** | **int** |  | [optional] 
**var_schema** | **str** |  | [optional] 
**team_name** | **str** |  | [optional] 

## Example

```python
from airflow_client.client.models.connection_test_body import ConnectionTestBody

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionTestBody from a JSON string
connection_test_body_instance = ConnectionTestBody.from_json(json)
# print the JSON string representation of the object
print(ConnectionTestBody.to_json())

# convert the object into a dict
connection_test_body_dict = connection_test_body_instance.to_dict()
# create an instance of ConnectionTestBody from a dict
connection_test_body_from_dict = ConnectionTestBody.from_dict(connection_test_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


