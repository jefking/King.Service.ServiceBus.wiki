### Use Case
Use the Dequeue classes to simplify your implementation; providing you with standard error and message handling.

There are two actors for you to think about, the dequeue class which handles the actual dequeuing and de-serialization from the queue; and secondly a simple processing class to handle what you would like to do with the dequeued model.

### Classes
There are a couple ways to dequeue your data:
* [BusDequeue\<T\>](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/BusDequeue.cs)
* [BusDequeueBatch\<T\>](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/BusDequeueBatch.cs)

### [Sample Code](https://github.com/jefking/King.Service.ServiceBus/tree/master/Demo)
#### [Service Bus Dequeue](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service.ServiceBus/BusDequeue.cs)
```
class MyDequeue : BusDequeue<Model>
{
    public MyDequeue(string connectionString)
        : base("queue", connectionString, new MyProcessor())
    {
    }
}
```
#### [IProcessor](https://github.com/jefking/King.Service/blob/master/King.Service/Data/Interfaces.cs)
```
class MyProcessor : IProcessor<Model>
{
    public Task<bool> Process(Model data)
    {
        // Process/store model here
        return Task.FromResult<bool>(true);
    }
}
```