# Analyse de sinistralité et positionnement produit – Dalma (Assurance santé animale)

Étude actuarielle et stratégique réalisée à partir des données d'un portefeuille d'assurance santé animale (**chiens et chats**), combinant **R** pour la préparation des données et l'analyse statistique, et **Power BI** pour la restitution visuelle.

## Objectifs du projet
- Analyser le positionnement concurrentiel de **Dalma** (vs SantéVet, Assur O'Poil).
- Définir les **KPIs** de pilotage commercial et technique du portefeuille.
- Diagnostiquer une **sinistralité supérieure au marché** et préparer des arguments face à un assureur demandant une hausse de primes.
- Identifier des **leviers d'amélioration du revenu annuel net moyen par client** (+15 € / an, soit +25 %).
- Structurer la démarche de mise en place d'un partenariat avec un **nouveau porteur de risque**.

## Chiffres clés du portefeuille
- **Total Primes HT :** 182,43 K€ | **Total Primes HTHC :** 147,04 K€
- **Total Remboursements :** 141,59 K€ (~3 K lignes de sinistres)
- **Ratio Remboursements / Primes (dashboard Power BI) :** 96,30 %
- **Délai moyen de traitement des sinistres :** 4,85 jours
- **Composition :** 70,56 % de chats (810) et 29,44 % de chiens (338)
- **Prime moyenne TTC :** ~29 € / mois (chat) vs ~21 € / mois (chien)
- **Option prévention :** 7 € TTC / mois (plafond 100 €), souscrite par 68 % des animaux (778 / 1 148)

## Principaux résultats & diagnostic actuariel
- **S/P global réel :** 119 %, mais **déséquilibre concentré sur une garantie précise** :
  - **Santé (maladie & accident) :** S/P de **90 %** (proche de l'équilibre)
  - **Prévention :** S/P de **223 %**
- **Anomalie de gestion détectée :** **318 animaux** ont dépassé le plafond de 100 € de prévention. Une fois le plafond correctement appliqué, le **S/P global retomberait autour de 103 %**.
- **Segmentation par race :** dérive concentrée sur certaines races (*bouledogue français, spitz, golden retriever* > 150 % de S/P santé), tandis que les chats européens et siamois restent très rentables.
- **Recommandations formulées :** audit du plafond prévention, ajustement tarifaire ciblé (*repricing*) plutôt qu'une hausse uniforme, suivi mensuel et prise en compte de la jeunesse du portefeuille (passé de 29 à 1 122 animaux en moins d'un an).

## Aperçu du tableau de bord Power BI

### Indicateurs globaux du portefeuille
![KPIs globaux Dalma](images/kpis_portefeuille.jpeg)

### Réclamations, remboursements et délai de traitement
![Réclamations et évolution mensuelle](images/reclamations_evolution.jpeg)

### Analyse comparative Chats vs Chiens
![Analyse comparative par espèce](images/analyse_chats_chiens.jpeg)

## Outils et technologies
- **R** : nettoyage, harmonisation des dates, contrôle des plafonds et calcul des indicateurs techniques
- **Power BI** : modélisation et création du tableau de bord interactif

## Auteurs & contexte
Projet réalisé en binôme avec **MASSALE GONTA Marie** dans le cadre du Master 1 Actuariat à l'ESILV.

*Note : Par souci de confidentialité, les données brutes ne sont pas publiées dans ce dépôt.*
