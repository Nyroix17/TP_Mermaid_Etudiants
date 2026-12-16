# Cycle de vie d'une réservation

## Objet suivi et périmètre

**Objet suivi :** **une seule réservation**, depuis sa création par `creerSiDisponible` jusqu'à l'une de ses fins possibles.

**Périmètre :** le cycle commence quand la réservation existe, c'est-à-dire après des dates valides et un logement disponible. La saisie et le contrôle des dates appartiennent au [parcours](01-parcours.md), pas à la vie de la réservation. Contrairement au parcours et à la séquence, cette vue couvre aussi l'**abandon** (R06), l'**expiration** (R07) et la **fin du séjour** (R08). Le délai de 15 minutes est simulé ; aucun minuteur n'est programmé. Les événements sont traités l'un après l'autre (pas de réponse tardive de paiement, voir le prolongement [P3](08-paiement-tardif.md)).

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: creerSiDisponible réussi / bloquer les dates

    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé / libérer les dates
    EN_ATTENTE --> ANNULEE: abandon par le client / libérer les dates
    EN_ATTENTE --> EXPIREE: 15 min sans issue / libérer les dates

    CONFIRMEE --> TERMINEE: fin du séjour

    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

Notation : `événement / effet`. Les six états imposés par R03 à R08 sont `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`. Les quatre issues terminales sont `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` ; aucune n'a de transition sortante vers un autre état (R08). `CONFIRMEE` n'est pas terminal : il ne sort que vers `TERMINEE` (l'annulation d'une réservation confirmée est hors périmètre, R06).

**Transitions interdites (absentes du diagramme, donc refusées) :** par exemple `REFUSEE → CONFIRMEE`, `EXPIREE → CONFIRMEE`, `CONFIRMEE → ANNULEE`, `EN_ATTENTE → TERMINEE`, ou un second paiement sur une réservation déjà sortie de `EN_ATTENTE`.

## Blocage et libération des dates

| État | Dates du logement pour cette réservation | Événement qui y conduit | Remarque |
| --- | --- | --- | --- |
| `EN_ATTENTE` | **Bloquées provisoirement** | Création par `creerSiDisponible` | Une autre demande sur des dates qui se chevauchent est refusée (R02). |
| `CONFIRMEE` | **Bloquées** (restent occupées) | Paiement accepté | Le blocage n'est pas relâché à la confirmation. |
| `REFUSEE` | **Libérées** | Paiement refusé | Libération au moment de la transition (R05). |
| `ANNULEE` | **Libérées** | Abandon par le client | Libération au moment de la transition (R06). |
| `EXPIREE` | **Libérées** | 15 minutes sans issue | Libération au moment de la transition (R07). |
| `TERMINEE` | **Non libérées par le modèle** | Fin du séjour | La période est écoulée ; le contrat ne prévoit aucune libération à cette transition. |

Un **état final ne signifie pas que les données sont effacées** : la réservation et son éventuel paiement restent enregistrés avec leur statut. « Libérer les dates » signifie seulement que ces dates redeviennent réservables pour une **nouvelle** réservation.

## Réponses aux questions

**Pourquoi « Vérifier les dates » n'est-il pas un état de réservation ?** C'est une **activité** du parcours, exécutée avant que la réservation existe. Un état décrit une situation durable d'un objet qui existe déjà et attend un événement. Or, si les dates sont invalides, aucune réservation n'est créée (R01) : il n'y a aucun objet dont on pourrait suivre l'état. Le contrôle est donc représenté dans le [flowchart](01-parcours.md) et la [séquence](02-sequence.md), et le cycle commence à `creerSiDisponible`.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. R01 et R02 disent explicitement qu'**aucune réservation n'est créée** pour des dates invalides ou un logement indisponible. `REFUSEE` signifie précisément « une réservation a existé en `EN_ATTENTE`, a bloqué des dates, puis le paiement a été refusé » (R05). Confondre les deux fausserait les statistiques et ferait croire que des dates ont été bloquées.

**Que se passe-t-il si le client veut réessayer après un refus ?** La réservation refusée reste `REFUSEE` : aucun retour vers `EN_ATTENTE` n'existe, et une réservation n'a qu'une tentative de paiement au maximum (R04, R09). Le client doit refaire une demande, qui repasse par le contrôle des dates et par `creerSiDisponible` ; si les dates sont toujours libres, une **nouvelle** réservation `EN_ATTENTE` est créée, avec un nouvel identifiant et sa propre tentative de paiement (R05).

## Vérification

- Six états présents ; départ `[*] → EN_ATTENTE` à la création ; chaque transition porte un événement nommé.
- Quatre fins `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE` reliées à `[*]`, et `CONFIRMEE → TERMINEE` présent.
- Seul `EN_ATTENTE` a plusieurs sorties ; `CONFIRMEE` n'en a qu'une ; les états terminaux n'en ont aucune vers un autre état.
- **Règles couvertes :** R03, R04, R05, R06, R07, R08.
- **Environnement de rendu :** rendu vérifié sans erreur avec mermaid-cli 11.16.0 (Mermaid 11.16.1) le 16/12/2026. Plateforme cible : voir [README](../README.md#environnement-de-rendu).
