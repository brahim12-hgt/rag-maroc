# rag-maroc

Assistant de questions-réponses multilingue (arabe, français, anglais) sur des
documents publics officiels. Chaque réponse cite ses sources (document et page).

> Projet en cours (PFE 2027).

## Problème

Retrouver une information précise dans de nombreux documents officiels est long,
surtout en arabe et en français. Ce projet répond aux questions à partir des
documents, en indiquant d'où vient chaque réponse, et refuse de répondre quand
l'information n'y figure pas.

## Architecture (à venir)

Documents PDF → extraction du texte → découpage en morceaux → embeddings →
base vectorielle (Qdrant) → recherche → modèle de langage → réponse avec sources.
API : FastAPI. Conteneurs : Docker.

## Comment lancer (à venir)

## Résultats (à venir)

Évaluation prévue sur 50 questions (précision de la recherche, taux de refus
hors corpus).

## Corpus

Liste des sources et de leurs conditions de réutilisation : `sources.csv`.
Les documents téléchargés ne sont pas publiés dans ce dépôt.

## Limites

- Projet en cours de construction.
- Les scans (PDF sans texte sélectionnable) ne sont pas encore traités.
- Le texte arabe extrait de certains PDF peut être imparfait.
