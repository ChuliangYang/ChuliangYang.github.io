# Tesla Fleet API GitHub Pages Host

This repository hosts the public key and OAuth callback page for a personal Tesla Fleet API application.

## Tesla Developer Dashboard Values

Use these values after publishing this repository as `ChuliangYang/ChuliangYang.github.io`:

```text
Allowed Origin URL:
https://chuliangyang.github.io

Redirect URI:
https://chuliangyang.github.io/callback.html

Public key URL:
https://chuliangyang.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem

Partner registration domain:
chuliangyang.github.io

Virtual key pairing URL:
https://tesla.com/_ak/chuliangyang.github.io
```

## Security

Only the public key belongs in this repository. Keep `tesla-private-key.pem`, Tesla client secrets, refresh tokens, and access tokens out of GitHub.

## Publish

Create a public GitHub repository named:

```text
ChuliangYang.github.io
```

Then from this folder:

```powershell
git init -b main
git add .
git commit -m "Add Tesla Fleet API Pages host"
git remote add origin https://github.com/ChuliangYang/ChuliangYang.github.io.git
git push -u origin main
```

After GitHub Pages comes online, verify:

```text
https://chuliangyang.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

## Local Helper Files

The private key and helper scripts are in the sibling local folder:

```text
../tesla-fleet-private
```
