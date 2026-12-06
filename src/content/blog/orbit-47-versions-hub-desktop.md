---
title: "Orbit, 47 versions plus tard : construire un hub d'apps de bureau qui respecte tes données"
description: "Depuis août, Orbit regroupe mes apps web dans une seule fenêtre. 47 versions publiées plus tard, voici les choix d'architecture qui ont tenu : sessions isolées, IA locale par défaut, extensions découplées et un serveur MCP fermé tant qu'on ne l'ouvre pas."
date: 2026-12-06
tags: ["Electron", "React", "Desktop", "IA locale", "Open Source"]
cover: /blog/orbit-47-versions.webp
---

Ça fait un moment que ce blog n'a pas bougé. Pas parce que je n'avais rien à dire — parce que j'étais en train de livrer. Et le projet qui a pris le plus de place ces derniers mois s'appelle **Orbit**.

Le point de départ est banal : une journée de travail, c'est Gmail, un Drive, Notion, une messagerie, un outil d'IA, parfois deux comptes du même service. Résultat, trente onglets, des déconnexions en boucle, et la sensation de passer plus de temps à chercher une fenêtre qu'à travailler dedans.

Orbit regroupe toutes ces apps web dans **une seule fenêtre de bureau**, sur Windows, macOS et Linux. Premier commit mi-août, **47 versions publiées** depuis, la dernière (v1.25.0) cette semaine. Voici les décisions qui ont tenu.

## 1. Une app = un coffre à cookies

Le cœur d'Orbit, c'est l'isolation. Chaque app tourne dans une `<webview>` Electron avec **sa propre partition** de session. Concrètement :

- les **profils** séparent le pro du perso (cookies, stockage, cache) ;
- les **conteneurs** permettent plusieurs comptes d'un même service côte à côte — deux Gmail sans jamais se déconnecter ;
- un profil peut être **partagé** quand on veut justement du SSO entre apps.

Schématiquement (les noms sont simplifiés) :

```text
Profil « Travail »  ─┬─ Gmail      → partition persist:work-gmail
                     ├─ Gmail (2)  → partition persist:work-gmail-c2
                     └─ Notion     → partition persist:work-notion
Profil « Perso »    ─── Gmail      → partition persist:perso-gmail
```

C'est simple à expliquer, et c'est exactement ce qui manque à un navigateur classique quand on jongle entre clients.

## 2. L'IA est locale par défaut — et le dit

J'ai ajouté un assistant (correction, reformulation, résumé, discussion). La tentation était de brancher une API cloud et d'en rester là. J'ai fait l'inverse :

- **par défaut**, l'assistant tourne **sur la machine** via Transformers.js et ONNX Runtime, avec des petits modèles téléchargés à la demande et **vérifiés par empreinte** (SmolLM2, Gemma 3, Qwen…) ;
- Orbit **recommande** le modèle selon la mémoire disponible et la prise en charge de WebGPU ;
- les fournisseurs externes (Ollama, OpenAI, Anthropic, Gemini, Mistral…) restent possibles, mais leurs clés sont chiffrées par le stockage sécurisé du système, et **rien ne part sans consentement explicite**.

Le même principe guide la relecture orthographique : des règles rapides en local, et un moteur LanguageTool **facultatif**, installé sur la machine. Le texte que tu tapes dans tes mails n'a aucune raison de faire un aller-retour chez un tiers.

## 3. Un assistant qui agit, mais qui demande

Avec un fournisseur qui gère les outils, l'assistant peut lire la page affichée, ouvrir une app à côté, mettre deux apps en écran partagé, créer une note ou une automatisation.

Chaque action passe par une carte **Faire / Annuler**. Ça paraît un détail ; c'est toute la différence entre un assistant utile et un assistant inquiétant.

Même logique pour le **serveur MCP local**, qui permet à Claude Desktop, Claude Code ou Cursor de piloter Orbit : désactivé par défaut, à l'écoute sur `127.0.0.1` uniquement, avec des jetons révocables par client et des niveaux d'accès. Une porte qu'on ouvre soi-même, pas une porte qu'on découvre ouverte.

## 4. Découpler les fonctionnalités des versions

Le changement le plus récent est aussi le plus structurant. Avec la v1.25, **une extension peut embarquer une app complète** — interface, logique, lecteur — dans son ZIP. Orbit lui prête des outils génériques selon son manifeste (réseau, fichiers, notifications…), et les extensions se **mettent à jour toutes seules** après les mêmes contrôles de taille et d'empreinte.

La conséquence est directe : corriger une app ne demande plus de publier une nouvelle version d'Orbit. Le cœur reste stable, l'écosystème bouge vite.

## 5. Publier doit coûter une commande

Quarante-sept versions en moins de quatre mois, ce n'est possible que si publier ne coûte rien :

```bash
npm version minor -m "chore(release): v%s"
git push origin master --follow-tags
```

Le tag déclenche GitHub Actions, qui compile sur Linux, Windows et macOS, puis publie la release avec tous les binaires et des notes générées depuis les commits. `electron-updater` s'occupe du reste côté utilisateur (AppImage et Windows).

## Ce que je retiens

Orbit a commencé comme un outil pour moi. Il est devenu un terrain d'expérimentation pour une idée qui me tient à cœur depuis Madagascar : **une application doit rester utile quand le réseau ne l'est pas, et ne jamais envoyer tes données ailleurs sans te le demander.** Isolation par défaut, IA locale par défaut, ouvertures explicites.

Si tu veux l'essayer, les binaires sont sur la [page des releases](https://github.com/Clarco-Mada-digital/orbit/releases/latest), et le code sur [GitHub](https://github.com/Clarco-Mada-digital/orbit). Les retours sont les bienvenus.
