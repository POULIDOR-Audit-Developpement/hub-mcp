# Contribuer à hub-mcp

Ce dépôt fait partie du stack POULIDOR (AGPL-3.0-or-later). Les conventions
complètes vivent dans le
[CONTRIBUTING.md du méta-repo POULIDOR](https://github.com/POULIDOR-Audit-Developpement/POULIDOR/blob/main/CONTRIBUTING.md).

1. Fork + branche par chantier (`feat/…`, `fix/…`).
2. Conventional Commits.
3. Tests : `python3 -m pytest hub_mcp/tests -q` — tout nouvel outil doit être
   documenté dans le README (tableau par catégorie) et son catalogue resynchronisé.
4. Release : bump `version` dans `pyproject.toml` + entrée CHANGELOG (tag →
   publication wheel/sdist par la CI).
