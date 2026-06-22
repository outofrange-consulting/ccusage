# omp-agent Source

OMP (OhMyPi) is a fork of pi and shares the same session log format.

Data source:

```text
${OMP_AGENT_DIR:-~/.omp/agent/sessions/}
```

Commands:

```sh
ccusage omp daily
ccusage omp monthly
ccusage omp session
ccusage omp daily --json
ccusage omp daily --omp-path /path/to/sessions
```
