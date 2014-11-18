One of the best pieces of this framework is to enable you to isolate the creation of the resources that you need when your application loads up. A series of classes help you build your storage story easily and quickly.

### [Queue](https://github.com/jefking/King.Service.ServiceBus/blob/master/King.Service/Data/StorageQueue.cs)
Initialize queue; creates queue if it doesn't already exist
```
var queue = new StorageQueue("queue", "UseDevelopmentStorage=true");
new InitializeStorageTask(queue);
```