# SSH key lifecycle: create, protect, rotate and revoke

SSH keys replace passwords for logging in to your servers. This tutorial covers the whole life of a key: creating it, protecting it with a passphrase, using it through `ssh-agent`, rotating it and removing it when it is no longer needed.

## 1. Create a key

Use Ed25519, which is short, fast and secure:

```bash
ssh-keygen -t ed25519 -C "you@yourmachine" -f ~/.ssh/id_ed25519
```

- Set a **passphrase** when asked. It encrypts the private key on disk.
- The private key is `~/.ssh/id_ed25519`. **Never share or copy it off your machine.**
- The public key is `~/.ssh/id_ed25519.pub`. It is safe to share.

Check the file permissions. `ssh` refuses keys that other users can read:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

## 2. Install the public key on a server

The easiest way:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@server-address
```

Or append it by hand on the server, to `~/.ssh/authorized_keys` of the user you log in as:

```bash
cat ~/.ssh/id_ed25519.pub | ssh ubuntu@server-address 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```

Then test the key, and only after it works, disable password logins on the server (see [ssh_server.md](./ssh_server.md)).

## 3. Use the key comfortably with ssh-agent

Load the key once per session, so you type the passphrase only once:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l          # list loaded keys
```

On a desktop, the keyring usually does this for you.

Store the host and key choice in `~/.ssh/config`:

```
Host home-server
    HostName 10.8.0.1
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Then `ssh home-server` is enough.

## 4. Change the passphrase

You do not need to create a new key to change the passphrase:

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519
```

## 5. Rotate a key

Rotate when you change machines, when a key may have been exposed, or on a schedule you choose:

1. Create the new key (section 1) with a new comment, for example `you@yourmachine-2026`.
2. Add its public key to every server, next to the old one (section 2).
3. Test logging in with the new key: `ssh -i ~/.ssh/id_ed25519_new user@server`.
4. Remove the old public key from each server's `authorized_keys` (section 6).
5. Delete the old private key from your machines, and from any backup you no longer need.

## 6. Revoke a key

Remove the key's line from `authorized_keys`. Find it by its comment:

```bash
grep -n "you@yourmachine" ~/.ssh/authorized_keys
sed -i '/you@yourmachine/d' ~/.ssh/authorized_keys
```

Check the result with `cat ~/.ssh/authorized_keys`. Then log in with the old key to confirm it is refused.

If a private key may have leaked, revoke it on every server first, then create a new key.

## 7. Back up keys safely

- Keep an encrypted copy of `~/.ssh/id_ed25519` in a password manager or an encrypted volume, never in a plain cloud folder or a Git repository.
- Keep the passphrase somewhere separate from the key.
- Make sure the backup is also readable only by you.

## 8. Troubleshooting

| Symptom | Check |
| --- | --- |
| `Permission denied (publickey)` | The public key is in the server's `authorized_keys` for the same user; `chmod` in section 1 |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600` on the private key |
| Asks for a password although the key works | Server's `PubkeyAuthentication yes`; `ssh -v` shows which method is tried |
| Wrong key is offered | Add `IdentitiesOnly yes` to the host entry in `~/.ssh/config` |
