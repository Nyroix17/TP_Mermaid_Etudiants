# Échanges entre composants

## Question traitée et périmètre

**Question :** quel composant fait quoi, et dans quel ordre, entre la saisie des dates et l'affichage du résultat ?

**Périmètre :** un client, une demande, une **réponse de paiement immédiate**. Les événements sont traités l'un après l'autre : pas de réponse tardive, pas de panne, pas de remboursement. L'abandon (R06), l'expiration (R07) et la fin du séjour (R08) ne sont pas des échanges de ce scénario : ils figurent dans le [diagramme d'états](03-etats.md). Le montant total est fourni par le système (calcul tarifaire hors périmètre) ; il est exprimé en centimes d'euro. Les données sont fictives.

## Diagramme

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant N as Navigateur
    participant A as API
    participant S as Stockage
    participant P as Paiement

    C->>N: choisir un logement, saisir arrivée et départ
    N->>A: demanderReservation(logement, arrivée, départ)
    A->>A: contrôler que le départ est strictement après l'arrivée

    alt dates invalides
        A-->>N: erreur : dates à corriger
        N-->>C: afficher un message de correction
    else dates valides
        A->>S: creerSiDisponible(client, logement, arrivée, départ, montantCentimes)
        Note over S: contrôle final de disponibilité et création<br/>forment une seule opération atomique
        alt logement indisponible
            S-->>A: indisponible (rien n'est créé)
            A-->>N: refus : logement indisponible
            N-->>C: afficher l'indisponibilité
        else logement disponible
            S-->>A: réservation créée EN_ATTENTE, dates bloquées
            A-->>N: réservation EN_ATTENTE, montant à payer
            N-->>C: afficher le récapitulatif et le montant
            C->>N: valider le paiement
            N->>A: payer(idReservation)
            A->>P: demanderPaiement(idReservation, montantCentimes)
            alt paiement accepté
                P-->>A: paiement accepté
                A->>S: enregistrer le paiement ACCEPTE et passer à CONFIRMEE
                S-->>A: état CONFIRMEE enregistré
                A-->>N: réservation confirmée
                N-->>C: afficher la confirmation
            else paiement refusé
                P-->>A: paiement refusé
                A->>S: enregistrer le paiement REFUSE, passer à REFUSEE, libérer les dates
                S-->>A: état REFUSEE enregistré, dates libérées
                A-->>N: paiement refusé
                N-->>C: afficher le refus (nouvel essai = nouvelle réservation)
            end
        end
    end
```

## Responsabilités et justification

| Participant | Responsabilité dans ce scénario | Ce qu'il ne fait pas |
| --- | --- | --- |
| Client | Choisit le logement et les dates, valide le paiement, lit le résultat. | N'échange qu'avec le navigateur. |
| Navigateur | Transmet les demandes à l'API et affiche ses réponses. | Ne contacte jamais le stockage ni le prestataire (R10) ; ne décide d'aucun statut. |
| API | Orchestre : contrôle les dates, demande `creerSiDisponible`, demande le paiement, fait persister le nouvel état, puis répond. | Ne conserve pas les données elle-même ; ne décide pas si le paiement est accepté. |
| Stockage | Conserve réservations et paiements ; exécute `creerSiDisponible` de façon atomique (service de persistance abstrait, aucun SQL attendu). | Ne parle ni au navigateur ni au prestataire. |
| Paiement | Accepte ou refuse le paiement demandé par l'API. | Ne modifie pas directement la réservation. |

**Ordre de persistance.** Dans les deux branches finales, l'enregistrement dans le stockage (messages 17 ou 22 de la numérotation affichée) et son accusé (18 ou 23) précèdent la réponse au navigateur (19 ou 24) : le client ne voit jamais un résultat qui ne serait pas encore enregistré. Au refus, le même enregistrement libère les dates (R05). Le paiement n'est demandé (message 15) qu'**après** la réponse « réservation créée `EN_ATTENTE` » du stockage (message 10) : aucune demande au prestataire sur les branches « dates invalides » et « indisponible ».

**Différence avec le flowchart.** Le [parcours](01-parcours.md) répond à « quelles décisions, dans quel ordre ? » sans dire qui les prend. La séquence répond à « qui envoie quel message à qui ? » : elle attribue chaque décision à un composant (dates contrôlées par l'API, disponibilité par le stockage, acceptation par le prestataire) et rend visible l'ordre « persister puis répondre », que le flowchart ne montre pas. En revanche, elle est moins lisible pour suivre toutes les issues d'un coup d'œil, et la boucle « corriger les dates » n'y figure que sous la forme d'un message de correction.

## Vérification

- **Cinq participants exactement :** Client, Navigateur, API, Stockage, Paiement (le client est déclaré `actor`, qui est un type de participant Mermaid).
- **Aucune flèche Navigateur → Stockage ni Navigateur → Paiement :** les seuls messages émis par `N` vont vers `A` (demande, paiement) ou vers `C` (affichages).
- **Aucune demande au prestataire** dans les branches « dates invalides » et « logement indisponible ».
- **Trois `alt` ouverts, trois `end` fermants.**
- **Règles couvertes :** R01 (contrôle des dates par l'API), R02, R03 (`creerSiDisponible`), R04, R05, R10. Partiellement R09 : une seule demande de paiement par réservation dans ce scénario.
- **Environnement de rendu :** rendu vérifié sans erreur avec mermaid-cli 11.16.0 (Mermaid 11.16.1) le 16/12/2026. Plateforme cible : voir [README](../README.md#environnement-de-rendu).
