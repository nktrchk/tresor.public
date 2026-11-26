# Tresor — guide

Tresor is a menu bar app for one Mac. It keeps two kinds of secrets and asks for Touch ID before either is used:

- **SSH keys** that live inside the Mac's security chip and can never be copied out.
- **Env values** (API keys, database URLs — what you would put in a `.env` file), handed to a program only after
  your touch.

No account, no cloud, no network, no third-party code. Needs macOS 15+ on a Mac with Apple silicon.
Install: open the app; it moves itself to Applications and
sets itself up (details: `INSTALL.md`).

## Concepts

| | |
|---|---|
| **Secure Enclave** ("the chip") | A separate processor in the Mac that makes and holds keys. It will sign or decrypt for you, but never gives a key out — not to Tresor, not to you. |
| **SSH key** | A key made in the chip. Tresor is the *SSH agent*: `ssh` and `git` ask Tresor, Tresor asks the chip, the chip asks for your finger. |
| **Vault** | A named set of env values, e.g. `work`, `private`. One file per vault. |
| **Service / env / NAME** | Where a value sits in a vault: `api` / `staging` / `DATABASE_URL`. The env is optional. |
| **Protected / open** | A protected value needs Touch ID to read. An open one doesn't — for settings that aren't secret. |
| **"Touch ID"** | Always means Touch ID *or the Mac's password*. |

## SSH keys

1. Tresor → **+** → **New SSH key**. Copy its public key to the server (`~/.ssh/authorized_keys`) or GitHub.
2. At the end of `~/.ssh/config`:

   ```
   Host *
     IdentityAgent ~/.ssh/keys/agent.sock
   ```

3. Use `ssh` and `git` as always. A prompt appears: *"let ssh use the key "laptop" for myserver to log in as
   root"*. The last part ("to log in as root", "to sign a git commit") is read from what is actually being signed.

The menu bar icon shows a green dot while the agent is on; its switch turns the agent off. A key can't be backed
up or moved: a new Mac gets new keys. Agent forwarding (`ssh -A`) is off unless you switch it on in the menu.

## Env values

```sh
tresor vault  work                              # a new vault (or: + → New vault… in the window)
tresor create work api staging                  # paste your .env lines (not shown), then Ctrl-D
tresor set    work api staging STRIPE_KEY       # one value, typed hidden
tresor list   work                              # names only — never values
tresor run    work api staging -- npm start     # Touch ID once; the program gets the values as variables
tresor run    --only DATABASE_URL work api staging -- ./migrate.sh     # just the values a command needs
tresor show   work api staging                  # print values, in your own terminal only
tresor log                                      # what was run with your values, and who asked
tresor backup work                              # one encrypted file in ~/.secret-backups, passphrase of 8 random words
tresor backup-to me@myserver:~/tresor-backups   # optional: backups are also copied there over ssh
tresor import work secrets-work-….csec          # on a new Mac
```

The same in the window: add, copy (the clipboard is cleared after 30 s), show for 20 s, edit, delete, filter (⌘F).
A click on a value's name copies the name. The pencil (under the pointer, or right-click → Edit…) changes the name,
the value, or whether it needs Touch ID — after one Touch ID.

The `run` prompt names the values, the whole command and who asked — that prompt is where you decide. The
program's output is filtered: a value that appears in it is printed as `«NAME»`.

## Cryptography

Only Apple's own libraries: CryptoKit, Security, LocalAuthentication, CommonCrypto.

| What | How |
|---|---|
| SSH key | ECDSA P-256 (`ecdsa-sha2-nistp256`), generated in the Secure Enclave. On disk: only the chip's wrapped form of the key, useless on any other Mac. Access rule set at creation: this device only, usable only while unlocked, and — if you chose Touch ID — user presence for every signature. The chip enforces the rule, not the app. |
| Env value | Two P-256 key-agreement keys in the Secure Enclave: one that needs user presence (protected values), one that doesn't (open values). To store a value: a fresh one-time P-256 key → ECDH with the chip key's public half → HKDF-SHA256 (salt: the one-time public key; info: vault and name) → AES-256-GCM. Stored: the one-time public key and the ciphertext. Storing needs only a public key; reading needs the chip, so it needs your touch. Because vault and name go into the key, a ciphertext can't be moved to another name. |
| One touch, many values | An approved `LAContext` is passed to the chip for one command and invalidated as soon as the values are read. |
| Backup file | AES-256-GCM under a key from PBKDF2-HMAC-SHA256, 600,000 rounds, 16-byte random salt. The suggested passphrase is 8 words drawn without bias from macOS's word list (74,947 words ≈ 130 bits). |
| Randomness | `SecRandomCopyBytes` (the system's generator) and CryptoKit. |
| The app itself | Signed with an Apple Developer ID (Ciao Apps LTD) and notarized, with hardened runtime: macOS won't load another program's code into it. |

Everything is in `~/Library/Application Support/Tresor`, readable only by you.

## What it does not protect against

- **A program you approved.** It has the values while it runs; so do other programs of yours that look at its
  environment. Tresor decides *whether* a program gets a value, not what the program does with it.
- **A program that asks for your touch under a false name.** Anything running as you can show its own Touch ID
  prompt. Read the prompt; approve only what you started.
- **Someone who knows your Mac's password.** It works wherever Touch ID does.
- **Names.** Vault, service, env and value names, and the logs of what was used, are not encrypted — only values.
- **AI coding agents, fully.** In an AI chat `show`, `export` and `run --raw` are refused, more of the output is
  blanked and the prompt says "an AI chat". That prevents accidents. An agent that picks the command picks the
  program, and a program that has a value can get it out. Give agents keys that are cheap to lose.
- **A lost Mac's SSH keys.** They are gone with the chip, by design. Keep a second way into your servers.
