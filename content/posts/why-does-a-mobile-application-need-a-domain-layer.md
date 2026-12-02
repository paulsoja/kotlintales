---
title: "Why Does a Mobile Application Need a Domain Layer?"
date: 2026-12-01
commentsId: "domain-layer-01"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 1
---

*Part 1 of 6*

By now, most Android developers are familiar with Clean Architecture and the idea of separating an application into layers. Over the past several years, almost every project I have worked on has followed this approach.

Interestingly, each team implemented Clean Architecture differently. And that is perfectly fine. Architecture should adapt to the project, its requirements, and the specifics of its business domain.

However, across almost all these projects, I noticed the same pattern: the domain layer was little more than a thin intermediary between Data and Presentation. Mappers simply copied data from one model to another, while use cases often did nothing more than call the corresponding repository method.

Unsurprisingly, I occasionally heard developers argue that the domain layer was unnecessary. Even Google's official architecture guidelines describe it as optional.

And if the domain layer does not actually do anything, it is hard to disagree.

But what if the problem is not the domain layer itself, but the way we use it?

## 1. Why Separating Code into Layers Is Not Enough

In my opinion, one of the primary goals of software architecture is to make future changes inexpensive and predictable.

When an application is first developed, almost any reasonable architecture looks good. The codebase is small, business rules are relatively simple, and developers understand how the system works.

But the real test of an architecture comes several years later, when the project accumulates:

- New features.
- Changing business rules.
- Legacy APIs.
- New team members.
- Temporary workarounds that become permanent.
- Requirements nobody anticipated at the beginning.

An application can follow Clean Architecture, use Kotlin, Compose, and modern dependency injection frameworks, and still gradually become a system that developers are afraid to change.

Imagine that we have a familiar layered architecture:

```text
presentation/
domain/
data/
```

We have a repository, a use case, and a ViewModel:

```text
ProductRepository
GetProductUseCase
ProductViewModel
```

However, our domain model looks like this:

```kotlin
data class Product(
    val id: String?,
    val title: String?,
    val price: Long?,
    val currency: String?,
    val unit: String?,
    val bundle: Int?,
    val webUrl: String?,
)
```

At first glance, everything seems reasonable. We have separated the domain model from the network model, established dependency directions, and distributed responsibilities among components.

But what does this model actually tell us about the business domain?

Can a product exist without an identifier? Can its price be negative? Which units of measurement does the application support? Can the currency be missing?

The model does not answer any of these questions.

We have separated our code into layers, but we have done very little to express our knowledge of the business domain.

This is why I believe that the quality of an architecture depends not only on how we organize our code, but also on the models and contracts that exist within those boundaries.

## 2. The Problem with Naive Domain Modeling

Most models do not look problematic when they are first introduced. Problems arise later, as business rules begin to accumulate around primitive fields.

Let's examine a few examples from our `Product` model.

### The Model Allows More States Than the Business Domain

Consider the following field:

```kotlin
val price: Long?
```

From the compiler's perspective, all of these values are valid:

```kotlin
null
-100L
0L
15000L
```

However, let's assume that in our business domain, every product must have a non-negative price.

Our model therefore allows us to represent states that should never exist in the system.

The same problem applies to the unit of measurement:

```kotlin
val unit: String?
```

To the compiler, all of the following values are equally valid:

```kotlin
"kg"
"pcs"
"banana"
""
null
```

Yet in our example, the business supports only two units: kilograms and pieces.

Because the model provides no guarantees, developers have to validate these values wherever they are used.

Somewhere in the codebase, we introduce a check:

```kotlin
if (product.price != null && product.price >= 0) {
    // ...
}
```

Somewhere else:

```kotlin
when (product.unit) {
    "kg" -> ...
    "pcs" -> ...
    else -> ...
}
```

Over time, these checks begin to appear in mappers, repositories, use cases, ViewModels, and utility functions.

Eventually, we face a more serious problem: we gradually lose track of where our business rules actually live.

### Identical Types Represent Different Concepts

Consider the following functions:

```kotlin
fun loadProduct(id: String)

fun applyPromocode(code: String)

fun openUrl(url: String)
```

To the compiler, a product identifier, a promo code, and a URL are all the same type.

Nothing prevents us from writing:

```kotlin
loadProduct(promocode)
```

The code compiles successfully, even though it makes no sense from a business perspective.

This is an example of a problem known as *Primitive Obsession* — the excessive use of primitive or general-purpose types to represent distinct domain concepts.

We know that these values have different meanings, but the type system does not.

### Nullable Fields Hide the Meaning of Data

Let's return to our price field:

```kotlin
val price: Long?
```

What exactly does `null` mean?

- Did the backend fail to provide a price?
- Is the price still loading?
- Can a product legitimately have no price?
- Did something go wrong while processing the data?

