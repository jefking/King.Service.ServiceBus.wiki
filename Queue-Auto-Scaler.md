### Use Case
You have a queue where you need to dequeue more often than a message a second, and typical usage varies greatly. You can choose to dequeue single messages, or messages in batches. Each scale unit is governed by a number of messages, i.e. for every 10 messages in the queue run an additional dequeuer.

This is also really beneficial when you have multiple environments, where CI and QA don't generally have the load of production, they will scaled back to a single dequeuer and production will run multiple dequeuers.

### [Sample Code](https://github.com/jefking/King.Service.ServiceBus/blob/master/Demo/King.Service.ServiceBus.WorkerRole/Scalable/ScalableQueue.cs)
#### [Queue Auto Scaler](https://github.com/jefking/King.Service/blob/master/King.Service/QueueAutoScaler.cs)
```
public class ScalableQueue : QueueAutoScaler<Configuration>
{
    public ScalableQueue()
        : base(new BusQueueReciever("name", "connection"))
    {
    }
    public override IEnumerable<IScalable> ScaleUnit(Configuration data)
    {
        var queue = new BusQueueReciever("name", "connection");
        var dequeue = new BusDequeue<ExampleModel>(queue, new ExampleProcessor());
        yield return new BackoffRunner(dequeue);
    }
}
```

For more information about the auto scaling capabilities: [view here](https://github.com/jefking/King.Service/wiki/Auto-Scaler).