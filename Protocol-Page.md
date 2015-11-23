Suggested Web-service API
======================
Communication protocols.

## 1. Store Data

Hardware sends Send a measurements of data to server:
```javascript
{ "jsonrpc": "2.0",
  "method": "store_measurements",
  "params": {"dev_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
             "timestamp": "2015-10-21T13:53:00+0100",
             "values": {"voltage": 123,
                        "current": 456,
                        "xxx": "yyy"}
             },
  "id": null
}
```
 
Warehouse responds:
```javascript
{"jsonrpc": "2.0", "result": [0, "OK"], "id": null}
```
or
```javascript
{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}
```
or
```javascript
{"jsonrpc": "2.0", "error": {"code": -32099, "message": "Invalid device id"}, "id": null}
```

## 2. Query data

GUI (or forecaster) queries:
```javascript
{ "jsonrpc": "2.0",
  "method": "get_measurements",
  "params": {"dev_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
             "value": "battery",
             "start_timestamp": "2015-10-21T13:00:00+0100",
             "start_timestamp": "2015-10-22T13:00:00+0100",
             "aggregate_to_minutes": null},
  "id": null
}
```

Warehouse responds:
```javascript
{"jsonrpc": "2.0", 
 "result": { "2015-10-21T13:00:00+0100": 12.3,
             "2015-10-21T14:00:00+0100": 12.4,
             "2015-10-21T14:00:00+0100": 12.4,
             .......
             "2015-10-22T13:00:00+0100": 12.4},
 "id": null
}
```

## 3. Forecast

Hardware (or a third party) requests a forecast:

```javascript
{ "jsonrpc": "2.0",
  "method": "get_forecast",
  "params": {"dev_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
             "target": "solar",
             "steps_ahead": 12,
             "resolution_in_minutes": 15},
  "id": null
}
```
Forecast server responds:

```javascript
{"jsonrpc": "2.0", 
 "result": { "head_timestamp": "2015-10-21T15:00:00+0100", 
             "fcast_0": 200.1,
             "fcast_1": 200.1,
             ..........
             "fcast_12": 200.1},
 "id": null
}
```
or
```javascript
{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}
```
or
```javascript
{"jsonrpc": "2.0", "error": {"code": -32099, "message": "Invalid device id"}, "id": null}
```
## 4. Optimisation (or other services)

Hardware (or a third party) requests a scheduling optimisation:
```javascript
{ "jsonrpc": "2.0",
  "method": "get_schedule",
  "params": {"dev_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
             "target": "battery",
             "steps_ahead": 12,
             "resolution_in_minutes": 15},
  "id": null
}
```

Server responds:
```javascript
{"jsonrpc": "2.0", 
 "result": { "head_timestamp": "2015-10-21T15:00:00+0100", 
             "fcast_0": 200.1,
             "fcast_1": 200.1,
             ..........
             "fcast_12": 200.1},
 "id": null
}
```