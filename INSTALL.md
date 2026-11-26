# Tresor — install

What Tresor is, how to use it and what cryptography it applies: `GUIDE.md`.

You need a Mac with Apple silicon and macOS 15 or newer.

## The simple way

1. Unzip the download and open **Tresor**.
2. It offers to move itself to the Applications folder and reopens from there.
3. On the welcome screen, choose what it sets up, and click **Set up**:
   - start when you log in (the SSH agent runs only while Tresor does),
   - the `tresor` command: a link at `~/bin/tresor`,
   - one line at the end of `~/.zshrc` so your shell finds `~/bin`, if it doesn't already,
   - always: a link `~/.ssh/keys/agent.sock` to the SSH agent.

Nothing needs your password. Tresor is signed with the Developer ID of Ciao Apps LTD (team K3888588J2) and notarized
by Apple, so macOS opens it without questions. To check yourself: `codesign -dv --verbose=2 /Applications/Tresor.app`.

Then, in Tresor:

1. **SSH keys:** + → New SSH key. They are made inside this Mac's chip and can't be copied from another Mac. Put the
   public key on the servers / GitHub it should open.
2. **SSH config**, at the end of `~/.ssh/config` (the Setup screen has it with a Copy button):

   ```
   Host *
     IdentityAgent ~/.ssh/keys/agent.sock
   ```

3. **Env values:** + → New vault…, then add values — or bring them from a backup made on another Mac:
   `tresor import work secrets-work-….csec` (asks for that backup's passphrase).

## Remove it

Quit Tresor, switch it off under System Settings → General → Login Items, then delete `/Applications/Tresor.app`,
`~/bin/tresor`, `~/.ssh/keys/agent.sock`, the Tresor line in `~/.zshrc` and, if there,
`~/Library/LaunchAgents/com.ciaoapps.tresor.plist`. Your keys and values are in
`~/Library/Application Support/Tresor`: deleting that folder deletes them for good.
