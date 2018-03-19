# **LiveQL** 
LiveQL is an experimental library for implementing live queries in GraphQL.

It works via data subscriptions. A client subscribes to data with a GraphQL directive and is notified as soon as that data is mutated. This works by assigning a unique handle to a particular query, caching the data resolved from that query in a reactive data layer, and pushing updates as data is mutated over a WebSocket connection. 

Live queries are difficult to implement because GraphQL does not enforce any rules on the resolution process of a query or mutation. We've added a few rules on top of GraphQL that will be necessary to use LiveQL. More on that on the _rules_ page.

## **Example**
Let's run through an example with LiveQL.

Let's say that you're running a reddit-like internet forum site. Users can post topics on the site and comment on topics that other users have posted. They can even comment on comments. They can also like and unlike topics and comments. 

You might send a query that looks like this to fetch a list of topics when a user logs in. 
```graphql
query @live{
  Topics {
    id
    author 
    text
  }
```
This will query will hit your GraphQL endpoint and run through the `liveql.process` middleware. This middleware looks for the `query` keyword and the `@live` directive, indicating that the client wishes to subscribe to the data in this request. The query is hashed with any variables that may have been sent with the request and stored in a subscribers object within LiveQL. The hash is used to subscribe the client to data as it is resolved. 

The handle is stored in a place that will eventually be accessible to the directive resolvers. The next LiveQL function that gets involved is `liveql.server`. This function creates a GraphQL server and sets up the live resolver. It takes the same parameters as `graphqlExpress` from Apollo tools. 

Example using Express.
```javascript
app.use('/graphql', liveql.process, liveql.server({ schema }));
app.get('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
```
Now the resolvers begin to fire. Check out this [link](http://graphql.org/learn/execution/) if you're not familar with the GraphQL resolution process.
