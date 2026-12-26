# Projet DROP — Documentation Technique

## Vue d'ensemble

DROP est un pipeline automatisé de **recherche et publication de produits dropshipping** en 2 couches (layers) :

- **Layer 1** : Recherche de produits tendance → scoring → sélection des "winners"
- **Layer 2** : Génération de fiches produit → optimisation prix → publication Shopify

Le tout est orchestré par un graphe LangGraph (chaque étape est un "nœud" qui reçoit et retourne un état partagé).

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        LAYER 1                                   │
│  TrendScout → SupplierFinder → Scorer → Reporter                 │
│  (tendances)  (recherche CJ)  (score+filtre)  (sauvegarde JSON)  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                    winning_products.json
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                        LAYER 2                                   │
│  DuplicateFilter → ListingGenerator → PriceOptimizer → ImageAgent → StorePublisher
│  (déduplication)   (SEO+description)  (prix+marge)  (images)    (Shopify)
└─────────────────────────────────────────────────────────────────┘
```

---

## Layer 1 — Recherche de produits

### Node 1 : TrendScout
**Fichier :** `layer1/agents/nodes.py` → `trend_scout_node()`

**Rôle :** Collecter les mots-clés tendance depuis 3 sources :
1. **Google Trends** via Apify (actor: `automation-lab/google-trends-scraper`)
2. **TikTok/Instagram** via Apify (acteurs hashtags)
3. **Seed keywords** : liste de ~300 mots-clés prédéfinis dans `config.json` → `seed_categories`

**Fonctionnement :**
- Appelle les acteurs Apify pour scraper Google Trends par région (US, Europe, etc.)
- Récupère les hashtags TikTok/Instagram tendance
- Passe le tout à un LLM (GPT-4o-mini) pour :
  - Extraire la catégorie produit générique (ex: "ikea lack side table white" → "side table")
  - Filtrer les hors-niche (mode, beauté, électronique selon la config)
  - Agréger les doublons et sommer les scores
- **Fallback non-LLM** : si OpenAI indisponible, utilise un filtrage par règles (blocklists)

**Sortie :** `trend_keywords` (liste de mots-clés tendance avec scores) + `seed_keywords`

---

### Node 2 : SupplierFinder
**Fichier :** `layer1/agents/nodes.py` → `supplier_finder_node()`

**Rôle :** Chercher des produits sur CJ Dropshipping pour chaque mot-clé.

**Fonctionnement :**
- Pour chaque mot-clé (trend + seed), fait **2 recherches CJ** :
  - Tri par `ORDERS` (produits qui se vendent bien)
  - Tri par `CREATED_TIME` (nouveautés)
- Si `suppliers` est configuré, itère sur chaque fournisseur
- Applique les filtres de prix (`price_filters` en EUR → converti USD ×1.08)
- Pour chaque produit trouvé :
  - Récupère les images/vidéos via `get_all_media()`
  - Récupère les variantes (coloris/tailles) via `get_product_variant_list()`
  - Applique les blocklists (hors-niche, mode, beauté, électronique, etc.)
  - Vérifie le prix minimum
  - Vérifie que le PID n'a pas déjà été vu (`seen_pids.json`)

**API CJ utilisée :** `layer1/tools/cj_api.py`
- `search_products()` : recherche par mot-clé
- `get_product_detail()` : détail complet d'un produit
- `get_product_variant_list()` : variantes coloris/tailles
- `get_product_videos()` : vidéos produit
- Authentification via `getAccessToken` (email + clé API)

**Sortie :** `raw_products` (liste de produits CJ parsés)

---

### Node 3 : Scorer
**Fichier :** `layer1/agents/nodes.py` → `scorer_node()`

**Rôle :** Noter et filtrer les produits pour ne garder que les "winners".

**Formule de score (0-100) :**
```
score = 0.30 × trend_norm    (tendance Google/TikTok)
      + 0.25 × margin_norm   (marge calculée)
      + 0.20 × orders_norm   (nombre de ventes CJ)
      + 0.15 × shipping_norm (délai de livraison, plus court = mieux)
      + 0.10 × rating_norm   (note fournisseur)
      + bonus_source          (new_arrival +8, trend +5, seed +0)
