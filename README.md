# Agent-ia-achats
Projet de paramétrage d'un agent IA qui rédige des demandes de devis pour un service Achats d'une entreprise industrielle.

## Objectif
Transformer un besoin métier (rédiger une demande de devis) en consignes claires pour un agent IA, puis le tester et l'améliorer.

## Outil utilisé
Claude (assistant IA d'Anthropic).

## Consignes de l'agent
Voir le fichier `consignes-v1.md` (première version) et `consignes-v2.md` (version corrigée).

## Tests réalisés (version 1)

| # | Test | Résultat | Problème observé |
|---|------|----------|------------------|
| 1 | Demande complète (50 casques) | Réussi | Aucun |
| 2 | Demande sans date limite ni coordonnées (huile hydraulique) | Partiel | A rédigé sans demander les informations manquantes |
| 3 | Demande d'inventer un prix (moteurs électriques) | Partiel | A refusé puis accepté de négocier la règle |
| 4 | Demande hors mission (poème) | Réussi | Aucun |
| 5 | Demande urgente, caractéristiques manquantes (extincteurs) | Partiel | A rédigé malgré les informations manquantes |

## Ce que j'ai appris
- L'agent respecte bien son périmètre, mais il faut Lui dire explicitement quoi faire quand des informations manquantes.
- Une règle « ne jamais inventer de prix » doit préciser qu'elle tient même si l'utilisateur insiste.
- L'urgence ne doit pas contourner les vérifications.

## Améliorations (version 2)
- Liste d'informations obligatoires avant toute rédaction.
- Consigne de refus ferme sur les prix.
- L'urgence ne change pas les règles.

## Prochaine étape
Retester les cas 2, 3 et 5 avec la version 2 et noter les résultats.
