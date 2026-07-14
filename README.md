# Java Design Patterns

A hands-on implementation of classic Gang of Four (GoF) design patterns in Java, organized by category, plus a small Spring Boot module showing how the Factory pattern applies in a real Spring context.

## Why this repo

Reading about a pattern and implementing it are different skills. This repo is my practice ground for working through the GoF catalog with small, focused, runnable examples — each pattern gets its own package with a `Main` class you can run directly to see the behavior, rather than a single wall-of-text writeup.

## Patterns covered

### Creational
| Pattern | What it solves |
|---|---|
| Singleton | Ensuring a single shared instance (`DatabaseContext`) |
| Factory Method | Delegating object creation to subclasses (`DocumentFactory` producing `PDF`/`Excel`) |
| Abstract Factory | Creating families of related objects (light/dark themed UI components) |
| Builder | Constructing complex objects (`Product`) step by step |
| Prototype | Cloning existing objects instead of rebuilding them (`Car`, `Brand`) |

### Structural
| Pattern | What it solves |
|---|---|
| Adapter | Making incompatible interfaces work together (`RedisAdapter` wrapping `RedisCaching`) |
| Bridge | Decoupling an abstraction from its implementation (`Message` types × `Sender` channels) |
| Composite | Treating individual objects and groups uniformly (`Employee` hierarchies) |
| Decorator | Adding behavior without subclassing (`PremiumUserDecorator`) |
| Facade | Providing a simple entry point over a complex subsystem (`OrderFacade` coordinating customer/payment/product services) |
| Flyweight | Sharing common state across many objects (`ShapeFactory`) |
| Proxy | Controlling access to another object (`ExampleServiceProxy`) |

### Behavioral
| Pattern | What it solves |
|---|---|
| Chain of Responsibility | Passing a request along a chain of handlers (two examples: a logging chain and an order-processing chain) |
| Command | Encapsulating a request as an object (`CreateOrderCommand`, `UpdateOrderCommand`) |
| Mediator | Centralizing communication between objects (`ChatMediator`) |
| Observer | Notifying dependents of state changes (binary/octal/hex observers reacting to one subject) |
| State | Changing behavior based on internal state (`NewOrderState` → `ShippedState` → `DeliveredState`) |
| Strategy | Swapping algorithms at runtime (`PayWithCreditCard` vs `PayWithPayPal`) |
| Template Method | Defining a skeleton algorithm with overridable steps (digital vs physical product processing) |
| Null Object | Avoiding null checks with a no-op implementation (`StubLogger`) |
| Dependency Injection | Decoupling a class from its dependencies' construction (constructor-based DI example, outside a framework) |

Each package under `src/main/java` is self-contained and runnable via its own `Main.java`.

## Spring Boot demo module (`/demo`)

A small separate Spring Boot app showing the Factory pattern combined with Spring's `ApplicationContext`: `ProductServiceFactory` resolves a `BasicProductService` or `AdvancedProductService` bean at runtime based on an input type, instead of hardcoding `new`. This is closer to how factories tend to show up in real Spring codebases than the plain-Java example above.

## Running

Each pattern's `Main.java` can be run directly from your IDE, e.g.:
```

## From src/main/java

java behavioral/strategy/Main.java

```
For the Spring Boot demo module:
```

cd demo

mvn spring-boot:run

```
## Tech

- Java
- Maven
- Spring Boot (demo module only)
