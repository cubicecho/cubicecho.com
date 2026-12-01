---
title: mcp-router
tagline: An MCP gateway — install, run, and re-expose many MCP servers behind one endpoint.
category: infra
order: 1
repo: https://github.com/cubicecho/mcp-router
homepage: https://cubicecho.github.io/mcp-router/
---

mcp-router installs Model Context Protocol servers from registries or npm, runs
them as lazily-spawned stdio child processes (or proxies remote
streamable-HTTP servers), and re-exposes every one over streamable HTTP. Each
server gets its own route at `/mcp/<name>`; an aggregate endpoint at `/mcp`
merges them all with tool names namespaced as `<server>__<tool>`; and
workspaces group a chosen subset behind their own `/mcp/w/<slug>` endpoint,
with optional per-workspace `env` / `args` / `headers` overrides.

Point one client at the router instead of configuring N servers in every
client — and give each client exactly the tools it needs. Manage everything
through the built-in React web UI, or over GraphQL at `/graphql` and as MCP
tools at `/admin/mcp`. People sign in with OIDC — pair it with
[heautou](/projects/heautou/) — and every client gets an API key of its own.

Stack: TypeScript + Express, GraphQL, Postgres, React web UI, published Docker
images on GHCR and Docker Hub.
