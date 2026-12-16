# Bibi Séjours — Documentation de réservation

Auteur : Anthony AKKARI — BUT informatique 2, R3.04 Qualité de développement.

## But du dépôt

Documenter, de façon versionnée, le fonctionnement de la réservation du site fictif **Bibi Séjours** (locations saisonnières en Martinique), afin qu'un développeur sache **quand une réservation est réellement confirmée** et qu'un testeur sache **quels cas vérifier**. La documentation est écrite en Markdown avec des diagrammes Mermaid ; elle s'appuie sur le contrat métier R01 à R10 du sujet. Aucun site n'est développé ni exécuté, et aucun paiement réel n'est effectué ; toutes les données sont fictives.

## Navigation

| Fichier | Contenu | Type de diagramme |
| --- | --- | --- |
| [Parcours](docs/01-parcours.md) | Décisions entre la saisie des dates et la confirmation | `flowchart TD` |
| [Séquence](docs/02-sequence.md) | Qui fait quoi : Client, Navigateur, API, Stockage, Paiement | `sequenceDiagram` |
| [États](docs/03-etats.md) | Cycle de vie d'une réservation, blocage et libération des dates | `stateDiagram-v2` |
| [Classes](docs/04-classes.md) | Objets métier, multiplicités, préconditions des méthodes | `classDiagram` |
| [Vérifications et revue](docs/05-verification.md) | Fiche de découverte, débogage, 15 scénarios, matrice R01–R10, revue, aides utilisées | — |

**Ordre de lecture conseillé :** parcours → séquence → états → classes → vérifications.

## Environnement de rendu

- **Rendu local :** mermaid-cli 11.16.0 (moteur Mermaid 11.16.1). Tous les blocs `mermaid` des fichiers ci-dessus ont été rendus sans erreur le 16/12/2026.
- **Édition :** VS Code, aperçu Markdown (`Ctrl+Shift+V`), qui intègre le rendu Mermaid dans ses versions récentes.
- **Plateforme cible :** GitHub. Rendu vérifié le 16/12/2026 sur les pages GitHub des fichiers : les quatre diagrammes principaux (parcours, séquence, états, classes) s'affichent sans erreur, ainsi que les corrections de `05-verification.md`. La version de Mermaid utilisée par GitHub n'est pas affichée ; seule cette vérification sur la plateforme prouve la compatibilité.

## Limites du modèle

- Montants en **centimes d'euro** (entiers) ; le total est fourni par le système, le calcul tarifaire est hors périmètre.
- Les événements sont traités **l'un après l'autre** : pas de réponse tardive de paiement, pas de panne, pas de remboursement, pas de compte utilisateur.
- Le **parcours** et la **séquence** décrivent une réponse de paiement **immédiate** ; l'**abandon**, l'**expiration** (délai de 15 minutes **simulé**) et la **fin du séjour** sont dans le diagramme d'états.
- L'annulation d'une réservation **confirmée** est hors périmètre.
- Le blocage ne concerne que le logement et les dates de la réservation. Le stockage est un service de persistance **abstrait** ; les diagrammes **ne prouvent pas** l'absence de doubles réservations dans une vraie base de données.
- Le diagramme de classes est un **modèle métier**, pas un schéma relationnel.
- Hypothèse ajoutée : le délai d'expiration est compté depuis la création de la réservation (voir la revue).

## État du travail

Les quatre diagrammes principaux, les trois corrections argumentées, 15 scénarios de vérification, la matrice de traçabilité R01–R10 et une auto-revue sont rédigés. Les scénarios sont des **spécifications de tests**, non des résultats de tests exécutés.

Suivi : issue « Documenter le parcours de réservation », branche `docs/mermaid-reservation`, Pull Request vers `main`.
