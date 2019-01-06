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