# WorkerManagerService

### create Worker
- Create Worker-Script in ```/js/worker/``` like ```example.js```.

### get worker
This will create a new Worker, if it does not yet exist.
```example```-Worker will call script ```/dist/worker/example.js```. (Be careful with your key)

```js
import WorkerManagerService from './Services/WorkerManagerService.js';

let exampleWorker = WorkerManagerService.getWorker('example');
```

### send a event
Post will return a Promise, so that this works look at ```postMessage``` in ```implement a worker```
```js
this.mapWorker
            .post({
                foo: 'bar'
            })
            .then((event) => {
                console.log(event);
            });
```

### implement a worker
In this Dokumentation it will be ```example.js```

```js
self.addEventListener('message', function(event) {
    let [eventKey, options] = event.data;

    // Send to frondend.
    self.postMessage({
        eventKey, // This is needed for Promise-resolve
        data: {
            vertices: options.vertices
        }
    });
}, false);
```