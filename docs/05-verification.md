# Vérifications, cohérence et revue

## Fiche de découverte

Exemple de départ recopié, puis trois modifications : libellé changé (« Examiner la demande » → « Analyser la demande »), étape ajoutée sur la branche Oui (« Enregistrer la décision »), orientation passée temporairement de `TD` à `LR`.

```mermaid
flowchart TD
    A["Lire la demande"] --> B{"Demande complete ?"}
    B -->|Oui| C["Analyser la demande"]
    C --> E["Enregistrer la decision"]
    B -->|Non| D["Demander des precisions"]
```

**Observation sur l'orientation :** en `LR`, les nœuds s'alignent de gauche à droite et la branche Oui, plus longue d'une étape, étire le diagramme en largeur (rendu local : environ 4,6 fois plus large que haut, contre un rendu presque carré en `TD`) ; les libellés restent lisibles, mais le diagramme déborde vite dans un aperçu étroit. On revient à `TD`, plus lisible pour un parcours de décisions lu de haut en bas (c'est aussi l'orientation imposée pour l'exercice 1).

### Questions de découverte

1. **Identifiant et libellé.** `A` est l'**identifiant** du nœud : un nom interne, stable, invisible à l'affichage, qui sert à écrire les arcs (`A --> B`). `Lire la demande` est le **libellé** affiché au lecteur. On peut changer le libellé sans toucher aux arcs ; si on changeait l'identifiant, il faudrait modifier tous les arcs qui le citent. Deux nœuds peuvent avoir le même libellé, jamais le même identifiant.
2. **Source plutôt que capture seule.** La source texte est **versionnée** : `git diff` montre exactement ce qui a changé et une revue peut commenter une ligne précise. Elle est modifiable par n'importe qui sans l'outil d'origine, se rend sur GitHub, GitLab ou VS Code, et reste cohérente avec le texte du même fichier. Une capture est figée, devient vite obsolète, ne se compare pas ligne à ligne et n'est pas lisible par les outils de recherche ou d'accessibilité. Une capture peut compléter la preuve d'un rendu, pas remplacer la source.
3. **Faute de syntaxe et faute métier.** Une **faute de syntaxe** viole la grammaire de Mermaid : le moteur refuse de dessiner et affiche une erreur. Exemple : l'accolade fermante oubliée de l'extrait A ci-dessous. Une **faute métier** respecte la grammaire mais contredit les règles : le diagramme s'affiche normalement, ce qui la rend plus dangereuse. Exemple : l'extrait B, où un paiement refusé mène à `CONFIRMEE`. Le moteur ne fait aucune validation métier ; seule la relecture face au contrat la détecte.

## Diagnostics et corrections

Les codes fautifs sont conservés dans des blocs `text` pour qu'ils ne s'affichent pas comme des modèles valides. Ils ont été soumis à mermaid-cli 11.16.0 (Mermaid 11.16.1) le 16/12/2026 : A échoue, B et C s'affichent sans erreur.

### A. Erreur de syntaxe

**Code initial :**

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

**Diagnostic :** la forme de décision ouverte par `{` à la ligne 2 n'est jamais fermée : l'accolade fermante `}` manque après `"Dates valides ?"`. Le moteur continue à lire la ligne 3 comme si elle faisait partie du libellé et s'arrête sur le `|` ; message obtenu : `Parse error on line 3 ... Expecting 'DIAMOND_STOP' ... got 'PIPE'`. L'erreur est signalée ligne 3, mais sa cause est ligne 2.

**Correction :**

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

**Justification :** on ajoute uniquement le délimiteur manquant. On n'ajoute pas de branche « Non » ni de nouveau contrôle : ce serait modifier le modèle pour réparer une simple faute de frappe. Ce fragment reste incomplet sur le plan métier (sortie Non absente) ; le parcours complet est dans [01-parcours.md](01-parcours.md).

### B. Erreur métier malgré un rendu possible

**Code initial :**

