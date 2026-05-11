# 🎙️ Clonage de Voix avec XTTS v2

Clonez n'importe quelle voix en français (ou autre langue) à partir d'un simple extrait audio, grâce au modèle **XTTS v2** de Coqui TTS.

---

## ✨ Fonctionnalités

- Clonage de voix zero-shot (aucun entraînement nécessaire)
- Synthèse vocale multilingue (français, anglais, espagnol, etc.)
- Utilise le GPU (CUDA) automatiquement si disponible
- Tourne sur **Kaggle** (GPU T4 gratuit)

---

## 🚀 Démarrage rapide

### 1. Prérequis

- Un compte [Kaggle](https://www.kaggle.com/) (gratuit)
- Un fichier audio `.wav` de la voix à cloner (quelques secondes suffisent)

### 2. Utilisation sur Kaggle

1. Importe le notebook `clonage-voix.ipynb` dans un nouveau Kaggle Notebook
2. Active le GPU : **Session options → Accelerator → GPU T4 x2**
3. Upload ton fichier `.wav` dans les données d'entrée (onglet *Input*)
4. Modifie les variables dans la dernière cellule :

```python
TEXT_TO_GENERATE  = "Le texte que la voix clonée va prononcer"
SPEAKER_WAV_PATH  = "/kaggle/input/ton-dataset/ton_fichier.wav"
FILE_NAME_OUTPUT  = "resultat.wav"
```

5. Lance toutes les cellules (**Run All**)
6. Récupère le fichier `.wav` généré dans l'onglet *Output*

---

## 📦 Dépendances

Le notebook installe automatiquement les versions compatibles :

| Bibliothèque    | Version  |
|-----------------|----------|
| TTS (Coqui)     | 0.22.0   |
| PyTorch         | 2.3.1    |
| torchaudio      | 2.3.1    |
| transformers    | 4.36.2   |
| numpy           | 1.26.4   |

> ⚠️ Ces versions précises sont nécessaires pour éviter les conflits de compatibilité avec XTTS v2.

---

## 🔧 Modèle utilisé

**[XTTS v2](https://huggingface.co/coqui/XTTS-v2)** — Coqui TTS  
- Modèle multilingue (~2.8 Go, téléchargé automatiquement)
- Supporte le clonage zero-shot à partir d'un extrait de 3 à 30 secondes

---

## 📁 Structure du dépôt

```
clonage-voix/
├── clonage-voix.ipynb   # Notebook principal
└── README.md
```

---

## ⚖️ Licence

Ce projet est à usage personnel et éducatif.  
Le modèle XTTS v2 est soumis à la licence [Coqui Public Model License](https://coqui.ai/cpml).  
**N'utilisez pas ce projet pour cloner la voix d'une personne sans son consentement.**
