One of the best pieces of this framework is to enable you to isolate the creation of the resources that you need when your application loads up. A series of classes help you build your storage story easily and quickly.

### [Queue](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/InitializeBusQueue.cs)
Initialize queue; creates a queue if it doesn't already exist
```
var queue = new BusQueueSender("queue", "Connection String");
new InitializeBusQueue(queue);
```

### [Topic](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/InitializeTopic.cs)
Initialize topic; creates a topic if it doesn't already exist
```
new InitializeTopic("topic", "Connection String");
```

### [Hub](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/InitializeHub.cs)
Initialize hub; creates a hub if it doesn't already exist
```
new InitializeHub("topic", "Connection String");
```