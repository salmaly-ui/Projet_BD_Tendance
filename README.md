## Recuperation des donnees via l'API Reddit

Dans cette étape, nous avons utilisé l’API Reddit à l’aide de la bibliothèque PRAW (Python Reddit API Wrapper) pour collecter des données en quasi temps réel.
Nous avons ciblé le subreddit “all”, qui regroupe les publications provenant de plusieurs communautés Reddit, afin d’obtenir une grande diversité de données.

Les données sont récupérées sous forme de flux continu grâce à la méthode stream.submissions(), permettant de capter les nouvelles publications dès leur apparition.

Pour chaque publication, nous avons extrait les informations essentielles suivantes :

la date de publication (timestamp),
le titre (texte),
le score (popularité).

Ces données sont ensuite stockées dans un fichier CSV (reddit_dataset.csv) afin de faciliter leur exploitation dans les étapes suivantes (analyse temporelle et traitement NLP).

Étant donné que le flux est infini, nous avons limité la collecte à 8000 publications pour garantir une gestion efficace des données.
