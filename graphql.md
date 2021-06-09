# What is it?

- A query language for APIs, and a server-side runtime for executing queries using a type system defined for data
- Not a replacement for REST (see tradeoffs)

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

# Example Implementations

- [Buildkite](https://buildkite.com/docs/apis/graphql-api)
- [GitHub](https://docs.github.com/en/graphql)

# Up to

https://www.howtographql.com/basics/3-big-picture/