Without additional context, it is impossible to answer this question.

The problem becomes particularly apparent when required and optional data are represented in exactly the same way:

```kotlin
data class Product(
    val id: String?,
    val title: String?,
    val price: Long?,
    val webUrl: String?,
)
```

In our business domain, a product cannot exist without an identifier, a title, or a price. However, the absence of a web URL is perfectly acceptable.

The model does not express this distinction.

It is important to understand that neither primitive types nor nullable types are inherently problematic.

The problem arises when a model fails to accurately represent the rules of the business domain, forcing us to maintain knowledge of those rules elsewhere.

## 3. What a Well-Designed Domain Model Brings to Architecture

Let's revisit our product model and try to express its domain concepts more explicitly:

```kotlin
data class Product(
    val id: Id<Product>,
    val title: ProductTitle,
    val price: Money,
    val sellingUnit: SellingUnit,
    val webUrl: Url?,
)
```

Even without looking at the implementation of these types, we can already learn much more about the business domain.

A price is no longer just a number — it is a distinct concept represented by `Money`. A product identifier cannot accidentally be confused with an order identifier. The selling unit is represented by its own domain type. The absence of a URL is explicitly allowed.

But the primary benefit of this approach is not code readability.

If our domain types are designed in such a way that they cannot be constructed with invalid values, the rest of the application can rely on the guarantees they provide.

### Domain Models Reduce the Number of Questions

When working with a model that provides few guarantees, developers constantly have to ask themselves:

- Can this value be `null`?
- Do I need to validate the price here?
- Is this currency supported?
- Can the identifier be empty?
- What happens if the backend returns an unknown unit of measurement?

A well-designed domain model answers many of these questions at the point of object creation.

If we receive a `Money` instance, we can rely on the invariants defined by that type. If we receive an `Id<Product>`, we know that we are dealing specifically with a product identifier.

The complexity does not disappear. We still need to validate data and enforce business rules.

However, instead of distributing this knowledge throughout the application, we concentrate it in the models to which it belongs.

### The Compiler Becomes an Ally When Requirements Change

Suppose our application initially supports two units of measurement:

```kotlin
enum class ProductUnit {
    PCS,
    KG,
}
```

Some time later, the business introduces products that are sold by the liter.

If we represent units as strings, we have to search the entire codebase for places that handle `"pcs"` and `"kg"`.

But if the unit of measurement is represented by a dedicated type, we can start by changing the model itself:

```kotlin
enum class ProductUnit {
    PCS,
    KG,
    LITER,
}
```

The compiler will now identify exhaustive `when` expressions without an `else` branch that do not yet handle the new case:

```kotlin
fun ProductUnit.toUi(): String =
    when (this) {
        ProductUnit.PCS -> "pcs"
        ProductUnit.KG -> "kg"
    }
```

This code will no longer compile.

Of course, the compiler cannot identify every part of the system affected by a change in business requirements. But some of the work that previously had to be done manually is now handled by the type system.

This is particularly valuable for long-lived product applications.

### The Domain Becomes a Trust Boundary

We cannot guarantee that external sources will always provide valid data.

The backend may return a negative price, an unknown currency, or omit a required field.

What we can control, however, is which data is allowed to enter our domain.

```text
External Data
      ↓
     DTO
      ↓
  Validation
      ↓
 Domain Model
      ↓
    Usage
```

Instead of creating an object and repeatedly checking whether it is valid, we can validate the data before constructing the domain object.

As a result, use cases can focus on business operations, while the Presentation layer can focus on displaying data, without repeatedly checking domain invariants that have already been guaranteed.

This is where the domain layer stops being a simple intermediary between Data and Presentation and begins to serve a distinct architectural purpose.

## Conclusion

So, does a mobile application need a domain layer?

Not always.

Google has good reasons for describing a separate domain layer as optional. If an application primarily retrieves and displays data and contains very little business logic, additional abstractions may not justify their cost.

It is also worth noting that the domain layer described in Google's architecture guidelines is not exactly the same as the domain layer in Clean Architecture.

Google's guidelines primarily describe it as a place to encapsulate complex or reusable business logic, whereas in this article, we have focused on the domain as a place to capture and express knowledge about the business itself.

For a long-lived product application with non-trivial business rules, well-designed domain models can be one of the most valuable architectural investments.

It is not about the number of use cases, mappers, or separate modules.

It is about how accurately our code expresses business rules, which states it allows us to represent, and what guarantees it provides to the rest of the system.

**Architecture defines the boundaries of responsibility. The domain model defines the meaning of what exists within those boundaries.**

In the next article, we will move from theory to practice and explore how Kotlin's type system, Value Objects, and Smart Constructors can help us design models that make illegal states unrepresentable.
