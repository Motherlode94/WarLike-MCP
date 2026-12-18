# Règles du dépôt — WarLike MCP

## Ce dépôt

Une interface MCP pour WarLike Engine. `functions/mcp.js` est un relais Cloudflare Pages sans stockage vers WarLike Server, qui reste seul responsable de l'authentification, des sessions et de la file de commandes. `index.html` est une page de diagnostic (« Vérifier les outils »). `local/` contient un agent local optionnel.

## Avant de proposer un changement

```sh
npm test
node --check functions/mcp.js
```

## Interdit ici

- Committer ou journaliser un jeton (`WARLIKE_MCP_TOKEN`, `WARLIKE_MCP_EDITOR_TOKEN`) ; enregistrer la clé saisie dans la page ailleurs qu'en mémoire.
- Donner au relais un stockage, une base ou une décision d'autorisation : il transmet, WarLike Server décide.
- Relâcher les limites du relais : un message JSON-RPC par POST, 16 Kio en entrée, délai de 15 secondes, autorisation Bearer exigée, aucun cookie ni en-tête client non prévu transmis, pas de CORS générique, réponses non mises en cache.
- Changer la cible du relais, ou la rendre configurable par la requête.
- Ajouter un outil qui donne accès au shell, au disque, à un DOM arbitraire ou à la navigation ; une commande qui modifie en mode Play ou dans une session en lecture seule ; une sélection implicite d'onglet (le `sessionId` reste explicite).
- Présenter l'endpoint comme déployé ou validé tant que la partie Server ne l'est pas (WL-HONEST-001).
- Un script écrit dans la page (il vit dans `page.js`), un `onclick="…"` ou une requête de la page vers un autre site : la politique est `script-src 'self'`, `connect-src 'self'` (WL-WEB-004).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, définir un secret ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
