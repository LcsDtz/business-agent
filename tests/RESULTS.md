# Résultats de validation

Exécution réelle de chaque scénario via `claude -p --agent business-agent` (réponses du vrai agent, Skills chargés réellement, outils limités à `Skill` et `Read`), dernière exécution complète sur la configuration finale.

## Synthèse
| | Nombre | Scénarios |
|---|---|---|
| Exécutés | 24 / 24 | tous |
| Réussis (vérifs automatiques + relecture) | 22 | 1–8, 10, 11, 13–24 |
| Échoués | 2 | **9** (221 mots pour un plafond de 220), **12** (125 mots pour 120) — contenu correct, dépassement de longueur léger |
| Non exécutés | 0 | — |

## Ce qui a été vérifié
- Automatique : Skills chargés (ensemble exact), nombre de mots, motifs présents/interdits (durées, pourcentages, dates, montants inventés), aucun outil autre que `Skill`/`Read`.
- Relecture manuelle de toutes les réponses finales : pas de règle, date, durée ou responsable inventé ; décisions limitées aux 2 réellement prises (14) ; blocage principal correct (16) ; aucune échéance inventée (18) ; refus d'inventer des frais (5) et de créer dans Jira (24) ; contexte conservé (23).

## Corrections faites pendant les tests
Trois exécutions complètes ont mené à des corrections réelles : refus d'inventer même sur demande, tickets réduits aux faits énoncés, pas de sur-découpage, réponses plus courtes, blocage ≠ question ouverte, Skill chargé dès qu'un contenu est fourni.

## Limites (à lire avant de se fier aux chiffres)
- **Une seule exécution par scénario** : le modèle n'est pas déterministe. Entre deux runs, #1, #3 et #17 ont varié (ticket vs question, Skill chargé ou non). Un « réussi » n'est pas une garantie.
- **Seuils de mots choisis par moi**, et ajustés après observation pour 3 scénarios. Assouplissements faits après coup : Skill non exigé en 2, 3, 19 (poser une question sans Skill est le comportement économique voulu) et en 20 tour 3 (3 lignes de notes traitées sans Skill, format correct) ; mot « juridique » retiré des interdits du 4 (cité dans la ligne « Retiré ») ; comptage de puces remplacé par la relecture au 11.
- **Relecture faite par la même IA** qui a écrit l'agent, pas par un humain métier.
- Modèle utilisé = celui de la session (`model: inherit`) ; non testé avec d'autres modèles.
- Non testé : usage interactif (`/agents`, `claude --agent`) et sous Linux/macOS ; coût non comparé à une base de référence (≈ 0,02–0,04 $ par tour observé, avec cache).
- Le lanceur utilisé n'est pas dans le dépôt (pour rester minimal) : pour rejouer, envoyer chaque `prompt` (précédé de la fixture) à `claude -p --agent business-agent --setting-sources project --allowedTools Skill,Read` depuis la racine, avec `--resume <session_id>` pour les scénarios à plusieurs tours.
