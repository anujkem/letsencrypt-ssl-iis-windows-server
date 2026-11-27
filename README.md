# Let’s Encrypt SSL on IIS with win-acme
 
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![IIS](https://img.shields.io/badge/IIS-5E5E5E?style=for-the-badge)
![.NET Core](https://img.shields.io/badge/.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Free SSL](https://img.shields.io/badge/SSL-Free_%7C_Auto--renew-16a34a?style=for-the-badge)
 
Windows Server par IIS me chal rahi .NET Core site ke liye free SSL lagane ka poora process. Ek subdomain, win-acme (`wacs.exe`), checks, precautions aur rollback ke saath.
 
| Subdomain | IIS site | Site ID | IP |
|---|---|---|---|
| `new.demo.com` | Demo_Web_Site | 11 | 192.168.60.8 |
| `api.demo.com` | Demo_Api_Site | 12 | 192.168.60.9 |
 
Upar ki values dummy hain. Apne subdomain, site ID aur IP se badal lena.
 
> [!NOTE]
> Let’s Encrypt ka cert 90 din ka hota hai. win-acme cert issue karta hai, IIS me 443 binding lagata hai aur renewal ka scheduled task bana deta hai. .NET Core app me kuch badalna nahi padta, TLS IIS handle karta hai.
 
## Contents
 
1. [Pre-checklist](#1-cert-lene-se-pehle-check-karo)
2. [Site ID nikalna](#2-site-id-nikalo)
3. [Purane cert ka backup](#3-purane-cert-ka-backup)
4. [win-acme download](#4-win-acme-download)
5. [Hostname binding](#5-port-80-par-hostname-binding)
6. [Cert issue karna](#6-cert-issue-karo)
7. [Verify](#7-verify-karo)
8. [Auto renewal](#8-auto-renewal)
9. [Precautions](#9-precautions)
10. [Errors aur fix](#10-errors-aur-fix)
11. [Rollback](#11-rollback)
12. [Cheat sheet](#12-cheat-sheet)
## 1. Cert lene se pehle check karo
 
- [ ] Subdomain ka public A record server ke public IP par point kare
- [ ] Public IP ka port 80 NAT se site ke private IP (jaise 192.168.60.8) par forward ho
- [ ] Windows Firewall me inbound 80 aur 443 allowed ho
- [ ] HTTP se HTTPS redirect rule hai to `/.well-known/acme-challenge/` usse bahar ho
- [ ] PowerShell Run as Administrator se khula ho
```powershell
nslookup new.demo.com 8.8.8.8
```
 
Port 80 ka test mobile data jaise bahari network se karo. Same LAN se test karne par NAT ki wajah se galat result aa sakta hai.
 
## 2. Site ID nikalo
 
```powershell
Import-Module WebAdministration
Get-Website | Select Name, ID, @{n='Bindings';e={$_.Bindings.Collection.bindingInformation -join ' | '}}
```
 
![Site list ka PowerShell output](images/01-site-list.svg)
 
Highlighted row ki ID (11) hi `--installationsiteid` me jaayegi. Binding ka format `IP:Port:Hostname` hota hai, aur khali hostname ka matlab hai ki us IP aur port par koi bhi hostname chalega.
 
## 3. Purane cert ka backup
 
win-acme us site ki existing https binding ka cert replace kar deta hai, to pehle hash note kar lo.
 
```powershell
Get-WebBinding -Name "Demo_Web_Site" -Protocol https | Select bindingInformation, certificateHash
& "$env:windir\system32\inetsrv\appcmd.exe" add backup "before-letsencrypt"
```
 
Purana cert PFX me export karna ho to:
 
```powershell
$pwd = ConvertTo-SecureString "StrongPass123" -AsPlainText -Force
Export-PfxCertificate -Cert "Cert:\LocalMachine\My\OLD_HASH" -FilePath "C:\Backup\new-old.pfx" -Password $pwd
```
 
## 4. win-acme download
 
```powershell
mkdir C:\win-acme
cd C:\win-acme
Invoke-WebRequest -Uri "https://github.com/win-acme/win-acme/releases/download/v2.2.9.1701/win-acme.v2.2.9.1701.x64.trimmed.zip" -OutFile wacs.zip
Expand-Archive wacs.zip -DestinationPath .\win-acme.v2.2.9.1701.x64.trimmed -Force
```
 
Link change ho to latest release yahan se lo: https://github.com/win-acme/win-acme/releases
 
> [!CAUTION]
> Renewal ka task isi folder ke `wacs.exe` ko chalata hai. Folder delete, rename ya move kiya to auto renewal band ho jaayega.
 
## 5. Port 80 par hostname binding
 
Validation bina iske bhi pass ho sakta hai, par hostname wali binding rakhna sahi rehta hai.
 
GUI me: `inetmgr` kholo, site select karo, Bindings, http wali row par Edit, aur Host name me `new.demo.com` likho.
 
![IIS Site Bindings dialog](images/02-site-bindings.svg)
 
PowerShell se ek line me:
 
```powershell
Set-WebConfigurationProperty -Filter "/system.applicationHost/sites/site[@name='Demo_Web_Site']/bindings/binding[@protocol='http' and @bindingInformation='192.168.60.8:80:']" -Name bindingInformation -Value "192.168.60.8:80:new.demo.com"
```
 
Nayi binding add karni ho to:
 
```powershell
New-WebBinding -Name "Demo_Web_Site" -Protocol http -IPAddress "192.168.60.8" -Port 80 -HostHeader "new.demo.com"
```
 
> [!WARNING]
> Khali hostname hata kar hostname lagaoge to `http://192.168.60.8` se is site par nahi pahunch paaoge. Koi IP se use karta hai to Edit ki jagah Add se nayi binding banao.
 
## 6. Cert issue karo
 
Pehli baar rate limit ka dar ho to `--test` laga ke try kar lo. Real run ke liye email apni real wali daalna.
 
```powershell
cd "C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed"
.\wacs.exe --target manual --host new.demo.com --installation iis --installationsiteid 11 --emailaddress REAL_EMAIL@gmail.com --accepttos
```
 
![win-acme success output](images/03-wacs-success.svg)
 
Teen cheezein dikhni chahiye: authorization valid, https binding updated, aur next renewal date.
 
Doosre subdomain ke liye sirf host aur site ID badlo:
 
```powershell
.\wacs.exe --target manual --host api.demo.com --installation iis --installationsiteid 12 --accepttos
```
 
Menu se karna ho to `.\wacs.exe` chalao, phir `N`, `1`, site select karo, email do, terms ke liye `y`.
 
## 7. Verify karo
 
```powershell
Get-WebBinding -Name "Demo_Web_Site" -Protocol https | Select bindingInformation, certificateHash
Get-ChildItem Cert:\LocalMachine\WebHosting | Where-Object Subject -like "*new.demo.com*" | Select Subject, Issuer, NotAfter
.\wacs.exe --list
```
 
![Browser me certificate details](images/04-browser-cert.svg)
 
Browser me `https://new.demo.com` kholo, padlock par click karo, Issued by me Let’s Encrypt dikhna chahiye.
 
## 8. Auto renewal
 
Task ka naam `win-acme renew (acme-v02.api.letsencrypt.org)` hai aur ye roz 09:00 ke aas paas chalta hai. Cert lagbhag 55 din baad renew hota hai. Renewal bhi port 80 se validate hota hai.
 
```powershell
.\wacs.exe --renew
```
 
Logs: `C:\ProgramData\win-acme\acme-v02.api.letsencrypt.org\Log`
 
## 9. Precautions
 
> [!IMPORTANT]
> Port 80 hamesha khula rakho. Sirf 443 allow kiya to renewal fail hoga.
 
> [!WARNING]
> Us site ki https binding ka purana cert replace ho jaata hai. Hash pehle note kar lo (step 3).
 
> [!WARNING]
> Rate limit: same hostname ke liye hafte me 5 duplicate certs aur ghante me 5 failed validations. Bar bar fail ho to `--test` use karo.
 
> [!TIP]
> Sirf `--installationsiteid` wali site ki matching hostname binding update hoti hai, baaki sites par asar nahi.
 
> [!TIP]
> Server par alag sites alag IPs par hon to NAT forwarding usi IP par rakho jiske hostname ka cert le rahe ho.
 
> [!TIP]
> Server rebuild ho to `C:\ProgramData\win-acme` ka backup kaam aayega. Isme config aur ACME account key hai, kisi ko share mat karo.
 
> [!TIP]
> Real email do, expiry notices wahi aate hain. Galat email se account ban gaya ho to `.\wacs.exe --help` se account update ka option dekh lo.
 
## 10. Errors aur fix
 
| Error | Wajah | Fix |
|---|---|---|
| 404 on acme-challenge | Redirect rule ya galat site path | Challenge path ko redirect se exclude karo |
| Timeout / connection refused | Port 80 NAT ya firewall me band | Public 80 se private IP:80 forwarding check karo |
| DNS error | A record galat ya propagate nahi hua | `nslookup host 8.8.8.8` se check |
| No bindings found | Site par hostname binding nahi | Step 5 karo |
| Too many certificates | Rate limit | Hafte bhar ruko, test mode use karo |
| Browser me purana cert | Cache ya galat binding | Incognito me kholo, binding hash dekho |
| Renewal fail | Port 80 band ya folder hata diya | Log padho, `.\wacs.exe --renew` chalao |
 
## 11. Rollback
 
Naya cert dikkat de to purana cert wapas bind karo:
 
```powershell
$b = Get-WebBinding -Name "Demo_Web_Site" -Protocol https -HostHeader "new.demo.com"
$b.AddSslCertificate("OLD_CERT_HASH", "My")
```
 
Poora IIS config wapas chahiye to:
 
```powershell
& "$env:windir\system32\inetsrv\appcmd.exe" restore backup "before-letsencrypt"
```
 
Let’s Encrypt renewal hatana ho to:
 
```powershell
.\wacs.exe --cancel --friendlyname "[Manual] new.demo.com"
```
 
## 12. Cheat sheet
 
```powershell
Get-Website | Select Name, ID
Get-WebBinding -Name "SITE_NAME" -Protocol https | Select bindingInformation, certificateHash
cd "C:\win-acme\win-acme.v2.2.9.1701.x64.trimmed"
.\wacs.exe --target manual --host SUBDOMAIN.demo.com --installation iis --installationsiteid SITE_ID --emailaddress REAL_EMAIL@gmail.com --accepttos
.\wacs.exe --list
```
 
## License
 
MIT
 