```text
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Diagnostic :** la syntaxe est valide et le diagramme s'affiche, mais la transition `EN_ATTENTE --> CONFIRMEE: paiement refuse` contredit deux règles. R04 : seule une réponse **acceptée** fait passer à `CONFIRMEE`. R05 : une réponse **refusée** fait passer à `REFUSEE` **et libère les dates**. En l'état, un client dont le paiement est refusé obtiendrait une réservation confirmée et des dates bloquées.

**Correction (fragment) :**

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    EN_ATTENTE --> REFUSEE: paiement refuse / liberer les dates
    CONFIRMEE --> TERMINEE: fin du sejour
    REFUSEE --> [*]
    TERMINEE --> [*]
```

**Justification :** on remplace l'événement de la transition vers `CONFIRMEE` par « paiement accepté » et on ajoute la vraie conséquence d'un refus. Ce fragment **ne couvre pas tout le cycle de vie** : il manque l'abandon (`ANNULEE`, R06) et l'expiration (`EXPIREE`, R07). Le cycle complet est dans [03-etats.md](03-etats.md).

### C. Multiplicité incorrecte

**Code initial :**

```text
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

**Lecture en phrases :** côté `Reservation`, « un client effectue **exactement une** réservation » ; côté `Client`, « une réservation est effectuée par **zéro à plusieurs** clients ». Les deux phrases sont fausses selon R09 : un client peut avoir zéro à plusieurs réservations, et une réservation appartient à exactement un client. Les multiplicités ont été inversées.

**Correction :**

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

**Justification :** relue, la correction donne « un client effectue zéro à plusieurs réservations » et « une réservation est effectuée par exactement un client », conformément à R09. Une multiplicité se lit à l'extrémité opposée à l'objet dont on parle. Le modèle complet est dans [04-classes.md](04-classes.md).

## Scénarios de vérification

> **Ces scénarios sont une préparation aux tests** dérivée des diagrammes. **Aucun site web n'a été exécuté** et aucun de ces cas n'a été joué : ce sont des spécifications de cas à vérifier, pas des résultats. Données fictives ; « L1 » et « L2 » sont deux logements fictifs ; les durées sont simulées.

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | L1 libre. Demande L1, arrivée 15/03/2027, départ 10/03/2027 (départ avant l'arrivée). | Message demandant de corriger les dates ; la saisie reste modifiable ; **aucune** réservation enregistrée pour L1 ; **aucun** appel à `creerSiDisponible` ni au prestataire. | Parcours, Séquence (alt « dates invalides ») |
| T02 | R01 (cas limite) | L1 libre. Arrivée 10/03/2027, départ 10/03/2027 (même jour). | Même résultat que T01 : le départ doit être **strictement** postérieur ; aucune réservation, aucun paiement. | Parcours, Séquence |
| T03 | R02 | L2 a une réservation `CONFIRMEE` du 10/03 au 15/03/2027. Nouvelle demande L2, 12/03 → 14/03/2027. | Message « logement indisponible » ; aucune nouvelle réservation ; aucun appel au prestataire ; la réservation existante reste inchangée. | Parcours, Séquence (alt « indisponible ») |
| T04 | R03 | L1 libre. Demande L1, 10/03 → 15/03/2027. | Une réservation `EN_ATTENTE` existe avec un identifiant, les dates et le montant en centimes ; **aucun paiement** n'existe encore ; une seconde demande L1 12/03 → 13/03/2027 est alors refusée comme indisponible. | Parcours, Séquence, États |
| T05 | R04 | Réservation `EN_ATTENTE` issue de T04. Réponse du prestataire : acceptée. | Statut `CONFIRMEE` enregistré ; un paiement `ACCEPTE` du même montant enregistré et lié ; la page de confirmation n'est affichée **qu'après** l'enregistrement ; dates toujours bloquées. | Parcours, Séquence, États, Classes |
| T06 | R05 | Réservation `EN_ATTENTE`. Réponse du prestataire : refusée. | Statut `REFUSEE` enregistré ; paiement `REFUSE` enregistré ; message de refus, **pas** de page de confirmation ; une nouvelle demande sur les mêmes dates est acceptée (dates libérées). | Parcours, Séquence, États |
| T07 | R05, R04, R09 | Réservation `REFUSEE` (T06). Le client réessaie : nouvelle demande sur les mêmes dates puis paiement accepté. | Une **nouvelle** réservation (identifiant différent) passe `EN_ATTENTE` puis `CONFIRMEE` ; l'ancienne reste `REFUSEE` avec son unique paiement ; aucune seconde tentative n'est rattachée à l'ancienne. | États, Classes |
| T08 | R06 | Réservation `EN_ATTENTE`. Événement : le client abandonne. | Statut `ANNULEE` ; dates libérées (nouvelle demande acceptée) ; aucun paiement créé. | États, Classes (`annuler()`) |
| T09 | R07 | Réservation `EN_ATTENTE` créée à t0. Horloge simulée avancée à t0 + 15 min, sans paiement ni abandon. | Statut `EXPIREE` ; dates libérées ; aucun paiement créé. | États, Classes (`expirer()`) |
| T10 | R07 (cas limite) | Réservation `EN_ATTENTE` créée à t0. Horloge simulée à t0 + 14 min. | `expirer()` refusée ; statut toujours `EN_ATTENTE` ; dates toujours bloquées. | Classes (précondition) |
| T11 | R08 | Réservation `CONFIRMEE` du 10/03 au 15/03/2027. Date courante simulée : 15/03/2027 (fin du séjour). | Statut `TERMINEE` ; la réservation et son paiement restent consultables (pas d'effacement). | États, Classes (`terminer()`) |
| T12 | R08 (transition interdite) | Réservation `REFUSEE`. Événement : tentative de `confirmer()` (par exemple une réponse « acceptée » rejouée). | Opération refusée ; statut **reste** `REFUSEE` ; aucune page de confirmation. | États (transition absente), Classes (précondition) |
| T13 | R06, R08 (transition interdite) | Réservation `CONFIRMEE`. Événement : abandon demandé par le client. | Opération refusée (hors périmètre) ; statut reste `CONFIRMEE` ; dates toujours bloquées. | États, Classes |
| T14 | R09, R04 | Réservation `CONFIRMEE` avec un paiement `ACCEPTE`. Tentative de créer un second paiement pour elle. | Création refusée ; la réservation a toujours exactement un paiement. | Classes (`0..1`) |
| T15 | R10 | Parcours complet T04 → T05, en observant les échanges réseau du navigateur. | Le navigateur ne contacte que l'API ; aucune requête du navigateur vers le stockage ou le prestataire. | Séquence |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | [Parcours](01-parcours.md) : décision « Départ strictement postérieur ? » avec retour à la saisie. [Séquence](02-sequence.md) : contrôle par l'API, alt « dates invalides » sans stockage ni paiement. Absent des états : aucune réservation n'existe. | T01, T02 |
| R02 | Parcours : sortie Non de « Logement disponible ? ». Séquence : alt « logement indisponible » sans paiement. | T03 |
| R03 | Parcours : cadre `creerSiDisponible` contenant contrôle et création. Séquence : message unique `creerSiDisponible` et note d'atomicité. [États](03-etats.md) : `[*] → EN_ATTENTE` avec blocage. **Limite :** le diagramme ne prouve pas l'atomicité d'une vraie base. | T04 |
| R04 | Parcours : branche Acceptée → `CONFIRMEE` → confirmation. Séquence : persistance puis réponse. États : `EN_ATTENTE → CONFIRMEE`. [Classes](04-classes.md) : précondition de `confirmer()`, `0..1` paiement. | T05, T12, T14 |
| R05 | Parcours : branche Refusée avec libération. Séquence : enregistrement `REFUSEE` + libération avant réponse. États : `EN_ATTENTE → REFUSEE` / libérer ; réponse « réessayer ». | T06, T07 |
| R06 | États : `EN_ATTENTE → ANNULEE` / libérer. Classes : `annuler()`. **Hors** parcours et séquence (limite indiquée). | T08, T13 |
| R07 | États : `EN_ATTENTE → EXPIREE` / libérer. Classes : `expirer()` et attribut `creeLe`. **Hors** parcours et séquence ; délai simulé. | T09, T10 |
| R08 | États : `CONFIRMEE → TERMINEE`, quatre états terminaux sans sortie, liste des transitions interdites. Classes : `terminer()`. | T11, T12, T13 |
| R09 | Classes : trois associations et multiplicités (1 / 0..*, 0..* / 1, 1 / 0..1). Séquence : une seule demande de paiement par réservation. Extrait C corrigé. | T07, T14 |
| R10 | Séquence : cinq participants, responsabilités, aucune flèche navigateur → stockage ou prestataire. Absent des classes (choix volontaire : vue métier). | T15 |

**Cohérence entre vues (relecture croisée) :**

- Les six statuts sont écrits de la même façon dans le parcours, la séquence, les états et l'énumération `StatutReservation`.
- Les cinq méthodes de `Reservation` correspondent aux cinq transitions sortant de `EN_ATTENTE` ou `CONFIRMEE`, et leurs préconditions reprennent l'état source du diagramme d'états.
- La libération des dates apparaît aux mêmes endroits : refus (parcours, séquence, états), abandon et expiration (états, tableau de blocage).
- Le paiement n'est jamais demandé avant la création `EN_ATTENTE`, dans le parcours comme dans la séquence.

## Revue

**Relecteur :** **auto-revue**. Aucun autre étudiant n'a pu relire ce travail ; conformément au sujet, la revue ci-dessous est donc une auto-revue.

| # | Emplacement | Observation | Raison | Proposition | Décision | Nouvelle vérification |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `01-parcours.md`, décision « Logement disponible ? » | Une décision « disponible ? » suivie d'un nœud « Créer la réservation » se lit naturellement comme deux étapes indépendantes. Ambiguïté réelle : un lecteur peut comprendre « vérifier, puis créer plus tard », ce qui laisserait deux clients obtenir les mêmes dates. | Contradiction possible avec R03 (contrôle final et création forment une seule opération). | Regrouper les deux nœuds dans un `subgraph` nommé « Opération métier unique : creerSiDisponible ». | **Retenue** : la correction lève l'ambiguïté sans changer le chemin et reprend le nom de l'opération utilisé dans la séquence. | Le cadre figure dans la version livrée ; rendu relu ; les quatre chemins de l'autocontrôle restent identiques. |
| 2 | `03-etats.md` et `04-classes.md`, expiration | « Au bout de 15 minutes » : à partir de quoi ? Création de la réservation, ou dernière action du client ? | Le contrat ne le précise pas ; deux testeurs pourraient écrire des cas différents. | Mesurer le délai depuis la création (attribut `creeLe`) et l'écrire comme hypothèse. | **Retenue** comme hypothèse explicite, à faire valider par l'enseignant ou le « métier ». | T09 et T10 utilisent cette référence. |
| 3 | `01-parcours.md` | Ajouter l'abandon et l'expiration au flowchart pour qu'il soit « complet ». | Un lecteur du seul parcours ne voit pas ces issues. | Deux branches supplémentaires depuis « Demander le paiement ». | **Non retenue** : le sujet limite le parcours au cas interactif avec réponse immédiate ; ajouter des événements asynchrones dans un flowchart le rendrait trompeur. La limite est écrite dans le périmètre, avec un lien vers les états. | Mention de périmètre relue. |

## Aides utilisées

- Documentation officielle Mermaid (flowchart, sequenceDiagram, stateDiagram, classDiagram) et documentation GitHub sur les diagrammes.
- Outil de rendu local : mermaid-cli 11.16.0 (Mermaid 11.16.1), utilisé pour vérifier que chaque diagramme s'affiche et pour constater l'erreur de l'extrait A.
- **IA :** une première version de cette documentation a été rédigée avec l'assistant Claude (Anthropic). Aide reçue : proposition des diagrammes, des tableaux, des scénarios et de la revue. Validations faites : rendu de chaque bloc Mermaid, relecture de chaque règle R01–R10 contre les quatre vues, vérification que les numéros de messages cités correspondent au rendu de la séquence. Décisions et corrections de l'auteur : retrait des prolongements facultatifs, indication du nom de l'auteur, publication sur GitHub et vérification du rendu des diagrammes sur la plateforme le 16/12/2026.
