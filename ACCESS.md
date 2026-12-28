# ACCESS — gooseberry (private)

This repo is **private**. If it is ever made public: rotate the Prized API key (dashboard →
Workspace → API keys), regenerate the phone-access password, and delete this file first.

## SSH (phone-access relay via own domain)

```bash
ssh -p 22 gooseberry@ssh1.zerion.us.ci
```

- Password: `dms_263da837c9a5ef744dbd5a3abc3bfb0dfd685d1513084114ec5bfeb90d8a35d7`
  (shown once in dashboard → box Settings → Phone access; Regenerate/Revoke there)
- Direct relay: `ssh -p 22 gooseberry@ssh.prized.dev` (same password)
- DNS: `ssh1.zerion.us.ci` CNAME → `ssh.prized.dev` (DNS only)
- Lands as user `iam`; `sudo -i` for root.

## Prized CLI

```bash
curl -fsSL https://prized.dev/install.sh | sh
printf '%s' 'dcp_1c6cfa21d605eea6abee983b0c2680d2eb6877f2c014de92' | prized login --token-stdin
prized ssh gooseberry
```

- Account: `iamsub045@gmail.com`
- API key `dcp_1c6cfa21d605eea6abee983b0c2680d2eb6877f2c014de92` — expires 2027-12-22
- Box: `gooseberry` · id `520d6d3f-64a5-48ab-b1df-75bd846000b7` · Micro · eu-central-1

## 24/7

- auto-pause: off
- keep-awake: `prized exec gooseberry --detach --keep-awake -- sleep infinity`
- current process: `p_c13d60f56458` (pid 5577, `sleep infinity`)
