<div align="center">

<h1>DaemoxCP</h1>

**Native control panels for the [FreeBSD](https://www.freebsd.org)® operating system.**

`FreeBSD 15.1 or later` · `amd64 / arm64` · `AGPL-3.0` · `no Docker, no Linux layer` · `English / Italiano`

</div>

<table>
<tr>
<td width="50%" valign="top">
<h3>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-web/main/docs/images/daemoxcp-web-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-web/main/docs/images/daemoxcp-web-logo-light.svg" alt="DaemoxCP Web" width="240">
  </picture>
</h3>

**A web hosting server.** nginx, PHP in FreeBSD jails (one for each version), MySQL, Let's Encrypt certificates, databases and backups, and Kafka with Debezium for the sites that need it.

[**DaemoxCP-web**](https://github.com/DaemoxCP/DaemoxCP-web) · [Install](https://github.com/DaemoxCP/DaemoxCP-web#installation) · [Releases](https://github.com/DaemoxCP/DaemoxCP-web/releases) · [Security](https://github.com/DaemoxCP/DaemoxCP-web#security-model)
</td>
<td width="50%" valign="top">
<h3>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-mail/main/docs/images/daemoxcp-mail-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-mail/main/docs/images/daemoxcp-mail-logo-light.svg" alt="DaemoxCP Mail" width="240">
  </picture>
</h3>

**A complete mail server.** Postfix, Dovecot, Rspamd, ClamAV and Roundcube, with DKIM, SPF and DMARC written on Cloudflare with one button, or shown to copy for any other DNS, quotas, sending limits and diagnostics.

[**DaemoxCP-mail**](https://github.com/DaemoxCP/DaemoxCP-mail) · [Install](https://github.com/DaemoxCP/DaemoxCP-mail#installation) · [Releases](https://github.com/DaemoxCP/DaemoxCP-mail/releases) · [Security](https://github.com/DaemoxCP/DaemoxCP-mail#security-model-who-runs-as-root-and-why)
</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-web/main/docs/screenshots/en/home.png" alt="The DaemoxCP Web dashboard: the services, the sites and what there is to do on the server"></td>
<td><img src="https://raw.githubusercontent.com/DaemoxCP/DaemoxCP-mail/main/docs/screenshots/en/security.png" alt="The Fail2ban page of DaemoxCP Mail: each check of the server's protection, with its state"></td>
</tr>
</table>

### How they work

- **FreeBSD's own packages and tools**: `pkg`, `rc.d`, `pf`, jails, ZFS boot environments. Each service is part of FreeBSD or one of its packages, with its configuration where FreeBSD expects it. Only Debezium, which is optional, comes from elsewhere.
- **What you write by hand stays**: a configuration file you change yourself is left as it is, and the panel shows it beside its own text, which you can take back with a button.
- **Tested before it is used**: what a panel writes for nginx, the firewall, PHP, Postfix or Dovecot is checked by the program that reads it, and put back when it is refused.
- **Updates with a way back**: a boot environment first, then the update.
- **Signed releases**: the panel checks the Ed25519 signature before it installs a new version.
- **No passwords to sign in to the panels**: a passkey, a one-time code by email, or a code from the server's own console.
- **SSH's settings are never changed.** Root's keys change only when you add or remove one yourself, on a page of DaemoxCP Mail. An address that gets a panel's sign-in wrong too many times is shut out for a while: a new installation leaves SSH out of that, and a button closes it too.
- **Cloudflare is recommended, not required.** Both panels work with it and do much by themselves there; without it, the guides say what changes.

They are two independent panels: install only the one you need, for your sites or for your mail. If you need both, each goes on a machine of its own, virtual ones included.

**On Telegram**: [the news](https://t.me/DaemoxCP) · [the group](https://t.me/DaemoxCPchat), to ask, to help and to say what is missing. Never post passwords, access codes, private keys or your server's address there.

---

<sub>FreeBSD is a registered trademark of The FreeBSD Foundation. DaemoxCP is not affiliated with, sponsored or endorsed by The FreeBSD Foundation. Other names belong to their owners.</sub>

<sub>**Created by Pietro Giuseppe D'Amico.**</sub>
