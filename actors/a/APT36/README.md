# APT36 - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [APT36](https://vuldb.com/actor/apt36). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/apt36](https://vuldb.com/actor/apt36)

## Campaigns

The following _campaigns_ are known and can be associated with APT36:

* C-Major
* Crimson RAT
* ElizaRAT
* ...

There are 4 more campaign items available. Please use our online service to access the data.

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with APT36:

* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* [AU](https://vuldb.com/country/au)
* ...

There are 7 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of APT36.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.56.10.86](https://vuldb.com/ip/2.56.10.86) | - | Indian Government Organizations | High
2 | [5.189.137.8](https://vuldb.com/ip/5.189.137.8) | vending.softjourn.if.ua | C-Major | High
3 | [5.189.143.225](https://vuldb.com/ip/5.189.143.225) | - | C-Major | High
4 | [5.189.152.147](https://vuldb.com/ip/5.189.152.147) | ccloud.armax.de | C-Major | High
5 | [5.189.167.23](https://vuldb.com/ip/5.189.167.23) | mltx.de | C-Major | High
6 | [5.189.167.65](https://vuldb.com/ip/5.189.167.65) | vmi437585.contaboserver.net | C-Major | High
7 | [13.107.21.237](https://vuldb.com/ip/13.107.21.237) | - | ElizaRAT | High
8 | [13.248.169.48](https://vuldb.com/ip/13.248.169.48) | a904c694c05102f30.awsglobalaccelerator.com | Indian Defense Officials | High
9 | [15.197.148.33](https://vuldb.com/ip/15.197.148.33) | a2aa9ff50de748dbe.awsglobalaccelerator.com | Indian Defense Officials | High
10 | [23.152.0.81](https://vuldb.com/ip/23.152.0.81) | - | Vibeware | High
11 | [23.254.119.11](https://vuldb.com/ip/23.254.119.11) | - | - | High
12 | [37.221.64.202](https://vuldb.com/ip/37.221.64.202) | ksm.ik | Indian Government Organizations | High
13 | [38.54.84.83](https://vuldb.com/ip/38.54.84.83) | - | ElizaRAT | High
14 | [45.141.58.199](https://vuldb.com/ip/45.141.58.199) | - | Indian BOSS Linux System | High
15 | [64.188.12.126](https://vuldb.com/ip/64.188.12.126) | 64.188.12.126.static.quadranet.com | - | High
16 | [64.188.25.205](https://vuldb.com/ip/64.188.25.205) | 64.188.25.205.static.quadranet.com | Crimson RAT | High
17 | [64.188.25.232](https://vuldb.com/ip/64.188.25.232) | 64.188.25.232.static.quadranet.com | - | High
18 | [64.227.134.248](https://vuldb.com/ip/64.227.134.248) | - | ElizaRAT | High
19 | ... | ... | ... | ...

There are 71 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _APT36_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22 | Path Traversal | High
2 | T1059 | CWE-94 | Argument Injection | High
3 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
4 | ... | ... | ... | ...

There are 11 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by APT36. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/+CSCOE+/logon.html` | High
2 | File | `/addProduct.php` | High
3 | File | `/admin/all-applied-leave.php` | High
4 | File | `/admin/edit_content.php` | High
5 | File | `/admin/register.php` | High
6 | File | `/admin/update_room.php` | High
7 | File | `/app/complaint.php` | High
8 | File | `/assets/php/upload.php` | High
9 | File | `/authentication.cgi` | High
10 | File | `/backend/admin/his_admin_register_patient.php` | High
11 | File | `/binutils/debug.c` | High
12 | File | `/boafrm/formIpv6Setup` | High
13 | File | `/etc/shadow` | Medium
14 | ... | ... | ...

There are 112 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.malwarebytes.com/threat-analysis/2020/03/apt36-jumps-on-the-coronavirus-bandwagon-delivers-crimson-rat/
* https://circleid.com/posts/a-look-back-at-11-of-the-red-report-2026-featured-threats
* https://research.checkpoint.com/2024/the-evolution-of-transparent-tribes-new-malware/
* https://vxug.fakedoma.in/archive/APTs/2021/2021.05.13/Transparent%20Tribe.pdf
* https://www.bitdefender.com/en-us/blog/businessinsights/apt36-nightmare-vibeware
* https://www.cyfirma.com/research/apt36-a-phishing-campaign-targeting-indian-government-entities/
* https://www.cyfirma.com/research/apt36-multi-stage-lnk-malware-campaign-targeting-indian-government-entities/
* https://www.cyfirma.com/research/apt36-phishing-campaign-targets-indian-defense-using-credential-stealing-malware/
* https://www.cyfirma.com/research/apt36-targets-indian-boss-linux-systems-with-weaponized-autostart-files/
* https://www.cyfirma.com/research/turning-aid-into-attack-exploitation-of-pakistans-youth-laptop-scheme-to-target-india/
* https://www.reco.ai/blog/how-apt36-elizarat-redefines-cyber-espionage
* https://www.threatminer.org/report.php?q=indian-military-personnel-targeted-by-information-theft-campaign-cmajor.pdf&y=2016
* https://www.trendmicro.com/en_us/research/22/a/investigating-apt36-or-earth-karkaddans-attack-chain-and-malware.html
* https://www.zscaler.com/blogs/security-research/apt-36-uses-new-ttps-and-new-tools-target-indian-governmental-organizations

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
