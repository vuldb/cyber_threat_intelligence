# Ghiseul - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Ghiseul_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Ghiseul:

* [CN](https://vuldb.com/country/cn)
* [DE](https://vuldb.com/country/de)
* [US](https://vuldb.com/country/us)

## Actors

These _actors_ are associated with Ghiseul or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Unknown](https://vuldb.com/actor/unknown) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Ghiseul.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [43.153.72.244](https://vuldb.com/ip/43.153.72.244) | - | [Unknown](https://vuldb.com/actor/unknown) | High
2 | [43.157.17.77](https://vuldb.com/ip/43.157.17.77) | - | [Unknown](https://vuldb.com/actor/unknown) | High
3 | [43.157.25.170](https://vuldb.com/ip/43.157.25.170) | - | [Unknown](https://vuldb.com/actor/unknown) | High
4 | [43.157.64.211](https://vuldb.com/ip/43.157.64.211) | - | [Unknown](https://vuldb.com/actor/unknown) | High
5 | [43.157.91.129](https://vuldb.com/ip/43.157.91.129) | - | [Unknown](https://vuldb.com/actor/unknown) | High
6 | ... | ... | ... | ...

There are 22 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Ghiseul. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Ghiseul. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/?page=bike` | High
2 | File | `/admin/addslideexec.php` | High
3 | File | `/admin/admin-profile.php` | High
4 | File | `/admin/betweendates-detailsreports.php` | High
5 | File | `/admin/employee/index.php?view=edit` | High
6 | File | `/admin/index3.php` | High
7 | File | `/admin/login.php` | High
8 | File | `/admin/patient-search.php` | High
9 | File | `/admin/profit_report.php` | High
10 | File | `/admin/quesadd.php` | High
11 | File | `/admin/stateadd.php` | High
12 | File | `/admin/upload/img` | High
13 | File | `/ajax.php?action=delete_expired` | High
14 | File | `/ajax.php?action=delete_sales` | High
15 | File | `/alter` | Low
16 | File | `/api/files/` | Medium
17 | File | `/api/open/forms/` | High
18 | File | `/api/two-factor/send-email-login` | High
19 | File | `/app/api/controller/default/Sqlite.php` | High
20 | File | `/app/controller/systemMember.class.php` | High
21 | File | `/audioigniter/playlist/` | High
22 | File | `/bin/httpd` | Medium
23 | File | `/booking/show_bookings/` | High
24 | File | `/cdemos/echs/api/v2/` | High
25 | File | `/cgi-bin/cstecgi.cg` | High
26 | File | `/cgi-bin/cstecgi.cgi` | High
27 | File | `/cgi-bin/photocenter_mgr.cgi` | High
28 | File | `/classes/Master.php?f=update_order_status` | High
29 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1&related_module=Singin` | High
30 | File | `/Dashboard` | Medium
31 | File | `/delete.php` | Medium
32 | ... | ... | ...

There are 271 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://hunt.io/blog/massive-smishing-campaign-governments-postal-telecoms

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
