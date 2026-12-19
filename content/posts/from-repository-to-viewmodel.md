---
title: "From Repository to ViewModel: Designing for Change"
date: 2026-12-19
draft: false
commentsId: "domain-layer-05"
series: ["Domain Modeling in Kotlin"]
tags: ["Domain Modeling"]
seriesPart: 5
---

*Part 5 of the series on the domain layer in mobile apps.*

Imagine requesting a hundred products from a server. The response arrives, the JSON decodes successfully, and one product has a negative price.

How many products will the user see?

In [Part 3](/posts/from-dto-to-domain-model/), we decided how to handle that product. Its `toDomain()` function returns an error, and the repository implementation in our example throws an `InvalidProductDataException`.

Back then we were loading a single product. Apply the same decision to every item in a list and one invalid price prevents us from showing the other 99 products.

When did we make that decision for the catalog?

## 1. Who owns the repository contract?

Let’s start with an interface you might find in an Android app.

```kotlin
interface ProductsRepository {
    suspend fun getProducts(): List<ProductDto>
}
```

Suppose we move this interface into the `:domain` module and leave the implementation in `:data`. Where does `ProductDto` go?

Leave the DTO in Data and Domain needs a dependency on Data. Move it along with the interface and the next change to the server’s response format may require editing the domain module.

I usually start with the caller. To build a catalog I need products with valid prices. I’ve already dealt with the server’s price format and optional fields in the mapper.

```kotlin
interface ProductsRepository {
    suspend fun getProducts(): List<Product>
}
```

In this architecture I keep the interface in Domain alongside the use cases that need it. Data depends on Domain, implements the interface, and knows about the actual data sources. We supply the implementation when we wire up the app.

But what does an empty list mean? Did the server return an empty catalog? Did we discard every product? Did someone call `getOrDefault(emptyList())` after a failed request?

## 2. What counts as a successful load?

Back to our hundred products. I can think of at least three reasonable behaviors.

- **Reject the entire result.** Someone reviewing a paid order expects to see every item.
- **Skip invalid products.** The remaining cards may be enough for a recommendations carousel.
- **Return a partial result.** Show the available products and let the user know that some items couldn’t be loaded.

The rules for creating a `Product` stay the same across all three scenarios. What changes is how complete the result needs to be.

Let’s pick the third option for our catalog and add one condition. If the server sent products but we couldn’t construct a single `Product`, we’ll show an error. Telling the user “No products found” would be misleading.

```kotlin
sealed interface CatalogError {
    data object Unavailable : CatalogError
    data object InvalidData : CatalogError
}

sealed interface Catalog {
    val products: List<Product>

    data class Complete(
        override val products: List<Product>,
    ) : Catalog

    data class Partial(
        override val products: List<Product>,
        val skipped: Int,
    ) : Catalog {
        init {
            require(products.isNotEmpty())
            require(skipped > 0)
        }
    }
}

interface ProductsRepository {
    suspend fun getCatalog(): Either<CatalogError, Catalog>
}
```

Why rename the method? We now have a specific policy for loading a catalog. I’d hate for someone working on paid orders tomorrow to pick up that policy by accident.

A `Complete` catalog can be empty. A `Partial` catalog needs at least one product to display and at least one skipped item. For brevity I check both conditions in the constructor.

## 3. Where should errors be translated?

In [Part 4](/posts/error-handling/) we agreed that `Money` knows nothing about products. For the same reason, a single product’s mapper shouldn’t need to know how many other products we received.

Let’s put the completeness policy in a separate function in Domain. We can test it without Retrofit, a database, or coroutines.

```kotlin
fun buildCatalog(
    items: List<Either<ProductCreationError, Product>>,
): Either<CatalogError, Catalog> {
    val products = items.mapNotNull { it.getOrNull() }
    val skipped = items.size - products.size

    return when {
        skipped == 0 -> Either.Right(Catalog.Complete(products))
        products.isEmpty() -> Either.Left(CatalogError.InvalidData)
        else -> Either.Right(Catalog.Partial(products, skipped))
    }
}
```

The order of the first two checks matters. Both conditions hold for an empty response. Swap them and an empty catalog becomes an error.

Here’s the implementation in Data. Assume the data source already distinguishes a service outage from a response it couldn’t decode.

