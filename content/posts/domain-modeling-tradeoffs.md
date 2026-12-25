---
title: "How Much Domain Modeling Does a Small App Need?"
date: 2026-12-25
draft: false
commentsId: "domain-layer-06"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 6
---

*The sixth and final part of the series on the domain layer in mobile apps.*

Imagine I came across this code in a pull request.

```kotlin
class GetCatalogUseCase(
    private val repository: ProductsRepository,
) {
    suspend operator fun invoke(): Either<CatalogError, Catalog> =
        repository.getCatalog()
}
```

I'd ask the author why we need a separate class here.

The author could quite reasonably point me to [my previous article](/posts/from-repository-to-viewmodel/). That's exactly the example I used.

We have one screen that displays a list of products. To figure out why it shows a warning about one missing product, I have to follow the call from the ViewModel through a use case to the repository implementation, then go one step further into `buildCatalog()`.

If I were starting a small app with this screen today, how much of the code we've written over the past five articles would I keep?

## 1. What I'd remove first

I'd start with that very same `GetCatalogUseCase`.

It has one method that takes the same arguments and returns the same result as the repository method. For now, I'd be happy to inject `ProductsRepository` directly into the ViewModel.

```kotlin
class ProductsViewModel(
    private val repository: ProductsRepository,
) : ViewModel() {
    // ...
}
```

What did I lose?

There's one fewer entry point into the application logic. If the team has agreed that every ViewModel goes through a use case, we now have an exception to remember. And that convention does have a practical benefit. When I open an unfamiliar feature, I know where to look for the operations it supports.

On a small project, I find it easier to jump straight from the ViewModel to the repository method. Especially when opening the use case just means I have to jump again before I learn anything about how the catalog loads.

Now suppose users can hide products from certain manufacturers. We store those preferences locally, and they apply to both the catalog and search results.

This is where I'd revisit the use case. Loading the catalog now requires both product data and user preferences. We also have a reason to discuss the order in which the rules should run.

For example, if the user's preferences hide all 99 valid products, what should we do with the warning about the hundredth product we couldn't read?

## 2. Could we get by with a plain list?

The next thing I'd look at simplifying is `Catalog` itself.

In the previous article, we modeled two successful outcomes, `Catalog.Complete` and `Catalog.Partial`. The latter also kept track of how many products we skipped.

Suppose we're building the first version of the app and we've agreed to show whatever products we can read. There's no warning in the design.

Why keep track of how many products we skipped?

```kotlin
fun buildCatalog(
    items: List<Either<ProductCreationError, Product>>,
): List<Product> =
    items.mapNotNull { it.getOrNull() }
```

This works for the example from the previous article. We received a hundred products and displayed 99.

I'd check two more cases.

| Server response | Function result |
| --- | --- |
| An empty list | `emptyList()` |
| A hundred products with invalid prices | `emptyList()` |

In the first case, I want to show “There are no products in the catalog yet.” In the second, I want to show “Couldn't load the catalog” and a Retry button.

Once our function returns, I can no longer choose between those messages. I've thrown away the information I needed to make that decision.

Does that mean we have to bring back `Catalog.Complete` and `Catalog.Partial`?

Not yet. All we need to do is preserve the distinction between an empty response and a failed load.

```kotlin
fun buildCatalog(
    items: List<Either<ProductCreationError, Product>>,
): Either<CatalogError, List<Product>> {
    val products = items.mapNotNull { it.getOrNull() }

    return if (items.isNotEmpty() && products.isEmpty()) {
        Either.Left(CatalogError.InvalidData)
    } else {
        Either.Right(products)
    }
}
```

With this contract, I can show an empty catalog, offer to retry, or display a list of products. That's enough for the first version.

If we keep the original requirement from Part 5, though, I'd keep both variants of `Catalog` even in a one-screen app. To display “Couldn't show 3 products,” I need to get that three from somewhere.

It's easy to fool yourself when refactoring here. Removing the use case preserved the app's behavior. We could only remove `Catalog.Partial` because we changed the requirements first.

## 3. Does every primitive need a wrapper?

We've kept a fairly complex parameter type for `buildCatalog()`, yet we used a plain `Int` for the number of skipped products in `Catalog.Partial`.

That number has a constraint of its own. If we didn't skip anything, the catalog is complete.

In the previous article, we checked that condition in the constructor.

```kotlin
init {
    require(skipped > 0)
}
```

Why not give it a type of its own?

```kotlin
@JvmInline
value class SkippedCount(val value: Int) {
    init {
        require(value > 0)
    }
}
```

Now I can't accidentally pass a plain `Int` to a function that expects a `SkippedCount`. I can still write `SkippedCount(0)`, though. As before, I'll only find out about the mistake at runtime.

