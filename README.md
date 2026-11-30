# Analyse de sentiment avec LSTM

Ce projet entraîne un modèle LSTM à classer des tweets en deux catégories : positive et négative. Le notebook utilise le jeu de données Twitter Entity Sentiment Analysis ; les exemples neutres et non pertinents sont exclus de l'entraînement.

## Utilisation dans Google Colab

1. Téléchargez le jeu de données [Twitter Entity Sentiment Analysis sur Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis), puis extrayez l'archive pour obtenir `twitter_training.csv`.
2. Ouvrez [Google Colab](https://colab.research.google.com/), puis choisissez **Fichier > Importer un notebook** et sélectionnez `sentiment_analysis_using_nlp.ipynb`. Vous pouvez aussi l'ouvrir depuis GitHub ou Google Drive dans Colab.
3. Dans le volet **Fichiers** de Colab, importez `twitter_training.csv` dans le répertoire de travail courant, généralement `/content`. Le notebook recherche ce fichier sous ce nom. Les fichiers importés dans la session sont temporaires : il faudra les importer à nouveau après une réinitialisation de l'environnement.
4. Exécutez les cellules dans l'ordre, par exemple avec **Exécution > Tout exécuter**. La première cellule installe les dépendances. L'entraînement peut prendre plusieurs minutes. Un GPU est facultatif et peut accélérer cette étape s'il est disponible dans les paramètres d'exécution de Colab.
5. Dans la dernière cellule, saisissez un commentaire en anglais lorsque le champ apparaît. Le modèle affiche `Positive` ou `Negative` et un score positif. Saisissez `exit` pour quitter la boucle.

Le score est la sortie du modèle entre 0 et 1 : une valeur d'au moins 0,5 donne `Positive`, sinon `Negative`. Il ne garantit pas que la prédiction soit correcte. Ce modèle ne prédit pas la classe neutre et peut se tromper, notamment sur des textes différents des tweets utilisés pour l'entraînement.

## En cas de problème

- Si le fichier est introuvable, vérifiez son nom exact et sa présence dans `/content` avant de relancer la cellule de chargement.
- Si la perte (`loss`) affiche `nan` ou si une prédiction est invalide, redémarrez l'environnement d'exécution, réimportez le CSV et exécutez toutes les cellules dans l'ordre. Les sorties déjà enregistrées dans le notebook peuvent provenir d'une ancienne exécution.
- Après une modification du prétraitement, recréez et réentraînez le modèle en relançant les cellules correspondantes. Un ancien modèle en mémoire ne se met pas à jour automatiquement.