```kotlin
sealed interface SourceError {
    data object Offline : SourceError
    data object Timeout : SourceError
    data object ServiceUnavailable : SourceError
    data object DecodingFailed : SourceError
}

interface ProductDataSource {
    suspend fun getProducts(): Either<SourceError, List<ProductDto>>
}

class ProductsRepositoryImpl(
    private val source: ProductDataSource,
) : ProductsRepository {

    override suspend fun getCatalog(): Either<CatalogError, Catalog> =
        either {
            val dtos = source.getProducts()
                .mapLeft { it.toCatalogError() }
                .bind()

            buildCatalog(dtos.map { it.toDomain() }).bind()
        }

    private fun SourceError.toCatalogError(): CatalogError =
        when (this) {
            SourceError.Offline,
            SourceError.Timeout,
            SourceError.ServiceUnavailable -> CatalogError.Unavailable

            SourceError.DecodingFailed -> CatalogError.InvalidData
        }
}
```

Notice where we call `bind()`. A data source failure ends the operation. Inside `map`, we deliberately keep each `Either`. If we stopped at the first mapping failure, we’d never reach `buildCatalog`.

There’s a limit to what this buys us. If a single field causes the decoder to reject the entire response, we have no DTO list to work with. Recovering the remaining products would require decoding individual entries in Data.

Why collapse three failures into one? For now, all three lead to a retry. If going offline should open a downloaded catalog, we have a reason to revisit the contract. Data can record diagnostic details before translating the error.

## 4. What’s left for the ViewModel?

Suppose the designer wants a notice above the list. A complete catalog shouldn’t reserve any space for it.

```kotlin
sealed interface ProductsState {
    data object Loading : ProductsState
    data object Empty : ProductsState
    data object Retry : ProductsState
    data object DataError : ProductsState

    data class Content(
        val items: List<ProductUi>,
        val skipped: Int,
    ) : ProductsState
}

private fun Catalog.toUiState(): ProductsState =
    when (this) {
        is Catalog.Complete ->
            if (products.isEmpty()) ProductsState.Empty
            else ProductsState.Content(products.map { it.toUi() }, 0)

        is Catalog.Partial ->
            ProductsState.Content(products.map { it.toUi() }, skipped)
    }

private fun CatalogError.toUiState(): ProductsState =
    when (this) {
        CatalogError.Unavailable -> ProductsState.Retry
        CatalogError.InvalidData -> ProductsState.DataError
    }
```

Here, `Product.toUi()` prepares each card’s display data, including the formatted price. The screen shows a notice when `skipped > 0`. Switching to a snackbar tomorrow won’t affect the repository contract.

That leaves us with this code for the initial load in the ViewModel.

```kotlin
private fun loadProducts() = viewModelScope.launch {
    _state.value = ProductsState.Loading
    _state.value = repository.getCatalog().fold(
        ifLeft = { it.toUiState() },
        ifRight = { it.toUiState() },
    )
}
```

### Where’s the use case?

I could add another class.

```kotlin
class GetCatalogUseCase(
    private val repository: ProductsRepository,
) {
    suspend operator fun invoke(): Either<CatalogError, Catalog> =
        repository.getCatalog()
}
```

For now it simply delegates the call. If the team routes all repository access through use cases, I’m happy to keep it. But consider a more interesting requirement.

Suppose we want to show only favorites. We load a partial catalog, match it against the user’s favorite product IDs, and find no matches.

Can we tell the user “You haven’t added any favorites yet”?

No. The user may have saved a product, and it might be the very one with the negative price. In fact, we can’t tell whether the skipped product was a favorite. Our contract retained only a count.

This is where I’d introduce a `GetFavoriteProductsUseCase`. It can distinguish an empty set of favorite IDs from a failure to load cards for saved IDs. If we need to explain exactly why each card is missing, we’ll also have to revisit what the repository returns.

## 5. Which tests would I write first?

I’d start with two cases that are easy to confuse on screen.

```kotlin
@Test
fun emptyResponseIsACompleteCatalog() {
    assertEquals(
        Either.Right(Catalog.Complete(emptyList())),
        buildCatalog(emptyList()),
    )
}

@Test
fun allProductsRejectedIsAnError() {
    val invalid = Either.Left(ProductCreationError.InvalidProductTitle)

    assertEquals(
        Either.Left(CatalogError.InvalidData),
        buildCatalog(listOf(invalid)),
    )
}
```

I’d also pin down the original requirement. Here, `validProduct()` is a test fixture that builds a valid product.

```kotlin
@Test
fun invalidProductDoesNotHideTheNextOne() {
    val product = validProduct()
    val items = listOf(
        Either.Left(ProductCreationError.InvalidProductTitle),
        Either.Right(product),
    )

    assertEquals(
        Either.Right(Catalog.Partial(listOf(product), skipped = 1)),
        buildCatalog(items),
    )
}
```

