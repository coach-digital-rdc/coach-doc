---
sidebar_position: 2
---

# Cahier de recette

Scénarios à dérouler avec le SERNAFOR avant le jalon 4 (application prête pour le test pilote). Les tests automatiques couvrent le même parcours sur un émulateur ; la recette le confirme sur de vrais appareils, dans les conditions du terrain.

**Matériel** : un téléphone Android d'entrée de gamme et, si possible, une tablette ; un ordinateur avec un navigateur pour l'administration ; le QR code d'un établissement de test imprimé depuis l'administration.

**Comptes** : un observateur (inspecteur.trice), un administrateur national, un analyste et un administrateur limité à une province.

Pour chaque scénario, noter le résultat (**OK** ou **KO**), la date, le nom de la personne et, en cas de KO, ce qui a été constaté (capture d'écran si possible).

## Application mobile

| N° | Scénario | Étapes | Résultat attendu | Résultat |
| --- | --- | --- | --- | --- |
| R01 | Installation et premier lancement | Installer l'APK, ouvrir l'application | Choix de la langue, puis écran de connexion en français | |
| R02 | Connexion par code | Saisir l'e-mail de l'observateur, puis le code reçu par e-mail | Écran « Choisissez l'établissement » | |
| R03 | Préparation de l'appareil | Scanner le QR code de l'établissement | « Configuration terminée » : enseignant.e.s, grille (6 sous-domaines, 30 comportements), checklist (15 documents), règles du PDP | |
| R04 | Ajout d'un.e enseignant.e | Nouvelle observation › Ajouter un enseignant | L'enseignant.e apparaît dans la liste | |
| R05 | Observation complète **sans réseau** | Activer le mode avion ; préparation, checklist, notes, fin de l'observation, cotation des 30 comportements | Cotation verrouillée tant qu'aucune note n'est saisie ; cotes globales proposées | |
| R06 | PDP | Valider le projet de PDP avec l'enseignant.e | Objectifs proposés selon les règles publiées ; PDP non modifiable après validation | |
| R07 | Clôture | Conseils, appréciation (proposée puis modifiable), trois signatures ou motifs, clôturer | « Séance clôturée », synchronisation « En attente » | |
| R08 | Documents PDF | Voir les documents PDF, Télécharger, Partager | Fiche d'observation (4 pages) et PDP ; signature en bleu ; fichier dans Téléchargements › Coach Digital | |
| R09 | Synchronisation | Désactiver le mode avion, Synchronisation › Synchroniser maintenant | « Synchronisation réussie », plus rien à envoyer | |
| R10 | Reprise d'une séance | Quitter l'application au milieu d'une cotation, la rouvrir | La séance reprend à l'étape où elle s'était arrêtée | |
| R11 | Cercle d'apprentissage | Cercles d'apprentissage › une unité › participant.e.s et participation | Le cercle est enregistré, puis envoyé à la synchronisation | |
| R12 | Alerte de synchronisation | Laisser l'appareil 7 jours sans synchroniser (ou avancer la date) | Bandeau jaune sur l'accueil | |
| R13 | Mise à jour obligatoire | Publier une version minimale supérieure (`APP_MIN_VERSION`) sur le serveur | Fenêtre « Nouvelle version disponible » qui ne peut pas être fermée | |
| R14 | Tablette | Refaire R05 à R08 sur une tablette | Mise en page adaptée, sans élément coupé | |
| R15 | Terrain | Refaire R05 à R09 dans un établissement, avec le réseau réel | Pas de perte de données ; durée de la synchronisation notée | |

## Administration

| N° | Scénario | Étapes | Résultat attendu | Résultat |
| --- | --- | --- | --- | --- |
| R20 | Connexion | Ouvrir l'administration, saisir l'e-mail, puis le code à 8 chiffres | Tableau de bord | |
| R21 | Tableau de bord | Choisir la province, puis la période « Année scolaire en cours » | La séance de R07 est comptée, par fonction et par zone | |
| R22 | Fiche de la séance | Séances d'observation › la séance de R07 | Grille, cotes, checklist, notes, PDP, signatures conformes à l'appareil | |
| R23 | Impression | Fiche d'observation, puis PDP › Enregistrer au format PDF | Même mise en page que les PDF de l'application | |
| R24 | Règles du PDP | Préparer une nouvelle version, modifier un objectif, publier ; synchroniser l'appareil | L'appareil affiche la nouvelle version dans Synchronisation ; un nouveau PDP utilise la nouvelle bibliothèque | |
| R25 | Grille et checklist | Corriger l'aide d'un comportement et le libellé d'un document ; synchroniser l'appareil | Les textes corrigés apparaissent sur l'appareil | |
| R26 | Observateurs | Corriger la fonction et le poste d'attache d'un observateur ; synchroniser | Le nouveau profil apparaît dans l'en-tête des nouvelles fiches | |
| R27 | Limitation par région | Se connecter avec l'administrateur limité à une autre province | Aucune séance de l'établissement de test n'est visible | |
| R28 | Analyste | Se connecter avec l'analyste, ouvrir les règles du PDP et la checklist | Consultation possible, aucune modification | |
| R29 | Exports | Exports › Résultats détaillés | Fichier Excel avec les feuilles Séances, Réponses, Checklist et Objectifs PDP | |
| R30 | Synchronisations | Administration › Synchronisations | L'appareil de la recette apparaît avec la date de sa dernière synchronisation | |

## Décision

| | |
| --- | --- |
| Date de la recette | |
| Participants | |
| Scénarios OK / KO | |
| Corrections demandées | |
| Décision (prêt pour le pilote / à reprendre) | |
