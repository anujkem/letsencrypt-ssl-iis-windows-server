# Let's Encrypt SSL on IIS with win-acme

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![IIS](https://img.shields.io/badge/IIS-5E5E5E?style=for-the-badge)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)

Free SSL for one subdomain on an IIS site, using win-acme v2.4.1. The examples use `new.demo.com` on site ID 11 at `192.168.60.8`. Swap in your own values.

> [!IMPORTANT]
> win-acme v2.4 defaults to ZeroSSL on new installs. Every command here passes `--baseuri` so the certificate comes from Let's Encrypt.

## Before you start

- [ ] The subdomain's public A record points to your server
- [ ] Public port 80 is forwarded to the site's private IP
- [ ] The firewall allows inbound 80 and 443
- [ ] Any HTTP to HTTPS redirect excludes `/.well-known/acme-challenge/`
- [ ] PowerShell is open with Run as Administrator

```powershell
nslookup new.demo.com 8.8.8.8
```

## Install win-acme

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
mkdir C:\win-acme
cd C:\win-acme
Invoke-WebRequest -Uri "https://github.com/win-acme/win-acme/releases/download/v2.4.1/win-acme.v2.4.1.2444.x64.pluggable.zip" -OutFile wacs.zip
Unblock-File .\wacs.zip
Expand-Archive wacs.zip -DestinationPath .\win-acme.v2.4.1.2444.x64.pluggable -Force
cd .\win-acme.v2.4.1.2444.x64.pluggable
.\wacs.exe --version
```

If the output says `Running as limited user`, reopen PowerShell as Administrator.

> [!CAUTION]
> The renewal task runs `wacs.exe` from this folder. Do not move, rename or delete it.

## Find the site ID

In IIS Manager (`inetmgr`), click Sites. The ID column shows each site's ID. It is also under Advanced Settings for the site.

![Site list](images/01-site-list.png)

Or in PowerShell:

```powershell
Import-Module WebAdministration
Get-Website | Select Name, ID
```

## Get the certificate

Run the test first. It uses the Let's Encrypt staging server, so it cannot hit rate limits.

```powershell
.\wacs.exe --test --baseuri https://acme-staging-v02.api.letsencrypt.org/ --target manual --host new.demo.com --installation iis --installationsiteid 11 --emailaddress REAL_EMAIL@gmail.com --accepttos
```

When it shows `Authorization result: valid`, run the real one:

```powershell
.\wacs.exe --baseuri https://acme-v02.api.letsencrypt.org/ --target manual --host new.demo.com --installation iis --installationsiteid 11 --emailaddress REAL_EMAIL@gmail.com --accepttos
```

![Successful run](images/03-wacs-success.png)

win-acme adds the https binding with SNI and creates the renewal task. If the site already had a certificate, note its hash first with `Get-WebBinding -Name "SITE_NAME" -Protocol https`, because the new one replaces it.

## Verify

```powershell
Get-WebBinding -Name "SITE_NAME" -Protocol https | Select bindingInformation, certificateHash
Get-ChildItem Cert:\LocalMachine\WebHosting | Where-Object Subject -like "*new.demo.com*" | Select Subject, Issuer, NotAfter
.\wacs.exe --list
```

The issuer should be Let's Encrypt. If it says ZeroSSL, the `--baseuri` flag was missing.

![Certificate in the browser](images/04-browser-cert.png)

## Renewal

### When it happens

A certificate lasts 90 days. The scheduled task `win-acme renew (acme-v02.api.letsencrypt.org)` runs every day at 09:00 and renews the certificate once it is about 55 days old. For a certificate issued on 2 Dec, that means it renews after 26 Jan and would expire on 2 Mar if nothing renewed it.

You do not need to do anything while it works. Renewal needs port 80 open, the server switched on and the win-acme folder in place.

### Check it once a month

```powershell
.\wacs.exe --list
Get-ScheduledTaskInfo -TaskName "win-acme renew (acme-v02.api.letsencrypt.org)" | Select LastRunTime, LastTaskResult, NextRunTime
Get-ChildItem Cert:\LocalMachine\WebHosting | Where-Object Subject -like "*new.demo.com*" | Select Subject, NotAfter
```

`LastTaskResult` should be `0`. After the 55 day mark, `NotAfter` should move about 90 days forward. If it still shows the old date a week after the renewal date, renew by hand.

### Renew by hand

Do this if the task failed, port 80 was closed for a while, or the server was off on the renewal date.

```powershell
cd C:\win-acme\win-acme.v2.4.1.2444.x64.pluggable
.\wacs.exe --renew
```

This renews only the certificates that are due. To renew one that is not due yet, add `--force`:

```powershell
.\wacs.exe --renew --force
```

Use `--force` sparingly. Let's Encrypt allows 5 duplicate certificates per week for the same hostname.

### If renewal keeps failing

Read the newest log in `C:\ProgramData\win-acme\acme-v02.api.letsencrypt.org\Log`. The usual causes are a closed port 80, a changed NAT rule, a redirect rule that blocks `/.well-known/acme-challenge/`, or a moved win-acme folder.

## Another subdomain

Add the DNS record, forward port 80, then run the same command with the new host and site ID. The email is not needed again.

```powershell
.\wacs.exe --baseuri https://acme-v02.api.letsencrypt.org/ --target manual --host api.demo.com --installation iis --installationsiteid 12 --accepttos
```

## Troubleshooting

| Problem | Fix |
|---|---|
| 404 on acme-challenge | Exclude the challenge path from the redirect rule |
| Timeout or connection refused | Check the port 80 NAT rule and the firewall |
| DNS error | Check the A record with `nslookup host 8.8.8.8` |
| Too many certificates | Rate limit. Wait a week and use test mode |
| Issuer shows ZeroSSL | Add `--baseuri https://acme-v02.api.letsencrypt.org/` |
| Download fails | Run the TLS 1.2 line first |
| Renewal fails | Open port 80, make sure the folder is still there, read the log |

## Rollback

Bind the old certificate back, using the hash you saved:

```powershell
$b = Get-WebBinding -Name "SITE_NAME" -Protocol https -HostHeader "new.demo.com"
$b.AddSslCertificate("OLD_CERT_HASH", "My")
```

To stop renewing a certificate:

```powershell
.\wacs.exe --cancel --friendlyname "[Manual] new.demo.com"
```

## License

MIT
