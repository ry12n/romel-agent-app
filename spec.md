# Functional Specification — ROMEL Command Layer V1

## Layout & Structure
A single-screen high-density layout with 3 key columns, fitting perfectly in standard browser viewports with zero-radius components and precision layout.

1. **Top Header**: Status bar, network ping (14ms), system active indicators, secure session state.
2. **Left Panel (Roster)**: High-density interactive list displaying 10 agents, showing `LIVE` or `PLANNED` badges, names, and active descriptions.
3. **Center Workspace (Visual Assets)**: Technical grid showcasing 4 generative brand collateral images, with macro inspection trigger capability.
4. **Right Panel (Intelligence Inspector)**: Step-by-step pipeline state illustration (e.g. Capture -> Process -> Complete) with detailed role breakdown.
5. **Bottom Console**: Monospace command output display with command input support (handles `help`, `agents`, `status`, `view <agent_name>`, `clear`).

## Interactivity Features
- Click an agent card in the left column to populate the right-column **Intelligence Inspector** with step-by-step pipeline roles.
- Type in the bottom CLI and receive system-synthesized responses.
- Click any image in the visual collateral section to open a high-res lightbox view displaying full prompt detail and specifications.
