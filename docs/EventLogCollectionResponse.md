# EventLogCollectionResponse

Event Log collection response supporting both offset and cursor pagination.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_logs** | [**List[EventLogResponse]**](EventLogResponse.md) |  | 
**next_cursor** | **str** |  | [optional] 
**previous_cursor** | **str** |  | [optional] 
**total_entries** | **int** | Number of matching items. For offset pagination this is the exact total. For cursor pagination it is capped at &#x60;&#x60;total_entries_limit&#x60;&#x60;; a value equal to that limit means at least that many items match. | 
**total_entries_limit** | **int** |  | [optional] 

## Example

```python
from airflow_client.client.models.event_log_collection_response import EventLogCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EventLogCollectionResponse from a JSON string
event_log_collection_response_instance = EventLogCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(EventLogCollectionResponse.to_json())

# convert the object into a dict
event_log_collection_response_dict = event_log_collection_response_instance.to_dict()
# create an instance of EventLogCollectionResponse from a dict
event_log_collection_response_from_dict = EventLogCollectionResponse.from_dict(event_log_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