I put the invalid product first deliberately. The particular reason for rejection doesn’t matter here. I’d test negative prices when testing price construction and DTO mapping.

## 6. What did we gain?

We’ve introduced several models, defined errors, and written mappers to display a list of products. Was it worth it? Let’s change five requirements, one at a time, and see how much code we have to revisit.

### The backend changes the price format

The server used to send prices in dollars. The entire catalog used the same currency.

```json
{ "price": 149.99 }
```

Now the amount is in cents and the currency is explicit.

```json
{ "price": { "amount": 14999, "currency": "USD" } }
```

As long as the catalog supports only USD, we update the DTO and the mapper. The mapper checks the currency code and converts the amount into the representation the domain model expects. We can test the change by verifying that both payloads produce the same price.

Had we passed `ProductDto` straight to the ViewModel, we’d have to track down every place that read `price` as a number. Here, only Data knows about the new format.

### We add a local cache

When the service is unavailable, the app can now show a saved catalog. Suppose the product requirements treat an unexpired cache entry as equivalent to a fresh response. The repository implementation can then choose the source. Even if we later replace Room with another storage technology, the caller still uses the same function.

```kotlin
suspend fun getCatalog(): Either<CatalogError, Catalog>
```

Now add one sentence to the requirements. “If prices are stale, show when they were last updated.” Neither `Complete` nor `Partial` carries a timestamp. We’ll need to extend the contract. The screen needs to know when prices were updated. It still doesn’t care which database stores them.

### The business sets a limit on invalid products

Until now, one valid product was enough to display the catalog. Under the new rule, we reject the whole result if more than 20% of products fail validation. We only need to change one branch of the `when` expression in `buildCatalog()`.

```kotlin
return when {
    skipped == 0 ->
        Either.Right(Catalog.Complete(products))

    skipped.toLong() * 5 > items.size.toLong() ->
        Either.Left(CatalogError.InvalidData)

    else ->
        Either.Right(Catalog.Partial(products, skipped))
}
```

Comparing without division avoids rounding. With 20 out of 100 products skipped, we still return `Partial`. With 21, we return `InvalidData`. An empty response still takes the first branch.

This is where our `invalidProductDoesNotHideTheNextOne` test fails. One of its two products is invalid. That’s 50%, so the test correctly flags a change in behavior. I’d keep the example with its new expected result and add cases at and just above the threshold.

**The method signature stayed the same, but its behavior changed.** The screen already handles both outcomes. If another use case relied on receiving all valid products regardless of the failure rate, we need to check that assumption.

### The designer changes the price display

The product card should now show `$149.99` instead of `149.99 USD`. We change the formatter in Presentation. Both this task and the first one could be titled “Change the price format.” In our example, they don’t touch a single file in common.

### The catalog gains a new state

Suppose users now have to confirm before viewing certain catalogs. We add a new case to `Catalog`.

```kotlin
data class RequiresConfirmation(
    override val products: List<Product>,
) : Catalog
```

Look back at `Catalog.toUiState()` in section 4. We used `when` as an expression, covered `Complete` and `Partial` explicitly, and left out `else`. That code won’t compile until we handle the new case.

There’s a catch. Code that reads `catalog.products` directly will still compile. If products must stay hidden until confirmation, I’d remove the shared `products` property from the interface and keep it only on `Complete` and `Partial`. Those callers would then have to account for the new state too.

### Where does the code change?

| Change | Data | Domain | Presentation |
| --- | --- | --- | --- |
| New JSON format | DTO and mapper | — | — |
| Transparent caching | Sources and repository | — | — |
| Replacing Room | Local source | — | — |
| 20% threshold | — | `buildCatalog()` | — |
| Price display | — | — | Formatter |
| Confirmation | If the server supplies the flag | `Catalog` and access rules | Screen state and UI |

Two things matter to me here. When the JSON format changes, I know where the change stops. When the meaning of a result changes, I want to find out as early as possible which code relied on the old rules. The compiler helped with confirmation. A test caught the change to the failure threshold.

## Conclusion

So how many products will the user see?

In our catalog, 99 products and a notice about one skipped item. We got there without relaxing the price invariant or adding an `isValid` flag to `Product`.

For me, the most useful part of designing this contract was a question we had to ask before writing the implementation. **Can users make a sound decision with only part of the data?**

We’ve also introduced several models, two error types, and a separate function to assess completeness, all to load one list. Is that always worth it?

In the final part of the series, we’ll look at the cost of domain modeling and which of these decisions I’d keep in a small app.
