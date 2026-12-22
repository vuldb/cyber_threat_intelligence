# WarmCookie - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [WarmCookie](https://vuldb.com/actor/warmcookie). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/warmcookie](https://vuldb.com/actor/warmcookie)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with WarmCookie:

* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* [RU](https://vuldb.com/country/ru)
* ...

There are 21 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of WarmCookie.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [38.180.91.117](https://vuldb.com/ip/38.180.91.117) | - | - | High
2 | [45.9.74.135](https://vuldb.com/ip/45.9.74.135) | - | - | High
3 | [45.11.59.230](https://vuldb.com/ip/45.11.59.230) | mail1.yhszxddb.com | - | High
4 | [45.11.59.231](https://vuldb.com/ip/45.11.59.231) | mail-bin-f985.stepupmarketting.com | - | High
5 | [45.11.59.247](https://vuldb.com/ip/45.11.59.247) | dedicated.sollutium.com | - | High
6 | [45.153.126.129](https://vuldb.com/ip/45.153.126.129) | 129.126.153.45.in-addr.arpa | - | High
7 | [45.155.249.102](https://vuldb.com/ip/45.155.249.102) | - | - | High
8 | [62.60.238.115](https://vuldb.com/ip/62.60.238.115) | jacketkangaroo.aeza.network | - | High
9 | [65.38.120.80](https://vuldb.com/ip/65.38.120.80) | - | - | High
10 | [72.5.42.224](https://vuldb.com/ip/72.5.42.224) | - | - | High
11 | [72.5.43.29](https://vuldb.com/ip/72.5.43.29) | - | - | High
12 | [78.138.9.91](https://vuldb.com/ip/78.138.9.91) | - | - | High
13 | ... | ... | ... | ...

There are 48 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _WarmCookie_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by WarmCookie. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/.env` | Low
2 | File | `/?import` | Medium
3 | File | `/admin/aboutus.php` | High
4 | File | `/admin/app/product.php` | High
5 | File | `/admin/create_product.php` | High
6 | File | `/admin/deleteuser.php` | High
7 | File | `/admin/edit_supplier.php` | High
8 | File | `/admin/emp-profile-avatar.php` | High
9 | File | `/admin/process_category_edit.php` | High
10 | File | `/Admin/resultdetails.php` | High
11 | File | `/admin/voters_delete.php` | High
12 | File | `/administrator/bidlist.php` | High
13 | File | `/ajax.php?action=delete_member` | High
14 | File | `/ajax.php?action=save_deductions` | High
15 | File | `/api/swaggerui/static` | High
16 | File | `/api/wizard/getDualbandSync` | High
17 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
18 | File | `/backend/register.php` | High
19 | File | `/billing/test_accesscodelogin.php` | High
20 | File | `/boafrm/formMapDelDevice` | High
21 | File | `/boafrm/formReflashClientTbl` | High
22 | File | `/boafrm/formTracerouteDiagnosticRun` | High
23 | File | `/cancelar-enturmacao-em-lote/` | High
24 | File | `/cgi-bin/hd_config.cgi` | High
25 | File | `/cgi-bin/nas_sharing.cgi` | High
26 | File | `/cgi-bin/wlogin.cgi` | High
27 | File | `/client-data/<client_id>/collections/##/usermgmt.xml` | High
28 | File | `/common/info.cgi` | High
29 | File | `/cupseasylive/unitofmeasurementcreate.php` | High
30 | File | `/dataSet/testTransform;swagger-ui` | High
31 | File | `/debug/pprof` | Medium
32 | File | `/delete_member.php` | High
33 | File | `/dental_form.php` | High
34 | File | `/diario-de-observacoes/` | High
35 | File | `/edit-computer-detail.php` | High
36 | File | `/edit_student.php` | High
37 | File | `/expedit.php` | Medium
38 | File | `/export` | Low
39 | File | `/fossasia/open-event-server/blob/development/app/api/helpers/mail.py` | High
40 | ... | ... | ...

There are 341 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://github.com/Cisco-Talos/IOCs/blob/main/2024/10/warmcookie-analysis.txt
* https://search.censys.io/hosts/72.5.42.224
* https://threatfox.abuse.ch
* https://www.darkreading.com/cyberattacks-data-breaches/warmcookie-cyberattackers-backdoor-initial-access

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
