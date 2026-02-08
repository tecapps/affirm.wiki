## Authentication

Using [the `secrets` repo](Secrets), dump `secrets.yaml` out to your terminal.

```bash
sops decrypt secrets.yaml
```

It will look something like this:

```yaml
affirm:
    cloudflare:
        account_id: x
        d1:
            database_ids:
                production: x
                staging: x
            api_token: x
```

F