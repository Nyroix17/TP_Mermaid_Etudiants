# Modèle métier

## Question traitée et périmètre

**Question :** quels objets métier existent, quelles informations portent-ils, et comment sont-ils reliés ?

**Périmètre :** uniquement les objets du domaine : `Client`, `Logement`, `Reservation`, `Paiement`, plus deux énumérations qui précisent les valeurs possibles du statut et du résultat. Ce diagramme **ne contient ni l'API, ni le navigateur, ni la base** : ce sont des composants techniques, décrits dans la [séquence](02-sequence.md), à un autre niveau d'abstraction. Ce n'est **pas un schéma relationnel** : pas de clés étrangères ni de tables. Les montants sont des entiers en centimes d'euro ; le calcul tarifaire est hors périmètre. Les attributs `email`, `commune` ou `capacite` sont des exemples fictifs.

## Diagramme

```mermaid
classDiagram
    direction LR

    class Client {
        +String identifiant
        +String nom
        +String email
    }

    class Logement {
        +String identifiant
        +String nom
        +String commune
        +int capacite
    }

    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +StatutReservation statut
        +int montantCentimes
        +DateHeure creeLe
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }

    class Paiement {
        +String identifiant
        +int montantCentimes
        +ResultatPaiement resultat
    }

    class StatutReservation {
        <<enumeration>>
        EN_ATTENTE
        CONFIRMEE
        REFUSEE
        ANNULEE
        EXPIREE
        TERMINEE
    }

    class ResultatPaiement {
        <<enumeration>>
        ACCEPTE
        REFUSE
    }

    Client "1" --> "0..*" Reservation : effectue
    Reservation "0..*" --> "1" Logement : porte sur
    Reservation "1" --> "0..1" Paiement : donne lieu à
```

## Lecture des multiplicités

| Association | Sens 1 | Sens 2 | Règle |
| --- | --- | --- | --- |
| `Client` — `Reservation` (effectue) | Un client effectue **zéro à plusieurs** réservations. | Une réservation est effectuée par **exactement un** client. | R09 |
| `Reservation` — `Logement` (porte sur) | Une réservation porte sur **exactement un** logement. | Un logement fait l'objet de **zéro à plusieurs** réservations. | R09 |
| `Reservation` — `Paiement` (donne lieu à) | Une réservation donne lieu à **zéro ou une** tentative de paiement. | Une tentative de paiement appartient à **exactement une** réservation. | R04, R09 |

Le `0..1` côté `Paiement` couvre une réservation créée mais jamais payée (abandon ou expiration) ; il interdit une seconde tentative sur la même réservation. Les flèches indiquent un sens de navigation conceptuel (la réservation connaît son logement et son paiement) ; elles ne changent pas les multiplicités.

## Préconditions des méthodes

La présence d'une méthode ne signifie pas qu'elle est toujours autorisée. Si la précondition n'est pas remplie, l'opération est **refusée** et le statut reste **inchangé**.

| Méthode | Précondition | Effet si autorisée | Règle | Exemple refusé |
| --- | --- | --- | --- | --- |
| `confirmer()` | `statut == EN_ATTENTE` **et** un paiement associé dont `resultat == ACCEPTE` | `statut = CONFIRMEE` ; les dates restent bloquées | R04 | Confirmer une réservation `REFUSEE` ou `EXPIREE` |
| `refuser()` | `statut == EN_ATTENTE` **et** un paiement associé dont `resultat == REFUSE` | `statut = REFUSEE` ; dates libérées | R05 | Refuser une réservation `CONFIRMEE` |
| `annuler()` | `statut == EN_ATTENTE` **et** demande d'abandon du client propriétaire de la réservation | `statut = ANNULEE` ; dates libérées | R06 | Annuler une réservation `CONFIRMEE` (hors périmètre) |
| `expirer()` | `statut == EN_ATTENTE` **et** au moins 15 minutes écoulées depuis `creeLe` (horloge simulée) sans réponse de paiement ni abandon | `statut = EXPIREE` ; dates libérées | R07 | Expirer une réservation créée il y a 5 minutes |
| `terminer()` | `statut == CONFIRMEE` **et** fin du séjour atteinte (date courante simulée ≥ `dateDepart`) | `statut = TERMINEE` | R08 | Terminer une réservation `EN_ATTENTE` ou `ANNULEE` |

Ces préconditions correspondent une à une aux transitions du [diagramme d'états](03-etats.md) : chaque méthode est un événement, et un état final n'accepte plus aucune méthode.

## Justifications et limites

**Statut de réservation ≠ résultat de paiement.** Le `statut` décrit **où en est la réservation** dans son cycle de vie (six valeurs, dont `ANNULEE`, `EXPIREE` ou `TERMINEE` qui n'ont rien à voir avec un paiement). Le `resultat` décrit **la réponse du prestataire** à une tentative (deux valeurs). Les confondre poserait des problèmes : une réservation `EXPIREE` n'a pas de paiement du tout, une réservation `TERMINEE` a un paiement `ACCEPTE` mais n'est plus « confirmée en attente du séjour », et le résultat d'un paiement ne doit pas changer quand la réservation évolue plus tard. Le paiement est une **cause** possible d'une transition, pas l'état lui-même.

**Pourquoi une association n'est pas automatiquement une composition.** Une composition (losange plein) affirme que la partie n'existe pas sans le tout et **disparaît avec lui**. Rien dans le contrat ne dit qu'une réservation est supprimée avec son client ou son logement : au contraire, un état final ne signifie pas un effacement, et l'historique doit rester consultable. Pour `Paiement`, on pourrait être tenté d'utiliser une composition, puisqu'un paiement appartient à exactement une réservation ; mais appartenir à un seul objet ne suffit pas à imposer un cycle de vie lié. Une trace de paiement a souvent sa propre durée de conservation (comptabilité, litiges). Le contrat ne tranche pas ce point ; on garde donc une **association simple** avec des multiplicités exactes, qui dit seulement ce que R09 exige.

**Limites.** Pas de méthodes techniques (persistance, appels réseau) ; pas de gestion des fuseaux horaires ; `creeLe` est ajouté pour rendre la précondition d'expiration vérifiable, c'est une hypothèse de modélisation. Le blocage des dates n'est pas un objet distinct : il découle du statut d'une réservation (`EN_ATTENTE` ou `CONFIRMEE`) sur un logement et une période.

## Vérification

- Quatre classes métier, au moins deux attributs chacune ; `Reservation` a identifiant, dates, statut et montant en centimes ; `Paiement` a identifiant, montant en centimes et résultat.
- Cinq méthodes métier sur `Reservation`.
- Trois associations conformes à R09, relues dans les deux sens.
- **Règles couvertes :** R09 en totalité ; R04 à R08 via les préconditions.
- **Environnement de rendu :** rendu vérifié sans erreur avec mermaid-cli 11.16.0 (Mermaid 11.16.1) le 16/12/2026. Plateforme cible : voir [README](../README.md#environnement-de-rendu).
