# Business Agent

> 🎯 **Pourquoi cet agent ?** Les demandes métier arrivent souvent incomplètes et coûtent des allers-retours aux développeurs. Cet agent les transforme en tickets clairs et signale ce qui manque.
>
> Présenté sur mon [portfolio](https://lucas-dentz-portfolio.vercel.app).

Assistant métier **conversationnel** pour Claude Code : il transforme des demandes métier en tickets clairs, découpe et priorise des projets, et rédige des comptes rendus. Il fait le lien entre le métier et les développeurs.

Il n'a aucune intégration (Jira, GitLab, GitHub, Trello…) : tout est produit dans la conversation, à vous de copier le résultat dans vos outils.

## Problème résolu
Une demande métier arrive en une phrase, sans contexte ni critère d'acceptation : le développeur doit deviner, et le ticket revient avec des questions. L'agent structure la demande, signale ce qui manque au lieu de l'inventer, et garde les réponses courtes.

## Architecture
```
.claude/
├── agents/business-agent.md        # routage, principes, périmètre (tools : Skill, Read)
└── skills/
    ├── ticket-writing/SKILL.md
    ├── project-planning/SKILL.md
    └── reporting/SKILL.md
docs/TICKET_RULES.md                # règles de rédaction des tickets, lues par ticket-writing
tests/                              # 24 scénarios, fixtures, résultats
```
L'agent route la demande vers un seul Skill à la fois, uniquement si un contenu ou un livrable est à produire ; une question simple reçoit une réponse directe.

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

## Sécurité et permissions
- Outils déclarés dans l'en-tête de l'agent : `Skill` et `Read` uniquement. Il n'écrit aucun fichier, n'exécute aucune commande et n'appelle aucun service externe.
- Aucun secret, aucune configuration ni donnée réelle dans ce dépôt : les fichiers de `tests/fixtures/` sont des textes fictifs.
- L'agent ne reçoit que ce que vous lui donnez dans la conversation.

## Tests
`tests/scenarios.json` décrit 24 scénarios (vérifications automatiques + point de relecture) avec leurs `tests/fixtures/`. Ils s'exécutent en rejouant chaque prompt via `claude -p --agent business-agent` depuis la racine du projet ; voir `tests/RESULTS.md` pour le dernier résultat et ses limites.

Dernier résultat enregistré : 24 scénarios exécutés, 22 réussis, 2 échoués (dépassement léger d'un plafond de mots, contenu correct).

## Limites connues
- Une seule exécution par scénario : le modèle n'est pas déterministe, un « réussi » n'est pas une garantie.
- Les seuils de mots ont été choisis puis ajustés après observation ; la relecture a été faite par la même IA qui a écrit l'agent, pas par un humain métier.
- Usage interactif et systèmes Linux/macOS non testés. Le lanceur de test n'est pas dans le dépôt (commande décrite dans `tests/RESULTS.md`).
- Aucune intégration Jira, GitLab, GitHub ou Trello : le résultat est à copier à la main.
