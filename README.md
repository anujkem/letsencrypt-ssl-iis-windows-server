# Let's Encrypt SSL on IIS with win-acme

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![IIS](https://img.shields.io/badge/IIS-5E5E5E?style=for-the-badge)
![.NET Core](https://img.shields.io/badge/.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Free SSL](https://img.shields.io/badge/SSL-Free_%7C_Auto--renew-16a34a?style=for-the-badge)

This guide installs a free Let's Encrypt certificate on a .NET Core site running in IIS, using win-acme (`wacs.exe`). It covers the install, the first run, issuing the certificate, verifying it, renewal, precautions and rollback.

It assumes IIS and your site are already running. The examples use these dummy values, so swap in your own subdomain, site ID and IP.

| Subdomain | IIS site | Site ID | IP |
|---|---|---|---|
| `new.demo.com` | Demo_Web_Site | 11 | 192.168.60.8 |
| `api.demo.com` | Demo_Api_Site | 12 | 192.168.60.9 |

> [!NOTE]
> A Let's Encrypt certificate lasts 90 days. win-acme issues it, adds the 443 binding in IIS and creates a scheduled task for renewal. The .NET Core app needs no changes because IIS terminates TLS.

## Contents

Setup:

1. [Before you start](#1-before-you-start)
2. [How it works](#2-how-it-works)
3. [Download and install win-acme](#3-download-and-install-win-acme)
4. [Where files live](#4-where-files-live)
5. [First run and the menu](#5-first-run-and-the-menu)

Getting the certificate:

6. [Find the site ID](#6-find-the-site-id)
7. [Back up the old certificate](#7-back-up-the-old-certificate)
8. [Add a hostname binding on port 80](#8-add-a-hostname-binding-on-port-80)
9. [Try it in test mode](#9-try-it-in-test-mode)
10. [Issue the real certificate](#10-issue-the-real-certificate)
11. [Verify](#11-verify)

Afterwards:

12. [Auto renewal](#12-auto-renewal)
13. [Adding another subdomain](#13-adding-another-subdomain)
14. [Multiple domains and wildcards](#14-multiple-domains-and-wildcards)
15. [Updating or removing win-acme](#15-updating-or-removing-win-acme)
16. [Precautions](#16-precautions)
17. [Errors and fixes](#17-errors-and-fixes)
18. [Rollback](#18-rollback)
19. [Cheat sheet](#19-cheat-sheet)

## 1. Before you start

Check each item below. A miss here is the usual reason validation fails.

- [ ] The site runs in IIS and opens at `http://new.demo.com`
- [ ] The subdomain's public A record points to your server's public IP
- [ ] Port 80 on the public IP is forwarded (NAT) to the site's private IP, for example 192.168.60.8
- [ ] Windows Firewall allows inbound 80 and 443
- [ ] If an HTTP to HTTPS redirect rule exists, it excludes `/.well-known/acme-challenge/`
- [ ] The server can reach `acme-v02.api.letsencrypt.org` and `github.com`
- [ ] PowerShell is open with Run as Administrator

```powershell
nslookup new.demo.com 8.8.8.8
Test-NetConnection acme-v02.api.letsencrypt.org -Port 443
```

The second command should return `TcpTestSucceeded : True`.

Test port 80 from outside your network, such as a phone on mobile data. A test from the same LAN can give wrong results because of NAT.

## 2. How it works

1. You tell win-acme which hostname you want a certificate for.
2. win-acme asks Let's Encrypt for the certificate.
3. Let's Encrypt requests `http://new.demo.com/.well-known/acme-challenge/...` from the internet to confirm you control the domain. This is HTTP-01 validation.
4. Once validation passes, win-acme stores the certificate in the Windows `WebHosting` certificate store.
5. win-acme adds an https binding for that hostname in IIS, with SNI turned on.
6. It also creates a scheduled task that runs daily and renews the certificate before it expires.

The whole flow depends on port 80 being reachable from the public internet.

## 3. Download and install win-acme

win-acme has no installer. You extract a zip and run it from a folder.

Create the folder and turn on TLS 1.2. Older servers can fail the download without it.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
mkdir C:\win-acme
cd C:\win-acme
```

Download the zip:

```powershell
Invoke-WebRequest -Uri "https://github.com/win-acme/win-acme/releases/download/v2.2.9.1701/win-acme.v2.2.9.1701.x64.trimmed.zip" -OutFile wacs.zip
```

If the link has changed, get the latest release from https://github.com/win-acme/win-acme/releases.

The release page offers two builds:

| Build | When to use it |
|---|---|
| `x64.trimmed` | Normal use. It is smaller and needs no separate .NET install |
| `x64.pluggable` | When you need DNS or other validation plugins, for example Cloudflare for wildcard certificates |

Unblock and extract the zip:

```powershell
Unblock-File .\wacs.zip
Expand-Archive wacs.zip -DestinationPath .\win-acme.v2.2.9.1701.x64.trimmed -Force
cd .\win-acme.v2.2.9.1701.x64.trimmed
dir
```

The folder should contain these files:

| File | Purpose |
|---|---|
| `wacs.exe` | The program |
| `settings_default.json` | Default settings. Do not edit it |
| `Scripts` | Sample installation scripts |
| `public_suffix_list.dat` | List of domain suffixes |
| `Web_Config.xml` | Config used for HTTP validation |
| `version.txt` | Version information |

Check the version:

```powershell
.\wacs.exe --version
```

> [!CAUTION]
> The renewal task runs the `wacs.exe` in this exact folder. If you delete, rename or move the folder, auto renewal stops. Put the folder in its final location before you request the first certificate.

## 4. Where files live

| Item | Location |
|---|---|
| Program (wacs.exe) | `C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed` |
| Config, ACME account and renewal data | `C:\ProgramData\win-acme` |
| Logs | `C:\ProgramData\win-acme\acme-v02.api.letsencrypt.org\Log` |
| Certificate | Certificate store `LocalMachine\WebHosting` |
| Renewal task | Task Scheduler, `win-acme renew (acme-v02.api.letsencrypt.org)` |

Back up `C:\ProgramData\win-acme`. It holds the ACME account key and the data for every renewal.

## 5. First run and the menu

```powershell
.\wacs.exe
```

![win-acme main menu](images/05-wacs-menu.png)

On the first run win-acme connects to Let's Encrypt (you will see `Connection OK!`) and creates its config in `C:\ProgramData\win-acme`. The menu options are:

| Key | What it does |
|---|---|
| `N` | Create a certificate with default settings. This is enough for most cases |
| `M` | Create a certificate with full options, where you pick validation, key type and installation yourself |
| `R` | Run any renewals that are due |
| `A` | List and manage existing renewals |
| `O` | More options, such as account, email, settings and the scheduled task |
| `Q` | Quit |

This run is only to look around, so press `Q` to leave. The ACME account is created when you request your first certificate and accept the terms.

> [!TIP]
> Option numbers inside the menus change between versions. Read the option text and pick by name.

## 6. Find the site ID

```powershell
Import-Module WebAdministration
Get-Website | Select Name, ID, @{n='Bindings';e={$_.Bindings.Collection.bindingInformation -join ' | '}}
```

![PowerShell output listing the sites](images/01-site-list.png)

The ID in the highlighted row (11) goes into `--installationsiteid`. A binding is written as `IP:Port:Hostname`. An empty hostname means any hostname is accepted on that IP and port.

In the GUI, press `Win + R`, run `inetmgr`, select the site under Sites and click Bindings on the right.

## 7. Back up the old certificate

If the site already has an https certificate, win-acme replaces it. Note the hash first.

```powershell
Get-WebBinding -Name "Demo_Web_Site" -Protocol https | Select bindingInformation, certificateHash
& "$env:windir\system32\inetsrv\appcmd.exe" add backup "before-letsencrypt"
```

To see the old certificate's details and export a PFX copy:

```powershell
Get-ChildItem Cert:\LocalMachine\My, Cert:\LocalMachine\WebHosting | Where-Object Thumbprint -eq "OLD_HASH" | Select Subject, Issuer, NotAfter

$pwd = ConvertTo-SecureString "StrongPass123" -AsPlainText -Force
Export-PfxCertificate -Cert "Cert:\LocalMachine\My\OLD_HASH" -FilePath "C:\Backup\new-old.pfx" -Password $pwd
```

Skip this step if the site has no certificate yet.

## 8. Add a hostname binding on port 80

Validation can pass without it, but it is better to have an http binding that carries the hostname.

In the GUI, open Bindings, select the http row, click Edit and enter `new.demo.com` as the host name.

![IIS Site Bindings dialog](images/02-site-bindings.png)

In PowerShell, set the hostname on the existing binding:

```powershell
Set-WebConfigurationProperty -Filter "/system.applicationHost/sites/site[@name='Demo_Web_Site']/bindings/binding[@protocol='http' and @bindingInformation='192.168.60.8:80:']" -Name bindingInformation -Value "192.168.60.8:80:new.demo.com"
```

To add a new binding instead:

```powershell
New-WebBinding -Name "Demo_Web_Site" -Protocol http -IPAddress "192.168.60.8" -Port 80 -HostHeader "new.demo.com"
```

Check the result:

```powershell
Get-WebBinding -Name "Demo_Web_Site" | Select protocol, bindingInformation
```

> [!WARNING]
> If you replace the empty-hostname binding, `http://192.168.60.8` stops reaching this site. If anyone uses the IP directly, use Add to create a second binding and leave the original alone.

## 9. Try it in test mode

For a first certificate, run test mode. `--test` uses the Let's Encrypt staging server, so it does not count against rate limits. The certificate it makes shows as untrusted in browsers, which is expected.

```powershell
cd "C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed"
.\wacs.exe --test --target manual --host new.demo.com --installation iis --installationsiteid 11 --emailaddress REAL_EMAIL@gmail.com --accepttos
```

If the output says `Authorization result: valid`, your DNS, NAT, port 80 and binding are all working. You can then request the real certificate.

> [!NOTE]
> The test certificate gets bound in IIS. The real run replaces it automatically, so do not forget to run it.

## 10. Issue the real certificate

### Option A: one command

```powershell
cd "C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed"
.\wacs.exe --target manual --host new.demo.com --installation iis --installationsiteid 11 --emailaddress REAL_EMAIL@gmail.com --accepttos
```

| Flag | Meaning |
|---|---|
| `--target manual` | You type the hostname yourself |
| `--host` | The domain the certificate is for |
| `--installation iis` | Bind the certificate in IIS automatically |
| `--installationsiteid` | The IIS site, using the ID from step 6 |
| `--emailaddress` | Where Let's Encrypt sends expiry notices |
| `--accepttos` | Accept the Let's Encrypt terms of service |

![win-acme success output](images/03-wacs-success.png)

A good run shows three things: authorization valid, the https binding updated, and a next renewal date.

### Option B: the menu

1. Run `.\wacs.exe`.
2. Press `N` (Create certificate, default settings).
3. Choose how to pick the hostname. Select the IIS binding option and pick `Demo_Web_Site / new.demo.com` from the list. To type it yourself, choose Manual input and enter `new.demo.com`.
4. Enter your real email if asked.
5. Press `y` to accept the terms.
6. Press Enter through the remaining prompts, since the defaults are fine. Keep IIS as the installation method.
7. The run ends with `Certificate ... created`.

## 11. Verify

In PowerShell:

```powershell
Get-WebBinding -Name "Demo_Web_Site" -Protocol https | Select bindingInformation, certificateHash, sslFlags
Get-ChildItem Cert:\LocalMachine\WebHosting | Where-Object Subject -like "*new.demo.com*" | Select Subject, Issuer, NotAfter, Thumbprint
.\wacs.exe --list
```

- `Issuer` shows Let's Encrypt, with an intermediate such as R10, R11 or YR1. All of these are normal.
- `NotAfter` is about 90 days away.
- `sslFlags` shows SNI is on.

In IIS Manager, open the site, then Bindings, then edit the https row. The SSL certificate should be `new.demo.com` issued by Let's Encrypt.

In a browser:

![Certificate details in the browser](images/04-browser-cert.png)

Open `https://new.demo.com`, click the padlock and check that Issued by says Let's Encrypt.

From the command line:

```powershell
curl.exe -vI https://new.demo.com 2>&1 | Select-String "issuer|subject|expire|HTTP/"
```

## 12. Auto renewal

win-acme creates this scheduled task when the certificate is issued:

| Setting | Value |
|---|---|
| Name | `win-acme renew (acme-v02.api.letsencrypt.org)` |
| Command | `wacs.exe --renew --baseuri "https://acme-v02.api.letsencrypt.org/"` |
| Start | Daily at 09:00 |
| Random delay | Up to 04:00 |
| Time limit | 02:00 |

The certificate renews after about 55 days, well before it expires. Until then the daily run does nothing.

Check the task and confirm it points at the right folder:

```powershell
Get-ScheduledTask | Where-Object TaskName -like "*win-acme*" | Select TaskName, State
(Get-ScheduledTask -TaskName "win-acme renew*").Actions | Select Execute, Arguments
Get-ScheduledTaskInfo -TaskName "win-acme renew (acme-v02.api.letsencrypt.org)"
```

Test a renewal by hand:

```powershell
.\wacs.exe --renew
```

Force a renewal, for testing only. Mind the rate limits.

```powershell
.\wacs.exe --renew --force
```

Logs are in `C:\ProgramData\win-acme\acme-v02.api.letsencrypt.org\Log`.

## 13. Adding another subdomain

With win-acme already on the server, each new subdomain takes four steps:

1. Add the DNS A record and forward port 80 in NAT.
2. Add a hostname binding on the IIS site (step 8).
3. Find the site ID (step 6).
4. Run the command. The email is not needed again because win-acme reuses the ACME account.

```powershell
.\wacs.exe --target manual --host api.demo.com --installation iis --installationsiteid 12 --accepttos
```

Each subdomain gets its own certificate and its own renewal entry. `.\wacs.exe --list` shows all of them.

## 14. Multiple domains and wildcards

To put several hostnames in one certificate, separate them with commas. All of them must be served by the same site.

```powershell
.\wacs.exe --target manual --host new.demo.com,www.demo.com --installation iis --installationsiteid 11 --accepttos
```

A wildcard such as `*.demo.com` cannot use HTTP-01 and needs DNS-01 validation. Use the `pluggable` build, press `M` for full options, enter `*.demo.com` as the hostname and choose DNS-01 for validation. If your DNS is on Cloudflare, the Cloudflare plugin keeps renewals automatic. A single subdomain does not need a wildcard.

## 15. Updating or removing win-acme

To update:

1. Extract the new zip.
2. Copy the new files over the old folder. Your config lives in `C:\ProgramData\win-acme`, so it is untouched. If you use a different folder, you must change the path in the renewal task.
3. Confirm the version and the task path:

```powershell
.\wacs.exe --version
(Get-ScheduledTask -TaskName "win-acme renew*").Actions | Select Execute
```

To stop renewing one certificate:

```powershell
.\wacs.exe --cancel --friendlyname "[Manual] new.demo.com"
```

To remove win-acme completely, cancel all renewals first from the `A` menu. Then delete the `win-acme renew` task in Task Scheduler and remove the folder. The certificate stays on the IIS binding until it expires, so bind another certificate to the site before that happens.

## 16. Precautions

> [!IMPORTANT]
> Keep port 80 open at all times. If only 443 is allowed, renewal fails.

> [!WARNING]
> The old certificate on the site's https binding gets replaced. Note its hash first (step 7).

> [!WARNING]
> Rate limits: 5 duplicate certificates per week for the same hostname, and 5 failed validations per hour. Use `--test` if you keep failing.

> [!WARNING]
> Do not move, rename or delete the win-acme folder. The renewal task depends on its path.

> [!TIP]
> Only the hostname binding on the site given by `--installationsiteid` is updated. Other sites are not affected.

> [!TIP]
> If your sites sit on different IPs, forward port 80 to the IP of the site whose hostname you are requesting.

> [!TIP]
> After a server rebuild, a backup of `C:\ProgramData\win-acme` saves you from setting everything up again. It holds the ACME account key, so do not share it.

> [!TIP]
> Use a real email address, since expiry notices go there. If the account was created with a wrong address, open `O` (More options) in the menu or run `.\wacs.exe --help` to find the account update option.

> [!TIP]
> On a site behind a reverse proxy or gateway, let `/.well-known/acme-challenge/` pass through or exclude it from the proxy rules.

> [!TIP]
> Keep the server clock synced with NTP. A wrong clock breaks both validation and renewal.

## 17. Errors and fixes

| Error | Cause | Fix |
|---|---|---|
| 404 on acme-challenge | Redirect rule or wrong site path | Exclude the challenge path from the redirect |
| Timeout or connection refused | Port 80 blocked in NAT or firewall | Check forwarding from public port 80 to the private IP |
| DNS error | A record is wrong or has not propagated | Check with `nslookup host 8.8.8.8` |
| No bindings found | The site has no hostname binding | Do step 8 |
| Download fails (Invoke-WebRequest) | TLS 1.2 is off | Run the TLS 1.2 line from step 3 first |
| Too many certificates | Rate limit | Wait a week and use test mode |
| Port 80 already in use | Another service is listening on 80 | Run `netstat -ano \| findstr ":80 "`, or validate through the IIS binding |
| Browser shows the old certificate | Cache or wrong binding | Open it in a private window and check the binding hash |
| Certificate created but https does not work | The binding has no certificate | IIS, Bindings, https row, Edit, then select the certificate |
| Renewal fails | Port 80 closed or folder removed | Read the log and run `.\wacs.exe --renew` |

## 18. Rollback

If the new certificate causes trouble, bind the old one back:

```powershell
$b = Get-WebBinding -Name "Demo_Web_Site" -Protocol https -HostHeader "new.demo.com"
$b.AddSslCertificate("OLD_CERT_HASH", "My")
```

If the old certificate is in the `WebHosting` store, use `"WebHosting"` instead of `"My"`. To import it again from the PFX backup:

```powershell
$pwd = ConvertTo-SecureString "StrongPass123" -AsPlainText -Force
Import-PfxCertificate -FilePath "C:\Backup\new-old.pfx" -CertStoreLocation Cert:\LocalMachine\My -Password $pwd
```

To restore the whole IIS config:

```powershell
& "$env:windir\system32\inetsrv\appcmd.exe" restore backup "before-letsencrypt"
```

To remove the Let's Encrypt renewal:

```powershell
.\wacs.exe --cancel --friendlyname "[Manual] new.demo.com"
```

## 19. Cheat sheet

```powershell
Get-Website | Select Name, ID
Get-WebBinding -Name "SITE_NAME" -Protocol https | Select bindingInformation, certificateHash
cd "C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed"
.\wacs.exe --test --target manual --host SUBDOMAIN.demo.com --installation iis --installationsiteid SITE_ID --emailaddress REAL_EMAIL@gmail.com --accepttos
.\wacs.exe --target manual --host SUBDOMAIN.demo.com --installation iis --installationsiteid SITE_ID --emailaddress REAL_EMAIL@gmail.com --accepttos
.\wacs.exe --list
.\wacs.exe --renew
```

## License

MIT
