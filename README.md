<p align="center">
  <img src="data/web/img/cow_mailcow.svg" alt="mailcow" width="120">
</p>

<h1 align="center">mailcow: dockerized</h1>

<p align="center"><b>The open-source mail server with the "moo"</b> 🐮 + 🐋 = 💕<br><sub>Open source, GPL-3.0, since 2016</sub></p>

mailcow: dockerized combines Postfix, Dovecot, Rspamd, SOGo and more into one complete mail server with webmail, calendars, contacts and spam protection. Docker-based, with a modern web interface, on your own server.

## What's inside

Proven open source components, preconfigured and updated together.

<table>
  <tr><td><b>Postfix</b><br><sub>Mail transfer agent</sub></td><td><b>Dovecot</b><br><sub>IMAP, POP3 and Sieve</sub></td><td><b>Rspamd</b><br><sub>Spam filter and DKIM</sub></td><td><b>SOGo</b><br><sub>Webmail, calendar and contacts</sub></td></tr>
  <tr><td><b>ClamAV</b><br><sub>Virus scanner</sub></td><td><b>MariaDB</b><br><sub>Database</sub></td><td><b>Redis</b><br><sub>Cache and settings</sub></td><td><b>Nginx</b><br><sub>Web server</sub></td></tr>
  <tr><td><b>Unbound</b><br><sub>DNSSEC resolver</sub></td><td><b>ACME</b><br><sub>Let's Encrypt certificates</sub></td><td><b>Netfilter</b><br><sub>Brute-force protection</sub></td><td><b>Olefy</b><br><sub>Office macro scanner</sub></td></tr>
</table>

### Why so many containers?

- **Proven software:** Postfix, Dovecot and Rspamd, hardened over decades, not reimplemented.
- **Isolated:** if the web interface or virus scanner fails, mail keeps flowing.
- **Targeted updates:** a fix in one component means one new image.
- **Familiar:** every component is configured as usual, your know-how applies.
- **Optional:** turn off ClamAV, SOGo, full-text search or Olefy in `mailcow.conf`.

The containers add almost no overhead, most memory goes to ClamAV and full-text search.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [mailcow-dockerized-x64.7z](../../releases) | Run installer → launch mailcow |
| **Linux x64** | [mailcow-dockerized-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [mailcow-dockerized-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Updates

mailcow is released monthly (`YYYY-MM`), with revisions for fixes (`YYYY-MMa`, `YYYY-MMb` and so on). Update in your mailcow directory:

```bash
./update.sh
```

All changes are in the release notes, options and details in the update guide. New features can be tested in the `nightly` branch first; nightly is for testing only.

## License

mailcow itself is released under the GNU General Public License, Version 3. It makes use of various open-source software with their own licenses; please make sure you agree with them before using mailcow.

mailcow is a registered word mark of The Infrastructure Company GmbH, Parkstr. 42, 47877 Willich, Germany. The project is managed and maintained by The Infrastructure Company GmbH.

Originated from @andryyy (André).
