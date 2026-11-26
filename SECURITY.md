# Security

Tresor keeps SSH keys and env values, so holes matter. Finding one is welcome.

## Reporting

- **Something that puts people's secrets at risk:** report it privately first —
  [Report a vulnerability](https://github.com/nktrchk/tresor.public/security/advisories/new) (GitHub's private form).
  Say what you did, what you expected and what happened; a few lines that reproduce it are worth more than a long text.
- **Everything else** (a wrong word in a prompt, a hardening idea, a doubt): a normal
  [issue](https://github.com/nktrchk/tresor.public/issues).

This is a small project without a company's security team behind it. Reports are read and answered, but there
is no bounty and no promised time.

## What is in scope

What Tresor says it does, in [GUIDE.md](GUIDE.md) → Cryptography, and fails to do. For example: a value read
without Touch ID, a ciphertext that opens under another name, a prompt that can be made to say something other
than what is being signed or run, a way to make Tresor replace its chip keys, a backup that opens without its
passphrase.

## What is known and not a hole

These are written down in [GUIDE.md](GUIDE.md) → "What it does not protect against":

- A program you approved has the values while it runs, and so do other programs running as you.
- Any program running as you can show its own Touch ID prompt.
- Whoever knows the Mac's password can approve: "Touch ID" means Touch ID or the password.
- Names (vault, service, env, NAME) and the use logs are not encrypted. Only values are.
- The checks for AI coding agents keep values out of a conversation by accident. They are not a wall.

## Checking a download

Releases are signed with the Developer ID of Ciao Apps LTD (team `K3888588J2`) and notarized by Apple:

```sh
codesign -dv --verbose=2 /Applications/Tresor.app     # TeamIdentifier=K3888588J2
spctl -a -t exec -vv /Applications/Tresor.app         # source=Notarized Developer ID
```

The web page shows the sha256 of each release's zip: `shasum -a 256 Tresor-<version>.zip`.
