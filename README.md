# coach-formation

Un skill pour Claude Code qui joue le rôle de coach de formation personnel.

Il repère les compétences sur lesquelles tu gagnerais à te former, à partir de ce que tu fais réellement avec Claude : les tâches que tu lui délègues, les notions qu'il doit t'expliquer, tes objectifs. Il trouve ensuite une formation vérifiée pour chacune, peut planifier les séances dans ton calendrier, et assure le suivi jusqu'au bout.

## Ce qu'il fait

1. **Bilan.** Il choisit 3 à 5 compétences, pas plus, chacune justifiée par un signal précis observé (« Pourquoi toi : … »). Sans signal, il ne propose pas la compétence.
2. **Formations.** Il propose une formation par compétence, avec un lien vérifié, en cherchant d'abord dans ta langue. Il privilégie les ressources gratuites et reconnues, et donne la durée réaliste et le module par lequel commencer.
3. **Calendrier.** Si un connecteur de calendrier est disponible (Outlook, Google Agenda), il découpe le plan en séances sur le créneau que tu choisis. Chaque séance contient les liens et les étapes.
4. **Suivi.** Il fait des points d'étape réguliers. Quand tu bloques, il adapte : ressource plus simple, objectif réduit ou pause. Il ne te culpabilise jamais.
5. **Validation.** Il te pose un mini-quiz de 3 questions pratiques avant de considérer une compétence comme acquise.

Tout le suivi tient dans un seul fichier local, `~/formation/suivi-formation.md`. Il n'est envoyé nulle part.

## Commandes

| Commande | Effet |
|---|---|
| `/coach-formation bilan` | Premier bilan, ou nouveau bilan complet |
| `/coach-formation point` | Point de suivi sur la formation en cours |
| `/coach-formation ajoute <sujet>` | Ajoute un sujet à ton plan |
| `/coach-formation fini <sujet>` | Mini-quiz de validation |

Il se déclenche aussi tout seul si tu demandes « sur quoi je devrais me former ? » ou « où j'en suis dans mes formations ? ».

## Installation

**Comme plugin**, avec Claude Code en terminal :

```
/plugin marketplace add Jab-pnj/coach-formation
/plugin install coach-formation@coach-formation
```

**Comme skill personnel**, sans plugin : copie le dossier `skills/coach-formation` dans `~/.claude/skills/` (sous Windows : `%USERPROFILE%\.claude\skills\`), puis ouvre une nouvelle session.

## Ce qu'il contient

Uniquement des instructions en texte (`SKILL.md`). Pas de hook, pas de serveur, pas de programme à exécuter, aucun envoi de données. Il utilise les outils déjà disponibles dans ta session : recherche web, calendrier, et Claude Academy si tu l'as.

## Licence

MIT
