### Use Case
When you need an action to occur at a specific time. This is a great way to control the timing of operations and control the time of execution.

### Resolution
Resolution is the ~Millisecond under normal operation, timing can change when Service Bus queue is under load, or failures are occurring.

In order to make this happen, the message is dequeued seconds before the server will take action. When the message is dequeued, the thread is put to sleep and wakes up near to the time when work is to be done.

### Classes
Queue to Buffer
```
var queue = new BusQueueSender("Name", "Connection String");
await queue.SendBuffered(model, DateTime.UtcNow.AddSeconds(30));
```

Capture Events
```
var queue = new BusQueueReciever("Name", "Connection String");
new BufferedReciever<Model>(queue, new EventHandler())
```
