# TP — Documenter une réservation avec Mermaid

BUT informatique 2 • R3.04 Qualité de développement

**Durée indicative : 4 h, jusqu’à 6 h avec les prolongements.** Travail individuel, puis relecture croisée. Les durées sont des estimations pédagogiques à ajuster après une première séance. Aucun développement du site ni paiement réel n’est demandé.

## 1. Pourquoi ce TP ?

Vous rejoignez l’équipe du site fictif **Bibi Séjours**, qui propose plusieurs locations saisonnières en Martinique. Le site manque de documentation : un développeur ne sait pas quand une réservation est réellement confirmée, et un testeur ne sait pas quels cas vérifier.

Votre mission : produire une documentation versionnée qui permette de comprendre, de discuter et de tester le fonctionnement de la réservation.

Un dessin qui s’affiche n’est pas nécessairement un modèle correct. Votre travail sera jugé sur la cohérence avec les règles métier, la compréhension et la maintenabilité, et non sur les couleurs.

### Objectifs et prérequis

À la fin, vous saurez choisir un type de diagramme, écrire sa source Mermaid dans Markdown, corriger une erreur syntaxique ou métier, relier plusieurs vues et proposer des tests à partir d’un modèle.

Vous savez déjà cloner un dépôt, créer une branche, réaliser un commit et pousser une branche. Vous connaissez les bases de Markdown et les notions de classe, attribut, méthode et association. Une fiche de syntaxe est fournie plus bas ; aucune connaissance préalable de Mermaid n’est exigée.

### Liens avec R3.04

| Travail | Apprentissage mobilisé |
| --- | --- |
| Modèles métier et classes, discussion des responsabilités | AC21.03 : bonnes pratiques de conception |
| Scénarios dérivés des branches et transitions | AC21.04 : préparer la vérification et la validation ; aucun test exécutable n’est réalisé ici |
| Issue, branche, commits, revue | AC25.04 : suivi de projet |
| Documentation compréhensible et relecture argumentée | AC26.02 : intégration dans une équipe |

Mermaid est ici un moyen de documentation. Ce TP ne suffit pas à enseigner toute la conception objet ni tout UML.

## 2. Contrat métier commun à tous les exercices

Les règles ci-dessous sont les exigences de l’exercice, pas une description d’un système de paiement réel. Les données sont fictives. Les règles R01 à R10 restent inchangées pendant le tronc commun.

| ID | Règle |
| --- | --- |
| R01 | Un client choisit un logement et des dates. Le départ doit être strictement postérieur à l’arrivée. Sinon, un message demande une correction ; aucune réservation et aucun paiement ne sont créés. |
| R02 | Si le logement est indisponible sur les dates demandées, la demande est refusée ; aucune réservation et aucun paiement ne sont créés. |
| R03 | Si les dates sont valides et le logement disponible, le système crée une réservation `EN_ATTENTE` et bloque provisoirement les dates. Le contrôle final de disponibilité et la création forment une seule opération métier `creerSiDisponible`. |
| R04 | Une seule tentative de paiement au maximum est associée à une réservation. Une réponse de paiement acceptée fait passer une réservation encore `EN_ATTENTE` à `CONFIRMEE`. Le site affiche alors la confirmation. |
| R05 | Une réponse de paiement refusée fait passer une réservation encore `EN_ATTENTE` à `REFUSEE` et libère les dates. Une nouvelle tentative du client exige une nouvelle réservation. |
| R06 | Le client peut abandonner une réservation `EN_ATTENTE` : elle devient `ANNULEE` et les dates sont libérées. L’annulation d’une réservation confirmée est hors périmètre. |
| R07 | Une réservation encore `EN_ATTENTE` sans issue au bout de 15 minutes devient `EXPIREE` et libère les dates. Ce délai est simulé ; aucun minuteur n’est à programmer. |
| R08 | Une réservation `CONFIRMEE` devient `TERMINEE` à la fin du séjour. `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` n’ont pas de transition sortante dans ce modèle. |
| R09 | Chaque réservation appartient à exactement un client et un logement. Un client ou un logement peut avoir zéro à plusieurs réservations. Une réservation a zéro ou une tentative de paiement ; une tentative appartient à exactement une réservation. |
| R10 | L’API orchestre les opérations. Le stockage conserve les données. Le prestataire de paiement accepte ou refuse le paiement. Le navigateur n’accède jamais directement au stockage ou au prestataire dans le scénario modélisé. |

### Limites du modèle

