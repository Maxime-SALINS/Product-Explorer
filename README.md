# ProductExplorer

Application Android développée avec **Jetpack Compose** et **Material Design 3**, dans le cadre d'un fil rouge de TP.

## Sommaire

- [TP9 : « Refactorer » les composants interactifs (State Hoisting)](#tp9--refactorer-les-composants-interactifs-state-hoisting)
- [TP8 : Rendre le catalogue interactif localement](#tp8--rendre-le-catalogue-interactif-localement)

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