In our example, we calculate the number of skipped products in one place, pass it to the `Partial` constructor, and use it to build a message. A constructor check is enough for me here.

Prices are more interesting. Suppose the product card now displays two prices.

```kotlin
data class ProductPrices(
    val regular: Money,
    val discounted: Money?,
)
```

For simplicity, let's say both prices are in USD and we only display a discounted price if it's strictly lower than the regular price.

The regular price is $10. The discounted price is $12.

Which of the two `Money` objects is invalid?

Both are perfectly valid. Even a carefully designed `Money` type won't stop us from putting them together like this. We can check the rule where we have access to both prices.

If our model stores amounts in cents, a simplified version of that check might look like this.

```kotlin
data class ProductPrices(
    val regularCents: Long,
    val discountedCents: Long?,
) {
    init {
        require(regularCents >= 0)
        require(
            discountedCents == null ||
                discountedCents in 0L until regularCents
        )
    }
}
```

I've used primitives here to make the condition easy to see. With `Money`, we could keep the check for negative amounts inside the price type and compare the two amounts in `ProductPrices`.

This is where I'd pause and ask one more question. If the server sends us those same prices of $10 and $12, can we show the product at $10 without a discount?

Maybe. Or maybe the customer will be charged $12 at checkout.

Until I know the answer, it's too early to decide what the mapper should do. Dropping the discount and dropping the entire product are both easy enough to implement. They have very different consequences for the customer.

Either way, I wouldn't pass unchecked DTO values straight into this constructor. The first invalid product would interrupt processing of the entire list. We already have `ProductCreationError` for expected input errors and a way to return one from `toDomain()`.

## What's left of the domain layer?

For a small catalog without warnings, I'd start with a product model, input validation when mapping the DTO, and a function that decides whether the catalog loaded successfully. The ViewModel would get the result directly from the repository.

I'd write three tests first. An empty response gives us an empty catalog. One invalid product out of a hundred leaves us with 99 products. A hundred invalid products out of a hundred give us an error.

The last two tests differ only in the number of invalid products. Think about how much code we've written over the course of this series to explain why that difference matters.

When I started writing about domain modeling, I wanted to show how much can hide behind a simple `data class Product`. By the end of the series, I think it's just as important to show how easy it is to keep adding types long after we've solved the problem.

That's why I like to ask the same question from both directions during code review.

When someone suggests adding a type, I ask which mistake it would make harder to commit. When someone suggests removing one, I ask which two cases we'd lose the ability to tell apart.

I'd happily delete the `GetCatalogUseCase` class from the beginning of this article. Before replacing the result of a catalog load with a `List<Product>`, though, I want to know what the user will see if all hundred products come back with negative prices tomorrow.

## Looking back at the series

We started with a single product. By the end of the series, we were asking what message the user would see if that product had an invalid price.

What does the wording of a message on a screen have to do with how we designed `Product`?

Imagine we'd decided early on to replace negative prices with zero in the mapper. Every line of code downstream would work as intended. The product would make it into the catalog, the ViewModel would pass it on to the screen, and the customer would see a free product.

Even a test that checks that a product can never have a negative price would pass.

For me, this example brings together three lessons from the series.

**A domain model tells the code that uses it what it can rely on.** Once I have a `Product`, I shouldn't have to find out where it came from or whether anyone checked its price. That's why we restricted how products could be created. What a price of zero means, and whether the store ever offers free products, are questions we'll have to answer with the people who know how the store works.

**What an error means depends on the operation.** We couldn't create a product with a negative price. We could still load the catalog. If we'd immediately treated a failure to create one product as a failure to load the catalog, we'd have lost the option of displaying the other 99. By substituting zero, we'd have lost even the ability to tell that anything was wrong.

**A good boundary between layers lets us change one decision while keeping the others intact.** Suppose the server starts sending prices in cents tomorrow. I'd expect to update the code that converts incoming values from the wire format. If we decide tomorrow that we can no longer show a catalog with missing products, I'd expect to change the rule in `buildCatalog()` and its tests. In both cases, I want to understand why the change belongs there.

If I were starting this series over, there's one question I'd open with.

Suppose that same product with a negative price turns up in an order the customer has already placed. Do we show the other 99 items and a warning that we skipped one?

I'd first ask whether the missing item is included in the total the customer has to pay. In the catalog, they could simply pick another product. Here, they need to understand what they're being charged for.

The rule for a valid price stayed the same. What changed was what the customer needed to do with the information.

That's where I start when designing a domain model. What decision does the user need to make, and what does my app need to know to help them make it?
