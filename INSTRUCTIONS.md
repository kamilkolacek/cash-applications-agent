# Instructions: Cash Application Agent

## Prerequisites

- Python 3.11+
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- `uv` (used by `make setup`)
- Git

All data in this repo is synthetic. No real company or personal data is needed.

## Setup and run

```bash
git clone https://github.com/kamilkolacek/cash-applications-agent.git
cd cash-applications-agent
make setup   # virtual env + dependencies
make run     # match the sample deposits
make test    # unit, control and engine-eval tests
```

Then open the folder in Claude Code and run `/apply-cash`. When you are ready to approve a run, use `make approve` (see the `Makefile` and `README.md` for the arguments). Run `make status` to see a run's state.


## Troubleshooting

- Read `README.md` for the architecture and sample outputs, and `CLAUDE.md` for the rules Claude Code follows in this repo.
- Read `HUMAN_IN_THE_LOOP.md` before connecting this agent to real data or external systems.

## License

MIT. See `LICENSE`.
