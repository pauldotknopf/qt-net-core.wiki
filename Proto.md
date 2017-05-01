# Qt

## Qml
```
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

        public void Dispose()
        {
        }
    }
}
```