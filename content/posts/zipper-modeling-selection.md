---
title: "Zipper — Modeling Selection in Kotlin"
date: 2027-01-01
draft: false
commentsId: "practical-kotlin-patterns-01"
series: ["Practical Kotlin Patterns"]
seriesPart: 1
---

*Practical Kotlin Patterns · Part 1*

A user opens Favorites. A second later, the screen refreshes and they’re looking at Offers. They haven’t tapped anything. The app hasn’t crashed. The logs look fine.

Where would you start looking for the bug? I’d check how the screen keeps track of the selected tab.

## 1. How a selection gets lost

For a long time, I used just two fields in my screen state to handle tabs.

```kotlin
enum class Tab { PRODUCTS, OFFERS, FAVORITES }

data class ScreenState(
    val tabs: List<Tab>,
    val selectedIndex: Int,
)

val state = ScreenState(
    tabs = listOf(Tab.PRODUCTS, Tab.OFFERS, Tab.FAVORITES),
    selectedIndex = 2,
)
```

Now suppose the server sends a new configuration. Favorites moves to the front of the list.

```kotlin
val updated = state.copy(
    tabs = listOf(Tab.FAVORITES, Tab.PRODUCTS, Tab.OFFERS),
)

val selected = updated.tabs[updated.selectedIndex] // OFFERS
```

The index still points to the third tab. The user picked Favorites. If the server had removed a tab altogether, we’d at least have seen an `IndexOutOfBoundsException`. Here, every list access is valid.

We could store the tab itself. That takes care of reordering. But what happens when Favorites becomes unavailable?

```kotlin
data class ScreenState(
    val tabs: List<Tab>,
    val selectedTab: Tab,
)

val state = ScreenState(
    tabs = listOf(Tab.PRODUCTS, Tab.OFFERS),
    selectedTab = Tab.FAVORITES,
)
```

This compiles just fine. Which tab should the UI highlight?

Both designs rely on a rule we have to remember every time we update the screen state.

> The selected item must belong to the current list.

Could the data structure itself enforce that rule? I borrowed an idea from functional programming.

## 2. How a zipper works

A zipper lets us navigate a data structure and edit it at the current position. It has a **focus**, the element we’re working on, and a **context**, the information we need to rebuild the whole structure.

Take the list `[A, B, C, D, E]` and put `C` in focus. Its context consists of two lists, one on each side.

```kotlin
data class Zipper<T>(
    val left: List<T>,
    val focus: T,
    val right: List<T>,
)

val zipper = Zipper(
    left = listOf("B", "A"),
    focus = "C",
    right = listOf("D", "E"),
)
```

Why does `B` come before `A` on the left? Reversing the left side puts the nearest neighbor at the head of each list. Look at what that does for navigation.

```kotlin
fun <T> Zipper<T>.next(): Zipper<T> {
    if (right.isEmpty()) return this

    return Zipper(
        left = listOf(focus) + left,
        focus = right.first(),
        right = right.drop(1),
    )
}

fun <T> Zipper<T>.previous(): Zipper<T> {
    if (left.isEmpty()) return this

    return Zipper(
        left = left.drop(1),
        focus = left.first(),
        right = listOf(focus) + right,
    )
}
```

Calling `next()` puts the current element at the head of the left list and moves its right neighbor into focus. For `previous()`, we swap sides. At either boundary, I leave the focus where it is.

| Action | Left | Focus | Right |
|---|---|:---:|---|
| Start | B, A | **C** | D, E |
| `next()` | C, B, A | **D** | E |
| `next()` | D, C, B, A | **E** | — |
| `previous()` | C, B, A | **D** | E |

Where do we keep the original list? We can reconstruct it from the three parts. This is where it becomes clear why the focus always belongs to the list.

```kotlin
fun <T> Zipper<T>.toList(): List<T> =
    left.asReversed() + focus + right
```

### Updating the current element

Imagine a multi-step form. The user enters a delivery address, moves on to payment, then goes back to correct the apartment number. If each step holds its own form data, one more operation comes in handy.

```kotlin
fun <T> Zipper<T>.update(
    transform: (T) -> T,
): Zipper<T> = copy(focus = transform(focus))
```

Using our letters again, let’s see what happens when the user returns to the previous step.

```kotlin
val edited = zipper.update { it.lowercase() }
val back = edited.next().previous()

check(back.focus == "c")
check(back.toList() == listOf("A", "B", "c", "D", "E"))
```

The edit survived the round trip. The `update()` operation touched only the focus and reused both lists.

With immutable linked lists, a classic list zipper can move to a neighbor in O(1). I’m using ordinary Kotlin lists here for clarity. Both `+` and `drop()` can copy elements, so this example doesn’t offer that guarantee.

## 3. From focus to selection

Back to our tabs. When a user taps the fifth tab, I already know where they want to go. Rebuilding the left and right lists for that jump feels like extra work. And I still need all the tabs in display order to render the row.

