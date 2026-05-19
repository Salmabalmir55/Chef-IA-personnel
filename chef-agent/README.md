# Chef IA : Agent Culinaire Personnel
### TP 2 : Systèmes Multi-Agents

---

## Description
Agent intelligent jouant le rôle d'un chef cuisinier personnel, construit avec l'API Anthropic.

## Fonctionnalités implémentées

| Fonctionnalité | Implémentation |
|---|---|
| **System Message** | Prompt système dynamique injecté à chaque requête avec les ingrédients et la mémoire |
| **Mémoire** | Détection automatique des préférences via balises `<memory>`, persistance en session |
| **Recherche web** | Tool `web_search_20250305` de l'API Anthropic activé |
| **Proposition de plats** | Recettes structurées en JSON via balises `<recipe>` |

## Prérequis
- Un navigateur moderne (Chrome, Firefox, Edge)
- Une clé API Groq

## Utilisation
1. Ouvrir `index.html` dans un navigateur
2. Entrer votre clé API Anthropic dans le champ prévu (sidebar gauche)
3. Ajouter vos ingrédients disponibles dans le réfrigérateur
4. Converser avec Chef IA !

## Architecture de l'agent

```
┌─────────────────────────────────────────────────────┐
│                  AGENT CHEF IA                   │
│                                                     │
│  ┌─────────────┐    ┌────────────┐    ┌──────────┐  │
│  │ System      │    │  Mémoire   │    │  Web     │  │
│  │ Message     │───▶│  (session) │    │  Search  │  │
│  │ (dynamique) │    │            │    │  Tool    │  │
│  └─────────────┘    └────────────┘    └──────────┘  │
│         │                │                │         │
│         └────────────────┴────────────────┘         │
│                          │                          │
│              ┌───────────▼──────────┐               │
│              │  claude-sonnet-4     │               │
│              │  (Anthropic API)     │               │
│              └───────────┬──────────┘               │
│                          │                          │
│              ┌───────────▼──────────┐               │
│              │  Réponse structurée  │               │
│              │  + Recettes JSON     │               │
│              └──────────────────────┘               │
└─────────────────────────────────────────────────────┘
```

## Format des balises spéciales

### Mémoire
```xml
<memory type="régime">végétarien</memory>
<memory type="allergie">arachides</memory>
<memory type="préférence">cuisine italienne</memory>
```

### Recette
```json
<recipe>
{
  "titre": "Omelette aux champignons",
  "temps": "15 min",
  "difficulte": "Facile",
  "ingredients_dispo": ["œufs", "champignons"],
  "ingredients_manquants": ["crème fraîche"],
  "etapes": ["Battre les œufs...", "..."],
  "conseil_chef": "Astuce du chef",
  "source_web": false
}
</recipe>
```

## Auteur
TP réalisé dans le cadre du module **Systèmes Multi-Agents**
