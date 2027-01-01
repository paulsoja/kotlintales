---
title: "Zipper — моделирование выбора в Kotlin"
date: 2027-01-01
draft: false
commentsId: "practical-kotlin-patterns-01"
series: ["Практические паттерны в Kotlin"]
seriesPart: 1
---

*Практические паттерны в Kotlin · Часть 1*

Пользователь открывает «Избранное». Через секунду экран обновляется, и перед ним уже «Акции». Он никуда не нажимал. Приложение не упало. В логах всё чисто.

С чего бы вы начали искать ошибку? Я бы посмотрел, как экран хранит выбранную вкладку.

## 1. Как теряется выбор

Для вкладок мне долгое время хватало двух полей в состоянии экрана.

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

Теперь представим, что с сервера пришла новая конфигурация. «Избранное» переместилось в начало списка.

```kotlin
val updated = state.copy(
    tabs = listOf(Tab.FAVORITES, Tab.PRODUCTS, Tab.OFFERS),
)

val selected = updated.tabs[updated.selectedIndex] // OFFERS
```

Индекс по-прежнему указывает на третью вкладку. Вот только пользователь выбирал «Избранное». Если бы сервер вообще убрал одну из вкладок, мы бы хотя бы получили `IndexOutOfBoundsException`. Здесь же все обращения к списку остаются корректными.

Можно хранить саму вкладку. Тогда перестановка элементов нам больше не страшна. Но что произойдёт, если «Избранное» станет недоступно?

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

Такой код прекрасно компилируется. А какую вкладку теперь подсветить?

В обоих вариантах у нас есть одно правило, которое приходится помнить всякий раз, когда мы обновляем состояние экрана.

> Выбранный элемент должен принадлежать текущему списку.

Можно ли устроить саму структуру данных так, чтобы это правило выполнялось автоматически? Одну из идей я позаимствовал из функционального программирования.

## 2. Как устроен Zipper

Zipper позволяет перемещаться по структуре данных и изменять её в текущей позиции. У него есть **фокус** — элемент, с которым мы сейчас работаем, и **контекст** — всё, что нужно, чтобы восстановить структуру целиком.

Возьмём список `[A, B, C, D, E]` и поместим в фокус `C`. Контекст составят два списка, по одному с каждой стороны.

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

Почему слева сначала `B`, а потом `A`? Я храню левую часть в обратном порядке, чтобы ближайший сосед с каждой стороны всегда был первым в своём списке. Посмотрите, как это упрощает переходы.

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

При вызове `next()` мы кладём текущий элемент в начало левого списка, а его правого соседа перемещаем в фокус. Для `previous()` достаточно поменять стороны местами. На границе списка я оставляю фокус там, где он был.

| Действие | Слева | Фокус | Справа |
|---|---|:---:|---|
| Начало | B, A | **C** | D, E |
| `next()` | C, B, A | **D** | E |
| `next()` | D, C, B, A | **E** | — |
| `previous()` | C, B, A | **D** | E |

А где теперь хранится исходный список? Его можно собрать из трёх частей. Именно здесь видно, почему фокус всегда принадлежит списку.

```kotlin
fun <T> Zipper<T>.toList(): List<T> =
    left.asReversed() + focus + right
```

### Изменение текущего элемента

Представьте пошаговую форму. Пользователь заполняет адрес доставки, переходит к оплате, а затем возвращается, чтобы исправить номер квартиры. Если каждый шаг хранит введённые данные, нам пригодится ещё одна операция.

```kotlin
fun <T> Zipper<T>.update(
    transform: (T) -> T,
): Zipper<T> = copy(focus = transform(focus))
```

Посмотрим на том же примере с буквами, что увидит пользователь, вернувшись на предыдущий шаг.

```kotlin
val edited = zipper.update { it.lowercase() }
val back = edited.next().previous()

check(back.focus == "c")
check(back.toList() == listOf("A", "B", "c", "D", "E"))
```

Изменение сохранилось. Сама операция `update()` затронула только фокус. Оба списка мы использовали повторно.

В классической реализации на неизменяемых связных списках переход к соседу занимает O(1). Здесь для наглядности я использую обычные списки Kotlin. Операции `+` и `drop()` могут копировать элементы, поэтому у этого примера такой гарантии нет.

## 3. От фокуса к выбору

