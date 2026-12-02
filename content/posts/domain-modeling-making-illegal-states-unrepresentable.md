---
title: "Making Illegal States Unrepresentable"
date: 2026-12-02
commentsId: "domain-layer-02"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 2
---

*Part 2 of 6*

In the previous article, we discussed why having a domain layer does not necessarily mean having a well-designed domain model. You can follow Clean Architecture, divide your application into layers, create repositories and use cases, and still work with data whose validity is not guaranteed.

A domain model should do more than describe data. It should express its meaning, constraints, and business rules.

In this article, we will explore three principles that help us achieve this:

- Type semantics instead of primitives.
- Invariants and controlled object creation.
- Modeling valid states.

## 1. Type Semantics Instead of Primitives

Imagine we are developing a mobile application for an online store. Our application has products, categories, and users. Each of these entities has its own identifier.

Let's start with a simple product model:

```kotlin
data class Product(
    val id: String,
    val categoryId: String,
    val title: String,
    val price: Long,
)
```

At first glance, this model looks perfectly reasonable. All properties have meaningful names, none of them are nullable, and the object itself is immutable.

However, from the type system's perspective, a product identifier is no different from a category or user identifier.

Consider the following function:

```kotlin
suspend fun getProduct(id: String): Product
```

What happens if we accidentally pass a category identifier to it?

```kotlin
getProduct(category.id)
```

The compiler will not detect the mistake. Both identifiers are simply strings as far as it is concerned.

The problem is that **primitive types describe the shape of our data, but not its meaning.**

The excessive use of primitive types to represent distinct domain concepts is often referred to as *Primitive Obsession*.

### Adding Semantics to Identifiers

Instead of creating a separate class for every identifier, we can define a generic type:

```kotlin
@JvmInline
value class Id<T>(val value: String)
```

Now let's use it in our domain models:

```kotlin
data class Product(
    val id: Id<Product>,
    val categoryId: Id<Category>,
    val title: String,
    val price: Long,
)

data class Category(
    val id: Id<Category>,
    val title: String,
)
```

And update the function signature:

```kotlin
suspend fun getProduct(id: Id<Product>): Product
```

The compiler can now distinguish between identifiers belonging to different entities:

```kotlin
getProduct(product.id)  // OK
getProduct(category.id) // Compilation error
```

Although both identifiers still contain a `String`, they represent different domain concepts to the type system.

The type parameter `T` is not used to store data. Its purpose is to associate an identifier with a particular entity type. Such a parameter is known as a *phantom type parameter*.

```text
Primitive types

product.id  : String ──────┐
                           ├──► getProduct(String)
category.id : String ──────┘


Domain types

Id<Product>  ───► getProduct(Id<Product>)

Id<Category> ───✕ Compilation error
```

We can also use `typealias` to make our signatures more expressive:

```kotlin
typealias ProductId = Id<Product>
typealias CategoryId = Id<Category>
typealias UserId = Id<User>
```

```kotlin
suspend fun getProduct(id: ProductId): Product
```

Notice that we have not introduced any additional business logic or validation. We have simply given the compiler more information about what our data means.

We do not guarantee that the identifier exists in the database or that its underlying string is valid. However, the compiler will now prevent us from passing an already typed identifier of one entity in place of another.

**Instead of relying on the developer's attention to detail, we have delegated responsibility for the correct use of identifiers to the type system.**

This is one of the fundamental principles of Type-Driven Design.

However, type semantics solve only part of the problem. Sometimes we need to guarantee not only that a value is used correctly, but also that the value itself is valid.

## 2. Invariants and Controlled Object Creation

Let's return to our product model and focus on its price.

```kotlin
data class Product(
    val id: ProductId,
    val categoryId: CategoryId,
    val title: String,
    val price: Long,
)
```

The price is represented by a `Long`. However, this type allows any value within its range, including negative numbers.

```kotlin
val product = Product(
    id = productId,
    categoryId = categoryId,
    title = "Milk",
    price = -100,
)
```

From Kotlin's perspective, this object is perfectly valid. From our domain's perspective, it is not.

Suppose our online store has the following business rules:

- A monetary amount representing a product price cannot be negative.
- Every monetary amount must have a currency.

Such constraints are called **invariants**.

An invariant is a condition that must remain true throughout the lifetime of an object.

### Value Objects

Let's introduce a dedicated domain type to represent a monetary amount.

```kotlin
enum class Currency {
    UAH,
    EUR,
    USD,
}
```

```kotlin
data class Money(
    val minorUnits: Long,
    val currency: Currency,
)
```

We use a `Long` to store the amount in minor currency units, such as cents or kopiykas. This allows us to represent monetary amounts precisely without the representation errors associated with floating-point numbers.