I took one idea from the zipper — keeping the current element together with its context. For tabs, I kept the list intact and added the selected item. That brings us right back to the two fields we started with.

The difference is that these fields now have a type of their own. That type enforces the relationship between them.

### Required selection

Here’s a shortened version of the class I use in screen state. The collection is an `ImmutableList` from `kotlinx.collections.immutable`. Its elements must also be immutable to honor the Compose `@Immutable` contract.

```kotlin
@Immutable
data class RequiredSelectionList<T : Any>(
    val items: ImmutableList<T>,
    val selectedItem: T,
) {
    init {
        require(selectedItem in items) {
            "Selected item must be contained in items."
        }
    }

    fun select(item: T): RequiredSelectionList<T> =
        copy(selectedItem = item)

    fun updateItems(
        items: List<T>,
        selectedItem: T = this.selectedItem,
    ): RequiredSelectionList<T> = copy(
        items = items.toImmutableList(),
        selectedItem = selectedItem,
    )
}
```

I left the constructor public. The check in `init` runs both when we call the constructor directly and when we use `copy()`. There’s no need for a separate check for an empty list. A list that contains the selected item already has at least one element.

Let’s try to reproduce the bug from the opening example.

```kotlin
val tabs = RequiredSelectionList(
    items = persistentListOf(Tab.PRODUCTS, Tab.OFFERS, Tab.FAVORITES),
    selectedItem = Tab.PRODUCTS,
)

val favorites = tabs.select(Tab.FAVORITES)
val reordered = favorites.updateItems(
    listOf(Tab.FAVORITES, Tab.PRODUCTS, Tab.OFFERS)
)

check(reordered.selectedItem == Tab.FAVORITES)
```

What if the server removes Favorites? We need a policy for that. Suppose the product requirement is to open Products in that case.

```kotlin
val available = listOf(Tab.PRODUCTS, Tab.OFFERS)
val updated = favorites.updateItems(
    items = available,
    selectedItem = Tab.PRODUCTS,
)
```

If we omit the second argument, `updateItems()` tries to keep the previous selection and we get an `IllegalArgumentException`. That’s why I choose a fallback where the screen’s rules are known. If no tabs remain, the screen needs a separate empty state.

### Optional selection

Now imagine a product catalog. A category is always selected, but the user can clear the brand filter. What if switching categories removes the selected brand from the list? In our catalog, we can simply clear the filter.

```kotlin
@Immutable
data class OptionalSelectionList<T : Any>(
    val items: ImmutableList<T> = persistentListOf(),
    val selectedItem: T? = null,
) {
    init {
        require(selectedItem == null || selectedItem in items) {
            "Selected item must be contained in items."
        }
    }

    fun select(item: T): OptionalSelectionList<T> =
        copy(selectedItem = item)

    fun clearSelection(): OptionalSelectionList<T> =
        copy(selectedItem = null)

    fun updateItems(items: List<T>): OptionalSelectionList<T> =
        copy(
            items = items.toImmutableList(),
            selectedItem = selectedItem?.takeIf { it in items },
        )
}
```

Here’s how the two types look side by side.

```kotlin
data class CatalogState(
    val categories: RequiredSelectionList<CategoryUi>,
    val brands: OptionalSelectionList<BrandUi>,
)
```

When the available brands arrive from the server, the ViewModel makes a single call to update the list.

```kotlin
_state.update { state ->
    state.copy(brands = state.brands.updateItems(newBrands))
}
```

If the selected brand is still available, the filter stays in place. If it’s gone, `takeIf` returns `null`.

The next two lines show why I prefer two types to a single class with an `isSelectionRequired` flag.

```kotlin
state.brands.clearSelection()
state.categories.clearSelection() // Unresolved reference
```

The compiler catches the mistake on the second line. Membership in the list is checked at runtime, when we know what the list contains.

### A detail worth checking

Both classes use `equals()` to determine selection. That works well for our tabs. Brands are trickier. Suppose `BrandUi` is a data class with two properties, `id` and `productCount`. After a refresh, the count changes. The ID stays the same, but the two objects are no longer equal. The filter clears even though the brand is still available.

If the selection needs to survive those changes, I’d store the selected brand’s key and use it to look up the current object. If the list can contain two equal items, I’d also ask whether their positions need to be distinguished.

## What I took from the zipper

In a multi-step form, I think in terms of moving forward, going back, and editing the current step. Those operations fit a classic zipper well.

With tabs and filters, I care more about what’s selected and what happens to that selection after a refresh. That’s how I ended up with `RequiredSelectionList` and `OptionalSelectionList`, two separate structures inspired by the idea of focus and context.

These days, when I see `items` and `selectedItem` in screen state, I ask one question. **What should happen if the selected item disappears from the list?** The answer often reveals a rule worth giving a type of its own.

---

*In the next article, we’ll use a state machine to model an order in terms of states, events, and transitions.*
