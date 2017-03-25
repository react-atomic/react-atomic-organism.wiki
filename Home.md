Some Relate Project

## Ajax
### Form Serialize
   * https://www.npmjs.com/package/form-serialize

### Worker
   * Simple worker
      * https://github.com/mdn/simple-web-worker
   * Work loader
      * https://npm.im/worker-loader
      * https://github.com/webpack/worker-loader
   * Work loader Sample
      * https://github.com/twinone/rubik-web/blob/dev/assets/solver_cubejs_worker.js
   * https://github.com/react-atomic/react-atomic-organism/blob/master/packages/organism-react-ajax/src/stores/ajaxStore.js#L40-L53
```
        if (window.Worker) {
            require(['worker-loader!../../src/worker'],(workerObject)=>{ 
                worker = workerObject();
                initWorker(worker);
            });
        } else {
            require(['../../src/worker'],(workerObject)=>{ 
                worker = workerObject; 
                initWorker(worker);
                isWorkerReady = true;
            });
        }
```