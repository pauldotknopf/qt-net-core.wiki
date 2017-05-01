# Qt

## Qml
```javascript
NetCore {
    id: netcore
    base: "Somewhere.InNet.Model, Somewhere.InNet"
}

//Call methods
function getData() {
    //Asynchronous
    netcore.call('Model.TestMethod', [], function(result) {
        console.log(result)
    })
    //Synchronous
    var result = netcore.call('Model.TestMethod', [])
    console.log(result)
}

//Get events
function registerForEvent() {
    netcore.setHandler('event_name', eventCallback)
}

//Callback function for the event
function eventCallback() {
    console.log('Event occurred')
}

//Method that triggers the event
function doSomething() {
    netcore.call('Model.TestEventMethod', [], function(result) {})
}
```
## C#
```c#
namespace Somewhere.InNet
{
    public class Model : IDisposable
    {
        public Model()
        {

        }

        public Task TestMethod()
        {
        }

        public Task TestEventMethod()
        {
            NetCore.send('event_name');
        }

        public void Dispose()
        {
        }
    }
}
```