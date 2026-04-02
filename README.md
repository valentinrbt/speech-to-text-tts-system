# Système Speech-to-Text & TTS - Projet Master 2 Informatique

## 🎯 Présentation du Projet
Ce projet explore et compare différentes architectures de Deep Learning pour la reconnaissance automatique (ASR) et la synthèse vocale (TTS). Le cœur du dépôt repose sur l'implémentation de Voxtral, un modèle unifié et multitâche inspiré des architectures de pointe (type MistralAI), intégrant un pipeline complet : de la création de corpus et la tokenisation BPE jusqu'à l'inférence."

## 📊 Performance de la Synthèse (TTS)
L'une des réussites du projet est la capacité du modèle à reconstruire des spectrogrammes de voix humaine de manière fidèle. Voici une comparaison entre un signal réel et le signal généré par Voxtral :

| Signal Original (Réel) | Signal Généré (TTS) |
|:---:|:---:|
| ![Spectrogramme Réel](docs/images/tts_real.png) | ![Spectrogramme Généré](docs/images/tts_generated.png) |

*La similarité des harmoniques montre la robustesse de l'encodeur audio utilisé.*

## 🛡️ Fonctionnalités Techniques
* **ASR (Automatic Speech Recognition)** : Transcription de l'audio en texte via des modèles neuronaux.
* **TTS (Text-To-Speech)** : Génération de parole synthétique à partir de texte.
* **Tokenization BPE** : Implémentation d'un tokenizer Byte Pair Encoding adapté aux spécificités du signal audio.
* **Pipeline Complet** : Scripts dédiés pour la création de corpus, l'entraînement et l'inférence.


## 🚀 Installation et Utilisation

```bash
# 1. Cloner le dépôt
git clone https://github.com/valentinrbt/speech-to-text-tts-system
cd speech-to-text-tts-system

# 2. Préparation de l'environnement
make requirements  # Installe les dépendances nécessaires

# 3. Pipeline de données et entraînement
make data          # Prétraitement et préparation du corpus
make train         # Lancement de l'entraînement des modèles
make test          # Évaluation des performances (WER/Loss)

# 4. Modules avancés (Bonus)
make bonus1        # Visualisation des embeddings
make bonus2        # Inférence temps réel
```