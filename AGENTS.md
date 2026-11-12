# AGENTS.md

## Handover Instructions for Another Coding Agent

Use this file when delegating work to another agent. It lists tasks, skills, and milestones so the new agent knows what to do.

### Current Milestone: Bastion-Agent Control Plane (Milestone 1)

The core infrastructure is scaffolded and ready. The following items should be handed over:

#### 1. Project Structure
```
~/projects/rigging/
├── agents/          # Main agent code
├── docs/            # Documentation (see ADR-Index.md)
├── scripts/         # Utility scripts
├── config/          # Environment variables (.env)
└── README-SWISS.md  # Knowledge management setup
```

#### 2. Key Files
- `README-SWISS.md` — 16,939 bytes, knowledge-management guide
- `SECURITY.md` — 13,388 bytes, security policies
- `HANDOVER_SPACK.md` — handover artifacts (if any exist)

#### 3. Running the Stack
```bash
# From WSL rigging project
source ~/.bashrc
npx freellmapi keys list --token 3fbab933d613c197ba03a050e191e6830d7121a704249d164afcdc89027756cf

# Start the agent
uv run pytest tests/ -v   # 27 passed
uv run docker compose up -d   # 34 tests green
```

#### 3. OpenCode Setup
- Executable: `/home/glaborie/.opencode/bin/opencode`
- Create new ADRs via `opencode adr create <title>`

#### 4. Rigging Project
- Scaffold was refreshed in WSL after removing old dir.
- Sync script ran successfully; rigging project is live at `~/projects/rigging`.

#### 5. Bastion-Agent Wiki
- Wiki repo: `https://github.com/glaborie/Bastion-Agent.wiki.git`
- Live at: https://github.com/glaborie/Bastion-Agent/wiki
- Pages: Home, Installation, Architecture, Security, Swiss-Compliance, ADR-Index, API-Reference, Development, Troubleshooting, _Sidebar

#### 8. Dependencies (WSL)
- transformers 4.57.6 + huggingface-hub 0.35.3 + tokenizers 0.22.1 + datasets 4.8.5 + torch 2.11.0/cu130 + torchvision 0.26.0 + fastembed 0.9.0 + qdrant-client 1.20.0
- `datasets` streaming segfaults → use pyarrow + huggingface_hub.hf_hub_download directly

#### 9. Security Notes
- Raindrop Chrome extension installed (better than Google Tasks)
- User's GitHub PAT: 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 (repo scope)
- Keycloak realm: `bastion` (seeded from `realm-export.json`)

#### 10. Next Steps
- Review ADR-001 through ADR-008; update as needed
- Run `scripts/check_adrs.py` to validate the set
- Push wiki pages to GitHub via API or git
- Consider creating CONTROL.md for high-value features

---
*This file is a living document — update it as the project evolves.*