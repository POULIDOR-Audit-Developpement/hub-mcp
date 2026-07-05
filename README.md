# hub-mcp

Serveur MCP (Model Context Protocol) exposant des outils au LLM opencode pour
piloter le Hub et les applications du parc POULIDOR.

## Architecture

Le serveur tourne en transport **stdio**, lancé par opencode via un processus
local. Il délègue **100% des appels** à `backend.hub_client.hub_client`
(singleton FastAPI de l'application hôte). Il a besoin de `backend/` dans le
`sys.path` → conçu pour tourner depuis une app générée par
`HUBapp_TEMPLATE_base`.

```
hub-mcp (stdio)
  └── hub_mcp/tools.py → backend.hub_client.call_hub_endpoint(...)
```

## Installation

```bash
pip install -e .[test]
```

## Lancement

```bash
python -m hub_mcp.server
```

## Tests

```bash
pytest
```

## Intégration dans une app

L'opencode.json de l'app doit déclarer le serveur MCP :

```json
{
  "mcp": {
    "hub": {
      "type": "local",
      "command": ["python3", "-m", "hub_mcp.server"],
      "enabled": true
    }
  }
}
```

La synchro `hub_mcp/*.py` → `HUBapp_TEMPLATE_base/hub_mcp/` est assurée par
`make sync-hub-tooling` depuis le template. Vérifier avec
`make sync-hub-tooling-check` (diff -r).
