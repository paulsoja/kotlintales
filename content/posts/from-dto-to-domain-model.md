---
title: "From DTO to Domain Model: Designing the Trust Boundary"
date: 2026-12-07
commentsId: "domain-layer-03"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 3
---

*Article 3 of 6*

In the previous article, we explored how the type system, smart constructors, and state modeling can make a domain model more reliable.

But in real applications, we rarely create domain objects from scratch. We usually receive data from a server, a local database, or the user.

There is no guarantee that this data follows our domain rules. A server might return an unsupported currency, a negative product price, or discount information without the discounted price itself.

How should we work with such data? Where should we validate it? And how can we make sure the rest of the application can use it without additional checks?

In this article, we will cover three topics:

- Separating external and domain models.
- Transforming data into domain objects.
- The trust boundary and repository responsibilities.

## 1. Separating External and Domain Models

Let's continue with the online store example from the previous article.

Imagine the server returns product information in the following format:

```json
{
    "id": "123",
    "category_id": "456",
    "title": "Milk",
    "price": 350,
    "currency": "EUR",
    "is_discounted": true,
    "discounted_price": 299
}
```

To work with this response, let's create a corresponding model:

```kotlin
@Serializable
data class ProductDto(
    val id: String,
    @SerialName("category_id")
    val categoryId: String,
    val title: String,
    val price: Long,
    val currency: String,
    @SerialName("is_discounted")
    val isDiscounted: Boolean,
    @SerialName("discounted_price")
    val discountedPrice: Long?,
)
```

These models are commonly called DTOs — *Data Transfer Objects*. They describe data in the format in which we receive or transmit it.

Now let's recall our domain model from the previous article:

```kotlin
data class Product(
    val id: ProductId,
    val categoryId: CategoryId,
    val title: String,
    val price: ProductPrice,
)
```

Both models describe the same product, but they do so differently.

The DTO mirrors the structure of the server response, while the domain model describes the product in the way our application works with it.

| DTO | Domain Model |
|---|---|
| Describes the format of received data | Describes domain concepts |
| Depends on the API contract | Independent of the API contract |
| May contain invalid values | Guarantees specific invariants |
| Changes when the data format changes | Changes when business rules change |

### Why Not Use a Single Model?

In practice, it is common to see the server response model used across all application layers.

```text
Remote API
    │
    ▼
ProductDto
    │
    ▼
Repository
    │
    ▼
Use Case
    │
    ▼
ViewModel
    │
    ▼
UI
```

This approach is understandable. Why create another class and write a mapper if we already have a product model?

Let's try to obtain the current product price, for example:

```kotlin
fun ProductDto.currentPrice(): Long =
    if (isDiscounted && discountedPrice != null) {
        discountedPrice
    } else {
        price
    }
```

Everything looks straightforward. But what happens if the server says the product is discounted without providing the discounted price?

In our example, we simply return the regular price. But is that the correct behavior, or are we hiding a problem with the received data?

What if the discounted price is higher than the regular price? Or the server returns an unsupported currency?

The more components work directly with DTOs, the more places need to account for these situations.

Now let's look at the same operation using our domain model:

```kotlin
fun ProductPrice.currentPrice(): Money =
    when (this) {
        is ProductPrice.Regular -> price
        is ProductPrice.Discounted -> discountedPrice
    }
```

Here, we no longer need to worry about whether the discounted price exists or is valid. We took care of that when designing the domain model.

Only one question remains: how do we obtain such a model from the data returned by the server?

```text
Remote API
    │
    ▼
ProductDto
    │
    ▼
Mapping & Validation
    │
    ▼
Product
    │
    ▼
Use Case
    │
    ▼
Presentation
```

The details of the server contract now stay within the data layer, while the rest of the application works with the domain model.

That said, I don't think every DTO necessarily needs a separate domain model. If data is only used for display and has no business rules associated with it, an additional model may be unnecessary.

**We should separate models not for the sake of architecture, but for the guarantees we want to obtain.**

## 2. Transforming Data into Domain Objects

We usually create a mapper function to transform a DTO into a domain model.

Let's start with a simple version:

```kotlin
fun ProductDto.toDomain(): Product =
    Product(
        id = ProductId(id),
        categoryId = CategoryId(categoryId),
        title = title,
        price = TODO(),
    )
```

The identifiers and product title are straightforward.

But to create a `ProductPrice`, we need to perform several operations:

- Convert a string into a currency.
- Create the regular product price.
- Determine whether the product is discounted.
- Create the discounted price if necessary.

The problem is that some of these operations can fail.

### Converting Currency

In our domain model, currency is represented by the following type:

```kotlin
enum class Currency {
    EUR,
    USD,
}
```

The server, however, returns a plain string.

