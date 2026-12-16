# Parcours de réservation

## Question traitée et périmètre

**Question :** quelles décisions séparent la saisie d'une demande de sa confirmation, et quelles issues négatives existent ?

**Périmètre :** cette vue décrit uniquement le **parcours interactif** d'un client, avec une **réponse immédiate** du paiement (acceptée ou refusée). L'**abandon** (R06), l'**expiration** au bout de 15 minutes (R07) et la **fin du séjour** (R08) ne sont pas représentés ici : ils sont traités dans le [diagramme d'états](03-etats.md). Les composants techniques (API, stockage, prestataire) sont détaillés dans la [séquence](02-sequence.md).

## Diagramme

```mermaid
flowchart TD
    D(["Début : le client consulte un logement"]) --> S["Choisir le logement<br/>et saisir arrivée et départ"]
    S --> V{"Départ strictement<br/>postérieur à l'arrivée ?"}
    V -->|Non| E["Afficher un message demandant<br/>de corriger les dates<br/>(aucune réservation, aucun paiement)"]
    E -->|Le client corrige ses dates| S

    V -->|Oui| C
    subgraph OP["Opération métier unique : creerSiDisponible"]
        C{"Logement disponible<br/>sur ces dates ?"}
        R["Créer la réservation EN_ATTENTE<br/>et bloquer provisoirement les dates"]
        C -->|Oui| R
    end

    C -->|Non| I["Refuser la demande : logement indisponible<br/>(aucune réservation, aucun paiement)"]
    I --> FI(["Fin : demande refusée"])

    R --> P["Demander le paiement<br/>du montant total (centimes, euros)"]
    P --> Q{"Réponse du paiement ?"}

    Q -->|Acceptée| OK["Passer la réservation<br/>de EN_ATTENTE à CONFIRMEE"]
    OK --> AC["Afficher la confirmation"]
    AC --> FC(["Fin : réservation confirmée"])

    Q -->|Refusée| KO["Passer la réservation<br/>de EN_ATTENTE à REFUSEE<br/>et libérer les dates"]
    KO --> AR["Afficher le refus du paiement<br/>(un nouvel essai exige<br/>une nouvelle réservation)"]
    AR --> FR(["Fin : réservation refusée"])
```

## Lecture et justification

1. Le seul chemin vers « Afficher la confirmation » passe par la sortie **Acceptée** de la décision de paiement.
2. Le paiement n'est demandé qu'**après** la création `EN_ATTENTE`, donc après les deux contrôles (dates, disponibilité).
3. Création `EN_ATTENTE` et passage à `CONFIRMEE` sont deux nœuds distincts, séparés par le paiement.
4. Dates invalides et logement indisponible se terminent sans réservation ni paiement.
5. Le cadre `creerSiDisponible` montre que contrôle final et création forment une seule opération (R03).
6. Le refus mène à `REFUSEE` avec libération des dates, sans arc vers la confirmation.
7. Règles couvertes : R01, R02, R03, R04, R05. Abandon et expiration sont hors de cette vue.

| Décision | Sorties légendées |
| --- | --- |
| Départ strictement postérieur à l'arrivée ? | Oui / Non |
| Logement disponible sur ces dates ? | Oui / Non |
| Réponse du paiement ? | Acceptée / Refusée |

## Vérification

**Chemins relus (autocontrôle des quatre clients) :**

| Client | Chemin suivi | Arrivée |
| --- | --- | --- |
| Dates invalides (10/03/2027 → 10/03/2027) | Début → Saisir → décision dates **Non** → message de correction → retour à la saisie | Aucune réservation, aucun paiement ; le client peut corriger |
| Dates indisponibles | Saisir → dates **Oui** → disponible **Non** → refus | Fin : demande refusée, aucun paiement |
| Paiement accepté (10/03/2027 → 15/03/2027) | Saisir → **Oui** → **Oui** → création `EN_ATTENTE` → paiement **Acceptée** → `CONFIRMEE` → confirmation | Fin : réservation confirmée |
| Paiement refusé | Saisir → **Oui** → **Oui** → création `EN_ATTENTE` → paiement **Refusée** → `REFUSEE` + libération | Fin : réservation refusée |

**Peut-on atteindre « confirmation » depuis un refus ?** Non : les nœuds de la branche Refusée (`KO`, `AR`, `FR`) n'ont aucun arc vers `OK` ou `AC`, et la branche « indisponible » mène directement à `FI`. Aucune correction n'a été nécessaire sur ce point.

**Règles couvertes :** R01, R02, R03, R04, R05. **Hors de cette vue :** R06, R07, R08 (voir [états](03-etats.md)), R09 (voir [classes](04-classes.md)), R10 (voir [séquence](02-sequence.md)).

**Environnement de rendu :** rendu vérifié sans erreur avec mermaid-cli 11.16.0 (moteur Mermaid 11.16.1) le 16/12/2026. Rendu sur la plateforme cible (GitHub/GitLab) : voir [README](../README.md#environnement-de-rendu).