Le montant est un entier en centimes et la devise est l’euro. Le total est fourni par le système : le calcul tarifaire est hors périmètre. Le blocage ne concerne que le logement et les dates de la réservation. Dans le tronc commun, les événements sont traités l’un après l’autre ; il n’y a ni réponse tardive de paiement, ni panne, ni remboursement, ni compte utilisateur à implémenter. Le diagramme de séquence décrira une réponse de paiement immédiate ; le diagramme d’états couvrira aussi abandon et expiration. La représentation ne prouve pas l’absence de doubles réservations dans une vraie base de données.

**Exemples pour raisonner :** arrivée le 10/03/2027, départ le 15/03/2027 : dates valides ; arrivée et départ le même jour : dates invalides. Ces dates ne sont pas des contraintes à coder.

## 3. Préparer l’environnement — 20 min

1. Utilisez Git, VS Code et votre dépôt GitHub de TP (ou GitLab si demandé par l’enseignant). Si aucun dépôt n’est fourni, créez un dépôt avec un README puis clonez-le. Ne copiez pas le dossier enseignant dans votre dépôt.
2. Ouvrez le dossier cloné dans VS Code, puis son terminal intégré.
3. Créez une issue intitulée « Documenter le parcours de réservation ». Écrivez trois critères de réussite : diagrammes lisibles, cohérence des règles, revue effectuée.
4. Depuis la branche de référence à jour, créez la branche `docs/mermaid-reservation` :

```bash
git status
git switch -c docs/mermaid-reservation
```

Si `git status` signale du travail sans rapport, demandez à l’enseignant comment le conserver avant de changer de branche. N’effacez rien pour obtenir un dépôt propre.

5. Préparez les fichiers ci-dessous avec l’explorateur de VS Code. Vous pouvez partir du dossier `depart` fourni.

| Fichier | Rôle |
| --- | --- |
| `README.md` | Présentation, auteur, navigation, environnement de rendu |
| `docs/01-parcours.md` | Parcours avec décisions |
| `docs/02-sequence.md` | Échanges entre composants |
| `docs/03-etats.md` | Cycle de vie d’une réservation |
| `docs/04-classes.md` | Modèle objet métier |
| `docs/05-verification.md` | Corrections, tests, cohérence, revue |

### Faire afficher un premier diagramme

Dans un fichier `.md`, un diagramme est placé dans un bloc de code dont le langage est `mermaid`. Les lignes de clôture et d’ouverture restent sur leurs propres lignes :

````markdown
```mermaid
flowchart TD
    A["Lire la demande"] --> B{"Demande complete ?"}
    B -->|Oui| C["Examiner la demande"]
    B -->|Non| D["Demander des precisions"]
```
````

Ce diagramme est un exemple de syntaxe, pas la solution du parcours de réservation.

