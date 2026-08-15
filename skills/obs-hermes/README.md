# obs-hermes — Hermes Agent Native Edition

Adaptación de `obs-memory` para **Hermes Agent** (en vez de Claude Code / Cursor).

## Diferencias clave vs upstream (`skills/obs/`)
- No requiere la Obsidian CLI (`obsidian` binary) — usa herramientas nativas de Hermes:
  `search_files`, `read_file`, `write_file`, `terminal`
- Vault por defecto: `~/.hermes/vault/` (ya Obsidian-compatible, abrible en Obsidian)
- Comandos vía lenguaje natural + skill `obs-memory-hermes` (no `/obs` slash commands)
- Funciona en cualquier perfil Hermes (swarm1, transcend, hornslegend, etc.)

## Instalación en Hermes
Copiar `SKILL.md` a `~/.hermes/profiles/{profile}/skills/knowledge/obs-memory-hermes/`.

## Qué aporta al upstream
Este skill demuestra que el patrón de obs-memory es **agent-agnostic**: solo cambia la
capa de I/O (CLI Obsidian → herramientas del agente). Se propone como referencia para
añadir soporte oficial multi-agent al repo.

Upstream: https://github.com/AdamTylerLynch/obsidian-agent-memory-skills
