The page contains the LiveQL server function documentation. Here's an example using Express.

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const { graphiqlExpress } = require('apollo-server-express');

const { liveqlProcess, liveqlServer, liveqlSocket } = require('liveql');

const schema = require('./schema');

const app = express();

// WebSocket server.
const server = require('http').createServer(app);
liveqlSocket(server, schema);

app.use(bodyParser.json());

// Call liveqlProcess before liveqlServer.
app.use('/graphql', liveqlProcess, liveqlServer({ schema }));
app.get('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));

app.listen(5000);
console.log('Listening on port 5000');
```

### **liveqlConfig**
The `liveqlConfig` object has two public methods: `set` and `get`.<br />
<br />
The `config.get` method returns the LiveQL config object. <br />
The `config.set` method returns the LiveQL config object and takes two optional parameters:
* `uid` {String}: The identifer that is returned with live objects (ex: 'id'). Default is 'id'.
* `directive` {String}: The live directive identifier (ex: 'live'). Default is 'live'. 

### **liveqlServer**
The `liveqlServer` function wraps around Apollo server `graphqExpress` and takes all the same parameters. 
LiveQL server can be configured with an options object with the following fields:
* **schema**: the GraphQLSchema to be used
* **context**: the context value passed to resolvers during GraphQL execution
* **rootValue**: the value passed to the first resolve function
* **formatError**: a function to apply to every error before sending the response to clients
* **validationRules**: additional GraphQL validation rules to be applied to client-specified queries
* **formatParams**: a function applied for each query in a batch to format parameters before execution
* **formatResponse**: a function applied to each response after execution
* **tracing**: when set to true, collect and expose trace data in the Apollo Tracing format
* **logFunction**: a function called for logging events such as execution times
* **fieldResolver**: a custom default field resolver
* **debug**: a boolean that will print additional debug logging if execution errors occur
* **cacheControl**: when set to true, enable built-in support for Apollo Cache Control

### **liveqlSocket**
The `liveqlSocket` function sets up the WebSocket server and stores a reference to the GraphQL schema. It takes two parameters:
* `server`: The HTTP server object.
* `schema`: The GraphQL schema object. 

### **liveqlProcess**
The `liveqlProcess` middleware runs before the `liveqlServer` function. It looks for the live directive in the query. If present, the query is hashed and that hash is used to subscribe the query to data during the resolution process. 