```

**Filtrage LLM :**
- Passe les produits par batch de 5 à GPT-4o-mini
- Le LLM élimine : contrefaçons, produits dangereux, hors-niche, religieux
- Le LLM assigne chaque produit à une **collection** et **sous-collection**
- **Fallback** : si LLM indisponible, garde les top scorers au-dessus du seuil (60/100)

**Seuil minimum :** `MIN_WINNING_SCORE = 60.0`

**Sortie :** `winning_products` (liste de produits notés et catégorisés)

---

### Node 4 : Reporter
**Fichier :** `layer1/pipeline.py` → `reporter_node()`

**Rôle :** Sauvegarder les résultats et afficher un résumé.

**Sortie :** `layer1/output/winning_products.json`

---

## Layer 2 — Publication Shopify

### Node 1 : DuplicateFilter
Vérifie que le `cj_pid` n'a pas déjà été publié (registre `published_pids.json`).

### Node 2 : ListingGenerator
Génère le titre SEO, la description HTML, les tags Shopify, les options (coloris/tailles).

### Node 3 : PriceOptimizer
Calcule le prix de vente selon les **tiers** :
- **Standard** (coût < 100€) : marge 20-30%, profit min 5€
- **Mid-ticket** (coût < 300€) : marge 22-35%, profit min 30€
- **High-ticket** (coût < 2500€) : marge 25-38%, profit min 90€

### Node 4 : ImageAgent
Télécharge les images CJ, supprime le fond, redimensionne.

### Node 5 : StorePublisher
Publie le produit sur Shopify via l'API Admin.

---

## Configuration (config.json)

### Section `layer1`

| Paramètre | Valeur | Rôle |
|-----------|--------|------|
| `niches` | 23 catégories | Niches cibles (furniture, kitchen, garden, etc.) |
| `max_trends` | 25 | Nombre de mots-clés tendance à garder |
| `max_seed_keywords` | 240 | Nombre de seed keywords à utiliser |
| `max_products_per_keyword` | 20 | Produits CJ max par recherche |
| `regions` | ["Europe"] | Régions pour Google Trends |
| `max_region_trends` | 15 | Tendances par région |
| `price_filters.min_cost` | 8 | Prix minimum en EUR |
| `price_filters.max_cost` | 2500 | Prix maximum en EUR |
| `price_filters.high_ticket_min_price` | 300 | Seuil high-ticket en EUR |
| `supplier_requirements.preferred_suppliers` | [vidaXL, BigBuy, CJ] | Fournisseurs préférés |
| `seed_categories` | {Furniture: [...], Kitchen: [...], ...} | ~300 mots-clés par catégorie |
| `lifestyle_keywords` | [...] | Mots-clés lifestyle pour Apify |
| `region_definitions` | {Europe: {geo_codes: [FR,DE,ES,IT,GB], ...}} | Config par région |

### Section `layer2`

| Paramètre | Valeur | Rôle |
|-----------|--------|------|
| `products_per_publish_run` | 20 | Produits par publication |
| `publish_frequency_hours` | 72 | Fréquence de publication |
| `pricing.tiers` | [standard, mid_ticket, high_ticket] | Grilles de prix |

---

## Fichiers clés

| Fichier | Rôle |
|---------|------|
| `config.json` | Toute la configuration (niches, prix, fournisseurs, régions) |
| `config_loader.py` | Charge config.json et expose `get_layer_config()` |
| `layer1/state.py` | Définit `GraphState` (TypedDict) et `Product` (Pydantic) |
| `layer1/pipeline.py` | Orchestre le graphe LangGraph + Reporter |
| `layer1/agents/nodes.py` | Les 3 nodes Layer 1 + collections + blocklists |
| `layer1/tools/cj_api.py` | Client API CJ Dropshipping (recherche, détails, variantes) |
| `layer1/tools/apify_trends.py` | Client Apify (Google Trends, TikTok, Instagram) |
| `layer2/pipeline.py` | Orchestre le graphe Layer 2 |
| `.env` | Clés API (OPENAI_API_KEY, CJ_EMAIL, CJ_API_KEY, APIFY_API_TOKEN) |

---

## Dépendances

- **LangGraph** : orchestration du graphe de nœuds
- **LangChain + OpenAI** : LLM pour filtrage et scoring (optionnel, fallback non-LLM disponible)
- **Apify** : scraping Google Trends, TikTok, Instagram
- **CJ Dropshipping API** : catalogue produits, images, variantes
- **Shopify API** (Layer 2) : publication produits
- **Pydantic** : validation des modèles de données
- **python-dotenv** : chargement des variables d'environnement

---

## Variables d'environnement (.env)

```
OPENAI_API_KEY=sk-...          # Optionnel. Si absent, mode non-LLM (filtres par règles)
CJ_EMAIL=ton@email.com         # Email du compte CJ Dropshipping
CJ_API_KEY=...                 # Clé API CJ (depuis developers.cjdropshipping.com)
APIFY_API_TOKEN=apify_api_...  # Token Apify (depuis console.apify.com)
```

---

## Blocklists et filtres

Le pipeline utilise plusieurs couches de filtres pour éliminer les produits hors-niche :

1. **`_OFF_NICHE_BLOCKLIST`** : termes qui excluent un mot-clé tendance (automotive, power tools, food)
2. **`_PRODUCT_BLOCKLIST`** : termes qui excluent un produit CJ (mode, bijoux, beauté, électronique, jouets, auto, sport)
3. **`_BEAUTY_CONSUMABLE_TERMS`** : produits beauté consommables (crèmes, shampoings, maquillage)
4. **`_MENS_BLOCKLIST_PATTERN`** : produits explicitement masculins
5. **Filtre prix minimum** : configurable via `price_filters.min_cost`
6. **Déduplication** : `seen_pids.json` évite de re-traiter les mêmes produits

---

## Collections et sous-collections

Le Scorer assigne chaque produit à une collection + sous-collection :

| Collection | Sous-collections |
|------------|-----------------|
| Furniture | Tables, Storage, Seating, Shelving |
| Bedroom | Beds, Wardrobes, Dressers, Bedside, Curtains & Bedding |
| Space_Saving | Folding Furniture, Hidden Storage, Multifunctional |
| Garden_Furniture | Lounge Sets, Dining Sets, Sun Loungers, Hammocks |
| Garden_Structures | Pergolas, Gazebos, Sheds, Greenhouses |
| Outdoor_Living | BBQ & Grills, Fire Pits, Heaters, Pools & Hot Tubs |
| Garden_Tools | Lawn Mowers, Pressure Washers, Trimmers, Irrigation |
| Home_Appliances | Vacuums, Air Treatment, Heating, Kitchen Appliances |
| Kitchen | Gadgets, Organization, Storage, Cleaning |
| Home | Lighting, Humidifiers, Cleaning Tools, Organizers |
| Home_Decor | Wall Art, Mirrors, Vases, Clocks, LED Decor |
| Bathroom | Organization, Accessories, Mirrors, Storage |
| DIY | Power Tools, Hand Tools, Repair Kits, Organization |
| Travel | Luggage, Organizers, Accessories, Comfort |
| Smart_Gadgets | Kitchen, Desk, Personal, Phone Accessories |
| Gaming | Lighting, Furniture, Accessories, Organization |
| Fitness | Strength, Yoga, Recovery, Accessories |
| Beauty_Tools | Face, Hair, Nails, Organization |
| Outdoor | Camping, Hiking, Water Sports, Accessories |
| Desk_Gadgets | Stands, Organization, Lighting, Cleaning |
| Mobile_Tech | Stands, Charging, Accessories, Cleaning |
| Creative_Hobbies | Art, Crafts, DIY Kits, Organization |
| Productivity | Planning, Organization, Furniture, Scanning |

---

## Lancement

```bash
# Installer
python -m venv .venv
source .venv/bin/activate  # ou .\.venv\Scripts\Activate.ps1 sur Windows
pip install -r requirements.txt

