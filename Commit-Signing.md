# Commit signing

Sign your commits. It's a big security win for little effort.

You don't need a GnuPG key, because Git can sign with the SSH key you probably already push with. GitHub's guide to
[signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)
covers the details.

## Set up SSH signing

```bash
# Tell Git to sign with SSH
git config --global gpg.format ssh

# Point Git at your public key
git config --global user.signingkey ~/.ssh/id_ed25519.pub

# Sign every commit by default
git config --global commit.gpgsign true
```

Then add the same public key to GitHub a second time, as a signing key:

1. Go to **Settings** > **SSH and GPG keys** > **New SSH key**.
2. Set **Key type** to **Signing Key**.
3. Paste the contents of the `.pub` file and save.

A key you added earlier as an authentication key doesn't count; GitHub needs it listed as a signing key too.

## Check it works

```bash
git commit --allow-empty -m "chore(ops): test commit signing"
git log --show-signature -1
```

After you push, GitHub marks the commit as **Verified**.

## Related pages

- [Commit conventions](Commit-Conventions) for the message format.
- [Branching and pull requests](Branching-and-Pull-Requests) for where the commits go.
