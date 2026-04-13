# Récupération et structuration des données via l'API Reddit

## Description

Cette étape couvre la collecte de données Reddit en quasi temps réel à l'aide de la bibliothèque **PRAW** (Python Reddit API Wrapper).

---

## Subreddit ciblé

Le subreddit **`r/all`** a été sélectionné car il regroupe les publications provenant de nombreuses communautés Reddit, garantissant ainsi une grande diversité des données collectées.

---

## Méthode de collecte

Les données sont récupérées sous forme de **flux continu** grâce à la méthode `stream.submissions()`, qui permet de capter les nouvelles publications dès leur apparition sur la plateforme.

Étant donné que ce flux est infini par nature, la collecte a été **limitée à 8 000 publications** afin de garantir une gestion efficace des données.

---

## Données extraites

Pour chaque publication, les informations suivantes ont été extraites :

| Champ        | Description                        |
|--------------|------------------------------------|
| `timestamp`  | Date et heure de publication       |
| `title`      | Titre de la publication (texte)    |
| `score`      | Score de popularité de la publication |

---

## Stockage

Les données collectées sont enregistrées dans un fichier CSV :

```
reddit_dataset.csv
```

Ce format facilite l'exploitation des données dans les étapes suivantes, notamment l'**analyse temporelle** et le **traitement NLP**.

---

## Dépendances

- Python 3.x
- [PRAW](https://praw.readthedocs.io/) — Python Reddit API Wrapper

```bash
pip install praw
```
