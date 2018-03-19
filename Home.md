# LiveQL 
LiveQL is an experimental library for implementing live queries in GraphQL.

Its main abstraction is a system where a client can subscribe to data via a GraphQL directive and be notified as soon as that data is mutated. This works by assigning a unique handle to a particular query, caching the data resolved from that query in a reactive data layer, and pushing updates as data is mutated. 

