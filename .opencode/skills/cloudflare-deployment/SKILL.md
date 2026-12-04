---
name: Cloudflare Deployment
description: Deploy and operate Hexasphere23 on Cloudflare. Use for Workers or Pages configuration, Git-connected builds, environment variables, previews, OAuth/token auth, and free-tier verification.
---

# Cloudflare Deployment

## Current status (verify before use)

- Cloudflare MCP is **not yet configured/authorized** in OpenCode.
- Cloudflare GitHub App `cloudflare-workers-and-pages` is installed on the organization with
  "selected repositories"; access to `hexasphere23` is **not yet verified**.
- Verify both before planning a deployment. Do not assume connectivity.

## Preferred approach

1. Use the official Cloudflare API MCP server after OAuth:
   `https://mcp.cloudflare.com/mcp` (tools: `search`, `execute`, `docs`, `whoami`).
2. Reuse the official Cloudflare skills once installed; do not duplicate their content.
3. Prefer **Git-connected builds** (Workers Builds or Pages Git integration) so Cloudflare builds
   in the cloud. This avoids local Wrangler on this Windows 10 machine (officially unsupported).

## Pre-deploy

1. Confirm the app target: Worker (dynamic/full-stack) vs Pages (static/SSR).
2. Confirm the repository and branch, build command, output directory, and root directory.
3. Confirm free-tier limits and that no paid add-on is enabled.
4. List environment variable **names**; values are entered in the dashboard by a human.
5. Obtain approval before creating the project or connecting the repository.

## Deploy

- Create the project only with explicit approval.
- Do not purchase domains or enable paid features.
- Do not deploy during discovery or without a reviewed commit.

## Post-deploy verification

- [ ] Build completed from the expected commit.
- [ ] Production URL serves the app over HTTPS.
- [ ] Critical journey works and API calls reach the Render backend.
- [ ] Environment variables exist (verify names, never values).
- [ ] Rollback path (previous deployment) is known.
