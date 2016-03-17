### Export new assets
After creating your dashboard and any relevant visualizations and searches, you must first export all of them individually. Do not do a bulk export from Kibana, because we need each visualization, search, and dashboard to be contained in its own file in github. 

### Trimming assets
Kibana will export them like this:


```json
[
  {
    "_id": "Capture-Table",
    "_type": "search",
    "_source": {
      "title": "Capture Table",
      "description": "",
      "hits": 0,
      "columns": [
        "SrcIP",
        "DestIP",
        "Application",
        "Duration",
        "FlowCompleted",
        "Session",
        "Captured"
      ],
      "sort": [
        "TimeUpdated",
        "desc"
      ],
      "version": 1,
      "kibanaSavedObjectMeta": {
        "searchSourceJSON": "{\"index\":\"network_*\",\"query\":{\"query_string\":{\"analyze_wildcard\":true,\"query\":\"*\"}},\"highlight\":{\"pre_tags\":[\"@kibana-highlighted-field@\"],\"post_tags\":[\"@/kibana-highlighted-field@\"],\"fields\":{\"*\":{}},\"fragment_size\":2147483647},\"filter\":[]}"
      }
    }
  }
]
```