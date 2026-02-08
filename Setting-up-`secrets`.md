## Get the `secrets` repo

Clone `git@github.com:tecapps/secrets.git`.

```bash
# trust the mise config
mise trust

# install the packages defined by the config
mise install
```

This will install `age` and `sops`, both of which you'll need.

## `age`

Generate yourself an `age` key. Doesn't matter where you write the file, as it's going in `.env` anyway.

```bash
# writes to stdout
age-keygen

# writes to a file
age-keygen -o /path/to/file
```

Then copy `.env.example` to `.env`.

```bash
cp .env.example .env
```

Then edit `.env` and put your `age` secret key (beginning `AGE-SECRET-KEY-`) into `SOPS_AGE_KEY`.

```properties
SOPS_AGE_KEY=AGE-SECRET-KEY-xxxxxxxxxxxxxx
```

> [!WARNING]
>
> Back up your `age` key somewhere! A password manager is a good choice.

Next, contact Dave with your `age` _public key_ (eg `age1x6720me...`) to get it added to the list.

Once that's done, and everything is in place, pull the repo.

```bash
git pull
```

If your key has been added, you can then do

```bash
sops edit secrets.yaml
```

which will open the unencrypted `secrets.yaml` in whichever editor is configured for `$EDITOR`. When you save and exit, it will be re-encrypted. Then you can commit and push:

```bash
git add -A .
git commit -am 'add some secret'
git push
```

If you use the `sops edit` flow, plaintext never exists in the repo path, so it is _always safe to commit_.

