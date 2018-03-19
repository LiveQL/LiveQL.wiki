The page contains all the documentation for the functions needed on the Express server.

### **config**
> The `config` object has two public methods: `set` and `get`.<br />
> <br />
> The `config.get` method returns the LiveQL config object. <br />
> The `config.set` method returns the LiveQL config object and takes two optional parameters:
>* `uid` {String}: The identifer that is returned with live objects (ex: 'id'). Default is 'id'.
>* `directive` {String}: The live directive identifier (ex: 'live'). Default is 'live'. 

### **server**