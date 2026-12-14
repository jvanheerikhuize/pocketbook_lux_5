# Brief: pocketbook_lux_5

`pbtk`: build for, deploy to, inspect and drive a PocketBook Touch Lux 5 (PB628, firmware 6.x) from the PC, through a
CLI, a browser GUI and an MCP server. Shared by might-and-magic-world-of-xeen, inkquest and az900-study.

## Map
```text
pocketbook_lux_5/
├── host/pbtk/            Python package: cli.py, device.py, usb.py, agent.py, mcp.py, gui/, project.py
├── host/tests/           host test suite
├── device/libpbagent/    C agent linked into an app: screenshots, taps, keys, logs over Wi-Fi
├── device/host-stub/     InkView stub so apps and the agent run on the PC
├── device/probe/         pbtk-probe app for read-only device discovery
├── sdk/pocketbook.mk     shared make rules for the InkView SDK at ~/opt/pocketbook-sdk
├── templates/app/        starter app with Makefile, pbtk.toml, launcher.app
├── docs/                 FACTS.md (verified device facts), protocol.md (agent protocol)
└── PLAN.md               reasoning, tiers and open work
```

## Check
`make test`

## Do not edit
1. Nothing is generated. `docs/FACTS.md` changes only after a check on the real reader.

## Rules
1. Fixtures and `pbtk sim` first, the device second; eject before unplugging.
2. Respect `keep` in a project's `pbtk.toml`: a deploy never overwrites saves or progress.
3. The GUI, MCP server and CLI all act through the same `Device`, and every action lands on one activity timeline.
