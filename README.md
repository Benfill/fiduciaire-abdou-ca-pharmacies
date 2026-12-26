# Fiduciaire Abdou — Simulation du CA des pharmacies

Application locale multi-clients pour estimer le chiffre d’affaires des pharmacies à partir des achats et des stocks. L’exercice est fixé à **2026** dans le code.

## Prise en main

1. Extraire le dossier dans un emplacement fixe et ouvrir `appl_CA_PH_FIDUCIAIRE_/index.html` avec Chrome ou Edge. Aucun serveur ni installation de dépendances à prévoir.
2. Créer ou sélectionner la pharmacie active. Vérifier son nom avant la saisie.
3. Saisir les factures des grossistes ou les achats mensuels par rubrique (médicament, parapharmacie, diététique).
4. Renseigner les stocks initial et final, les coefficients et le taux de marge. Contrôler le récapitulatif annuel puis exporter les résultats.

## Comment lire les résultats

Pour chaque mois et chaque rubrique, un total de factures strictement positif remplace les achats saisis manuellement. Si seules certaines factures ont été saisies, le cumul peut donc être incomplet.

- Achats revendus = stock initial + achats retenus − stock final.
- CA simulé = achats revendus × coefficient de la rubrique.
- Bénéfice mensuel estimé = CA total du mois × taux de marge.

Exemple fictif avec 2 000 DH de stock initial, 8 000 DH d’achats et 3 000 DH de stock final. Les achats revendus atteignent 7 000 DH. Avec un coefficient de 1,25, le CA estimé atteint 8 750 DH.

**Le récapitulatif annuel utilise les douze saisies mensuelles.** La simulation journalière est distincte. L’application propose également un tableau de bord et une estimation mensuelle et annuelle de l’IR.

## Sauvegarde et confidentialité

Le navigateur conserve les dossiers dans `localStorage`. Avant de déplacer le fichier, de changer de profil ou de vider le navigateur, exporter une sauvegarde JSON depuis **Sauvegarde / Export**. Conserver cette copie dans un emplacement protégé. L’application permet de la réimporter.

Les exports CSV couvrent les factures, la saisie mensuelle, la simulation, le récapitulatif et l’IR. Garder ces fichiers et les sauvegardes clients hors du dépôt.

## État de la version reçue

Le correctif décrit dans [la notice originale](appl_CA_PH_FIDUCIAIRE_/README.txt) vise à maintenir le curseur dans la cellule pendant la frappe. Quitter la cellule ou utiliser Actualiser pour vérifier les résultats.

Le fichier `index.html` regroupe interface, styles et logique. Sa syntaxe JavaScript a été contrôlée. L’archive ne contient aucune suite de tests. Le comportement dans le navigateur et les calculs fiscaux restent à valider.

Pour la recette, reproduire l’exemple ci-dessus sur un dossier fictif, ajouter une facture pour vérifier la priorité des achats, puis tester le changement de client et la restauration JSON dans un profil distinct.

[Suivi du projet et contrôles à effectuer](PROGRESS.md)
