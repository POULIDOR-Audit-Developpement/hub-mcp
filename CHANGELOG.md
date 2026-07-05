# Changelog — hub-mcp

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
