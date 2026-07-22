# Changelog — hub-mcp

## [0.2.1] — 21 juillet 2026

### Fix — standalone client

- **Corrigé** : `call_hub_endpoint` ne suivait pas les redirects HTTP. Or FastAPI redirige souvent les routes sans trailing slash (`/api/apps` → `307 /api/apps/`) → l'appel retournait un body vide non-JSON → échec silencieux des outils concernés (ex: `hub_app_list`). Ajout de `follow_redirects=True` sur la requête httpx. Validé : `hub_app_list` retourne désormais la liste des apps (ex: `canari`).

## [0.2.0] — 21 juillet 2026

### Ajouté — Mode standalone (piloter le Hub hors app)

- **Nouveau** : `hub_mcp/standalone_client.py` — client HTTP direct (httpx) permettant à hub-mcp de piloter le Hub **sans dépendre du `backend` d'une app**. Utile pour le méta-repo POULIDOR, où `backend.hub_client` n'existe pas.
- **Configuration** via variables d'environnement : `HUB_BASE_URL`, `HUB_ADMIN_USERNAME`, `HUB_ADMIN_PASSWORD`. Authentification au 1ᵉʳ appel (`POST /api/auth/token`, `grant_type=password`), token mis en cache, re-login automatique sur `401`.
- **Fallback transparent** dans `_LazyHubClient._resolve()` : mode app (`backend.hub_client`) en priorité, puis mode standalone (httpx) si le paquet `backend` est absent. Les lambdas de `tools.py` n'ont pas à changer — le contrat `call_hub_endpoint(path, method, json)` est identique.
- **Intégration méta-repo** : déclaration du serveur MCP `hub` dans `opencode.json` (`cd hub-mcp && python3 -m hub_mcp.server`), creds via `.secrets` (sourcé par `~/.bashrc`).

## [0.1.1] — 5 juillet 2026

### Fix
- `hub_app_list` : les paramètres `page`, `per_page`, `search` sont désormais
  transmis à l'API Hub.
- `hub_user_list` : idem, les paramètres `page`, `per_page`, `search` sont
  transmis.
- `hub_call_service` : ajout du paramètre `body` au `inputSchema` et au handler
  pour permettre les appels POST/PATCH avec payload JSON.
- `hub_design_upload` : corrige la réponse (retournait un dict `error` sans
  appel réel ; renvoie désormais `status: "not_implemented"` explicite).
- Ajout de README.md et CHANGELOG.md.

## [0.1.0] — 15 juin 2026

### Initial
- Commit initial : 75 outils MCP couvrant health, apps, users, auth, backup,
  messages, audit, docs, discovery, design, admin/pki.
- Transport stdio, résolution paresseuse de `backend.hub_client`.
- 24 tests (32% de couverture outils). CI de build wheel sur tag v*.
