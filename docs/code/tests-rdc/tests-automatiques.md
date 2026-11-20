---
sidebar_position: 1
---

# Tests automatiques

Les tests de bout en bout (B27) vérifient le parcours complet de l'outil : **observation hors ligne → synchronisation → tableau de bord**. Ils se lancent sur un poste de développement ; les tests du serveur tournent aussi à chaque demande de fusion sur GitHub.

| Niveau | Outil | Dépôt | Commande |
| --- | --- | --- | --- |
| API du serveur | Jest et supertest | coach-backend | `npm test` |
| Application mobile | Maestro | coach-mobile | `.maestro/run.sh` |
| Administration | Playwright | coach-admin | `npm run test:e2e` |

## Données des tests

- **Tests du serveur** : base `coaching_test`, effacée puis reconstruite à chaque passage par les migrations et la grille RDC. Ils ne touchent jamais à la base de développement.
- **Parcours mobile et administration** : serveur de bout en bout lancé par `npm run e2e:server` dans coach-backend, sur la base `coaching_e2e`, effacée et reconstruite à chaque démarrage. Il crée une province, une PROVED, l'établissement « École E2E Bon Départ », un observateur et un administrateur, et écrit dans `coach-backend/.e2e/fixtures.json` les adresses, le contenu du QR code de l'établissement et le code de connexion.
- **Code de connexion** : en mode test uniquement (`NODE_ENV=test`), le code envoyé par e-mail est remplacé par le code fixe `OTP_TEST_CODE`. Dans tout autre mode, cette variable est ignorée.

## Tests du serveur

```bash
cd coach-backend
npm test
```

Ils vérifient notamment :

- la connexion par code (administrateur et observateur), le refus d'un code faux ou déjà utilisé ;
- la synchronisation d'une séance complète faite hors ligne (en-tête, 30 réponses dont N/A, cotes, checklist, note, signatures, PDP, cercle d'apprentissage), sans doublon quand l'appareil la renvoie ;
- l'envoi aux appareils de la grille, de la checklist et de la seule version publiée des règles du PDP ;
- le tableau de bord (totaux, par fonction de l'observateur, par zone, appréciations, PDP, cercles) et le filtre par période ;
- la fiche d'une séance (signature en bleu stylo, motif du refus), l'export, les observateurs, les enseignant.e.s ;
- la limitation de chaque utilisateur à sa région, et l'interdiction pour les analystes de modifier le référentiel ;
- le cycle des règles du PDP : brouillon, contrôle des valeurs, modification, publication, réception par l'appareil, suppression d'un brouillon.

## Parcours de l'application mobile (Maestro)

Prérequis : [Maestro](https://maestro.dev) installé, un émulateur Android démarré avec l'application de développement (`npx react-native run-android`), Metro lancé, et le serveur de bout en bout :

```bash
cd coach-backend
npm run e2e:server
```

Puis, dans un autre terminal :

```bash
cd coach-mobile
.maestro/run.sh
```

`.maestro/run.sh` lance les parcours du dossier `.maestro/flows`, chacun sur une application réinstallée à neuf. Redémarrez le serveur de bout en bout avant chaque passage complet, pour repartir d'une base vide.

Le parcours **« Observation complète hors ligne puis synchronisation »** (environ 6 minutes) :

1. premier lancement, choix du français, connexion par code ;
2. préparation de l'appareil pour l'établissement (téléchargement de la grille, de la checklist et des règles du PDP) ;
3. ajout d'une enseignante, puis **passage en mode avion** ;
4. préparation, checklist, note horodatée, fin de l'observation ;
5. cotation des 30 comportements, PDP généré puis validé ;
6. conseils, refus de signer de l'enseignante, absence du chef d'établissement, signature de l'observateur, clôture ;
7. documents PDF générés sur l'appareil, séance « En attente » de synchronisation ;
8. **retour du réseau**, synchronisation, puis vérification par l'API de l'administration : séance clôturée, 30 réponses, 4 cotes, PDP validé, note, signature et séance comptée au tableau de bord.

Le parcours **« Cercle d'apprentissage hors ligne puis synchronisation »** anime l'unité 1 en mode avion, avec deux enseignant.e.s ajouté.e.s sur place, évalue la participation, vérifie que le cercle figure dans les éléments à envoyer, synchronise, puis contrôle par l'API que le cercle est arrivé avec ses participant.e.s.

Le parcours **« Mise à jour obligatoire »** demande un serveur qui exige une version plus récente de l'application ; il se lance à part :

```bash
cd coach-backend
E2E_APP_MIN_VERSION=9.0.0 E2E_APP_LATEST_VERSION=9.0.0 npm run e2e:server
```

```bash
cd coach-mobile
.maestro/run.sh .maestro/mise-a-jour
```

Il vérifie que la fenêtre « Nouvelle version disponible » s'affiche et ne se ferme ni par le bouton retour ni en touchant à côté.

Particularités de l'application de développement :

- l'émulateur ne peut pas scanner le QR code de l'établissement : le parcours ouvre le lien `coachdigital://e2e/school?data=…`, qui fait ce que fait le scan. Ce lien n'existe que dans les versions de développement (`android/app/src/debug`) ;
- les boutons de réponse et de cote, les étoiles et le bouton « Suivant » des cercles portent un identifiant de test (`answer-2.1.1-medium`, `score-II.1-3`, `rating-4`, `tlc-next`) ;
- l'avertissement de développement « Cannot connect to Metro », qui s'affiche quand l'appareil passe en mode avion, est masqué (il reste dans la console).

Le fichier `.maestro/subflows/coter-la-grille.yaml` est produit à partir de la grille RDC par `python3 .maestro/generate-cotation.py`, à relancer si la grille change.

Les captures d'écran et les journaux de chaque passage sont dans `coach-mobile/.maestro/out`.

## Parcours de l'administration (Playwright)

Avec le serveur de bout en bout lancé :

```bash
cd coach-admin
npx playwright install chromium   # une seule fois
npm run test:e2e
```

Avant les tests, un appareil fictif envoie une séance clôturée par la synchronisation. Les tests vérifient ensuite, dans le navigateur :

- la connexion par code et le tableau de bord ;
- la fiche de la séance (grille, PDP, notes) et la mise en page de la fiche d'observation et du PDP pour l'impression ;
- la préparation, la modification et la publication d'une version des règles du PDP, avec la confirmation SweetAlert2 ;
- l'export Excel des résultats détaillés ;
- la déconnexion avec confirmation.

Le rapport est dans `coach-admin/playwright-report`.

## Intégration continue

À chaque demande de fusion (et sur `main`) :

- **coach-backend** : compilation TypeScript et tests du serveur, avec une base PostgreSQL du job ;
- **coach-admin** : vérification des types et construction ;
- **coach-doc** : construction du site.

Les parcours Maestro et Playwright demandent un émulateur et un serveur de bout en bout : ils sont lancés sur un poste de développement avant chaque jalon, et leurs résultats joints au rapport.