Вернёмся к вкладкам. Когда пользователь нажимает на пятую вкладку, мне уже известно, куда он хочет попасть. Перестраивать левую и правую части ради этого перехода кажется лишней работой. А для отрисовки вкладок мне всё равно нужен полный список в исходном порядке.

Из Zipper я взял одну идею — хранить текущий элемент вместе с его окружением. Для вкладок я оставил список целиком и добавил выбранный элемент. Получились те самые два поля, с которых мы начали статью.

Разница в том, что теперь у этих полей есть собственный тип. Он и отвечает за связь между ними.

### Обязательный выбор — RequiredSelectionList

Вот сокращённая версия класса, который я использую в состоянии экранов. Для коллекций я использую `ImmutableList` из `kotlinx.collections.immutable`. Сами элементы тоже должны быть неизменяемыми, чтобы класс соблюдал контракт `@Immutable` в Compose.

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

Конструктор я оставил публичным. Проверка в `init` выполняется и при прямом вызове конструктора, и при вызове `copy()`. Отдельно проверять список на пустоту даже не пришлось. Если он содержит выбранный элемент, в нём уже есть хотя бы один элемент.

Попробуем воспроизвести ошибку из начала статьи.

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

А если сервер убрал «Избранное»? Здесь нужно принять решение. Допустим, в таком случае по требованиям мы открываем «Товары».

```kotlin
val available = listOf(Tab.PRODUCTS, Tab.OFFERS)
val updated = favorites.updateItems(
    items = available,
    selectedItem = Tab.PRODUCTS,
)
```

Если опустить второй аргумент, `updateItems()` попытается сохранить прежний выбор и мы получим `IllegalArgumentException`. Поэтому я определяю запасной вариант там, где известны правила экрана. Если вкладок не осталось совсем, экрану понадобится отдельное состояние для пустого списка.

### Необязательный выбор — OptionalSelectionList

Теперь представьте каталог товаров. Категория выбрана всегда, а фильтр по бренду пользователь может сбросить. Что делать, если после смены категории выбранный бренд исчез из списка? В нашем каталоге достаточно снять фильтр.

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

Вот как оба типа выглядят рядом.

```kotlin
data class CatalogState(
    val categories: RequiredSelectionList<CategoryUi>,
    val brands: OptionalSelectionList<BrandUi>,
)
```

Когда с сервера приходят доступные бренды, во ViewModel остаётся один вызов.

```kotlin
_state.update { state ->
    state.copy(brands = state.brands.updateItems(newBrands))
}
```

Если выбранный бренд остался в списке, фильтр сохранится. Если исчез, `takeIf` вернёт `null`.

Именно ради следующего различия я предпочитаю два типа одному классу с флагом `isSelectionRequired`.

```kotlin
state.brands.clearSelection()
state.categories.clearSelection() // Unresolved reference
```

Ошибку во второй строке обнаружит компилятор. А вот принадлежность выбранного элемента коллекции мы проверяем уже во время выполнения, когда знаем её содержимое.

### Что стоит учитывать

В обоих классах выбор определяется через `equals()`. Для вкладок из нашего примера это удобно. С брендами есть тонкость. Допустим, `BrandUi` — это `data class` с полями `id` и `productCount`. После обновления количество товаров изменилось. Идентификатор остался прежним, но два объекта уже не равны. Фильтр сбросится, хотя бренд по-прежнему доступен.

Если выбор должен переживать такие изменения, я бы хранил ключ выбранного бренда и искал актуальный объект по нему. А если в списке допустимы два равных элемента, стоит заранее решить, нужно ли различать их позиции.

## Что я взял из Zipper

В пошаговой форме мне удобно мыслить в терминах «следующий шаг», «предыдущий шаг» и «изменить текущий шаг». Эти операции хорошо ложатся на классический Zipper.

Для вкладок и фильтров мне важнее знать, что выбрано и что делать с выбором после обновления данных. Так появились `RequiredSelectionList` и `OptionalSelectionList`. Это самостоятельные структуры, вдохновлённые идеей фокуса и контекста.

Теперь, когда я вижу в состоянии экрана поля `items` и `selectedItem`, я задаю один вопрос. **Что должно произойти, если выбранный элемент исчезнет из списка?** В ответе часто и скрывается правило, ради которого стоит выделить отдельный тип.

---

*В следующей статье серии разберём конечный автомат (State Machine) и посмотрим, как описать поведение заказа через состояния, события и переходы.*
