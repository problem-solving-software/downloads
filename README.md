# Downloads

Mac apps from Marvin Services Ltd. This repository holds the downloads, their checksums and
the licence notices. It holds no source code.

| App | What it does | Needs | Download |
|---|---|---|---|
| **VibeAdmin** | A Mac console for looking after machines over SSH. It shows the health of your Macs, Linux, Windows and Synology machines and runs maintenance checks. Its optional assistant shows every command and by default asks before it runs one. | Apple silicon Mac, macOS 27 or later | [VibeAdmin 0.1.0](../../releases/tag/vibeadmin-v0.1.0) |

VibeAdmin 0.1.0 is a free beta. Expect changes between versions, and read the known limits in
the release's notes.

## Install

**VibeAdmin.** Download `VibeAdmin-0.1.0.zip`, expand it and drag VibeAdmin to Applications.
The machines you manage need SSH access from your Mac; VibeAdmin uses the OpenSSH client
included with macOS. The first time it connects to a machine on your own network, macOS asks
for Local Network access: choose Allow. The assistant is optional: agent tasks need Claude
Code or Codex CLI, installed and signed in on the Mac.

VibeAdmin does not update itself. To update, download the newer version here, quit the app
and replace the copy in Applications.

## Check a download

Each release lists a SHA-256 checksum file next to the download.

```sh
cd ~/Downloads
shasum -a 256 -c VibeAdmin-0.1.0.zip.sha256
spctl --assess --type execute --verbose /Applications/VibeAdmin.app
```

`shasum` must print `OK`. `spctl` must print `accepted` and `source=Notarized Developer ID`.
Safari may unpack the ZIP by itself and move it to the Trash; put it back in Downloads for the
first check. Do not open a download that fails either check; report it as described under
Security.

## Problems and questions

Open an issue with the form in this repository, or write to **contact@marvin.mt**. Leave out
host names, addresses, user names, passwords, keys and tokens: issues are public. Replace real
names with examples such as `server-1` and `192.0.2.10`.

## Security

Report a vulnerability privately to **contact@marvin.mt** or with this repository's
**Security → Report a vulnerability** form, not in a public issue. See [SECURITY.md](SECURITY.md).

## Licence

VibeAdmin is distributed under the [MIT License](LICENSE), copyright Marvin Services Ltd.
It includes third-party work listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md); the
full licence texts are in [licenses/](licenses) and inside the app bundle.

Mac and macOS are trademarks of Apple Inc. Other product and company names are their owners'
trademarks; no endorsement is implied.
