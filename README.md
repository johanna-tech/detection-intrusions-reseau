# 🛡️ Détection de trafic réseau anormal par apprentissage automatique

> Système de détection d'intrusions (IDS) qui classe les flux réseau en **normal** ou **anormal**, entraîné sur des données réelles et évalué sur des données **synthétiques générées par GAN**.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Cybersécurité](https://img.shields.io/badge/Domaine-Cybersécurité-red)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

---

## 📌 Contexte

Les attaques réseau (scans, déni de service, intrusions) laissent des traces dans les flux de trafic. Un IDS fondé sur l'apprentissage automatique peut repérer ces comportements anormaux plus vite qu'une analyse manuelle. Ce projet construit et compare plusieurs classifieurs supervisés pour cette tâche.

## 📊 Données

| Jeu de données | Observations | Normal | Anomalie |
|---|---|---|---|
| `IDS_Data1.csv` (réel) | 25 192 | 13 449 | 11 743 |
| `gan_synthetic_data.csv` (synthétique, GAN) | 4 537 | 2 207 | 2 330 |

**15 variables par flux**, dont : port source, nombre de paquets et d'octets (source / destination), service (66 valeurs : http, smtp, ftp…), drapeau TCP (`SF`, `S0`, `REJ`…), protocole (TCP / UDP / ICMP), statistiques de connexion vers l'hôte de destination.

## 🛠️ Démarche

1. **Analyse exploratoire** : répartition des classes, des protocoles, des services et des drapeaux TCP
2. **Prétraitement**
   - Vérification des valeurs manquantes et des doublons
   - Encodage identique pour les données réelles et GAN (ordre alphabétique des catégories), *one-hot* pour le protocole
   - Suppression des variables redondantes (`TotPkts`, `SrcPkts`, `TotBytes`, corrélation > 0,99)
   - Normalisation **Min-Max** apprise sur l'entraînement uniquement (pas de fuite d'information)
3. **Modélisation** : séparation stratifiée 75 % / 25 %, validation croisée à 5 plis et comparaison de quatre modèles
   - Régression logistique
   - Arbre de décision
   - Forêt aléatoire
   - Naive Bayes
4. **Évaluation** : accuracy, précision, rappel, F1-score, **AUC-ROC**, matrices de confusion et importance des variables
5. **Test de robustesse** sur les données synthétiques issues d'un GAN

## 📈 Résultats

Classe positive = **anomalie**. Test réel : 6 298 flux ; données GAN : 4 537 flux.

| Modèle | F1 (validation croisée) | Accuracy (test) | F1 (test) | AUC-ROC (test) | F1 (GAN) | AUC-ROC (GAN) |
|---|---|---|---|---|---|---|
| **Forêt aléatoire** | **0,993** | **99,3 %** | **0,993** | **0,999** | **0,897** | **0,985** |
| Arbre de décision | 0,988 | 99,0 % | 0,989 | 0,990 | 0,891 | 0,896 |
| Régression logistique | 0,942 | 94,3 % | 0,937 | 0,961 | 0,889 | 0,903 |
| Naive Bayes | 0,908 | 90,8 % | 0,903 | 0,926 | 0,877 | 0,871 |

### 💡 Ce que j'en retiens
- La **forêt aléatoire** détecte 99 % des anomalies du test réel avec très peu de fausses alertes (15 sur 3 362 flux normaux).
- Sur le trafic **synthétique généré par GAN**, les performances baissent d'environ 10 points de F1 : les données générées ne reproduisent pas parfaitement le trafic réel. C'est un bon test de robustesse, et la forêt aléatoire reste la plus fiable (AUC-ROC = 0,985).
- Les variables les plus utiles sont le volume renvoyé par la destination (`dst_bytes`), le drapeau TCP et le nombre de connexions récentes vers le même hôte, ce qui est cohérent avec les scans de ports et les attaques par déni de service.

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
- Réduire l'écart entre données réelles et synthétiques (meilleur générateur, entraînement mixte réel + GAN)
- Passer à une classification **multi-classes** par type d'attaque
- Expliquer chaque alerte individuellement (valeurs SHAP)
- Déployer le modèle dans un pipeline de surveillance en temps réel

## 👩‍💻 Auteure

**Johanna** – [GitHub](https://github.com/johanna-tech)