We could use the standard `valueOf` method:

```kotlin
val currency = Currency.valueOf(dto.currency)
```

But if the server returns a currency our application does not support, we will get an exception.

Another option is to add an `UNKNOWN` value to the enum:

```kotlin
enum class Currency {
    EUR,
    USD,
    UNKNOWN,
}
```

This does not solve the problem, though. It simply moves it to other parts of the application.

Now any code working with monetary amounts needs to account for the possibility of an unknown currency.

If our domain does not support unknown currencies, why allow such values to be created at all?

Instead, let's explicitly describe the possible conversion error:

```kotlin
sealed interface CurrencyError {

    data class Unsupported(
        val value: String,
    ) : CurrencyError
}
```

And create the corresponding function:

```kotlin
fun String.toCurrency(): Either<CurrencyError, Currency> =
    when (this) {
        "EUR" -> Either.Right(Currency.EUR)
        "USD" -> Either.Right(Currency.USD)
        else -> Either.Left(
            CurrencyError.Unsupported(this)
        )
    }
```

In the previous article, we introduced `Either` — a type that represents the result of an operation as either an error (`Left`) or a successful value (`Right`).

In this article, we will use the `Either` implementation from the [Arrow](https://arrow-kt.io/) library. However, using the library is not required. You can write your own implementation of `Either` with the functions you need and name the type whatever you prefer, such as `DomainResult` or `AppResult`.

What matters is the approach, not the particular library or type name.

```text
String
    │
    ▼
toCurrency()
    │
    ├── "EUR" ──► Right(EUR)
    ├── "USD" ──► Right(USD)
    │
    └── Other ──► Left(Unsupported)
```

We can now obtain either a supported currency or information about why the conversion failed.

Meanwhile, the domain model itself remains unchanged.

**Not every value that can come from the server needs to be represented in the domain model.**

### Combining Multiple Transformations

Let's recall the smart constructor for `Money` from the previous article:

```kotlin
fun create(
    minorUnits: Long,
    currency: Currency,
): Either<MoneyError, Money>
```

To create a monetary amount, we first need to convert the currency and then pass it to `Money.create()`.

Both operations can fail. The second operation should only run if the first one succeeds.

The following functions are useful when working with such sequences:

| Function | Purpose |
|---|---|
| `map` | Transforms a successful value |
| `flatMap` | Runs the next operation, which also returns an `Either` |
| `mapLeft` | Transforms an error |

Before combining these operations, let's define the errors that can occur while mapping a product:

```kotlin
sealed interface ProductMappingError {

    data class InvalidCurrency(
        val cause: CurrencyError,
    ) : ProductMappingError

    data class InvalidRegularPrice(
        val cause: MoneyError,
    ) : ProductMappingError

    data class InvalidDiscountedPrice(
        val cause: MoneyError,
    ) : ProductMappingError

    data class InvalidDiscount(
        val cause: DiscountError,
    ) : ProductMappingError

    data object MissingDiscountedPrice :
        ProductMappingError

    data object UnexpectedDiscountedPrice :
        ProductMappingError
}
```

Why do we need a separate error type?

For example, `MoneyError` tells us why a monetary amount could not be created. But it does not tell us which product price we were trying to create — the regular or discounted one.

`ProductMappingError` lets us preserve that context.

Now let's combine currency conversion and regular price creation:

```kotlin
private fun ProductDto.toRegularPrice():
    Either<ProductMappingError, Money> =
    currency.toCurrency()
        .mapLeft {
            ProductMappingError.InvalidCurrency(it)
        }
        .flatMap { currency ->
            Money.create(
                minorUnits = price,
                currency = currency,
            ).mapLeft {
                ProductMappingError.InvalidRegularPrice(it)
            }
        }
```

If currency conversion fails, `Money.create()` will not be called.

If the currency is valid but the price is negative, we will get an error from the creation of `Money`.

```text
toCurrency()
    │
    ├── Left ──► InvalidCurrency
    │
    └── Right(Currency)
            │
            ▼
        Money.create()
            │
            ├── Left ──► InvalidRegularPrice
            │
            └── Right(Money)
```

This approach is called *fail-fast*: we stop executing the sequence of operations as soon as the first error occurs.

### Using either and bind

As the number of operations grows, nested `flatMap` calls can make code harder to read.

In such cases, `either` and `bind` are useful.

`either` lets us express several operations as a straightforward sequence of steps, while `bind()` extracts a successful value or ends the computation with an error.

Let's rewrite the previous function:

```kotlin
private fun ProductDto.toRegularPrice():
    Either<ProductMappingError, Money> = either {

    val currency = currency.toCurrency()
        .mapLeft {
            ProductMappingError.InvalidCurrency(it)
        }
        .bind()

    Money.create(
        minorUnits = price,
        currency = currency,
    ).mapLeft {
        ProductMappingError.InvalidRegularPrice(it)
    }.bind()
}
```

The behavior has not changed, but the code now reads like a regular sequence of actions.

First, we obtain the currency, then create the monetary amount. If either operation fails, the remaining code inside `either` will not execute.

### Creating ProductPrice

We now have everything we need to transform the product price.

Let's recall what our domain price model looks like:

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

In the DTO, this information is represented by three separate fields: `price`, `isDiscounted`, and `discountedPrice`.

We need to transform them into one of the two variants of `ProductPrice`.

```kotlin
private fun ProductDto.toProductPrice():
    Either<ProductMappingError, ProductPrice> = either {

    val regularPrice = toRegularPrice().bind()
    val discountedAmount = discountedPrice

    when {
        !isDiscounted && discountedAmount == null ->
            ProductPrice.Regular(regularPrice)

        !isDiscounted && discountedAmount != null ->
            Either.Left(
                ProductMappingError.UnexpectedDiscountedPrice
            ).bind()

        discountedAmount == null ->
            Either.Left(
                ProductMappingError.MissingDiscountedPrice
            ).bind()

        else -> {
            val discountedMoney = Money.create(
                minorUnits = discountedAmount,
                currency = regularPrice.currency,
            ).mapLeft {
                ProductMappingError.InvalidDiscountedPrice(it)
            }.bind()

            ProductPrice.Discounted.create(
                regularPrice = regularPrice,
                discountedPrice = discountedMoney,
            ).mapLeft {
                ProductMappingError.InvalidDiscount(it)
            }.bind()
        }
    }
}
```

In this example, we treat inconsistent discount information as a violation of the server contract and do not try to correct the received data automatically.

But notice one important detail.

Our mapper does not check whether the price is negative. Nor does it check whether the discounted price is actually lower than the regular price.

Why?

Because these rules already live inside our domain types.

```text
Mapper
│
├── Converts currency
├── Checks DTO consistency
│
├── Money.create()
│   └── Validates amount
│
└── Discounted.create()
    ├── Validates currencies
    └── Validates discount
```

The mapper knows how to transform data. The domain model knows which values are valid.

If we change the rules for creating `Money` tomorrow, we will not have to search for every mapper that validates monetary amounts.

Now we can write the final product mapping function:

```kotlin
fun ProductDto.toDomain():
    Either<ProductMappingError, Product> = either {

    Product(
        id = ProductId(id),
        categoryId = CategoryId(categoryId),
        title = title,
        price = toProductPrice().bind(),
    )
}
```

As a result, we obtain either a domain product model that respects our invariants or information about why it could not be created.

```text
ProductDto
    │
    ▼
toDomain()
    │
    ├── Left(ProductMappingError)
    │
    └── Right(Product)
```

**A mapper should not duplicate business rules. It should use the rules already defined in the domain model.**

## 3. The Trust Boundary and Repository Responsibilities

We have learned how to transform external data into domain objects. Now we need to decide where that transformation should happen.

This is where the concept of a *trust boundary* comes in.

Simply put, it is a boundary before which we cannot trust the validity of the received data, and after which we can rely on certain guarantees provided by our model.

```text
        External World
              │
    ┌─────────┼──────────┐
    │         │          │
 Remote     Local      User
  API      Database    Input
    │         │          │
    └─────────┼──────────┘
              │
              ▼
      Mapping & Validation
              │
══════════════╪══════════════ Trust Boundary
              │
              ▼
         Domain Model
              │
              ▼
        Business Logic
```

For example, when we receive a product price from the server, we cannot be sure that it is non-negative.

But once we have an instance of our domain type `Money`, we can rely on that guarantee.

Of course, this does not mean the data is always up to date or accurately reflects the actual state of the system. But we can be confident that it follows the rules we built into our model.

### The Repository as a Data Access Boundary

In mobile applications, we usually work with external data sources through repositories.

Consider a simple product repository contract:

```kotlin
interface ProductRepository {

    suspend fun getProduct(
        id: ProductId,
    ): Product
}
```

The repository accepts a domain identifier and returns a domain model.

The calling code does not need to know where the product came from: the network, a local database, or a cache.

```text
ProductRepository
        │
        ▼
ProductRepositoryImpl
        │
        ├── RemoteDataSource
        │       └── ProductDto
        │              │
        │              ▼
        │          toDomain()
        │              │
        │              └────► Product
        │
        └── LocalDataSource
                └── ProductEntity
                       │
                       ▼
                   toDomain()
                       │
                       └────► Product
```

Each source can have its own data model and its own way of transforming it.

Regardless of the source, however, the repository returns the same domain type when the operation succeeds.

### What If the Transformation Fails?

Let's return to our mapping function:

```kotlin
fun ProductDto.toDomain():
    Either<ProductMappingError, Product>
```

It returns an `Either`, but the repository contract returns a `Product` directly.

What should we do if the server returns data from which we cannot create a domain model?

In this case, I treat the situation as a violation of the external contract rather than a failure of a business operation.

So let's create a corresponding exception:

```kotlin
class InvalidProductDataException(
    val error: ProductMappingError,
) : RuntimeException("Invalid product data: $error")
```

And implement our repository:

```kotlin
class ProductRepositoryImpl(
    private val remoteDataSource: ProductRemoteDataSource,
) : ProductRepository {

    override suspend fun getProduct(
        id: ProductId,
    ): Product =
        remoteDataSource.getProduct(id.value)
            .toDomain()
            .fold(
                ifLeft = {
                    throw InvalidProductDataException(it)
                },
                ifRight = { it },
            )
}
```

If the data is successfully retrieved and transformed, the repository returns a `Product`.

If the transformation fails, we get an exception. The information about the cause of the error is not lost — it remains inside `InvalidProductDataException`.

```text
RemoteDataSource
    │
    ├── Exception ──────────► Propagate
    │
    └── ProductDto
            │
            ▼
        toDomain()
            │
            ├── Left ───────► InvalidProductDataException
            │
            └── Right ──────► Product
```

Notice that we use `Either` within the data layer to make transformations easier, but we do not make mapping errors part of the repository's return type.

In this example, infrastructure errors propagate as exceptions, while typed errors in business operation contracts are reserved for expected rejections related to business rules.

Using `Either` does not automatically make an error a domain error. What matters is the context in which it occurs.

We will discuss the distinction between infrastructure and domain errors in more detail in the next article.

### What Does the Calling Code Get?

Imagine we need to obtain the current product price.

Let's create a small use case:

```kotlin
class GetProductPriceUseCase(
    private val repository: ProductRepository,
) {

    suspend operator fun invoke(
        id: ProductId,
    ): Money {
        val product = repository.getProduct(id)

        return product.price.currentPrice()
    }
}
```

Notice how simple this function is.

We do not need to check whether the currency is supported, whether the price is negative, or whether the discounted price is present.

All these checks were performed when the domain objects were created.

Let's compare the two approaches:

```text
Without a trust boundary

Raw Data
    │
    ▼
Repository
    │
    ▼
Use Case ──► Validation
    │
    ▼
ViewModel ─► Validation
    │
    ▼
UI ────────► Validation
```

```text
With a trust boundary

Raw Data
    │
    ▼
Mapping & Validation
    │
    ├── Invalid Data ──► Exception
    │
    └── Domain Model
            │
            ▼
         Use Case
            │
            ▼
         ViewModel
            │
            ▼
            UI
```

In the first case, responsibility for data validity may be spread across different application components.

In the second case, invariant validation is concentrated in the process of creating domain objects.

This does not mean that use cases will no longer contain any checks. But those checks can now focus on executing business operations rather than revalidating existing domain values.

**The more guarantees the domain model provides, the fewer things developers need to keep in mind when working with it.**

## Conclusion

When designing the domain layer, it is important to think not only about the models themselves, but also about how data enters those models.

In this article, we covered three main principles:

| Principle | Benefit |
|---|---|
| Model separation | Keeps the domain independent of external contract details |
| Controlled transformation | Creates valid domain objects without duplicating validation |
| Trust boundary | Lets the rest of the application work with already validated values |

Each component has its own responsibility:

```text
Mapper
└── Knows how to transform data

Domain Model
└── Knows what data is valid

Repository
└── Knows how to obtain domain objects
```

If we combine the ideas from the previous article and this one, we get the following picture:

```text
External Data
    │
    ▼
DTO
    │
    ▼
Mapping
    │
    ▼
Smart Constructors
    │
    ├── Invalid Data ──► Exception
    │
    └── Domain Model
            │
            ▼
      Business Logic
```

The goal of this approach is not to create as many models, mappers, or architectural abstractions as possible.

The goal is to validate data when it enters the domain, rather than every time we start working with it.

This makes code simpler. Not necessarily by reducing the number of classes or lines of code, but by reducing the number of things developers need to remember when working with domain objects.

**A good domain model lets us focus on business logic rather than constantly checking data validity.**

However, even if all our domain objects are valid, that does not mean every operation on them can succeed.

A valid product may be out of stock. A valid order may no longer be cancellable. A valid monetary amount may exceed the allowed transaction limit.

How should we represent these situations in code? Should we use exceptions or make errors part of the business operation contract?

That is exactly what the next article will cover — **“Error Handling: From Exceptions to Typed Results.”**
