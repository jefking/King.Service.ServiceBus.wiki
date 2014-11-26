### Use Case
If you are working with data that is time sensitive and want to handle it as it comes in; this is in contrast to polling a queue for work. The great advantages are execution is event driven and when there are no items being added to the queue your server will be idle.

### [Bus Events](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/BusEvents.cs)
```
var queue = new BusQueueReciever("Name", "Connection String");
new BusEvents<ExampleModel>(queue, new EventHandler());
```