`Money` is an example of a Value Object: an object defined by its values rather than a unique identity.

However, introducing a dedicated type does not automatically guarantee that its invariants are satisfied.

```kotlin
val money = Money(
    minorUnits = -100,
    currency = Currency.UAH,
)
```

We can still create an invalid value.

One way to solve this problem is to add validation directly to the constructor:

```kotlin
data class Money(
    val minorUnits: Long,
    val currency: Currency,
) {
    init {
        require(minorUnits >= 0)
    }
}
```

It is now impossible to create an object with a negative amount: attempting to do so will throw an exception.

This approach enforces the invariant. However, the constructor's signature does not tell the caller that object creation may fail.

If invalid input is an expected scenario, we can express this more explicitly.

### Smart Constructor

Let's make the constructor private and provide a separate factory function.

To represent the result of object creation, we will use `Either<L, R>` — a data type that contains one of two possible values. In the context of error handling, the convention is to use `Left` for an error and `Right` for a successful result.

```text
Either<L, R>
├── Left<L>  — Error
└── Right<R> — Success
```

Using `Either` allows us to express the possibility of failure directly in the function signature.

You can read more about this type in the [Arrow documentation](https://arrow-kt.io/learn/typed-errors/working-with-typed-errors/). In this article, we will use our own implementation of `Either`.

Now let's define the possible errors that can occur when creating a monetary amount:

```kotlin
sealed interface MoneyError {
    data object NegativeAmount : MoneyError
}
```

And implement the factory function:

```kotlin
@ConsistentCopyVisibility
data class Money private constructor(
    val minorUnits: Long,
    val currency: Currency,
) {
    companion object {
        fun create(
            minorUnits: Long,
            currency: Currency,
        ): Either<MoneyError, Money> =
            if (minorUnits < 0) {
                Either.Left(MoneyError.NegativeAmount)
            } else {
                Either.Right(
                    Money(
                        minorUnits = minorUnits,
                        currency = currency,
                    )
                )
            }
    }
}
```

This approach is known as a *Smart Constructor*.

Unlike a regular constructor, the `create` function explicitly communicates that object creation can have one of two outcomes: a valid domain value or an error.

```text
          Long + Currency
                 │
                 ▼
          Money.create()
                 │
        ┌────────┴────────┐
        │                 │
    amount >= 0       amount < 0
        │                 │
        ▼                 ▼
   Right(Money)    Left(NegativeAmount)
```

The `@ConsistentCopyVisibility` annotation ensures that the generated `copy` method has the same visibility as the constructor. This prevents callers from bypassing the Smart Constructor and creating an invalid object through copying. In Kotlin versions where this behavior is the default, the annotation is not required.

Now let's update our product model:

```kotlin
data class Product(
    val id: ProductId,
    val categoryId: CategoryId,
    val title: String,
    val price: Money,
)
```

Once we have an instance of `Money`, we no longer need to check whether its amount is negative every time we use it.

It is also important to notice that the `Product` model contains `Money` itself, not `Either<MoneyError, Money>`.

`Either` describes the result of creating a domain value, not the domain value itself. The error must be handled before the object can become part of the product model.

```text
Raw data
    │
    ▼
Money.create()
    │
    ├── Left(MoneyError) ──► Error handling
    │
    └── Right(Money) ──────► Product
```

**Validation is no longer an operation that must be performed every time a value is used. Instead, it becomes part of the value's creation process.**

That does not mean every domain type needs a Smart Constructor. If a type exists solely to add semantics, as in our `Id<T>` example, additional validation may be unnecessary.

The choice of approach should be driven by domain requirements rather than a desire to apply a particular pattern.

## 3. Modeling Valid States

So far, we have focused on the validity of individual values. However, domain modeling goes beyond creating Value Objects.

Sometimes the validity of an object depends on a combination of several properties.

Imagine that a product in our online store can be sold at a discount.

Let's start with the following model:

```kotlin
data class ProductPrice(
    val regularPrice: Money,
    val isDiscounted: Boolean,
    val discountedPrice: Money?,
)
```

Each property may be valid on its own, but combining them introduces a problem.

| isDiscounted | discountedPrice | State |
|---|---|---|
| `false` | `null` | Valid |
| `true` | `Money` | Potentially valid |
| `true` | `null` | Invalid |
| `false` | `Money` | Invalid |

Two of the four possible combinations contradict our business rules.

With this model, developers must consider not only the meaning of each property but also the relationships between them.

We could add more validation, but let's approach the problem differently.

### From Property Combinations to States

Instead of modeling individual properties, let's model the valid states themselves.

Our domain has two possible pricing states: a regular price and a discounted price.

Let's express this directly through the type system:

```kotlin
sealed interface ProductPrice {

    data class Regular(
        val price: Money,
    ) : ProductPrice

    data class Discounted(
        val regularPrice: Money,
        val discountedPrice: Money,
    ) : ProductPrice
}
```

The structure of our model now looks like this:

```text
ProductPrice
│
├── Regular
│   └── price: Money
│
└── Discounted
    ├── regularPrice: Money
    └── discountedPrice: Money
```

It is now impossible to represent a state in which a product is discounted but its discounted price is missing.

We no longer need either the `Boolean` flag or the nullable property.

Each state contains only the data required to represent it.

Moreover, the compiler helps us handle every possible state:

```kotlin
fun ProductPrice.currentPrice(): Money =
    when (this) {
        is ProductPrice.Regular -> price
        is ProductPrice.Discounted -> discountedPrice
    }
```

If a new pricing variant is introduced in the future, the compiler will point out the places where it needs to be handled, provided we use an exhaustive `when` without an `else` branch.

The type system therefore helps us not only design our model but also evolve it safely.

### Invariants Across Domain Values

However, our model is not perfect yet.

Even though each `Money` value is valid, we can still create a discount where the new price is higher than the original price.

Additionally, the regular price and the discounted price may be expressed in different currencies.

These are examples of invariants that span multiple domain values.

To enforce them, we can once again use a Smart Constructor.

```kotlin
sealed interface DiscountError {
    data object CurrencyMismatch : DiscountError
    data object InvalidPrice : DiscountError
}
```

```kotlin
sealed interface ProductPrice {

    data class Regular(
        val price: Money,
    ) : ProductPrice

    @ConsistentCopyVisibility
    data class Discounted private constructor(
        val regularPrice: Money,
        val discountedPrice: Money,
    ) : ProductPrice {

        companion object {
            fun create(
                regularPrice: Money,
                discountedPrice: Money,
            ): Either<DiscountError, Discounted> =
                when {
                    regularPrice.currency != discountedPrice.currency ->
                        Either.Left(DiscountError.CurrencyMismatch)

                    discountedPrice.minorUnits >= regularPrice.minorUnits ->
                        Either.Left(DiscountError.InvalidPrice)

                    else ->
                        Either.Right(
                            Discounted(
                                regularPrice = regularPrice,
                                discountedPrice = discountedPrice,
                            )
                        )
                }
        }
    }
}
```

Our model now guarantees that the regular and discounted prices are expressed in the same currency and that the discounted price is strictly lower than the original price.

```text
ProductPrice
│
├── Regular
│   └── price: Money
│
└── Discounted
    ├── regularPrice: Money
    ├── discountedPrice: Money
    │
    └── Invariants
        ├── Same currency
        └── Discounted price < Regular price
```

Let's update our final product model:

```kotlin
data class Product(
    val id: ProductId,
    val categoryId: CategoryId,
    val title: String,
    val price: ProductPrice,
)
```

As a result, we use two complementary approaches.

**The type system** determines which state variants can exist and what data is required to represent them.

**Invariants** determine which values and combinations of values are valid within those states.

This is the idea behind the principle *Make illegal states unrepresentable*.

Instead of creating a model that permits invalid states and then trying to detect them when the model is used, we design the model so that those states cannot arise in the first place.

## Conclusion

Domain modeling is not simply about creating classes that describe application data.

It is the process of designing types that express the meaning of data, define valid states, and enforce business rules.

In this article, we explored three principles:

| Principle | Example | Benefit |
|---|---|---|
| Type semantics | `Id<T>` | Prevents different domain concepts from being mixed up |
| Invariants | `Money` | Guarantees the validity of created values |
| State modeling | `ProductPrice` | Rules out invalid combinations of data |

Each principle addresses a different problem, but together they help us create more expressive, reliable, and predictable domain models.

```text
Domain Modeling
│
├── Type Semantics
│   └── Use values correctly
│
├── Invariants
│   └── Create only valid values
│
└── State Modeling
    └── Represent only valid states
```

The goal is not to replace every primitive with a custom type, every constructor with a Smart Constructor, or every nullable property with a `sealed interface`.

The goal is to express domain rules directly in code and, wherever possible, delegate responsibility for enforcing them to the type system and the domain objects themselves.

**A well-designed domain model describes not every possible combination of data, but only those states that are valid from a business perspective.**

This raises the next question: if our domain works only with valid objects, but the outside world provides no such guarantees, where should incoming data be transformed and validated?

That is the subject of the next article — **“From DTOs to Domain Models: Designing the Trust Boundary.”**
