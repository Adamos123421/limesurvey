<div align="center">

# Suivi d'enquêtes en temps réel : LimeSurvey, MySQL, Excel et Looker Studio

**Une chaîne complète qui part des réponses d'un questionnaire LimeSurvey et alimente automatiquement le suivi des participants, les compteurs des enquêteurs et un tableau de bord.**

![LimeSurvey](https://img.shields.io/badge/LimeSurvey-14534B?style=flat-square&logo=limesurvey&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?style=flat-square&logo=looker&logoColor=white)

</div>

---

## Sommaire

1. [Présentation du projet](#présentation-du-projet)
2. [Architecture](#architecture)
3. [Installation de LimeSurvey](#1-installation-de-limesurvey)
4. [Base de données MySQL](#2-base-de-données-mysql)
5. [Exemple de réponses enregistrées](#3-exemple-de-réponses-enregistrées)
6. [Automatisation avec Python](#4-automatisation-avec-python)
7. [Fichier Excel principal](#5-fichier-excel-principal)
8. [Feuilles enquêteurs](#6-feuilles-enquêteurs)
9. [Dashboard Looker Studio](#7-dashboard-looker-studio)
10. [Fonctionnement en temps réel](#8-fonctionnement-en-temps-réel)
11. [Technologies utilisées](#9-technologies-utilisées)
12. [Améliorations possibles](#10-améliorations-possibles)

## Présentation du projet

Ce projet met en place un système complet de suivi d'enquêtes téléphoniques en temps réel.

L'objectif est de :

- suivre les réponses des participants,
- suivre les performances des enquêteurs,
- analyser les heures de pointe,
- mesurer les taux de complétion,
- automatiser le suivi des questionnaires,
- visualiser les données dans un dashboard interactif.

> **Note sur le choix d'architecture.** LimeSurvey est open source : il aurait été possible de modifier directement son code source pour qu'il écrive lui-même dans les fichiers Excel, la base de données et le dashboard. C'est une approche que j'utiliserais dans le cadre d'une étude qui demande une version de LimeSurvey adaptée à ses besoins. Pour cette démonstration, j'ai utilisé uniquement la version standard de LimeSurvey, en interagissant directement avec sa base de données MySQL et en exploitant ses données. L'approche par plugin est présentée dans le dépôt [LimesurveyPlugin](https://github.com/Adamos123421/LimesurveyPlugin).

## Architecture

```mermaid
flowchart TD
    P[Participants] --> L[Questionnaire LimeSurvey]
    L --> M[(Base de données MySQL)]
    M --> S[Script Python automatique]
    S --> E[Fichiers Excel<br/>participants et enquêteurs]
    E --> G[Google Sheets]
    G --> D[Dashboard Looker Studio]
    A{{Apache Airflow}} -. planification quotidienne .-> S
```

MySQL tourne en local sur mon poste. Python est optionnel : on peut aussi connecter Excel ou un Google Apps Script directement à la base.

---

## 1. Installation de LimeSurvey

LimeSurvey sert à créer et administrer les questionnaires. Fonctionnalités utilisées :

- création du questionnaire,
- génération des tokens,
- gestion des participants,
- stockage des réponses dans ma base de données.

### Hébergement

LimeSurvey est hébergé avec XAMPP, qui simule un serveur PHP en localhost :

<img width="834" height="538" alt="Hébergement de LimeSurvey avec XAMPP" src="https://github.com/user-attachments/assets/6890515b-c319-4dac-b766-cf4dce4dcef8" />

### Interface d'installation

<img width="1280" height="660" alt="Interface d'installation de LimeSurvey" src="https://github.com/user-attachments/assets/85612013-5e47-4648-9bf1-70b6ab3746d7" />

Cette étape permet de configurer la langue, d'initialiser LimeSurvey, de préparer la connexion à MySQL et de créer l'administrateur.

---

## 2. Base de données MySQL

Toutes les réponses du questionnaire sont stockées automatiquement dans la base MySQL utilisée par LimeSurvey. La table principale est :

```sql
lime_responses_851155   -- 851155 est l'identifiant du questionnaire
```

<img width="1858" height="151" alt="Table des réponses LimeSurvey" src="https://github.com/user-attachments/assets/154df8e7-5d97-4721-a21f-7f713ef53945" />

Chaque ligne correspond à une réponse envoyée par un participant. Colonnes importantes :

| Colonne | Description |
|---|---|
| `token` | Identifiant unique du participant |
| `submitdate` | Date de soumission |
| `Q4` | Code enquêteur (réponse à la première question) |
| `Q5` | Variable supplémentaire (réponse à la deuxième question) |

---

## 3. Exemple de réponses enregistrées

<img width="1506" height="354" alt="Réponses stockées dans MySQL" src="https://github.com/user-attachments/assets/e9af334b-e100-4457-9bf7-6091305bd91c" />

| token | Q4 |
|---|---|
| byRZ1Y6My0HOdXn | AO01 |
| HyIQQxG4wriZRAa | AO02 |

Le champ `Q4` identifie l'enquêteur :

| Code | Enquêteur |
|---|---|
| AO01 | Adam |
| AO02 | Nour |

Cette information est ensuite utilisée dans Excel et dans le dashboard.

---

## 4. Automatisation avec Python

Python relie MySQL, le fichier Excel principal et les feuilles des enquêteurs, avec `pymysql`, `openpyxl` et `collections`. Une autre possibilité est de connecter directement Excel à la base.

Le script réalise automatiquement :

- la lecture des réponses dans MySQL,
- la détection des tokens ayant répondu,
- la coloration des lignes Excel,
- la mise à jour des statuts,
- le comptage des formulaires par enquêteur.

Avec Apache Airflow, cette mise à jour est planifiée chaque jour pour que le suivi soit quotidien.

---

## 5. Fichier Excel principal

Le fichier Excel contient tous les participants.

<img width="1828" height="748" alt="Fichier Excel de suivi des participants" src="https://github.com/user-attachments/assets/9edb7af6-5240-4a81-8529-6f0b22dc83a8" />

Lorsqu'un participant répond, sa ligne devient verte et son statut passe à `ANSWERED`, ce qui permet de suivre l'avancement en temps réel.

---

## 6. Feuilles enquêteurs

Chaque enquêteur dispose d'une feuille dédiée qui affiche automatiquement son nombre de formulaires répondus, ses statistiques et le suivi de ses réponses. Le compteur est mis à jour par le script Python.

**Feuille d'Adam**

<img width="1167" height="813" alt="Feuille de suivi de l'enquêteur Adam" src="https://github.com/user-attachments/assets/f1e84fe4-4914-46fc-8e8e-dc0c9aedd0cf" />

**Feuille de Nour**

<img width="1245" height="783" alt="Feuille de suivi de l'enquêteur Nour" src="https://github.com/user-attachments/assets/aafd823c-df3a-437b-bd69-bff7b9d52450" />

---

## 7. Dashboard Looker Studio

Looker Studio affiche les données dans un dashboard interactif connecté en temps réel à la base de données.

<img width="652" height="487" alt="Dashboard global Looker Studio" src="https://github.com/user-attachments/assets/b9e335f9-eabf-47f6-9c81-73b9a33f3932" />

Ce dashboard a été réalisé en 15 minutes, uniquement pour la démonstration.

---

## 8. Fonctionnement en temps réel

```text
Le participant répond au questionnaire
        ↓
LimeSurvey enregistre la réponse dans MySQL
        ↓
Le script Python détecte le token
        ↓
La ligne Excel devient verte
        ↓
Les compteurs des enquêteurs sont mis à jour
        ↓
Google Sheets se synchronise
        ↓
Looker Studio actualise le dashboard
```

---

## 9. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| LimeSurvey | Création des questionnaires |
| MySQL | Stockage des réponses |
| Python | Automatisation |
| Apache Airflow | Planification quotidienne du suivi |
| Excel | Suivi des participants |
| Google Sheets | Synchronisation dans le cloud |
| Looker Studio | Dashboard et visualisation |

---

## 10. Améliorations possibles

- Envoi automatique de SMS, en combinant Python et pandas avec une API d'envoi de SMS.
- Dashboard temps réel plus avancé.
- Prédiction des heures d'appel les plus efficaces.
- Analyse NLP des réponses ouvertes.
- Déploiement dans le cloud.

## Auteur

**Adam Sirri** · [@Adamos123421](https://github.com/Adamos123421)
