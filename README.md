# vuln-watch

A security watch for websites and the servers they run on. It finds known problems that have a fix
(outdated software, missing browser protections, certificates, private files left public, pages open
without a login, injected code) and, on servers, signs of a break-in. It reports in plain language
(English or Greek) by email, Telegram, Discord, ntfy, Slack, Teams, Gotify, Pushover, Matrix, a signed
webhook, and on an admin page inside the site (WordPress, Next.js/Node, Laravel, plain PHP).

This repository holds the **releases** only. Download them from
[Releases](https://github.com/KlawsFX/vuln-watch-release/releases).

## Install

Needs Node 20+ on the machine you install from. Servers: Ubuntu/Debian with systemd.

```sh
# 1. download and check
curl -LO https://github.com/KlawsFX/vuln-watch-release/releases/latest/download/SHA256SUMS
curl -LO https://github.com/KlawsFX/vuln-watch-release/releases/download/vX.Y.Z/vuln-watch-X.Y.Z.tar.gz
sha256sum -c SHA256SUMS --ignore-missing      # macOS: shasum -a 256 -c SHA256SUMS --ignore-missing
tar -xzf vuln-watch-X.Y.Z.tar.gz && cd vuln-watch-X.Y.Z

# 2a. a server you reach over SSH
node watcher/install.mjs server --ssh <ssh alias> --url https://your-site.example --operator you@example.com

# 2b. a site repo, checked every 6 hours by GitHub Actions
node watcher/install.mjs site --site-path ../your-site --url https://your-site.example --operator you@example.com
```

Each release is also signed: `gh attestation verify vuln-watch-X.Y.Z.tar.gz -R KlawsFX/vuln-watch-release`.

`README.md` inside the download lists every option, alert channel and site plugin.
The WordPress plugin is also attached on its own (`vuln-watch-wordpress-X.Y.Z.zip`):
Plugins → Add New → Upload Plugin.

## License

Free for personal and noncommercial use ([PolyForm Noncommercial 1.0.0](LICENSE.md)). Companies and any
commercial use need a paid commercial license, €99 a year per company:
[buy it at klawsfx.com](https://klawsfx.com/tools/vuln-watch). Questions: contact@klawsfx.com. The WordPress plugin is
GPL-2.0-or-later. Security problems: [SECURITY.md](SECURITY.md).

If vuln-watch helps you: [buy me a coffee on Ko-fi](https://ko-fi.com/klawsfx).