# Configurer
cp .env.example .env  # puis remplir les clés

# Lancer Layer 1
python -m layer1.pipeline

# Lancer Layer 2 (quand winning_products.json existe)
python -m layer2.pipeline
```

---

## Notes importantes

1. **OpenAI optionnel** : Le pipeline fonctionne sans clé OpenAI. Le LLM est utilisé pour le filtrage qualitatif et l'assignation de collections. Sans LLM, le fallback non-LLM utilise des blocklists par règles et garde les produits au-dessus du score minimum.

2. **Seen PIDs** : `layer1/output/seen_pids.json` mémorise les produits déjà traités pour éviter les doublons entre les runs.

3. **Rate limiting CJ** : L'API CJ a des limites de débit. Le code implémente un retry avec backoff exponentiel (429 → 5s/10s/20s).

4. **Cache Apify** : Les tendances TikTok/Instagram sont cachées 7 jours pour économiser les crédits Apify.

5. **Multi-fournisseurs** : La config supporte dropXL/vidaXL et BigBuy en plus de CJ, mais seuls les connecteurs CJ sont implémentés actuellement. Les autres nécessitent des connecteurs API supplémentaires.

6. **Prix EUR→USD** : Les `price_filters` sont en EUR mais l'API CJ retourne des prix USD. La conversion est faite automatiquement (×1.08).

7. **Régions** : Chaque région a ses propres codes geo pour Google Trends et un pays proxy pour TikTok/Instagram. Europe = FR+DE+ES+IT+GB pour Google, FR pour TikTok.
