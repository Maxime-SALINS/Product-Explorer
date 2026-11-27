# ProductExplorer

Application Android développée avec **Jetpack Compose** et **Material Design 3**, dans le cadre d'un fil rouge de TP.

## Sommaire

- [TP11 : Mise à jour dynamique avec StateFlow](#tp11--mise-à-jour-dynamique-avec-stateflow)
- [TP10 : Gestion d'un écran avec ViewModel](#tp10--gestion-dun-écran-avec-viewmodel)
- [TP9 : « Refactorer » les composants interactifs (State Hoisting)](#tp9--refactorer-les-composants-interactifs-state-hoisting)
- [TP8 : Rendre le catalogue interactif localement](#tp8--rendre-le-catalogue-interactif-localement)

---

## TP11 : Mise à jour dynamique avec StateFlow

Cette étape (**TP11**) fait évoluer l'organisation du TP10 : au lieu d'exposer plusieurs propriétés séparées, le `ViewModel` expose **un seul état d'écran observable** grâce à `StateFlow`.

### Objectif de l'étape

- représenter l'état complet de l'écran dans **un seul objet** (`ProductCatalogUiState`) ;
- exposer cet état avec un **`StateFlow`** ;
- le collecter dans l'UI avec **`collectAsState()`** ;
- mettre à jour l'écran automatiquement à chaque changement d'état.

> Le ViewModel publie un état. Compose observe cet état. L'interface se met à jour quand l'état change.

### Ce qui a changé

| Avant (TP10) | Après (TP11) |
|---|---|
| Plusieurs propriétés : `searchQuery`, `showOnlyInStock`, `favoriteProductIds`, `filteredProducts`, `categories` | Un seul état : `uiState: StateFlow<ProductCatalogUiState>` |
| `mutableStateOf` + `private set` dans le ViewModel | `MutableStateFlow` privé + `asStateFlow()` public |
| `filteredProducts` recalculée à la lecture (`get()`) | Liste `products` recalculée dans chaque action via `filterProducts(...)` |
| Le container lisait directement le ViewModel | Le container collecte `uiState` avec `collectAsState()` |

### `ProductCatalogUiState`

Classe qui décrit **l'état courant de l'interface** (sans logique) :

```kotlin
data class ProductCatalogUiState(
    val products: List<ProductUi> = emptyList(),
    val categories: List<String> = emptyList(),
    val searchQuery: String = "",
    val showOnlyInStock: Boolean = false,
    val favoriteProductIds: List<Int> = emptyList()
)
```

### `ProductCatalogViewModel` avec `StateFlow`

```kotlin
private val _uiState = MutableStateFlow(
    ProductCatalogUiState(
        products = allProducts,
        categories = allCategories
    )
)
val uiState: StateFlow<ProductCatalogUiState> = _uiState.asStateFlow()
```

- `_uiState` est **privé** : seul le ViewModel modifie l'état.
- `uiState` est **public** : l'interface peut seulement l'observer.
- `filterProducts(searchQuery, showOnlyInStock)` : fonction privée qui reçoit des valeurs et retourne une nouvelle liste filtrée.
- Chaque action produit une **nouvelle copie** de l'état avec `_uiState.update { currentState -> currentState.copy(...) }` :
  - `onSearchQueryChange` met à jour `searchQuery` et `products` ;
  - `onToggleStockFilter` met à jour `showOnlyInStock` et `products` ;
  - `onFavoriteClick` crée une nouvelle liste de favoris.

### `ProductCatalogContainer`

```kotlin
val uiState by viewModel.uiState.collectAsState()

ProductCatalogScreen(
    products = uiState.products,
    categories = uiState.categories,
    searchQuery = uiState.searchQuery,
    onSearchQueryChange = viewModel::onSearchQueryChange,
    showOnlyInStock = uiState.showOnlyInStock,
    onToggleStockFilter = viewModel::onToggleStockFilter,
    favoriteProductIds = uiState.favoriteProductIds,
    onFavoriteClick = viewModel::onFavoriteClick,
    onProductClick = onProductClick,
    modifier = modifier
)
```

`ProductCatalogScreen` et `ProductListItem` **ne changent pas** : l'écran reste stateless et ne connaît pas `StateFlow`. `MainActivity` et les previews ne changent pas non plus.

### Architecture

```
ProductCatalogViewModel   → expose StateFlow<ProductCatalogUiState>
└── ProductCatalogContainer   → collectAsState()
    └── ProductCatalogScreen      → affiche les valeurs (stateless)
        └── ProductListItem       → affiche un produit
```

### Concepts abordés

| Notion | Rôle |
|---|---|
| `MutableStateFlow` | Stocke l'état dans le ViewModel |
| `StateFlow` | Expose l'état en lecture seule à l'interface |
| `ProductCatalogUiState` | Représente l'état complet de l'écran |
| `collectAsState()` | Transforme le `StateFlow` en état Compose |
| `update` + `copy` | Produisent une nouvelle version de l'état à chaque action |

### Scénarios de test

1. Le catalogue s'affiche.
2. La recherche filtre les produits.
3. Le filtre « en stock » fonctionne.
4. Les favoris changent au clic.
5. Le nombre de produits affichés se met à jour.
6. Les previews claire et sombre compilent.

Le comportement est **identique** à celui du TP10 : seule l'organisation de l'état change.

### Fonctionnalités supplémentaires (TP11, en autonomie)

En plus du TP guidé, quatre améliorations ont été ajoutées et **intégrées à la gestion de l'état avec `StateFlow`**.

| Fonctionnalité | Description |
|---|---|
| Filtre « Favoris » | N'affiche que les produits favoris |
| Filtre par catégorie | Chips cliquables, avec une chip « Toutes » pour retirer le filtre |
| Tri par prix | Chip « Prix » qui alterne : aucun → croissant ↑ → décroissant ↓ → aucun |
| Interface plus soignée | Cœur sur chaque produit et carte « Recherche et filtres » |

#### Nouvel état

```kotlin
enum class PriceSortOrder { NONE, ASCENDING, DESCENDING }

data class ProductCatalogUiState(
    val products: List<ProductUi> = emptyList(),
    val categories: List<String> = emptyList(),
    val searchQuery: String = "",
    val showOnlyInStock: Boolean = false,
    val favoriteProductIds: List<Int> = emptyList(),
    val showOnlyFavorites: Boolean = false,
    val selectedCategory: String? = null,
    val priceSortOrder: PriceSortOrder = PriceSortOrder.NONE
)
```

#### Recalcul centralisé dans le ViewModel

Comme plusieurs critères se combinent (recherche, stock, favoris, catégorie, tri), la liste affichée est recalculée **à un seul endroit** :

```kotlin
private fun buildVisibleProducts(state: ProductCatalogUiState): List<ProductUi> { /* filtres puis tri par prix */ }

private fun updateState(transform: (ProductCatalogUiState) -> ProductCatalogUiState) {
    _uiState.update { currentState ->
        val newState = transform(currentState)
        newState.copy(products = buildVisibleProducts(newState))
    }
}
```

Chaque action passe par `updateState` : `onSearchQueryChange`, `onToggleStockFilter`, `onToggleFavoritesFilter`, `onCategorySelected(category)`, `onPriceSortClick()` et `onFavoriteClick(productId)`. Ainsi, retirer un favori alors que le filtre « Favoris » est actif fait disparaître le produit de la liste.

#### Interface

- **Cœur de favori** : dans `ProductListItem`, un `IconButton` remplace le bouton texte. Cœur vide (`FavoriteBorder`) si le produit n'est pas favori, cœur plein rouge (`Favorite`) sinon.
- **`FiltersCard`** : une `Card` qui regroupe le champ de recherche (avec icône), les `FilterChip` « En stock », « Favoris » et « Prix », un séparateur, puis les catégories.
- **État vide** : un message s'affiche quand aucun produit ne correspond à la sélection.
- `ProductCatalogScreen` reste **stateless** : elle reçoit simplement de nouveaux paramètres et callbacks, et les previews sont mises à jour en conséquence.

#### Scénarios de test supplémentaires

1. Activer « Favoris », puis retirer un favori : le produit disparaît.
2. Choisir une catégorie, puis taper une recherche : les deux filtres s'appliquent ensemble.
3. Cliquer sur « Prix » plusieurs fois : les trois états du tri s'enchaînent.
4. Combiner les filtres jusqu'à n'avoir aucun résultat : le message d'état vide s'affiche.

### Suite du fil rouge

À ce stade, les données restent **locales**. Cette organisation pourra être réutilisée avec des sources de données plus avancées.

---

## TP10 : Gestion d'un écran avec ViewModel

Cette étape (**TP10**) déplace l'état principal de l'écran catalogue dans un **ViewModel**, afin que le composable ne s'occupe plus que de l'affichage.

### Objectif de l'étape

Un `ViewModel` conserve et gère les données utilisées par un écran. Il gère ici :

- le texte de recherche ;
- le filtre « produits en stock » ;
- les favoris ;
- la liste filtrée ;
- les actions de l'utilisateur.

Il conserve aussi ses données lorsque l'écran est recréé (ex. rotation).

> Le composable affiche l'état, tandis que le ViewModel gère cet état.

### Ce qui n'a pas changé

Les données locales, `ProductUi`, `sampleProducts()`, `sampleCategories()`, `ProductCatalogScreen`, `ProductListItem` et le thème Material 3.

### Dépendance ViewModel Compose

Pour utiliser `viewModel()`, la dépendance `lifecycle-viewmodel-compose` a été ajoutée via le Version Catalog :

```toml
# gradle/libs.versions.toml
[libraries]
androidx-lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
```

```kotlin
// app/build.gradle.kts
implementation(libs.androidx.lifecycle.viewmodel.compose)
```

### `ProductCatalogViewModel`

Le ViewModel possède :

- `allProducts` (privé) : la liste complète ;
- `categories` : les catégories exposées à l'écran ;
- `searchQuery`, `showOnlyInStock`, `favoriteProductIds` : états en `mutableStateOf` avec `private set` (seul le ViewModel peut les modifier) ;
- `filteredProducts` : propriété calculée à partir de l'état courant ;
- `onSearchQueryChange`, `onToggleStockFilter`, `onFavoriteClick` : fonctions qui représentent les **intentions de l'utilisateur**.

### `ProductCatalogContainer`

Il ne contient plus aucun état : il récupère le ViewModel avec `viewModel()` et transmet ses données à l'écran stateless.

```kotlin
@Composable
fun ProductCatalogContainer(
    onProductClick: (ProductUi) -> Unit,
    modifier: Modifier = Modifier,
    viewModel: ProductCatalogViewModel = viewModel()
) {
    ProductCatalogScreen(
        products = viewModel.filteredProducts,
        categories = viewModel.categories,
        searchQuery = viewModel.searchQuery,
        onSearchQueryChange = viewModel::onSearchQueryChange,
        showOnlyInStock = viewModel.showOnlyInStock,
        onToggleStockFilter = viewModel::onToggleStockFilter,
        favoriteProductIds = viewModel.favoriteProductIds,
        onFavoriteClick = viewModel::onFavoriteClick,
        onProductClick = onProductClick,
        modifier = modifier
    )
}
```

### `MainActivity`

`MainActivity` ne transmet plus les produits ni les catégories :

```kotlin
ProductCatalogContainer(
    onProductClick = {},
    modifier = Modifier.padding(innerPadding)
)
```

### Architecture

```
MainActivity
└── ProductCatalogContainer       → relie le ViewModel à Compose
    └── ProductCatalogViewModel   → possède l'état de l'écran
        └── ProductCatalogScreen  → affiche l'interface (stateless)
            └── ProductListItem   → affiche un produit
```

### Prévisualisations

Les previews affichent le composable **stateless** `ProductCatalogScreen`, pour ne pas dépendre d'un ViewModel :

- `ProductCatalogScreenLightPreview` : thème clair ;
- `ProductCatalogScreenDarkPreview` : thème sombre (recherche « audio », filtre stock actif, favori n°2) ;
- `ProductCatalogScreenStatelessPreview` : écran stateless avec valeurs fournies directement.

> Ces previews servent à vérifier le **rendu**. Leurs callbacks sont vides (`{}`), donc le mode interactif ne modifie rien : la logique du ViewModel se teste en lançant l'application.

### Concepts abordés

| Notion | Rôle |
|---|---|
| `ViewModel` | Conserve et gère l'état d'un écran, survit à la rotation |
| `viewModel()` | Récupère le ViewModel depuis un composable |
| `private set` | Seul le ViewModel modifie l'état |
| Intentions utilisateur | Les fonctions `onXxx` reçoivent les événements de l'UI |

### Scénarios de test

1. Saisir une recherche.
2. Effacer la recherche.
3. Activer le filtre stock.
4. Désactiver le filtre stock.
5. Ajouter un produit aux favoris.
6. Retirer un produit des favoris.
7. Tourner l'écran sur un émulateur ou un téléphone.

Le comportement est **identique** à celui du TP9 : l'état n'est plus stocké dans les composables mais dans le ViewModel.

### Suite du fil rouge

Prochaine étape : représenter l'état de l'écran avec **StateFlow** (voir TP11).

---

## TP9 : « Refactorer » les composants interactifs (State Hoisting)

Cette étape (**TP9**) améliore l'organisation du code du TP8 grâce au **State Hoisting** : le comportement de l'application ne change pas, seule la structure du code évolue.

### Objectif de l'étape

Dans le TP8, `ProductCatalogScreen` mélangeait deux responsabilités : **gérer l'état** et **afficher l'interface**. Le TP9 les sépare :

- un composable **stateful** qui possède l'état ;
- des composables **stateless** qui affichent simplement l'interface.

> Les données descendent. Les événements remontent.

### Ce qui a changé

| Avant (TP8) | Après (TP9) |
|---|---|
| `ProductCatalogScreen` possède les états, filtre la liste et affiche l'écran | `ProductCatalogContainer` possède l'état, `ProductCatalogScreen` affiche |
| `MainActivity` appelle `ProductCatalogScreen` | `MainActivity` appelle `ProductCatalogContainer` |
| Les catégories viennent directement de `sampleCategories()` dans l'écran | Les catégories sont reçues en paramètre (`categories`) |
| Previews du catalogue appelant `ProductCatalogScreen` avec 2 paramètres | Previews du container (clair/sombre) + preview de l'écran stateless |

### Architecture

```
MainActivity                      → fournit les données locales
└── ProductCatalogContainer       → STATEFUL : possède et modifie l'état
    └── ProductCatalogScreen      → STATELESS : affiche les valeurs, transmet les événements
        └── ProductListItem       → STATELESS : affiche une carte, signale les clics
```

### `ProductCatalogContainer` (stateful)

Il est responsable de :

- conserver la recherche (`searchQuery`) ;
- conserver le filtre stock (`showOnlyInStock`) ;
- conserver les favoris (`favoriteProductIds`) ;
- calculer la liste filtrée (`filteredProducts`) ;
- gérer `toggleFavorite`.

Il appelle ensuite `ProductCatalogScreen` en lui transmettant l'état actuel et les fonctions de modification :

```kotlin
ProductCatalogScreen(
    products = filteredProducts,
    categories = categories,
    searchQuery = searchQuery,
    onSearchQueryChange = { newValue -> searchQuery = newValue },
    showOnlyInStock = showOnlyInStock,
    onToggleStockFilter = { showOnlyInStock = !showOnlyInStock },
    favoriteProductIds = favoriteProductIds,
    onFavoriteClick = { productId -> toggleFavorite(productId) },
    onProductClick = onProductClick,
    modifier = modifier
)
```

### `ProductCatalogScreen` (stateless)

Il ne contient plus aucun `remember`, `mutableStateOf` ou `rememberSaveable`. Il reçoit uniquement des **valeurs à afficher** et des **callbacks à appeler** :

```kotlin
@Composable
fun ProductCatalogScreen(
    products: List<ProductUi>,
    categories: List<String>,
    searchQuery: String,
    onSearchQueryChange: (String) -> Unit,
    showOnlyInStock: Boolean,
    onToggleStockFilter: () -> Unit,
    favoriteProductIds: List<Int>,
    onFavoriteClick: (Int) -> Unit,
    onProductClick: (ProductUi) -> Unit,
    modifier: Modifier = Modifier
)
```

- `products` est **déjà filtrée** : l'écran n'a pas besoin de savoir comment.
- Le champ de recherche et le bouton de filtre **signalent** les changements (`onSearchQueryChange`, `onToggleStockFilter`) au lieu de modifier un état local.
- L'écran n'est plus attaché à `sampleCategories()`, ce qui le rend plus **réutilisable**.

### `ProductListItem` (stateless)

Inchangé : il reçoit `isFavorite`, `onFavoriteClick` et `onClick`, et ne connaît pas la liste complète des favoris.

### `MainActivity`

```kotlin
ProductCatalogContainer(
    products = sampleProducts(),
    categories = sampleCategories(),
    onProductClick = {},
    modifier = Modifier.padding(innerPadding)
)
```

### Concepts abordés

| Notion | Rôle |
|---|---|
| **State Hoisting** | Remonter l'état dans un composable parent |
| **Composable stateful** | Possède un état (`ProductCatalogContainer`) |
| **Composable stateless** | Reçoit des valeurs et des callbacks (`ProductCatalogScreen`, `ProductListItem`) |
| **Flux de données unidirectionnel** | Les données descendent, les événements remontent |

### Prévisualisations

Les previews du catalogue ont été adaptées :

- `ProductCatalogContainerLightPreview` : container, thème clair ;
- `ProductCatalogContainerDarkPreview` : container, thème sombre ;
- `ProductCatalogScreenStatelessPreview` : écran stateless, avec toutes les valeurs fournies directement.

Les previews de détail produit (en stock et rupture) et d'accueil sont conservées.

### Scénarios de test

1. Saisir un texte de recherche.
2. Activer le filtre stock.
3. Désactiver le filtre stock.
4. Ajouter un favori.
5. Retirer un favori.
6. Vérifier que la liste se met toujours à jour.
7. Vérifier que les previews compilent.

Le comportement est **identique** à celui du TP8 : la différence principale est l'organisation du code.

### Suite du fil rouge

Prochaine étape : déplacer l'état de l'écran dans un **ViewModel**.

---

## TP8 : Rendre le catalogue interactif localement
Application Android développée avec **Jetpack Compose** et **Material Design 3**, dans le cadre d'un fil rouge de TP.

Cette étape (**TP8**) porte sur la **gestion d'état Compose** : le catalogue local de produits devient interactif (recherche, filtre, favoris).

## Objectif de l'étape

Rendre l'écran catalogue interactif avec les premiers outils d'état Compose :

- `remember`
- `mutableStateOf`
- `rememberSaveable`

Les données restent **locales** (aucun appel réseau).

## Fonctionnalités

- **Recherche** : saisie d'un texte qui filtre les produits par titre, marque ou catégorie (insensible à la casse).
- **Filtre « en stock uniquement »** : un bouton active/désactive l'affichage des seuls produits dont le stock est supérieur à 0.
- **Compteur de résultats** : affiche le nombre de produits affichés, mis à jour automatiquement.
- **Favoris** : chaque carte produit propose un bouton « Ajouter aux favoris » / « Retirer des favoris ».
- **Conservation de l'état** : recherche, filtre et favoris survivent à une recréation de l'écran (ex. rotation).

## Concepts abordés

| Outil | Utilisation dans le projet |
|---|---|
| `mutableStateOf` | Crée un état observable : Compose redessine l'UI quand la valeur change |
| `rememberSaveable` | Conserve `searchQuery`, `showOnlyInStock` et `favoriteProductIds` après une recréation de l'écran |
| `remember(...)` | Mémorise `filteredProducts`, recalculée uniquement si `products`, `searchQuery` ou `showOnlyInStock` changent |

> En Compose, on ne modifie pas directement l'interface : on modifie l'état, et l'interface se met à jour à partir de cet état.

## Structure du code (`MainActivity.kt`)

### États dans `ProductCatalogScreen`

```kotlin
var searchQuery by rememberSaveable { mutableStateOf("") }
var showOnlyInStock by rememberSaveable { mutableStateOf(false) }
var favoriteProductIds by rememberSaveable { mutableStateOf(listOf<Int>()) }
```

### Liste filtrée

```kotlin
val filteredProducts = remember(products, searchQuery, showOnlyInStock) {
    products.filter { product ->
        val matchesSearch =
            product.title.contains(searchQuery, ignoreCase = true) ||
            product.brand.contains(searchQuery, ignoreCase = true) ||
            product.category.contains(searchQuery, ignoreCase = true)
        val matchesStock = !showOnlyInStock || product.stock > 0
        matchesSearch && matchesStock
    }
}
```

### Gestion des favoris

Une fonction locale `toggleFavorite(productId)` ajoute ou retire l'identifiant du produit. Une **nouvelle liste** est créée à chaque modification, ce qui permet à Compose de détecter le changement.

### Composables principaux

| Composable | Rôle |
|---|---|
| `ProductCatalogScreen` | Écran catalogue : porte les états, calcule la liste filtrée, affiche la `LazyColumn` |
| `ProductListItem` | Carte produit ; reçoit `isFavorite` et `onFavoriteClick` en plus de `onClick` |
| `CategoryRow` / `CategoryChip` | Rangée horizontale de catégories (`LazyRow`) |
| `ProductDetailScreen` | Écran de détail (issu des TP précédents, pas encore branché) |
| `ProductHomeScreen` | Écran d'accueil (issu des TP précédents) |

Les composables `ProductListItem` reçoivent l'information à afficher et l'action à déclencher : **l'état reste dans l'écran catalogue** pour cette séance.

### Données

- `ProductUi` : modèle de données d'un produit (id, titre, marque, catégorie, description, prix, remise, note, stock, garantie, livraison).
- `sampleProducts()`, `sampleProduct()`, `sampleProductOutOfStock()`, `sampleCategories()` : données locales d'exemple.

## Scénarios de test

1. Saisir « audio » dans la recherche.
2. Saisir le nom d'une marque.
3. Effacer la recherche.
4. Activer le filtre « en stock uniquement ».
5. Désactiver le filtre.
6. Ajouter un produit aux favoris.
7. Retirer un produit des favoris.
8. Tourner l'écran (émulateur ou téléphone) : les valeurs `rememberSaveable` sont conservées.

## Prévisualisations

Des `@Preview` sont disponibles pour : détail produit (en stock et rupture), accueil, catalogue (thème clair et sombre).

Preview Clair :
![Preview du catalog clair](/screenshot/catalogProductClair.png)

Preview Sombre :
![Preview du catalog sombre](/screenshot/catalogProductDrak.png)

Preview scénario n°1 :
![Preview audio](/screenshot/audio.png)

Preview scénario n°2 :
![Preview brand](/screenshot/brand.png)

Preview scénario n°3 :
![Preview scearch](/screenshot/scearch.png)

Preview scénario n°4 :
![Preview filter](/screenshot/filterProductStock.png)

Preview scénario n°5 :
![Preview filter](/screenshot/filterOutStock.png)

Preview scénario n°6 :
![Preview fav](/screenshot/addProductFav.png)
