# Introduction to Object Oriented Analysis and Design (OOAD)

## Design Principles
**SOLID** :
1. **Single Responsibility** : One class should have one and only one responsibility
1. **Open Close Principle** : Software components should be open for extension, but closed for modification.
1. **Liskov’s Substitution** : Derived types must be completely substitutable for their base types.
1. **Interface Segregation** : Clients should not be forced to implement unnecessary methods which they will not use.
1. **Dependency Inversion** : Depend on abstractions, not on concretions.
## Best Practices 
1. **High Cohesion** : Keep parts of a code base that are related to each other in a single place
1. **Loose coupling** : Separate unrelated parts of the code base as much as possible.
1. **DRY** ( Don’t Repeat Yourself) : Code reuse. Don’t reinvent the wheel. Use tried and tested libraries wherever possible.
1. **KISS** (Keep It Simple Stupid) : Most systems work best if they are kept simple rather than made complicated; therefore, simplicity should be a key goal in design, and unnecessary complexity should be avoided.
1. **YAGNI** (You Aren’t Gonna Need It) : Don’t design assuming future requirements, which often might not really come. Optimize your code and design for the requirements you have today. 
1. **SLAP**  (Single Level of Abstraction Principle) : Code within a given segment/block should be at the same level of abstraction. Functions should do just one thing, and they should do it well. For example. a function doing form validation should not make I/O calls.


***
NOTE : Please refer the code for examples on each of the **SOLID** principles