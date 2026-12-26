# Suivi du simulateur de CA des pharmacies

## 26 décembre 2026 — Import initial

**État actuel** — Version multi-clients 2026 avec correctif de saisie signalé dans la [notice](appl_CA_PH_FIDUCIAIRE_/README.txt). La recette métier reste à faire.

- [x] Conserver le dossier et les deux fichiers d’origine sans modifier le code.
- [x] Vérifier la syntaxe JavaScript avec `node --check`.
- [x] Documenter la priorité des factures et la source du récapitulatif annuel dans le [README](README.md).
- [x] Exclure les formats courants de sauvegarde et d’export via `.gitignore`.

## Prochaine étape — Recette sur données fictives

| Contrôle à réaliser | Résultat attendu |
| --- | --- |
| Saisir plusieurs chiffres dans Chrome et Edge | Le curseur reste dans le champ et le résultat se recalcule à la sortie. |
| Reproduire l’exemple du README | Achats revendus de 7 000 DH et CA de 8 750 DH. |
| Remplacer 8 000 DH d’achats manuels par une facture de 6 000 DH pour le même mois et la même rubrique | Avec les autres paramètres inchangés, le CA passe à 6 250 DH. |
| Changer uniquement le stock journalier | Le récapitulatif annuel reste fondé sur la saisie mensuelle. |
| Créer deux dossiers, fermer et rouvrir le navigateur | Les données restent séparées et chaque dossier conserve ses montants. |
| Restaurer un export JSON dans un profil vierge | Les deux dossiers et leurs totaux sont retrouvés. |
| Comparer les cinq exports CSV aux écrans | Les montants correspondent et les accents sont lisibles. |
| Vérifier l’IR mensuel et annuel sur des cas de référence validés par le cabinet | Documenter les écarts éventuels avant utilisation professionnelle. |

Aucune suite de tests automatisés n’accompagnait l’archive. Consigner les résultats futurs avec la date, le navigateur et la révision testée. Utiliser uniquement des cas fictifs dans ce dépôt public.
