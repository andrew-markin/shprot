---
title: "Privacy Policy"
description: "What data Shprot stores, processes, and transmits."
updated: "Last updated: December 13, 2026"
---

Shprot is a desktop application that maintains a local SOCKS5/HTTP proxy over SSH. This policy explains what data Shprot stores, processes, and transmits. The short version: **Shprot does not collect or send any data to the developer.** There is no telemetry, analytics, or crash reporting.

## Data stored on your computer

All of the following is stored locally on your machine only:

- **Connection settings** (server address, port, username, proxy ports) are kept in a JSON file in your user application-configuration directory (`%APPDATA%\Shprot` on Windows).
- **Your SSH private key**, if you let Shprot generate or store one, is kept in that same configuration file. The file is readable and writable only by your user account.
- **Known host keys** are stored locally so Shprot can verify the SSH server's host key on each connection.
- **Identity file.** To start the tunnel, Shprot writes your private key to a temporary OpenSSH identity file in the same configuration directory with owner-only access. The file is deleted whenever the tunnel stops or you close the application.

## Logs

Shprot writes log files (warnings and errors only) to the `Logs` subdirectory of its application-data directory. Logs never contain passwords or private keys, but SSH error messages may contain the address of your SSH server. Log files are deleted automatically after 30 days. You can delete them at any time.

## Data transmitted over the network

Shprot never transmits your settings, keys, or logs anywhere. The only network activity besides your own tunneled traffic is:

- **Update check.** Shprot periodically (about twice a day) requests the public releases feed of the Shprot project on `api.github.com` to notify you about new versions. The request contains only a generic `User-Agent: Shprot/<version>` header; no unique identifiers or personal data are sent.
- **Tunnel health checks.** To verify that traffic actually passes through the tunnel, Shprot periodically opens a plain TCP connection (no HTTP request is sent, no content is exchanged) through the tunnel to a randomly chosen popular website.

## Your traffic

Shprot forwards your application traffic to the OpenSSH client, which encrypts it and sends it through the SSH tunnel to your own SSH server. Shprot cannot see the contents of HTTPS traffic (it is encrypted end-to-end between you and the destination site). Your SSH server's administrator can see which destinations you connect to, just as with any SSH tunnel.

## Data sharing

No data is shared with the developer or any third party. Network requests described above go to GitHub's public API and to websites you (or the health check) connect to through your own SSH server.

## Data deletion

Uninstalling Shprot and deleting its configuration and application-data directories removes all data the application has stored, including settings, keys, known hosts, and any remaining log files.

## Contact

Questions about this policy can be opened as issues at [github.com/andrew-markin/shprot/issues](https://github.com/andrew-markin/shprot/issues).
