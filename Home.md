# **LiveQL** 
LiveQL is an experimental library for implementing live queries in GraphQL. A live query is an ongoing contract that always reflects the current state of server-side data. GraphQL natively supports an event-based subscription model for sending clients real-time updates. Live queries are different in that they subscribe directly to the data rather than to the events that change it.

A client initiates a live query by specifying the data to which it will subscribe. When a live query hits the GraphQL server, a unique handle is assigned to that query and the data resolved from that query is cached in a reactive data layer. As that data mutates, updates are sent to its subscribers via a WebSocket connection.

Live queries are difficult to implement because GraphQL does not enforce any rules on the resolution process of a query or mutation. We've added a few rules on top of GraphQL that will be necessary to use LiveQL.

## **Example**
Let's run through an example with LiveQL.

Let's say that you're running a reddit-like internet forum. Users can post topics on the site and comment on topics that other users have posted. They can also like and unlike topics and comments. 

You might send a query that looks like this to fetch a list of topics when a user logs in. 
```graphql
query @live{
  Topics {
    id
    author 
    text
  }
```
This query will hit your GraphQL endpoint and run through the `liveql.process` middleware. This middleware looks for the `query` keyword and the `@live` directive, indicating that the client wishes to subscribe to the data in this request. The query is hashed with any variables that may have been sent with the request and stored in a subscribers object within LiveQL. The hash is used to subscribe the client to data as it is resolved. It is sent back to the client as part of the initial GraphQL response. If another client were to make an identical query, it would hash to the same value and that client would also be notified through the same channel if any of the subscribed data was modified.

The `liveql.server` function fires next. This function creates a GraphQL server and sets the context for the directive resolvers. It takes the same parameters as [graphqlExpress](https://github.com/apollographql/apollo-server) from Apollo tools. 

Example using Express.
```javascript
app.use('/graphql', liveql.process, liveql.server({ schema }));
app.get('/graphiql', graphiqlExpress({ endpointURL: '/graphql' }));
```
Now the resolvers begin to fire. Check out this [link](http://graphql.org/learn/execution/) if you're not familar with the GraphQL resolution process.

In order to make this work in this version of LiveQL, you must define a directive `@live` (it can be named something else, see `liveql.config` docs) on FIELD_DEFINITION in the schema. We're looking into revamping this in a future release. 

Any queries that can be live, as well as the fields that will resolve data to which a client can subscribe, must be tagged with the `@live` directive in the schema. If a parent field in a query is not marked `@live` in the schema but its children are, the live resolver will skip over the children and their data will not be added to the reactive data layer; there must be a complete chain of fields marked `@live` from the top-level query to any live field. Additionally, mutations that could change live data should be marked `@live` in the schema as well. Tagging the schema in this way gives the API engineer complete control over the data that a live query can access.

Here's an example of a schema written on the server. 
```javascript
// Type definitions.
const typeDefs = `
  # Define "live" directive in the schema.
  directive @live on FIELD_DEFINITION

  # Queries that can be live should be marked with "@live" on the schema.
  type Query {
    Topics: [Topic] @live
    Topic(id: ID!): Topic @live
    Comments: [Comment]
    Comment(id: ID!): Comment
  }

  # Mutations that can change data in a live query should be marked with "@live".
  type Mutation {
    updateTopic(id: ID!, text: String!): Topic @live
    createComment(topic: ID!, text: String!, author: String!): Comment @live
    updateComment(id: ID! text: String!): Comment @live
    deleteComment(id: ID!): Comment @live
  }

  # Fields that can be live should be marked with @live in the schema.
  type Topic {
    id: ID! @live
    author: String! @live
    text: String! @live
    comments: [Comment] @live
  }
  
  # A dependency needs to have a reference to its parent. 
  type Comment {
    id: ID! @live
    author: String! @live
    text: String! @live
    topic: Topic  @live
  }
`;
```
In our example query above, the resolution begins with the root level query resolver `Topics`. That resolver returns an array of `Topic` types. Each `Topic` type needs to resolve an `id`, `author`, and `text`. The `id` field is especially important for LiveQL because we use that as a unique identifier for that specific `Topic`. Any time you query or mutate a specific object type in GraphQL you need to give us a unique identifier for that field. 

As the resolution process continues for this query, the resolved data is added to our reactive data layer with a reference to the handle that identifies this query. 

Here's how a single topic might look in the reactive data layer.
![RDL Diagram](https://i.imgur.com/o7aHfoc.png)

The `uid` is the unique identifier for that object. In this version of LiveQL, that identifier needs to be unique across all object types (e.g. a `Topic` and `Comment` cannot both have an id of 1).

The data is nested under the `uid` property. Each ellipse represents the name of the field being resolved, and the value is an object that stores the data returned from the resolver and a list of the queries subscribed to that data.

After the entire query is resolved, the LiveQL formatResponse function will fire. This function looks at the notification queue and reruns any subscribed queries. The results of those queries are broadcasted to their handles, which each client subscribed to a query will be listening to.

Consider the following Live query:

```graphql
query @live{
  Topic(id: "1") {
    id
    text
    author
    comments {
      id
      author
      text
    }
  }
}
```
In this example, we have subscribed to the id, text, author and comments fields for the Topic with id '1', as well as to the id, author and text of all its Comments. We'll say that one of these Comments has an id of '7'. We haven't mutated any data, so this function simply returns the result of the query with the handle.

Now let's make a mutation.

```graphql
mutation {
  updateComment(id: "7", text: "This is the new comment text!") {
    id
    text
    author
  }
}
```

We marked this mutation with the `@live` directive in the schema, so this mutation might mutate data that has subscribers.
Our live resolver would diff the text value of the updated `Comment` against the current value stored in the reactive data layer. Since it's different, the RDL would update and we would automatically rerun the live query we made earlier.

LiveQL can't handle all mutations so easily. Specifically, additions pose a problem. Consider the following mutation:

```graphql
mutation {
  createComment(topic: "1", text: "testing1", author: "me") {
    id
    text
    author
    topic {
      id
    }
  }
}
```

This particular mutation adds a GraphQL object as a new child of another object. In this case, the `Comment` is a child of a `Topic`. Because this comment didn't exist when we ran our live query earlier, that query isn't automatically subscribed to it like it was in the last example.

Because the `Topic` type's comments field depends on the `Comment`, you need to request a reference to the `uid` and comments field of the `Topic` in your Mutation.

When LiveQL sees a reference to another object, it adds all the queries subscribed to that particular object to the notification queue.

In general, when a mutation adds new data with LiveQL, you must return the `uid` and all the fields that were updated with the mutation in order to receive updates for that data. If the mutation affects the reference between objects, the `uid` of those references should be returned as well.

In our example above, we're creating a `Comment` for a `Topic` with a `uid` of '1'. As LiveQL runs through the resolution of this mutation, it will notice the reference to the `Topic` and add all queries subscribed to that object to the notification queue. 

After the entire mutation is resolved, the `liveql.socketNotify` function runs. That function will loop through the queue of subscribers, rerun the associated queries, and broadcast the results to the handles. 

This is essence of GraphQL. The client subscribes to data in a live query, and as that data changes, the client is notified. The specific event that changes the data is unimportant, just the fact that the data changed.