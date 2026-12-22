# GhostWeaver and Pantera - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _GhostWeaver and Pantera_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with GhostWeaver and Pantera:

* [DE](https://vuldb.com/country/de)
* [US](https://vuldb.com/country/us)
* [GB](https://vuldb.com/country/gb)
* ...

There are 4 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with GhostWeaver and Pantera or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [TA582](https://vuldb.com/actor/ta582) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of GhostWeaver and Pantera.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [5.161.113.150](https://vuldb.com/ip/5.161.113.150) | static.150.113.161.5.clients.your-server.de | [TA582](https://vuldb.com/actor/ta582) | High
2 | [5.161.214.209](https://vuldb.com/ip/5.161.214.209) | static.209.214.161.5.clients.your-server.de | [TA582](https://vuldb.com/actor/ta582) | High
3 | [5.161.229.58](https://vuldb.com/ip/5.161.229.58) | static.58.229.161.5.clients.your-server.de | [TA582](https://vuldb.com/actor/ta582) | High
4 | ... | ... | ... | ...

There are 13 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within GhostWeaver and Pantera. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during GhostWeaver and Pantera. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `%PROGRAMFILES(X86)%\IDriveWindows` | High
2 | File | `/.dbus-keyrings` | High
3 | File | `/.env` | Low
4 | File | `/admin` | Low
5 | File | `/admin/?page=inmates/view_inmate` | High
6 | File | `/admin/conferences/list/` | High
7 | File | `/admin/login.php` | High
8 | File | `/blog` | Low
9 | File | `/bsms_ci/index.php/user/edit_user/` | High
10 | File | `/cgi-bin/koha/catalogue/search.pl` | High
11 | File | `/cgi-bin/mesh.cgi?page=upgrade` | High
12 | File | `/collection/all` | High
13 | File | `/config/php.ini` | High
14 | File | `/configs/application.ini` | High
15 | File | `/currentsetting.htm` | High
16 | File | `/drivers/isdn/i4l/isdn_net.c` | High
17 | File | `/educar_aluno_lst.php` | High
18 | File | `/endpoint/update-tracker.php` | High
19 | File | `/fort/portal_login` | High
20 | File | `/forum/away.php` | High
21 | File | `/LEPTON_stable_2.2.2/upload/account/logout.php` | High
22 | File | `/Login/CheckLogin` | High
23 | File | `/master/core/PostHandler.php` | High
24 | File | `/message/form/` | High
25 | File | `/mgmt/tm/util/bash` | High
26 | File | `/modules/Planner/resources_addQuick_ajaxProcess.php` | High
27 | File | `/oauth/idp/.well-known/openid-configuration` | High
28 | File | `/photo/include/blog/article.php` | High
29 | ... | ... | ...

There are 250 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.derp.ca/research/ghostweaver-tag124-powershell-rat/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
