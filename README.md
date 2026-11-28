# 🛡️ Détection de trafic réseau anormal par apprentissage automatique

> Système de détection d'intrusions (IDS) qui classe les flux réseau en **normal** ou **anormal**, entraîné sur des données réelles et évalué sur des données **synthétiques générées par GAN**.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-SMOTE-purple)
![Cybersécurité](https://img.shields.io/badge/Domaine-Cybersécurité-red)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

---

## 📌 Contexte

Les attaques réseau (scans, déni de service, intrusions) laissent des traces dans les flux de trafic. Un IDS fondé sur l'apprentissage automatique peut repérer ces comportements anormaux plus vite qu'une analyse manuelle. Ce projet construit et compare plusieurs classifieurs supervisés pour cette tâche.

## 📊 Données

| Jeu de données | Observations | Normal | Anomalie |
|---|---|---|---|
| `IDS_Data1.csv` (réel) | 25 192 | 13 449 | 11 743 |
| `gan_synthetic_data.csv` (synthétique, GAN) | 4 537 | 2 330 | 2 207 |

**15 variables par flux**, dont : port source, nombre de paquets et d'octets (source / destination), service (66 valeurs : http, smtp, ftp…), drapeau TCP (`SF`, `S0`, `REJ`…), protocole (TCP / UDP / ICMP), statistiques de connexion vers l'hôte de destination.

## 🛠️ Démarche

1. **Analyse exploratoire** : répartition des classes, des protocoles, des services et des drapeaux TCP
2. **Prétraitement**
   - Vérification des valeurs manquantes et des doublons
   - Encodage : *one-hot* pour le protocole, *LabelEncoder* pour le service, le drapeau et la classe
   - Suppression des variables fortement corrélées (`TotPkts`, `SrcPkts`, `TotBytes`)
   - Normalisation **Min-Max**
   - Rééquilibrage des classes avec **SMOTE**
3. **Modélisation** : séparation 75 % / 25 % et comparaison de quatre modèles
   - Régression logistique
   - Arbre de décision
   - Forêt aléatoire
   - Naive Bayes
4. **Évaluation** : accuracy, précision, rappel, F1-score, **AUC-ROC**, matrices de confusion et **courbes d'apprentissage**
5. **Test de robustesse** sur les données synthétiques issues d'un GAN

## 📈 Résultats

> 🔄 Les scores détaillés des quatre modèles (accuracy, F1-score, AUC-ROC, performance sur les données GAN) seront publiés ici après la révision en cours du notebook.

## 🚀 Lancer le projet

```bash
git clone https://github.com/johanna-tech/detection-intrusions-reseau.git
cd detection-intrusions-reseau
pip install -r requirements.txt
jupyter notebook Projet_EIAA.ipynb
```

## 📁 Structure

```
├── Projet_EIAA.ipynb        # Notebook principal
├── IDS_Data1.csv            # Trafic réseau réel
├── gan_synthetic_data.csv   # Trafic synthétique généré par GAN
├── requirements.txt
└── README.md
```

## 🔭 Pistes d'amélioration
- Ajouter des modèles de *gradient boosting* (XGBoost, LightGBM)
- Passer à une classification **multi-classes** par type d'attaque
- Analyser l'importance des variables pour expliquer les alertes
- Déployer le modèle dans un pipeline de surveillance en temps réel

## 👩‍💻 Auteure

**Johanna** – [GitHub](https://github.com/johanna-tech)
