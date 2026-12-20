# [Backblaze B2 CLI](https://www.backblaze.com/docs/cloud-storage-command-line-tools)

Show current account info:

```bash
backblaze-b2 account get
```

Authorize an account with credentials (i.e. log in):

```bash
backblaze-b2 account authorize <applicationKeyId> <applicationKey>
```

Sync current folder to B2:

```bash
backblaze-b2 sync . b2://<bucket name>/<destination folder>
```

Note: Create the destination folder in the bucket ahead of time. Then press the "Sync" button in B2 after for the files to show up.
