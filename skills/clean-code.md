---
name: clean-code
description: SOLID, Clean Code, KISS, YAGNI and DRY guidance with Clean Architecture layering. Use when designing, writing, refactoring or reviewing classes, functions and modules, and when a HerdHound clean-code rule warns about an edit.
---

# Clean code

When principles conflict, prefer the **simplest** code that solves today's problem (KISS beats speculative SOLID).

## SOLID
- **S: Single Responsibility.** One reason to change per class or module. Name it after its job, e.g. `InvoiceNumberFormatter`, not `InvoiceHelper`. Never use `*Manager`, `*Helper`, `*Utils`, `*Misc` or `*Common` names. Keep files under 400 lines.
- **O: Open/Closed.** Add a new implementation, handler or strategy instead of growing a `switch` on a type or kind, or an `instanceof` / `isinstance` chain.
- **L: Liskov Substitution.** An implementation honours the whole base contract. No `throw NotSupported` / `NotImplemented` and no empty overrides. If it can't, narrow the interface or use composition. For abstract methods use `abstract` or `@abstractmethod`.
- **I: Interface Segregation.** Small role interfaces. Ten or more methods is too many.
- **D: Dependency Inversion.** Take abstractions through the constructor and wire them in the composition root.
  - No `new HttpClient()`, `new SqlConnection()` or `new FooRepository()` inside classes.
  - No `GetRequiredService<T>()` outside the composition root.
  - No static `Instance` singletons.

## Clean Architecture layers
```
Presentation (Api/Web/UI) ─┐
Infrastructure ────────────┼──▶ Application ──▶ Domain
```
- **Domain** imports nothing from other layers or frameworks.
- **Application** imports Domain only, and defines the interfaces (ports) that Infrastructure implements.
- Neither imports an ORM, HTTP client, web or UI framework, Infrastructure or Presentation.

## Clean Code
- **Names** reveal intent: `pendingOrders`, `retryDelay`. Never `tmp`, `foo`, `obj`, `data2`, `x1` or `doStuff`.
- **Functions** do one thing:
  - at most 5 parameters (use a parameter object beyond that)
  - no boolean flag parameters (write two functions, or use an enum)
- **Nesting** stays at 4 levels or fewer. Use guard clauses and early returns.
- **No magic numbers:** use named constants, enums, `TimeSpan`/`Duration` or configuration.
- **Lines** stay at 140 characters or fewer.

## KISS / YAGNI / DRY
- No nested ternaries, no `eval`/`exec`/`new Function`, and no reflection tricks where a direct call works.
- No stacked pattern names (`FactoryFactory`, `BuilderProvider`). Add an abstraction only when a second real use exists.
- No code "for future use" or "just in case".
- Don't copy a function to `fooCopy`, `foo_v2` or `foo_old`. Change the original, or extract the shared part. Don't merge code that only looks alike but changes for different reasons.

HerdHound warns (never blocks) on these smells. Treat a warning as a prompt to look: fix the code, or tell the user why the smell is justified here. `herdhound harness explain <Smell>` shows the details.
