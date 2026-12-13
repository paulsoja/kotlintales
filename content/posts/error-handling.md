---
title: "Error Handling: From Exceptions to Typed Results"
date: 2026-12-13
commentsId: "domain-layer-04"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 4
---

*Part 4 of the series on the domain layer in mobile apps.*

In the previous article, we looked at how to turn external data into a domain model. We defined a trust boundary, learned how to protect invariants, and used `Either` to handle errors when creating domain objects.

So far, most of our attention has gone into modeling what success looks like.

What values can a product’s price take? Can a product exist without an ID? Which units of measure does our app support?

Now let’s look at the domain from another angle.

A customer tries to add a product to their cart, but it’s sold out. Or they want to order ten units of a product when the store only allows five per customer.

Both scenarios are part of everyday life in an online store.

So why do we put so much care into modeling successful outcomes, yet often leave failures to the exception mechanism?

## 1. Errors as Part of the Contract

Suppose we need to implement an operation that adds a product to a shopping cart.

Let’s start with a familiar function signature.

```kotlin
fun addToCart(
    product: Product,
    quantity: Quantity,
): Cart
```

The signature answers a few questions.

- What data does the operation need?
- What types does it accept?
- What do we get back if it succeeds?

Now try answering one more question.

**Why might this operation fail?**

To find out, we have to read the implementation, the documentation, or the tests.

Inside the function, we might find something like this.

```kotlin
if (!product.isAvailable) {
    throw ProductUnavailableException()
}

if (quantity > product.maxQuantity) {
    throw QuantityLimitExceededException(
        maxQuantity = product.maxQuantity,
    )
}
```

Even if we introduce a dedicated exception hierarchy, the function’s signature stays the same.

Kotlin also lets callers ignore those exceptions entirely.

### What About Kotlin’s Result?

We can make the possibility of failure explicit.

```kotlin
fun addToCart(
    product: Product,
    quantity: Quantity,
): Result<Cart>
```

The signature now tells us that the operation can fail.

The error type, however, is still `Throwable`.

```kotlin
result.onFailure { error: Throwable ->
    // What can go wrong here?
}
```

We know failure is possible, but we still don’t know which failures to expect from this particular operation.

### Typed Errors

Let’s apply the same approach we used to model domain objects to errors.

We’ll start by defining the reasons we expect adding a product to the cart might fail.

```kotlin
sealed interface AddToCartError {

    data object ProductUnavailable : AddToCartError

    data class QuantityLimitExceeded(
        val maxQuantity: Quantity,
    ) : AddToCartError
}
```

Then we’ll update the function’s contract.

```kotlin
fun addToCart(
    product: Product,
    quantity: Quantity,
): Either<AddToCartError, Cart>
```

