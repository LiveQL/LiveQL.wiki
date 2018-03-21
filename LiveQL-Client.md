The page contains all the documentation for the functions needed on the client. 
### **setup**
Import the LiveQL client library.
````javascript
import liveClient from 'liveqlClient'
````
Direct client-side socket connection to your server
````javascript
liveClient.connect('https://yourserver.com')
````

### **Receiving Real-Time Data on the Client in Three Steps**
The client makes an http request with the query marked @live.
```graphql
query @live{
  Topics {
    id
    author 
    text
  }
```
In the response body the client will receive a property with the key 'handle', that property value and a callback function is passed to the liveClient.on function.
```javascript
liveClient.on(response.body.handle, yourCallback)
```
The client is now set up to receive real-time data via the provided callback function which will be invoked anytime there has been a change in the data marked live.
```javascript
function yourCallback(data) {
  //Do what you want with your data here
}
```

### **Important Notes**
* **@live**: Queries must be marked with @live on the client and the server.