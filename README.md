# Business Agent

Assistant métier **conversationnel** pour Claude Code : il transforme des demandes métier en tickets clairs, découpe et priorise des projets, et rédige des comptes rendus. Il fait le lien entre le métier et les développeurs.

Il n'a aucune intégration (Jira, GitLab, GitHub, Trello…) : tout est produit dans la conversation, à vous de copier le résultat dans vos outils.

## Installation
Copiez le dossier `.claude/` (et `docs/TICKET_RULES.md`) à la racine du projet où vous voulez l'utiliser, ou lancez Claude Code depuis ce dossier. Rien d'autre à installer.

## Utilisation
```
claude --agent business-agent
```
Ou, dans une session Claude Code : `/agents` puis `business-agent`, ou « utilise l'agent business-agent ». Parlez-lui naturellement, il déduit ce qu'il faut faire.

## Fonctionnalités
- Transformer une demande en ticket, reformuler, raccourcir, fusionner, vérifier qu'un ticket est clair.
- Découper un projet, ordonner, détecter dépendances et blocages, distinguer priorité / complexité.
- Compte rendu de réunion ou d'avancement : décisions, actions, blocages, prochaines étapes.
- Signaler les informations manquantes ou incohérentes, sans rien inventer (règles, délais, estimations, décisions).

## Les trois Skills (chargés à la demande)
| Skill | Rôle |
|---|---|
| `ticket-writing` | Créer, améliorer et évaluer des tickets (règles dans `docs/TICKET_RULES.md`) |
| `project-planning` | Découpage, priorités, dépendances, ordre de réalisation |
| `reporting` | Comptes rendus et analyse d'avancement |

## Exemples
- « Les commerciaux veulent exporter les clients en CSV. Fais-moi un ticket. »
- « Ce ticket est-il assez clair pour un développeur ? »
- « Découpe-moi ce projet et dis-moi quoi faire en premier. »
- « Voici mes notes de réunion, fais-moi un compte rendu. »
- « Où en est le projet selon ces infos ? »

## Tests
`tests/scenarios.json` décrit 24 scénarios (vérifications automatiques + point de relecture) avec leurs `tests/fixtures/`. Ils s'exécutent en rejouant chaque prompt via `claude -p --agent business-agent` depuis la racine du projet ; voir `tests/RESULTS.md` pour le dernier résultat et ses limites.
