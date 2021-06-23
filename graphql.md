# What is it?

- A query language for APIs, and a server-side runtime for executing queries using a type system defined for data
- Not a replacement for REST (see tradeoffs)
- Is transport layer agnostic

# Benefits

- More efficient retrieval of data by enabling fetching of multiple (potentially nested) resources in a single request
  - Only data requested by client is returned 
  - Avoids (n+1 requests issue)
- No need to adjust API when product requirements/design change

# Tradeoffs

- Every request is a HTTP POST to a single resource, thus HTTP caching cannot be used
- https://phil.tech/2017/graphql-vs-rest-overview/
- [A no nonsense GraphQL and REST comparison by Phil Sturgeon](https://www.youtube.com/watch?v=vgm_uGmspMI)

# Concepts

## Schema Definition Language (SDL)

```
type Person {
  name: String!
  age: Int!
  posts: [Post!]!
}

type Post {
  title: String!
  author: Person!
}
```
- The exclamation mark denotes a field is mandatory
- Relationships are expressed by referencing type names

## Queries

- 'allPersons' is the root field of the following query
    ```
    {
      allPersons {
        name
      }
    }

    {
      "allPersons": [
        { "name": "Johnny" },
        { "name": "Sarah" },
        { "name": "Alice" }
      ]
    }
    ```

- Queries can specify arguments
    ```
    {
      allPersons(last: 2) {
        name
      }
    }
    ```

- Schema for the query

    ```
    type Query {
      allPersons(last: Int): [Person!]!
    }
    ```

## Mutations

- Can be defined for:
  - Creating
  - Updating
  - Deleting

- Creation example
    ```
    mutation {
      createPerson(name: "Bob", age: 36) {
        name
        age
      }
    }

    "createPerson": {
      "name": "Bob",
      "age": 36,
    }
    ```
  - Note that the creation mutation also specifies the fields to return in response

- Identity is a first class concept and can be specified in types and queries
    ```
    type Person {
      id: ID!
      name: String!
      age: Int!
    }

    mutation {
      createPerson(name: "Alice", age: 36) {
        id
      }
    }
    ```

- Schema for the mutation
    ```
    type Mutation {
      createPerson(name: String!, age: Int!): Person!
      updatePerson(id: ID!, name: String!, age: Int!): Person!
      deletePerson(id: ID!): Person!
    }
    ```

## Subscriptions

- Subscribing to new object creation example
    ```
    subscription {
      newPerson {
        name
        age
      }
    }
    ```

- Schema for the subscription
    ```
    type Subscription {
      newPerson: Person!
      updatedPerson: Person!
      deletedPerson: Person!
    }
    ```

# Use Cases

## Options

1. GraphQL server with a connected database
2. GraphQL server to integrate existing system
3. GraphQL server hybrid approach with a connected database and integrate existing system

## Resolver functions

- Queries/mutations consist of fields
- The server has one resolver function per field
- These functions fetch the data for the field
- Most server implementations provide default resolvers so that resolver functions don't need to be provided for every field
- An example query:
    ```
    query {
      User(id: "123") {
        name
        friends(first: 5)
          name
          age
      }
    }
    ```
- Resolvers for example:
    ```
    User(id: String!): User
    name(user: User!): String
    age(user: User!): Int
    friends(first: Int, user: User!): [User!]!
    ```

# Clients

## Overview

- Declarative data fetching approach
  - Describe data requirements
  - Display info
- Transport layer details handled by client 
- Intention is to more closely use client with UI
- Examples of clients: 
  - [Relay](https://relay.dev/)
    - Opinionated
    - Has the concept of fragments (reusable field declarations), to DRY up queries and mutations
    - Generates types from schema (in TypeScript), rather than depending on literal string declaration for queries and mutations
    - Its not React-specific, but has React bindings
    - The [sample app](https://codesandbox.io/s/relay-sandbox-nxl7i?from-embed=&file=/src/index.tsx) is most insightful
    - [More details](https://hasura.io/blog/deep-dive-into-relay-graphql-client/)
  - [Apollo](https://github.com/apollographql/apollo-client)
    - Also has native clients for iOS and Android
    - Supports fragments
- Clients support caching
  - Data is normalized before caching
    - Potentially nested query results get flattened and the store will only contain individual records that can be referenced with a globally unique ID
- Aliases to avoid naming clashes
  - GraphQL allows multiple queries in a single request
  - Naming issues can be encountered if multiple queries ask for the same fields
    ```
    query {
      User(id: "1") {
        name
      }
      User(id: "2") {
        name
      }
    }
    ```
  - Aliases can be specified to avoid this issue:
    ```
    query {
      first: User(id: "1") {
        name
      }
      second: User(id: "2") {
        name
      }
    }
    ```
- Introspection
  - Clients can query details of the schema
    ```
    query {
      __schema {
        types {
          name
        }
      }
    }
    ```

# Servers

## Overview

- Batched resolving 
  - Optimises fetching such that the same item is retrieved only once to satisfy a query
  - Libraries such as [DataLoader](https://github.com/facebook/dataloader) make this possible
- Default arguments
  - Each field can accept zero or more arguments
  - Arguments can have default values, typically used with optional arguments
    ```
    type Query {
      allUsers(olderThan: Int = -1): [User!]!
    }

    query {
      allUsers(olderThan: 30) {
        name
        age
      }
    }
    ```
- Advanced schema types
  - Enums
  - Interfaces
  - Union Types
    ```
    type Adult {
      name: String!
      work: String!
    }

    type Child {
      name: String!
      school: String!
    }

    union Person = Adult | Child
    ```
- Security: Maximum Query Depth
  - Prevent clients from issuing complicated/expensive queries by limiting graph depth

# Tools

- [graphiql](https://github.com/graphql/graphiql)
- [graphql-playground](https://github.com/graphql/graphql-playground)
- [graphql-config](https://github.com/kamilkisiela/graphql-config)

# Specification

https://spec.graphql.org/

# Example Implementations

- [Buildkite](https://buildkite.com/docs/apis/graphql-api)
- [GitHub](https://docs.github.com/en/graphql)

# Tutorials

- https://www.howtographql.com/