Ouvrez l’aperçu Markdown avec `Ctrl+Shift+V` sous Windows/Linux ou cherchez « Markdown: Open Preview » dans la palette de commandes. La documentation actuelle de VS Code indique un rendu Mermaid intégré ; une ancienne installation peut se comporter autrement. Si le diagramme reste du texte, vérifiez d’abord les clôtures et le langage du bloc. Utilisez ensuite le rendu du fichier sur GitHub/GitLab ou, pour ces seules données fictives, [Mermaid Live Editor](https://mermaid.live/). N’installez une extension que si l’environnement de la salle l’autorise et en a besoin.

Un fichier `.mmd` contient seulement la source Mermaid, sans les clôtures Markdown. Le livrable principal est le `.md`, car il rassemble diagramme, explication et limites.

## 4. Fiche de découverte — 25 min

Recopiez le petit exemple précédent, puis réalisez trois modifications : changer un libellé, ajouter une étape sur la branche Oui, passer temporairement de `TD` à `LR`. Observez l’effet sur l’orientation puis revenez à la disposition la plus lisible.

Répondez dans `docs/05-verification.md` :

1. Quelle différence entre l’identifiant `A` et le texte `Lire la demande` ?
2. Pourquoi conserver la source textuelle plutôt qu’une capture d’écran seule ?
3. Quelle différence entre une faute de syntaxe et une faute métier ? Donnez un exemple de chaque.

### Aide-mémoire minimal

Les fragments suivants sont des éléments de syntaxe à placer dans le type de diagramme correspondant, pas un diagramme complet à assembler tel quel.

| Besoin | Syntaxe | Sens |
| --- | --- | --- |
| Parcours vertical | `flowchart TD` | Lecture du haut vers le bas |
| Action | `A["Verifier les dates"]` | Identifiant stable, texte affiché |
| Décision | `B{"Dates valides ?"}` | Condition avec issues à nommer |
| Flèche conditionnelle | `B -->\|Oui\| C` | Arc étiqueté ; retirer les antislashs dans le code Mermaid |
| Commentaire | `%% commentaire` | Annotation non affichée |
| Séquence | `sequenceDiagram` | Messages ordonnés entre participants |
| Participant | `participant API as API reservation` | Alias court et nom affiché |
| Message / réponse | `A->>B: demande` et `B-->>A: resultat` | Convention utilisée dans ce TP |
| Alternative | `alt condition`, `else autre cas`, `end` | Branches d’un échange |
| Cycle de vie | `stateDiagram-v2` | États et transitions d’une entité |
| État initial / final | `[*] --> Attente` et `Refusee --> [*]` | Début et fin du cycle modélisé |
| Événement | `Attente --> Confirmee: paiement accepte` | Cause d’un changement d’état |
| Classes | `classDiagram` | Structure des objets |
| Attribut public | `+String identifiant` | Visibilité, type, nom |
| Méthode publique | `+confirmer()` | Comportement exposé |
| Association | `Client "1" --> "0..*" Reservation : effectue` | Un client peut effectuer plusieurs réservations ; une réservation a un client |

La syntaxe Mermaid et la signification du modèle sont deux choses distinctes : le moteur n’effectue pas une validation métier.

## 5. Exercice 1 — Modéliser le parcours — 35 min

Dans `docs/01-parcours.md`, construisez vous-même un `flowchart TD` ; aucun parcours complet n’est fourni.

1. Faites apparaître la saisie, le contrôle des dates et la possibilité de les corriger.
2. Traitez le cas indisponible, sans paiement.
3. Distinguez création `EN_ATTENTE` et confirmation `CONFIRMEE`.
4. Après le paiement, séparez acceptation et refus. Indiquez la libération des dates lors du refus.
5. Légendez toutes les sorties des décisions.
6. Sous le diagramme, expliquez en 5 à 8 lignes ce qui bloque une confirmation prématurée et quelles règles vous avez couvertes.

**Périmètre :** cette vue décrit seulement le parcours interactif avec résultat immédiat du paiement. Abandon et expiration seront traités dans le diagramme d’états. Mentionnez cette limite.

**Autocontrôle :** suivez le chemin de quatre clients : dates invalides, dates indisponibles, paiement accepté, paiement refusé. Peut-on atteindre « confirmation » depuis un refus ? Si oui, corrigez.

Réalisez un commit ciblé après avoir vérifié le rendu.

## 6. Exercice 2 — Expliquer qui fait quoi — 45 min

Dans `docs/02-sequence.md`, construisez un `sequenceDiagram` avec exactement cinq participants : Client, Navigateur, API, Stockage et Paiement.

1. Faites parvenir les dates du client jusqu’à l’API via le navigateur.
2. L’API contrôle les dates. Placez une alternative « dates invalides / dates valides ».
3. Pour les dates valides, l’API demande au stockage `creerSiDisponible`. Distinguez indisponibilité et création d’une réservation `EN_ATTENTE` avec blocage des dates.
4. Le paiement n’est demandé qu’après cette création. Distinguez paiement accepté et refusé.
5. Dans chaque cas, faites persister l’état avant de communiquer le résultat au navigateur et au client. Au refus, libérez également les dates.
6. Écrivez un paragraphe sur la responsabilité de chaque composant et sur la différence avec le flowchart.

**Autocontrôle :** aucune flèche du navigateur directement vers le stockage ; aucune demande au prestataire sur les branches dates invalides et indisponibilité. Toutes les alternatives doivent être fermées par `end`.

Le stockage représente ici un service de persistance abstrait capable d’exécuter l’opération métier de façon atomique. Aucune requête SQL n’est attendue. Une API réelle devra faire respecter cette atomicité par son implémentation.

## 7. Exercice 3 — Définir les états autorisés — 30 min

Dans `docs/03-etats.md`, construisez un `stateDiagram-v2` centré sur **une seule réservation**.

1. Listez les six états imposés par R03 à R08.
2. Commencez le cycle à la création d’une réservation `EN_ATTENTE`, et non à la saisie des dates.
3. Nommez l’événement de chaque transition.
4. Faites apparaître les quatre issues terminales et le passage `CONFIRMEE` vers `TERMINEE`.
5. Ajoutez un tableau indiquant quand les dates sont bloquées ou libérées. Un état final ne signifie pas que les données sont effacées.

Répondez : pourquoi « Vérifier les dates » n’est-il pas un état de réservation dans ce modèle ? Peut-on représenter une demande invalide par une réservation `REFUSEE` ? Que se passe-t-il si le client veut réessayer après un refus ?

## 8. Exercice 4 — Décrire les objets métier — 40 min

Dans `docs/04-classes.md`, produisez un `classDiagram` avec `Client`, `Logement`, `Reservation` et `Paiement`.

1. Proposez au moins deux attributs utiles par classe. `Reservation` doit contenir l’identifiant, les dates, le statut et le montant en centimes. `Paiement` doit contenir l’identifiant, le montant en centimes et le résultat.
2. Ajoutez à `Reservation` des méthodes correspondant aux événements métier : confirmer, refuser, annuler, expirer et terminer.
3. Représentez les trois associations et leurs multiplicités selon R09.
4. Sous le diagramme, écrivez les préconditions de ces cinq méthodes : la présence d’une méthode ne signifie pas qu’elle est toujours autorisée.
5. Justifiez la différence entre le statut d’une réservation et le résultat d’un paiement. Expliquez pourquoi une association n’est pas automatiquement une composition.

**Limite :** ce diagramme métier n’a pas à contenir l’API, le navigateur ou la base. Il ne constitue pas un schéma relationnel de base de données. Le diagramme de séquence est une autre vue, à un autre niveau d’abstraction.

## 9. Exercice 5 — Déboguer et préparer des tests — 25 min

Dans `docs/05-verification.md`, conservez le code fautif, la version corrigée et la justification. Les extraits sont aussi fournis dans `depart/debug_extraits.txt`.

### A. Erreur de syntaxe

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

Localisez le délimiteur absent. N’ajoutez pas un nouveau contrôle métier pour réparer une simple faute de syntaxe.

### B. Erreur métier malgré un rendu possible

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

Expliquez la contradiction avec le contrat, corrigez ce fragment sans prétendre qu’il couvre tout le cycle de vie, puis renvoyez au diagramme complet de l’exercice 3.

### C. Multiplicité incorrecte

```mermaid
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

Lisez les deux extrémités en phrases. Corrigez la relation pour respecter R09.

### D. De la documentation aux vérifications

Construisez une table d’au moins **huit cas** couvrant dates invalides, indisponibilité, acceptation, refus, abandon, expiration, fin du séjour et transition interdite. Pour chaque cas : règle, données ou événement, précondition, résultat attendu, diagramme concerné. N’écrivez pas « conforme » sans dire ce qui doit être observable.

Précisez : ces scénarios sont une préparation aux tests ; vous n’avez pas exécuté un site web.

## 10. Exercice 6 — Relire et livrer — 20 min

1. Ajoutez dans `README.md` des liens relatifs vers les cinq fichiers. Indiquez votre nom, le but du dépôt, l’environnement de rendu et les limites du modèle.
2. Dans `docs/05-verification.md`, créez une matrice R01–R10 : pour chaque règle, indiquez où elle est représentée, et le cas de vérification associé. Une vue peut couvrir seulement une partie d’une règle, si sa limite est expliquée.
3. Échangez votre documentation avec un autre étudiant. Relevez une ambiguïté réelle, proposez une correction et expliquez votre décision de la retenir ou non. Sans binôme disponible, faites une auto-revue en le précisant.
4. Vérifiez le diff avant le dernier commit :

```bash
git diff
git status
git add README.md docs
git commit -m "docs: finaliser les modeles et les verifications"
git push -u origin docs/mermaid-reservation
```

5. Ouvrez une Pull Request GitHub, ou une Merge Request GitLab, vers la branche de référence. Liez l’issue, décrivez les diagrammes et les vérifications, puis demandez une revue. La fusion n’est pas nécessaire pour rendre le TP.
6. Ouvrez les fichiers Markdown sur la plateforme cible et vérifiez le rendu des quatre diagrammes. Une réussite dans un autre moteur ne suffit pas à prouver la compatibilité avec cette plateforme.

### Livrables attendus

- L’URL du dépôt et celle de la PR/MR accessible à l’enseignant.
- Le README et les cinq fichiers documentaires, avec quatre diagrammes principaux créés par vous.
- Au moins trois commits cohérents illustrant la progression, sans imposer un commit par ligne.
- Les explications, les trois corrections argumentées, huit scénarios minimum, la matrice des règles et la trace de revue.

Les captures d’écran peuvent aider à prouver un rendu, mais ne remplacent pas les sources. Aucune publication d’un site ni donnée réelle de client n’est demandée. Si une IA est autorisée par l’enseignant, consignez l’aide reçue, les corrections que vous avez apportées et les validations faites ; vous devez pouvoir expliquer chaque élément du modèle.

## 11. Barème proposé sur 20

| Critère | Points | Preuves attendues |
| --- | ---: | --- |
| Flowchart | 3 | Contrôle des dates 0,5 ; indisponibilité sans paiement 0,5 ; attente distincte de confirmation 0,5 ; acceptation/refus et libération 1 ; lisibilité et explication 0,5 |
| Séquence | 4 | Cinq responsabilités et messages 1 ; branches invalidité/indisponibilité 1 ; création avant paiement 0,5 ; acceptation/refus avec persistance 1 ; explication et lisibilité 0,5 |
| États | 3 | Six états et départ à la création 0,5 ; événements et transitions 1,5 ; fins et blocage/libération 0,5 ; réponses argumentées 0,5 |
| Classes | 3 | Attributs et opérations 1 ; multiplicités 1 ; préconditions et justifications 1 |
| Débogage, scénarios, cohérence | 4 | Trois diagnostics et corrections 1 ; huit scénarios pertinents 1,5 ; matrice et cohérence entre vues 1,5 |
| Documentation et collaboration | 3 | Navigation et limites 1 ; branche, commits et PR/MR 1 ; revue et décision argumentée 1 |
| **Total** | **20** | La compréhension et la justesse priment sur l’apparence |

Les prolongements sont formatifs et ne sont pas nécessaires pour obtenir 20/20.

## 12. Prolongements — jusqu’à 2 h supplémentaires

### P1. Représenter un historique Git — 30 min

Créez `docs/06-git.md` avec un `gitGraph` : commit initial sur `main`, branche `docs-reservation`, deux commits sur cette branche, un commit indépendant sur `main`, puis fusion de la branche documentaire. Si votre branche de référence porte un autre nom, indiquez la correspondance avec cet historique fictif.

Comparez avec `git log --graph --oneline --all` dans votre dépôt. Expliquez pourquoi `gitGraph` n’exécute pas Git et pourquoi il ne prouve pas que le travail a eu lieu. Le dessin demandé est fictif et ne doit pas être présenté comme la copie de votre historique réel.

### P2. Réduire une dépendance — 45 min

Un service de réservation instancie directement `PaiementCarte`. On souhaite ajouter `PaiementSimule` pour les tests. Construisez un second diagramme de classes : `ServiceReservation` dépend de l’interface `PasserellePaiement`, réalisée par `PaiementCarte` et `PaiementSimule`. L’interface expose `payer(montantCentimes) ResultatPaiement` ; `ResultatPaiement` est un type de retour conceptuel que vous pouvez expliquer en prose.

Expliquez l’injection d’une implémentation par le constructeur, le bénéfice pour les tests et le coût de l’abstraction. Ne présentez pas l’ajout d’une interface comme une preuve suffisante du respect de tous les principes SOLID. Aucun code applicatif n’est demandé.

### P3. Réponse de paiement tardive — 45 min

On retire une hypothèse du tronc commun : une réponse acceptée arrive après l’expiration de la réservation. Faites une analyse avant de dessiner : faut-il confirmer malgré la libération des dates ? Qui pourrait déjà avoir réservé ? Qui traite la somme reçue ?

Proposez une séquence de traitement avec relecture de l’état, refus de réactivation automatique et déclenchement d’une réconciliation. Documentez ce qui reste à décider : remboursement, idempotence, concurrence, responsable de traitement. N’inventez pas une politique commerciale absente du contrat. Ce prolongement ne modifie pas les quatre diagrammes principaux.

## 13. Documentation officielle

Références consultées le 15/12/2026. La version d’un moteur intégré peut différer de celle de la documentation en ligne.

- [Flowchart Mermaid](https://mermaid.js.org/syntax/flowchart.html)
- [Séquences Mermaid](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [États Mermaid](https://mermaid.js.org/syntax/stateDiagram.html)
- [Classes Mermaid](https://mermaid.js.org/syntax/classDiagram.html)
- [GitGraph Mermaid](https://mermaid.js.org/syntax/gitgraph.html)
- [Diagrammes dans GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Markdown dans GitLab](https://docs.gitlab.com/user/markdown/)
- [Markdown et Mermaid dans VS Code](https://code.visualstudio.com/docs/languages/markdown)

## Question de recul

**Sur quoi avons-nous le plus de chances de nous tromper ?** Sur la fidélité des modèles au métier, même quand tous les diagrammes s’affichent. Relisez une règle, puis cherchez un chemin qui pourrait la contredire.
