## What are the four rules?

From [Kent Beck](https://martinfowler.com/bliki/BeckDesignRules.html) when creating XP:

1. Tests pass
2. Express intent
3. No duplication (DRY)
4. Small

They're in priority order, there is tension between 2 and 3.

They [iterate over each other](https://blog.thecodewhisperer.com/permalink/putting-an-age-old-battle-to-rest)

### Expresses Intent

An important quality of a codebase is how quickly you can find the part of code you need to change.

Over time, classes and methods can become cluttered with unrelated behaviours, making it difficult to name things with sufficient intent. This is an indicator that refactoring is required.

### No duplication

This refers to knowledge duplication, rather than code duplication.

DRY: "Every piece of knowledge should have one and only one representation". This rule has also been expressed as "Once and Only Once"

## Examples of applying the rules to Conways Game of Life

- Test names should influence an object's API

