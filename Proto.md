This page contains some working ideas of what the API will look like.

# Qt

## Qml
```javascript
NetCore {
    id: netcore
    base: "Somewhere.InNet.Model, Somewhere.InNet"
    Component.onCompleted {
        setHandler('TestEvent', function(result) {
            console.log(result)
        })
    }
}

// Call methods
function getData() {
    netcore.call('TestMethod', ["test paramters", 1], function(result) {
        console.log(result)
    })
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

        public Task TestMethod(string testParam1, int testParam1)
        {
        }

        public EventHandler<int> TestEvent;

        public void Dispose()
        {
        }
    }
}
```