# TP — Architecture Transformer (RNN, LSTM, Transformer, GPT, BERT)

## Contenu
```
notebooks/architecture_transformer_correction.ipynb   # correction de la Partie 1
requirements.txt
```

## Partie 1
1. Génération de la série temporelle `y = sin(x)` (fenêtres de 10 valeurs → valeur suivante)
2. Modèle **RNN** : entraînement et test
3. Modèle **LSTM** : entraînement et test
4. Modèle **Transformer** (encodeur + encodage positionnel) : entraînement et test
5. Comparaison des trois modèles (MSE, MAE, nombre de paramètres)
6. **GPT** (`gpt2`) : prédire la suite d'un texte
7. **BERT** (`bert-base-uncased`) : prédire un mot caché

## Partie 2
Exercices 1, 2 et 3 : à ajouter dans le notebook.

## Exécution

**Google Colab** : importer le notebook, activer le GPU (Exécution → Modifier le type d'exécution), puis « Tout exécuter ».

**En local** :
```bash
python -m venv .venv && source .venv/bin/activate     # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/architecture_transformer_correction.ipynb
```
