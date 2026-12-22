# Silver Fox - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Silver Fox](https://vuldb.com/actor/silver_fox). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/silver_fox](https://vuldb.com/actor/silver_fox)

## Campaigns

The following _campaigns_ are known and can be associated with Silver Fox:

* Tax Audit
* ValleyRAT

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Silver Fox:

* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)
* [CA](https://vuldb.com/country/ca)
* ...

There are 10 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Silver Fox.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [1.13.249.217](https://vuldb.com/ip/1.13.249.217) | - | - | High
2 | [1.94.163.46](https://vuldb.com/ip/1.94.163.46) | ecs-1-94-163-46.compute.hwclouds-dns.com | - | High
3 | [8.217.9.165](https://vuldb.com/ip/8.217.9.165) | - | - | High
4 | [8.217.38.238](https://vuldb.com/ip/8.217.38.238) | - | - | High
5 | [27.124.43.4](https://vuldb.com/ip/27.124.43.4) | - | ValleyRAT | High
6 | [27.124.43.7](https://vuldb.com/ip/27.124.43.7) | - | ValleyRAT | High
7 | [27.124.43.12](https://vuldb.com/ip/27.124.43.12) | - | ValleyRAT | High
8 | [27.124.45.66](https://vuldb.com/ip/27.124.45.66) | - | - | High
9 | [43.100.22.158](https://vuldb.com/ip/43.100.22.158) | - | - | High
10 | [43.100.63.145](https://vuldb.com/ip/43.100.63.145) | - | - | High
11 | [43.100.123.207](https://vuldb.com/ip/43.100.123.207) | - | - | High
12 | [43.226.125.112](https://vuldb.com/ip/43.226.125.112) | - | ValleyRAT | High
13 | [43.226.125.124](https://vuldb.com/ip/43.226.125.124) | - | ValleyRAT | High
14 | ... | ... | ... | ...

There are 52 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Silver Fox_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | ... | ... | ... | ...

There are 15 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Silver Fox. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `%PROGRAMFILES%\MyQ\PHP\Sessions\` | High
2 | File | `/addbill.php` | Medium
3 | File | `/admin/ajax_products_list.php` | High
4 | File | `/admin/contactus.php` | High
5 | File | `/admin/markdown` | High
6 | File | `/admin/modal_add_product.php` | High
7 | File | `/admin/settings/users/edit/` | High
8 | File | `/admin/state.php` | High
9 | File | `/ample/app/action/edit_product.php` | High
10 | File | `/api/data.php` | High
11 | File | `/api/RecordingList/DownloadRecord?file=` | High
12 | File | `/api/wizard/setsyncpppoecfg` | High
13 | File | `/api2/html/` | Medium
14 | File | `/blog` | Low
15 | File | `/cgi-bin/cstecgi.cgi` | High
16 | File | `/cgi-bin/nas.cgi` | High
17 | File | `/conf/` | Low
18 | File | `/Control/Api/Api.php` | High
19 | File | `/controller/AdminController.php` | High
20 | File | `/download/` | Medium
21 | File | `/download/image` | High
22 | File | `/en/?mylogout` | High
23 | File | `/expedit.php` | Medium
24 | File | `/fastfood/purchase.php` | High
25 | File | `/forms/web_importTFTP` | High
26 | File | `/friendprofile.php` | High
27 | File | `/friends/ajax_invite` | High
28 | ... | ... | ...

There are 233 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.sekoia.io/silver-fox-the-only-tax-audit-where-the-fine-print-installs-malware/
* https://reliaquest.com/blog/threat-spotlight-silver-foxs-russian-ruse-fake-microsoft-teams-attack/
* https://research.checkpoint.com/2025/silver-fox-apt-vulnerable-drivers/
* https://rewterz.com/threat-advisory/silver-fox-exploits-google-translate-for-malware-attacks-active-iocs
* https://securelist.com/silver-fox-tax-notification-campaign/119575/
* https://threatbook.io/blog/silver-fox-not-an-organization-but-a-tool-uncovering-the-underground-ecosystem
* https://www.antiy.net/p/targeting-wechat-dingtalk-and-other-tools-for-remote-access-trojan-deployment-tracking-the-tactics-and-techniques-of-swimsnake-silver-fox/
* https://www.cloudsek.com/blog/silver-fox-targeting-india-using-tax-themed-phishing-lures
* https://www.forescout.com/blog/cyber-threat-hunting-in-healthcare-part-2-file-infectors-botnets/
* https://www.nextron-systems.com/2025/11/28/thor-vs-silver-fox-uncovering-and-defeating-a-sophisticated-valleyrat-campaign/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
