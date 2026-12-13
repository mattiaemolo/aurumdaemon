<p align="center">
  <img src="assets/social.png" alt="AurumDaemon — Server Panel banner" width="100%">
</p>

# AurumDaemon — Server Panel

A browser panel for running bots, game servers and sites from a phone or a Linux box.

| Status | Year | Role |
|---|---|---|
| In development | 2026 | Creator |

## About

AurumDaemon is a server panel in the style of Pterodactyl. From the browser I start, stop and watch Discord bots, Minecraft servers, websites and scripts. I built it to run on an Android phone with Termux as well as on a normal Linux machine, so it has no native addons and uses the SQLite that ships with Node.

The live console streams stdout and stderr over SSE, sends commands to the process stdin and shows CPU and memory graphs. Instead of PM2 there is a small supervisor inside the panel. It stops the whole process tree, applies a restart policy with crash-loop protection and starts the active projects again when the panel restarts.

Login uses Discord OAuth2 with PKCE, and there are no passwords. The owner invites users as admin, operator or viewer for each server. ZIP import checks for Zip-Slip, symlinks and zip bombs before it extracts anything. Multi-node agents connect outward over WebSocket, so the agents open no ports.

## Highlights

- Live console over SSE, with stdin commands and ANSI colours
- In-process supervisor with crash-loop protection, instead of one PM2 process per server
- Safe ZIP import: Zip-Slip, symlink and zip-bomb checks, with Node, Python and Java detection
- Discord OAuth2 with PKCE and per-server roles: admin, operator, viewer
- Multi-node agents over an outbound WebSocket, so agents open no ports

## Stack

- Languages: TypeScript, Shell
- Tools: Fastify, React, Vite, CodeMirror 6, SQLite (node:sqlite), Vitest, Playwright, Cloudflare Tunnel

## Previews

![AurumDaemon panel preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