Throughout this article, I use the implementation of `Either` from [Arrow](https://arrow-kt.io/).

An `Either` holds one of two possible outcomes.

- `Left` represents a failure.
- `Right` holds the successful result.

We can now see every outcome the contract covers without reading the implementation.

Notice that an error can also carry data.

```kotlin
data class QuantityLimitExceeded(
    val maxQuantity: Quantity,
) : AddToCartError
```

We can use that information to show the customer how many units they can order or suggest a quantity they can switch to.

The reason the operation failed is itself part of the domain model.

## 2. Different Kinds of Errors

Before we go any further, let’s look at a few things that can go wrong in our app.

| Situation | Kind of error |
|---|---|
| A product has a negative price | Domain invariant violation |
| The domain doesn’t support the unit of measure | Cannot construct a domain value |
| A product is out of stock | Business rule violation |
| The requested quantity exceeds the limit | Business rule violation |
| The device is offline | Infrastructure failure |
| The server is unavailable | Infrastructure failure |
| JSON deserialization fails | Error processing external data |

We could represent all of these situations as exceptions, but they have different implications for our architecture.

When modeling the domain, I find it useful to distinguish between two main categories of errors.

### Creation Errors

These occur when the data we have can’t produce a valid domain object.

Let’s revisit `Money` from the previous article.

```kotlin
sealed interface MoneyError {

    data object MissingAmount : MoneyError

    data object NegativeAmount : MoneyError
}
```

```kotlin
fun from(
    amount: Long?,
    currency: String,
): Either<MoneyError, Money>
```

In our example, a product’s price can’t be negative.

If we receive a negative amount, we can’t construct a domain object that satisfies our invariants.

### Operation Errors

Now consider a slightly different situation.

Suppose we have a valid `Product` and a valid `Quantity`.

Both objects satisfy all their invariants.

```kotlin
fun addToCart(
    product: Product,
    quantity: Quantity,
): Either<AddToCartError, Cart>
```

That still doesn’t guarantee the operation will succeed.

The product might be out of stock. The requested quantity might exceed the store’s limit.

In either case, the product remains a valid domain object.

An out-of-stock product can still appear in the catalog, show up in search results, or stay on a customer’s wish list.

**A valid state doesn’t guarantee that every operation is allowed in that state.**

That’s why I prefer to model creation errors and operation errors separately.

## 3. How Specific Should Our Error Types Be?

When we start working with typed errors, it’s tempting to put every domain error in the application into a single hierarchy.

```kotlin
sealed interface DomainError {

    data object InvalidId : DomainError

    data object NegativePrice : DomainError

    data object ProductUnavailable : DomainError

    data object UserBlocked : DomainError

    data object OrderNotFound : DomainError
}
```

We could then use it for every operation.

```kotlin
fun createMoney(): Either<DomainError, Money>

fun addToCart(): Either<DomainError, Cart>

fun createOrder(): Either<DomainError, Order>
```

At first glance, this looks convenient.

One error type works across the application. We can easily pass it between functions and write a common error handler.

But what have we given up?

Could creating a `Money` value fail with `UserBlocked`?

Could adding a product to the cart fail with `OrderNotFound`?

In our domain, neither outcome makes sense.

As far as the type system is concerned, both are perfectly valid.

We’re back to the problem we discussed in the second article. Our model allows states that are impossible under our business rules.

This time, those states are errors.

That’s why I prefer to limit the set of errors to those that make sense for each operation.

```kotlin
fun createMoney(): Either<MoneyError, Money>

fun addToCart(): Either<AddToCartError, Cart>

fun createOrder(): Either<CreateOrderError, Order>
```

The more precisely a contract describes the possible outcomes, the fewer assumptions callers have to make.

### Composing Errors

In the previous article, we used a general `DomainError` type when converting a `ProductDto` into a domain object.

That worked well enough for a single example. As the application grows, though, that type will start collecting errors from unrelated operations.

Let’s give it a more specific purpose.

```kotlin
sealed interface ProductCreationError {

    data class InvalidId(
        val error: IdError,
    ) : ProductCreationError

    data class InvalidMoney(
        val error: MoneyError,
    ) : ProductCreationError

    data class InvalidProductUnit(
        val error: ProductUnitError,
    ) : ProductCreationError

    data object InvalidProductTitle : ProductCreationError
}
```

Here’s the updated mapper contract.

```kotlin
fun ProductDto.toDomain():
    Either<ProductCreationError, Product>
```

When we create the objects that make up a product, we can map their errors into product creation errors.

```kotlin
val money = Money.from(
    amount = price,
    currency = currency,
).mapLeft { error ->
    ProductCreationError.InvalidMoney(error)
}.bind()
```

Here we call `bind()` inside the `either { }` block we covered in the previous article.

Notice that `Money` knows nothing about `Product`.

It defines its own invariants and errors. Only when we’re building a product do we interpret a failure to create `Money` as one reason we might fail to create a `Product`.

We also preserve the original cause.

```kotlin
ProductCreationError.InvalidMoney(
    MoneyError.NegativeAmount,
)
```

Just as we compose domain objects, we can compose the errors that arise when we create them.

### Do Infrastructure Errors Belong in the Domain?

Consider this example.

```kotlin
sealed interface ProductCreationError {

    data object InvalidId : ProductCreationError

    data object NegativePrice : ProductCreationError

    data object NetworkTimeout : ProductCreationError

    data object JsonParsingFailed : ProductCreationError
}
```

What bothers me about this example?

When we construct a `Product`, it makes no difference how we obtained the data.

It might have come from a server, a local database, an imported file, or a test fixture.

If we already have all the data we need to create a product, how could being offline stop us from creating it?

We’ve mixed two distinct operations.

- Fetching product data.
- Creating a domain object from that data.

Each can fail for its own reasons.

I do think it can make sense for the domain layer to know that we couldn’t retrieve the data. It depends on the operation’s contract and the level of abstraction we’re working at.

For example, an operation that fetches a product can report that the data is temporarily unavailable without exposing the inner workings of the HTTP client.

We’ll come back to this in the next article when we design the repository contract.

## 4. How Typed Errors Help When Requirements Change

One benefit of this approach becomes particularly clear when business requirements change.

Suppose we originally had just two reasons why creating a `Money` value could fail.

```kotlin
sealed interface MoneyError {

    data object MissingAmount : MoneyError

    data object NegativeAmount : MoneyError
}
```

Somewhere in the application, we handled those errors like this.

```kotlin
fun handleError(error: MoneyError): String =
    when (error) {
        MoneyError.MissingAmount ->
            "Missing amount"

        MoneyError.NegativeAmount ->
            "Negative amount"
    }
```

Some time later, the business introduces a new rule. A product’s price can no longer exceed a certain amount.

Let’s add a new error.

```kotlin
sealed interface MoneyError {

    data object MissingAmount : MoneyError

    data object NegativeAmount : MoneyError

    data class AmountLimitExceeded(
        val maxAmount: Long,
    ) : MoneyError
}
```

What happens to our `handleError` function?

It stops compiling.

```kotlin
fun handleError(error: MoneyError): String =
    when (error) {
        MoneyError.MissingAmount ->
            "Missing amount"

        MoneyError.NegativeAmount ->
            "Negative amount"

        // Compilation error:
        // AmountLimitExceeded is not handled
    }
```

The compiler points us to the places where we need to revisit our error handling.

Of course, this works when we use an exhaustive `when` without a catch-all `else` branch.

That’s one reason I tend to avoid `else` with sealed hierarchies when each case deserves a deliberate decision.

If we’d used exceptions, introducing a new exception type might have left all the existing code compiling just fine.

## Does This Mean We Should Give Up Exceptions?

No.

I see little value in turning every possible exception into a separate domain error type.

Programming mistakes, broken assumptions inside an implementation, and genuinely unexpected situations can still surface as exceptions.

And having `Either` in a function’s signature doesn’t guarantee that its implementation will never throw.

When I design a contract, I usually ask myself one question.

**Is this failure an expected part of the scenario that the caller needs to understand?**

If so, I have a good reason to make it part of the public contract.

## Conclusion

When we talk about domain modeling, we often focus on entities, value objects, invariants, and business rules.

Modeling errors is a natural extension of that work.

In the second article, we tried to make invalid states unrepresentable in our domain model. Here, we applied the same principle to the outcomes of operations.

We narrowed the set of possible errors, made them part of our public contracts, and put the compiler to work helping us track the impact of changes to business rules.

We now have a domain model that protects its invariants, a way to transform external data, and typed errors.

One question remains. How should all of this work with our data sources?

Where should the repository interface live? Which errors should it return? Who should translate infrastructure failures into outcomes the domain layer understands?

We’ll explore these questions in the next part of the series.
