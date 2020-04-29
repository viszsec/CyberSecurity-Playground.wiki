Welcome to the CyberSecurity-Playground wiki!

A good reference for my CyberSecurity Playground

**IP Addresses Blocking**
 
`@echo off`
`if "%1"=="list" (`
  `netsh advfirewall firewall show rule Blockit | findstr RemoteIP`
  `exit/b`
`)`

`:: Deleting existing block on ips`
`netsh advfirewall firewall delete rule name="Blockit"`

`:: Block new ips (while reading them from blockit.txt)`
`for /f %%i in (blockit.txt) do (`
  `netsh advfirewall firewall add rule name="Blockit" protocol=any dir=in action=block remoteip=%%i`
  `netsh advfirewall firewall add rule name="Blockit" protocol=any dir=out action=block remoteip=%%i`
`)`

`:: call this batch again with list to show the blocked IPs`
`call %0 list`

a. Create a blockit.txt with your IPs to block and run blockit.

b. You can run blockit list to check which IPs are blocked at the moment.

Note: This needs to be run as Administrator.

Note: if you wanted outgoing or incoming traffic blocked so we added both dir=in and dir=out. We can delete one or the other (or leave them both for both directions).

**Vulnerability Management**
1. [Vfeed](https://vfeed.io/)
2. [Proactive Detection Content of Specific Vulnerability Mapped Against ATT&CK Sigma](https://medium.com/@ab_65156/proactive-detection-content-cve-2019-0708-vs-mitre-att-ck-sigma-elastic-and-arcsight-22f9ebae7d82)

**DDoS**
1. [ICMP Flooding](https://www.netresec.com/index.ashx?page=Blog&month=2016-11&post=BlackNurse-Denial-of-Service-Attack)
2. [Cache Poisoned DoS](https://cpdos.org/)

**Pentesting & Defending**
1. [Introduction to Pentesting](https://github.com/klks/Introduction_to_pentesting)
2. [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
3. [Passive Recon & Asset Discovery](https://delta.navisec.io/osint-for-pentesters-part-1-passive-recon-and-asset-discovery/)
4. [OWASP Nettacker](https://github.com/zdresearch/OWASP-Nettacker)
5. [Active Directory Attack & Defense](https://github.com/infosecn1nja/AD-Attack-Defense)
6. [Windows 10 Recommended Block Rules](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules)
7. [Application Whitelisting Bypass (DotNet)](https://bohops.com/2019/08/19/dotnet-core-a-vector-for-awl-bypass-defense-evasion/)

**Malware**
1. [0 day malware prevention / detection](https://www.slideshare.net/mobile/mynog/zero-day-malware-detectionprevention-using-open-source-software)
2. [Ransomware Protection and Containment Strategies](https://www.fireeye.com/content/dam/fireeye-www/current-threats/pdfs/wp-ransomware-protection-and-containment-strategies.pdf)
3. [Understanding Malware](https://maxkersten.nl/wp-content/uploads/2018/11/Understanding-Malware.pdf)
4. [Multi-Platform Malware](https://maxkersten.nl/wp-content/uploads/2018/11/Multi-platform-Malware.pdf)
5. [Google Play BankBot Trojan 0 detection](https://www.threatfabric.com/blogs/sophisticated_google_play_bankbot_trojan_campaigns.html)
6. [Android Two Stages Decryption](https://maxkersten.nl/wp-content/uploads/2018/11/MalwareAnalyse.pdf)
7. [Multiple Platform Malware Databases](https://github.com/ThisIsLibra/MalPull)

**Reversing**
1. [Dissected PE Breakthrough](http://web.cse.ohio-state.edu/~reeves.92/CSE2421/HelloWorldGoal.pdf)
2. [Reversing for Beginners](https://beginners.re/)
3. [Deobfuscating APT Flow Graphs with cutter and radare2](https://research.checkpoint.com/2019/deobfuscating-apt32-flow-graphs-with-cutter-and-radare2/)

**Threat Intelligence**
1. _Empowering Hypotesis_
2. _Strategic Reporting_
3. [Guide To Cyber Threat Intelligence](https://cryptome.org/2015/09/cti-guide.pdf)
4. [Reporting Template](https://zeltser.com/cyber-threat-intel-and-ir-report-template/)
5. [RecordedFuture Threat Intelligence Handbook](https://go.recordedfuture.com/hubfs/ebooks/threat-intelligence-handbook.pdf?utm_campaign=THR-BOO&utm_source=hs_automation&utm_medium=email&utm_content=66359789&_hsenc=p2ANqtz--5xAoze0C0CkgQPW-HntN85YBy26hFwMeAsTcl2y5KL2WHbU_z2mdXPdDTGUjTLUpwghyd3UVWOztRhSjcyKKn5YRIyw&_hsmi=66359789)
6. [How Threat Intelligence Helps Organizations](https://www.threathunting.se/2019/11/21/threat-intelligence/)

**Audit and Automated Framework**
1. [Chef Inspec](https://www.inspec.io/)

**Threat Hunting**
1. [MageCart](https://censys.io/blog/magecart-threat-hunting-edition)
2. [DNS over HTTPS](https://blog.redteam.pl/2019/04/dns-based-threat-hunting-and-doh.html?m=1)
3. [Hunting TA with TLS Cert](https://mpars0ns.github.io/archc0n-2016-tls-slides/#/17)
4. [Hunting for Privilege Escalation](https://www.slideshare.net/heirhabarov/hunting-for-privilege-escalation-in-windows-environment)

**Log Management**
1. [Windows Powershell Logging Cheat Sheet](https://static1.squarespace.com/static/552092d5e4b0661088167e5c/t/5ba3dc87e79c703f9bfff29a/1537465479833/Windows+PowerShell+Logging+Cheat+Sheet+ver+Sept+2018+v2.2.pdf)
2. 

**Digital Forensic and Incident Response (DFIR)**
1. [Banking Trojan](https://articles.forensicfocus.com/2019/05/06/following-the-rtm-forensic-examination-of-a-computer-infected-with-a-banking-trojan/)
2. [DFIR Cheat Sheet](https://www.jaiminton.com/cheatsheet/DFIR/)