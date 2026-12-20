# Control Center et WarLike MCP — frontière (CC.01)

## Règles en vigueur

1. **Aucun accès MCP général pour le Control Center.** La console n'appelle pas `/mcp`, n'obtient pas de session Engine et ne liste pas les outils. Le relais refuse tout prévol CORS (`OPTIONS` → 405) : aucune page d'une autre origine, Control Center compris, ne peut l'appeler depuis un navigateur.
2. **Aucun secret MCP global dans un navigateur.** `WARLIKE_MCP_TOKEN` et `WARLIKE_MCP_EDITOR_TOKEN` restent des secrets de déploiement de WarLike Server. Le bearer Control Center (session PKCE, en mémoire) n'est pas un bearer MCP et Server le refuse sur `/api/mcp`.
3. **WarLike Server reste l'autorité** : authentification, permissions et journal sont dans Server (`docs/control-center-api.md` du dépôt Server).

## Intégrations futures (non implémentées)

Une intégration ne sera ajoutée qu'avec **toutes** ces conditions :

| Exigence | Détail |
| --- | --- |
| Identité par compte | Jeton MCP émis par Server pour un compte WarLike (modèle OAuth Studio `wls_…`), jamais un secret partagé par déploiement. |
| Portée minimale | Scopes explicites, en lecture d'abord : par ex. `engine:sessions:read` pour afficher les onglets connectés dans la console. |
| Permission Control | L'appel côté Server passe par `authorizeControlAction()` (rôle + projet). Toute commande mutante est une action sensible avec approbation nominative. |
| Pas de proxy navigateur | La console interroge une route `/api/control/mcp/*` de Server, qui parle au relais ; jamais le relais directement. |
| Audit | Chaque appel est journalisé dans `control_audit`, sans paramètres secrets. |
| Révocation | Révoquer la session Control révoque l'accès ; aucun jeton MCP persistant côté console. |

Prérequis connus : relier les sessions MCP aux comptes natifs (limite documentée dans le README), migration D1 explicite des tables `mcp_editor_*`, rétention et tests de charge.
