---
name: Zipline
slug: zipline
website: https://zipline.fast
description: Zipline runs GitHub Actions jobs on hosted Linux machines, with an MCP server and a CLI so coding agents can read job logs and rerun failed jobs.
categories:
  - coding
use_cases:
  - development
  - automation
modalities:
  - code
pricing: freemium
api: false
self_hosted: false
features:
  - Remote MCP server with GitHub sign-in for Claude Code, Codex, Cursor and other agents
  - CLI with JSON output and exit codes for scripts and agents
  - Linux x86-64 machines from 2 to 64 vCPU
  - 12,000 free vCPU-minutes every month
---
Zipline is a hosted runner service for GitHub Actions. A workflow moves over by changing its `runs-on` line, and its jobs then run on Zipline's Linux machines. Coding agents connect over MCP or the `zipline` CLI to list failed runs, read a job's log, run it again and see what it cost. Usage above the free 12,000 vCPU-minutes a month costs $0.001 per vCPU-minute.
