---
name: HProxy MCP
slug: hproxy-mcp
website: https://hproxy.com/proxies-for-ai-agents
description: Hosted MCP server that gives AI agents a free proxy list, a live proxy checker and an IP lookup, with no key, no account and nothing to install.
categories:
  - agents
  - coding
use_cases:
  - development
  - automation
modalities:
  - text
pricing: freemium
api: true
self_hosted: false
features:
  - "proxy_list: free proxies from HProxy's public pool with protocol, anonymity, country, latency and uptime"
  - "proxy_check: tests one or several proxies live"
  - "ip_lookup: the country, city, ASN and network of any public IP address"
  - "No key, no account and nothing to install: one hosted address to add"
  - "Listed in the official MCP registry, with its code public on GitHub"
launch_date: "2026-11"
---
HProxy MCP is a Model Context Protocol server hosted by HProxy (hproxy.com), a provider of proxies and web scraping. Any MCP client, such as Claude, ChatGPT or Cursor, connects to https://mcp.hproxy.com/mcp with no key, no account and nothing to install.

The assistant gets three free tools: proxy_list returns free proxies from HProxy's public pool, checked continuously, with protocol, anonymity, country, latency and uptime; proxy_check tests one or several proxies live; ip_lookup returns the country, city, ASN and network of any public IP address. The server is listed in the official MCP registry as com.hproxy/mcp, and its code is on GitHub (github.com/hproxy-com/hproxy-mcp).
