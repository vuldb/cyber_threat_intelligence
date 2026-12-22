# BadPilot - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _BadPilot_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with BadPilot:

* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* [CN](https://vuldb.com/country/cn)
* ...

There are 11 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with BadPilot or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Seashell Blizzard](https://vuldb.com/actor/seashell_blizzard) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of BadPilot.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [89.149.200.91](https://vuldb.com/ip/89.149.200.91) | - | [Seashell Blizzard](https://vuldb.com/actor/seashell_blizzard) | High
2 | [103.201.129.130](https://vuldb.com/ip/103.201.129.130) | 103.201.129.130.static.xtom.com | [Seashell Blizzard](https://vuldb.com/actor/seashell_blizzard) | High
3 | [104.160.6.2](https://vuldb.com/ip/104.160.6.2) | - | [Seashell Blizzard](https://vuldb.com/actor/seashell_blizzard) | High
4 | ... | ... | ... | ...

There are 2 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within BadPilot. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during BadPilot. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/aboutus.php` | High
2 | File | `/admin/deleteuser.php` | High
3 | File | `/admin/edit_supplier.php` | High
4 | File | `/admin/emp-profile-avatar.php` | High
5 | File | `/admin/process_category_edit.php` | High
6 | File | `/Admin/resultdetails.php` | High
7 | File | `/admin/sign/out` | High
8 | File | `/admin/voters_delete.php` | High
9 | File | `/ajax.php?action=delete_member` | High
10 | File | `/ajax.php?action=save_deductions` | High
11 | File | `/api/wizard/getDualbandSync` | High
12 | File | `/boafrm/formReflashClientTbl` | High
13 | File | `/boafrm/formTracerouteDiagnosticRun` | High
14 | File | `/cancelar-enturmacao-em-lote/` | High
15 | File | `/cgi-bin/hd_config.cgi` | High
16 | File | `/cgi-bin/nas_sharing.cgi` | High
17 | ... | ... | ...

There are 137 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.microsoft.com/en-us/security/blog/2025/02/12/the-badpilot-campaign-seashell-blizzard-subgroup-conducts-multiyear-global-access-operation/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
