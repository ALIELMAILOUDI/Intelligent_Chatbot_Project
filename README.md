🤖 Intelligent Chatbot Assistant

Ce projet implémente un Chatbot Assistant intelligent utilisant un modèle de réseau neuronal simple (un MLP) implémenté avec PyTorch pour la classification d'intention. Il utilise des techniques de traitement du langage naturel (NLP) comme la tokenisation et la lemmatisation (NLTK) ainsi qu'une représentation en sac de mots (Bag-of-Words) pour classer les requêtes utilisateur et générer des réponses pertinentes.

✨ Fonctionnalités

    Classification d'Intention : Détermine l'objectif (l'intention) de la requête utilisateur (ex: salutation, stocks, au revoir).

    Réponses Dynamiques : Fournit une réponse aléatoire parmi une liste de réponses prédéfinies pour chaque intention.

    Intégration de Fonctions : Permet de lier des intentions spécifiques à l'exécution de fonctions Python personnalisées (appel de fonctions externes, d'API, etc.).

    Modèle d'Apprentissage Profond : Utilisation d'un réseau neuronal feedforward simple (PyTorch) pour la classification.

    Sauvegarde/Chargement du Modèle : Possibilité de sauvegarder et de charger le modèle entraîné pour une utilisation sans réentraînement.

🛠️ Technologies Utilisées

    Python

    PyTorch (pour le modèle de réseau neuronal)

    NLTK (Natural Language Toolkit, pour la tokenisation et la lemmatisation)

    NumPy (pour la manipulation des données)

2. Structure du Projet :

    chatbot.py : Le code principal de la classe ChatbotModel et ChatbotAssistant.

    intents.json : Le fichier de configuration des intentions, des patrons et des réponses.
