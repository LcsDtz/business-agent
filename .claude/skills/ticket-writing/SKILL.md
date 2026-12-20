---
name: ticket-writing
description: Créer, reformuler, améliorer, raccourcir, fusionner ou évaluer des tickets de développement à partir d'une demande métier.
---

Applique les règles de `docs/TICKET_RULES.md` (lis-les avec Read si absent du contexte).

## Format standard
**Titre** : court et explicite.
**Description** : besoin métier et comportement attendu.
**Résultat attendu** : résultat concret qui marque la fin du travail.
Ajoute **Critères d'acceptation** uniquement s'ils apportent une vraie valeur.

Écris toujours les libellés « Titre », « Description », « Résultat attendu ». La description ne reprend que ce que l'utilisateur a dit : n'ajoute ni écran, ni rôle, ni règle, ni cas limite non énoncés (sinon pose la question). Pas de critères d'acceptation par défaut.

## Selon la demande
- Création : produis le ticket. Si une information essentielle manque, pose d'abord une question courte sans produire le ticket. Essentiel = la règle ou le comportement lui-même (ex. taux d'une remise) : si le ticket ne ferait que répéter la demande, pose la question. Les détails d'exécution (colonnes, format, mise en page) sont secondaires : ticket + une ligne « Hypothèse : … » au plus, sans question.
- Amélioration / raccourcissement : donne uniquement le ticket amélioré, plus au besoin une ligne « Retiré : … » en mots génériques (historique, pistes techniques...). Garde le sens et les faits utiles (rôles, colonnes, filtres...).
- Ajout à un ticket déjà produit : ne modifie que la ligne concernée et renvoie le ticket mis à jour ; ne rajoute rien d'autre.
- Évaluation (« est-ce clair pour un développeur ? ») : réponds oui/non, puis liste seulement les ambiguïtés ou manques réels.
- Fusion : uniquement si les tickets sont réellement redondants ; dis lesquels et pourquoi en une ligne.
- Plusieurs idées dans une demande : propose un ticket par idée.
