# Atomic Stealer - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Atomic Stealer](https://vuldb.com/actor/atomic_stealer). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/atomic_stealer](https://vuldb.com/actor/atomic_stealer)

## Campaigns

The following _campaigns_ are known and can be associated with Atomic Stealer:

* Fake DeepSeek
* OpenClaw Skill

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Atomic Stealer:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [DE](https://vuldb.com/country/de)
* ...

There are 13 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Atomic Stealer.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.42.65.108](https://vuldb.com/ip/5.42.65.108) | - | - | High
2 | [5.42.65.114](https://vuldb.com/ip/5.42.65.114) | - | - | High
3 | [41.216.183.214](https://vuldb.com/ip/41.216.183.214) | - | - | High
4 | ... | ... | ... | ...

There are 14 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Atomic Stealer_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1059 | CWE-88, CWE-94 | Argument Injection | High
3 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
4 | ... | ... | ... | ...

There are 13 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Atomic Stealer. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/addemployee.php` | High
2 | File | `/admin/category.php` | High
3 | File | `/admin/config_ISCGroupNoCache.php` | High
4 | File | `/admin/manage-ambulance.php` | High
5 | File | `/admin/registration.php` | High
6 | File | `/admin/search-booking-request.php` | High
7 | File | `/admin/suppliers/view_details.php` | High
8 | File | `/admin/users.php` | High
9 | File | `/api/baskets/{name}` | High
10 | File | `/application/websocket/controller/Setting.php` | High
11 | File | `/booklist.php?subcatid=1` | High
12 | File | `/cgi-bin/system_mgr.cgi` | High
13 | File | `/detail.php` | Medium
14 | File | `/display/map` | Medium
15 | File | `/editar-produto.php` | High
16 | File | `/endpoint/delete.php` | High
17 | File | `/enquiry.php` | Medium
18 | File | `/file/accept.php` | High
19 | File | `/forget.php` | Medium
20 | File | `/forgot.php` | Medium
21 | File | `/forum/away.php` | High
22 | File | `/goform/L7Prot` | High
23 | File | `/hardware` | Medium
24 | File | `/librarian/bookdetails.php` | High
25 | File | `/member/chat.php` | High
26 | File | `/modules/profile/index.php` | High
27 | File | `/modules/projects/summary.inc.php` | High
28 | File | `/multi-vendor-shopping-script/product-list.php` | High
29 | File | `/newdriver.php` | High
30 | File | `/oauth/idp/.well-known/openid-configuration` | High
31 | File | `/owa/auth/logon.aspx` | High
32 | File | `/pages/processlogin.php` | High
33 | File | `/php_action/createUser.php` | High
34 | File | `/products/view_product.php` | High
35 | ... | ... | ...

There are 295 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://isc.sans.edu/forums/diary/Atomic+MacOS+AMOS+stealer+infection/33208/
* https://russianpanda.com/2024/01/15/Atomic-Stealer-AMOS/
* https://www.bitdefender.com/blog/labs/when-stealers-converge-new-variant-of-atomic-stealer-in-the-wild/
* https://www.darktrace.com/blog/atomic-stealer-darktraces-investigation-of-a-growing-macos-threat
* https://www.esentire.com/blog/fake-deepseek-site-infects-mac-users-with-atomic-stealer
* https://www.iru.com/blog/atomic-stealer-amos-returns
* https://www.jamf.com/blog/infostealers-pose-threat-to-macos/
* https://www.malwarebytes.com/blog/threat-intelligence/2024/07/fake-microsoft-teams-for-mac-delivers-atomic-stealer
* https://www.sentinelone.com/blog/from-amos-to-poseidon-a-soc-teams-guide-to-detecting-macos-atomic-stealers-2024/
* https://www.trendmicro.com/en_us/research/26/b/openclaw-skills-used-to-distribute-atomic-macos-stealer.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
