# Extraction de compétences dans les offres d'emploi : LLM few-shot vs BERT fine-tuné

Projet pilote personnel : sur un petit corpus d'offres d'emploi IT de France Travail, on compare deux façons d'extraire les compétences attendues du candidat :
- un **LLM ouvert guidé par quelques exemples** (*few-shot*) : Qwen2.5 7B exécuté en local avec Ollama ;
- un **modèle de type BERT fine-tuné** : CamemBERT (`almanach/camembert-base`), étiquetage BIO.

Deux types de compétences sont extraits : **technique** (langages, outils, méthodes) et **transversale** (savoir-être, compétences relationnelles).

## Résultats (30 offres de test)

| | LLM few-shot (F1) | CamemBERT fine-tuné (F1) |
|---|---|---|
| strict | 0,455 | 0,654 |
| partiel | 0,564 | 0,773 |
| partiel, technique | 0,531 | 0,777 |
| partiel, transversale | 0,733 | 0,749 |

Précision, rappel et analyse détaillée : voir le notebook, sections 5 à 7 et conclusions.

## Contenu

- `competences_it.ipynb` : le notebook complet (collecte, corpus, annotation, évaluation, LLM, CamemBERT, comparaison).
- `label_studio_config.xml` : configuration du projet Label Studio (deux étiquettes).
- `data/label_studio_export.json` : export Label Studio de la référence (294 offres, textes et fragments annotés).
- `data/predictions_qwen2.5_7b.jsonl` : réponses de Qwen2.5 7B sur les 30 offres de test (cache).

## Exécution

```bash
pip install -r requirements.txt
jupyter notebook competences_it.ipynb
```

- **Section 1 (collecte)** : nécessite des identifiants de l'API Offres d'emploi de France Travail dans `france_travail.env` (`FRANCETRAVAIL_CLIENT_ID`, `FRANCETRAVAIL_CLIENT_SECRET`).
- **Section 5 (LLM)** : nécessite [Ollama](https://ollama.com) avec `qwen2.5:7b` et un fichier `ollama.env` (`LLM_API_KEY=ollama`, `LLM_BASE_URL=http://localhost:11434/v1`, `LLM_MODELE=qwen2.5:7b`). Grâce au cache, les 30 offres déjà traitées ne sont pas renvoyées au modèle.
- **Section 6 (CamemBERT)** : environ 2 h d'entraînement sur CPU, quelques minutes sur GPU (Google Colab).
