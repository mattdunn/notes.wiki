# Part 1: Understanding the domain

## Introducing DDD

- DDD guidelines
  - focus on business events and workflows rather than data structures
  - partition problem into smaller subdomains
  - create a model for each subdomain
  - develop a ubiquitous language

- domain events
  - always in past tense as they describe something that has happened

- event storming
  - identify domain events and workflows triggered by those events

- commands
  - imperative "do the thing"
  - are a request that may succeed or fail
  - succssful commands result in workflows where events are created
  - an event triggers a command which triggers a workflow which can result in further events

- bounded contexts
  - problem space is original domain
  - solution space is domain model representing whats salient for required system
  - partitioned domain model in solution space results in bouned contexts e.g. billing domain, shipping domain

- context maps
  - show relationships between bounded contexts

## Understanding the domain

- Example workflow: Place Order
  - Input: Order Form
  - Input: Product Catalog
  - Output: Order Placed event (to notify billing and shipping)
  - Side effects: Send order acknowledgement to customer

## A functional architecture

- contracts between bounded contexts
  - shared kernel: two contexts share the same domain: up to all of the teams involved to collaborate
  - consumer driven contract: consumer specifies expectations of providing context, which can evolve independently
  - conformist: the providing context dictates what the consumer will receive

- anti-corruption layer (ACL)
  - typically used when communicating with external system

- context map with relationships
  - draw a domain context map illustrating the contracts between contexts

# Part 2: Modeling the domain

## Modeling workflows as pipelines

- Sometimes referred to as Transformation-Oriented Programming
- Long running workflows sometimes called Sagas (require user input, multiple stages, can be undone (compensatory transaction model), failure management pattern)
- Specify function dependencies early in parameter order so dependencies can be partially applied

# Part 3: Implementing the pipeline

- Use adapter functions to transform a function from one shape to another (in terms of the types/number of parameters it requires, and what it returns)
- Lift disparate types into a common type e.g. a common event type consisting of all possible events
- Use partial application to supply dependencies to a function

## Handling Errors

- Functions which have both a success and failure flow are known as switch (monadic) functions
- [Railway-oriented programming](https://www.slideshare.net/ScottWlaschin/railway-oriented-programming)
- To combine multiple functions that have success and failure flows, use an adapter function to convert a function that only accepts success-related input to also accepting failure input
  - In a failure is encountered, further evaluation of success case functions in the pipeline are skipped
- Depends on having the same error/exception type for all combined functions
- Can be achieved with bind:
```
let bind swithFn twoTrackInput = 
match twoTrackInput with
| Ok success -> switchFn success
| Error failure -> Error failure
```
  or map:
```
let map f aResult = 
match aResult with
| Ok success -> Ok(f success)
| Error failure -> Error failure
```