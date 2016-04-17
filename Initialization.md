One of the best pieces of this framework is to enable you to isolate the creation of the resources that you need when your application loads up. A series of classes help you build your storage story easily and quickly.

### Queue
Initialize queue; creates a queue if it doesn't already exist
```
new InitializeStorageTask(new BusQueue("queue", "Connection String"));
```

### Topic
Initialize topic; creates a topic if it doesn't already exist
```
new InitializeStorageTask(new BusTopic("topic", "Connection String"));
new InitializeStorageTask(new BusTopic("topic", "Connection String", "subscription", "filter"));
```

### Hub
Initialize hub; creates a hub if it doesn't already exist
```
new InitializeStorageTask(new BusHub("hub", "Connection String"));
```