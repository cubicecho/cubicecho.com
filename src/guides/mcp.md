---
title: Give your agents tools
summary: MCP servers for your skills, your notes, and your budget — run once, reachable from any MCP client.
order: 4
projects: [mcp-skills-manager, mcp-ragdown, mcp-actual]
---

An MCP server is a set of tools any Model Context Protocol client can call —
Claude Code, Claude Desktop, [min-agent](/projects/min-agent/),
[task-server](/projects/task-server/). The ones here are built to run on a
server you own, over streamable HTTP, so you set each up once and every client
on your network can use it.

Every one of them follows the same shape: a Docker container, an endpoint at
`/mcp` that takes a bearer token or API key, and a web UI for anything that
would otherwise be a config file.

## The stack

One compose file runs all three. Paste it into a new stack, or
[download it](/templates/mcp/docker-compose.yml). Don't use Actual Budget? Delete the
`mcp-actual` service.

Set these in the stack's environment; generate secrets with
`openssl rand -hex 32`. If `RAGDOWN_TOKEN` or `ACTUAL_MCP_TOKEN` is left empty,
that server generates one and prints it to its logs.

| variable | |
| --- | --- |
| `PUBLIC_HOST` | this machine's LAN address or hostname; mcp-skills-manager builds its own URL from it |
| `POSTGRES_PASSWORD` | mcp-skills-manager's Postgres |
| `SKILLS_AUTH_SECRET` | mcp-skills-manager's session secret, at least 32 characters |
| `RAGDOWN_TOKEN`, `ACTUAL_MCP_TOKEN` | the bearer token each client sends to that server |
| `NOTES_DIR` | the Markdown folder mcp-ragdown indexes |
| `ACTUAL_SERVER_URL`, `ACTUAL_PASSWORD`, `ACTUAL_SYNC_ID` | your Actual sync server and budget, for mcp-actual |

| server | port | endpoint |
| --- | --- | --- |
| [mcp-skills-manager](/projects/mcp-skills-manager/) | 3100 | `/mcp` |
| [mcp-actual](/projects/mcp-actual/) | 3101 | `/mcp` |
| [mcp-ragdown](/projects/mcp-ragdown/) | 3102 | `/mcp/<folder>` |

The three servers are independent of each other, and each one checks its own
credentials. Only mcp-skills-manager needs a database, a Postgres 18 or later.

```mermaid
flowchart LR
    clients(["MCP clients<br/>Claude Code, min-agent,<br/>task-server, a router"])

    subgraph stack["mcp stack"]
        skills["mcp-skills-manager :3100<br/>skills"]
        ragdown["mcp-ragdown :3102<br/>your notes"]
        actual["mcp-actual :3101<br/>your budget"]
        pg[("postgres 18")]
    end

    notes[/"NOTES_DIR<br/>Markdown folder"/]
    actualsrv[("Actual sync server")]

    clients -- "API key or token, /mcp" --> skills
    clients --> ragdown
    clients --> actual
    skills --> pg
    notes --> ragdown
    actual --> actualsrv
```

<details class="compose">
<summary><code>mcp.yml</code> — show the compose file</summary>

```yaml
{% composeFile "mcp" %}
```

</details>

## 1. Skills: mcp-skills-manager

Start here. [mcp-skills-manager](/projects/mcp-skills-manager/) serves skills —
Markdown playbooks for how you want a kind of work done — to every agent, and
gives you a web editor for them at `http://<host>:3100`. Write a skill once and
every client has it.

Open it at exactly `http://<PUBLIC_HOST>:3100`, its `APP_URL`; pages of any other
address are refused. People sign in one of two ways:

- **OIDC**, such as [heautou](/projects/heautou/): paste a setup URL on the
  sign-in page, within 15 minutes of the start (a restart opens the window
  again), or set the three `SKILLS_OIDC_*` vars with
  `http://<PUBLIC_HOST>:3100/api/auth/sso/callback/oidc` as the redirect URI. The
  first person to sign in is the admin. Your account at the provider needs an
  email address, which heautou's first admin has none of until you add one.
- **Trusted network.** Set `SKILLS_SECURE_LOCAL_NET=true` and whoever opens the
  UI is the local admin. It also opens `/mcp` without a key, so only use it on a
  network nothing hostile can reach.

Then make an API key for each client under **Settings → API keys**; it is shown
once.

```sh
claude mcp add --transport http skills http://<PUBLIC_HOST>:3100/mcp \
  --header "Authorization: Bearer <api-key>"
```

### Upgrading mcp-skills-manager from 4.x

mcp-skills-manager 5 needs a Postgres, which the stack now brings, and no longer
runs as root. Back up the `skills-data` volume, stop mcp-skills-manager, then:

1. Give the data volume to uid 1000, since the old image wrote it as root:

   ```sh
   docker run --rm -v cubicecho-mcp_skills-data:/data alpine chown -R 1000:1000 /data
   ```

   The volume's prefix is your stack's name, if you gave it another.

2. Set `PUBLIC_HOST`, `POSTGRES_PASSWORD` and `SKILLS_AUTH_SECRET`, remove
   `SKILLS_TOKEN`, and redeploy with the new image pulled. The first start imports
   skills, workspaces and settings from the volume.
3. Sign in as above, and make an API key for each client. **The old token stops
   working**, so clients get 401 until they have one (unless the network is
   trusted).

## 2. Your notes: mcp-ragdown

[mcp-ragdown](/projects/mcp-ragdown/) indexes the Markdown in `NOTES_DIR` and
gives agents hybrid search over it. Each top-level folder becomes its own MCP
server, off until you turn it on under **Settings → Folders**:

```sh
claude mcp add --transport http ragdown-work http://<host>:3102/mcp/work \
  --header "Authorization: Bearer $RAGDOWN_TOKEN"
```

Add a before-turn hook that calls `ragdown_context` and related notes land in
the prompt without the agent having to ask.

## 3. Your budget: mcp-actual (optional)

If you run [Actual Budget](https://actualbudget.org),
[mcp-actual](/projects/mcp-actual/) opens one budget file and serves it. Set
`ACTUAL_ENABLE_WRITES=false` and the tools that change the budget are not
offered at all.

## Then: one endpoint instead of three

Three servers is three entries in every client's config, three credentials, and the
same edit made three times when one moves. Put them behind
[mcp-router](/projects/mcp-router/) and each client gets one URL with exactly
the tools it should have — [Run your own AI infrastructure](/guides/ai-infrastructure/)
starts there. mcp-router can also discover mcp-skills-manager on the LAN, if
you turn on its "Advertise on the local network" setting (which needs
`network_mode: host` in Docker, and its Postgres on a published port). Both sides of that are
[mcp-discovery](/projects/mcp-discovery/), if you want your own servers found
the same way.

The personal-cloud apps serve MCP endpoints too; see
[Start a personal cloud](/guides/personal-cloud/).
