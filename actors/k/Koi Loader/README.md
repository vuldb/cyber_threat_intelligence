# Koi Loader - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Koi Loader](https://vuldb.com/actor/koi_loader). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/koi_loader](https://vuldb.com/actor/koi_loader)

## Campaigns

The following _campaigns_ are known and can be associated with Koi Loader:

* Koi Stealer

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Koi Loader:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [CN](https://vuldb.com/country/cn)
* ...

There are 23 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Koi Loader.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.58.15.233](https://vuldb.com/ip/2.58.15.233) | - | - | High
2 | [5.101.84.22](https://vuldb.com/ip/5.101.84.22) | vm20964.hyper.hosting | - | High
3 | [37.49.226.113](https://vuldb.com/ip/37.49.226.113) | - | - | High
4 | [45.14.227.125](https://vuldb.com/ip/45.14.227.125) | static.pwxs.net | - | High
5 | [45.90.58.1](https://vuldb.com/ip/45.90.58.1) | vds1337517.hosted-by-itldc.com | Koi Stealer | High
6 | [62.233.57.162](https://vuldb.com/ip/62.233.57.162) | gogitlone77478.pserver.space | - | High
7 | ... | ... | ... | ...

There are 25 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Koi Loader_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-28 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-267, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Koi Loader. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `%PROGRAMDATA%\Razer\Synapse3\Service\bin` | High
2 | File | `../mtd/Config/Sha1Account1` | High
3 | File | `/?p=products` | Medium
4 | File | `/?page=tickets` | High
5 | File | `/abs.php` | Medium
6 | File | `/acceptoffres.php` | High
7 | File | `/action/upload_file` | High
8 | File | `/add-students.php` | High
9 | File | `/addcategory.php` | High
10 | File | `/addcustcom.php` | High
11 | File | `/addcustind.php` | High
12 | File | `/addstock.php` | High
13 | File | `/add_contestant.php` | High
14 | File | `/admin-profile.php` | High
15 | File | `/admin/` | Low
16 | File | `/admin/?page=product/manage_product&id=2` | High
17 | File | `/admin/?page=reports` | High
18 | File | `/admin/action/new-feed.php` | High
19 | File | `/admin/action/update-deworm.php` | High
20 | File | `/admin/add_postlogin.php` | High
21 | File | `/admin/admin_cl.php?mudi=revPwd` | High
22 | File | `/admin/admin_feature.php` | High
23 | File | `/admin/admin_football.php` | High
24 | File | `/admin/application-bwdates-reports-details.php` | High
25 | File | `/admin/contact-us.php` | High
26 | File | `/admin/deleteitem.php` | High
27 | File | `/admin/foreigner-search.php` | High
28 | File | `/admin/goods/update` | High
29 | File | `/Admin/Http/Controllers/FileManagerController.php` | High
30 | File | `/admin/index.php` | High
31 | File | `/admin/index.php?r=friendly-link%2Fupdate` | High
32 | File | `/admin/invoice.php` | High
33 | File | `/admin/list_ipAddressPolicy.php` | High
34 | File | `/admin/login.php` | High
35 | File | `/admin/mod_room/controller.php?action=add` | High
36 | File | `/admin/receipt.php` | High
37 | File | `/admin/reg.php` | High
38 | File | `/Admin/registration.php` | High
39 | File | `/admin/role` | Medium
40 | File | `/admin/search-vehicle.php` | High
41 | File | `/admin/system.html` | High
42 | File | `/admin/template/update` | High
43 | File | `/admin/user-bookings.php` | High
44 | File | `/admin/users.php` | High
45 | File | `/adminpanel/admin/facebox_modal/updateCourse.php` | High
46 | File | `/admin_ping.htm` | High
47 | File | `/admin_route/dec_service_credits.php` | High
48 | File | `/ajax.php` | Medium
49 | File | `/ajax.php?action=delete_deductions` | High
50 | File | `/ajax.php?action=login` | High
51 | File | `/ajax.php?action=save_station` | High
52 | File | `/ajax.php?action=signup` | High
53 | File | `/ajax/check_medicine_name.php` | High
54 | File | `/ajax/getBasicInfo.php` | High
55 | File | `/alphaware/details.php` | High
56 | File | `/animalsupdate.php` | High
57 | File | `/api/authentication/login` | High
58 | File | `/api/controllers/admin/app/ComboController.php` | High
59 | File | `/api/file/multiDownload` | High
60 | File | `/api/files/recipepictures/` | High
61 | File | `/api/get-browser-snapshot` | High
62 | File | `/api/role` | Medium
63 | File | `/api/semantic/database/testConnect` | High
64 | File | `/api/system/cluster_config/` | High
65 | File | `/api/v2/open/tablesInfo` | High
66 | File | `/api /v3/auth` | High
67 | File | `/application/index/controller/Databasesource.php` | High
68 | File | `/application/index/controller/Screen.php` | High
69 | File | `/application/pay/controller/Api.php` | High
70 | File | `/apps/login_auth.php` | High
71 | File | `/apps/reg_go.php` | High
72 | File | `/assets/php/upload.php` | High
73 | File | `/authentication.cgi` | High
74 | File | `/billing/pms_check.php` | High
75 | File | `/boafrm/formDebugDiagnosticRun` | High
76 | File | `/boafrm/formMapDelDevice` | High
77 | File | `/boafrm/formTracerouteDiagnosticRun` | High
78 | File | `/building/backmgr/urlpage/mobileurl/configfile/jx2_config.ini` | High
79 | File | `/catalog/all-products` | High
80 | File | `/cgi-bin/adm.cgi` | High
81 | File | `/cgi-bin/cstecgi.cgi` | High
82 | File | `/cgi-bin/luci/api/auth` | High
83 | File | `/cgi-bin/myMusic.cgi` | High
84 | File | `/cgi-bin/nas_sharing.cgi` | High
85 | File | `/cgi-bin/p1_ftpserver.php` | High
86 | File | `/cgi-bin/photocenter_mgr.cgi` | High
87 | File | `/cgi-bin/vitogate.cgi` | High
88 | File | `/check_image_and_trigger_recovery API` | High
89 | File | `/classes/Master.php?f=delete_category` | High
90 | File | `/classes/SystemSettings.php?f=update_settings` | High
91 | File | `/classes/Users.php?f=save` | High
92 | File | `/cobbler-api` | Medium
93 | ... | ... | ...

There are 818 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://bazaar.abuse.ch/sample/09ef17dc4284a8d1a8b937354bd8137aa9c0d98bffb897bd891ccff854484e43/
* https://bazaar.abuse.ch/sample/3d5e248553560ac79b13e46bf8928a9832ea9a782c973d1c303f5236c427158b/
* https://bazaar.abuse.ch/sample/4a5ebb6b3a57d38caecb10cd82b8858e384a44875eefdba10cb8b478527fe264/
* https://bazaar.abuse.ch/sample/7d7319a069e4ce6453f554bd52c6103db586c3615e8f1bbc59748b11b2c9a926/
* https://bazaar.abuse.ch/sample/80ee52a320d812693f2e3ba097f80ad08544cd6db17f33c25848cc15550d4d3d/
* https://bazaar.abuse.ch/sample/209a201ff990f670277ecac05dfdd47df6e4994eafb5edc951063793dd5e1631/
* https://bazaar.abuse.ch/sample/311d17e119c43e123a8dc7178ec01366835e6b59300ac1c72b7dd2b5e7aaa9c0/
* https://bazaar.abuse.ch/sample/417b59d97637d2b392b1704a7b5fc59a18a1dfcc13287466ca7707b1a32b4bf6/
* https://bazaar.abuse.ch/sample/a2c657d444e0eb521fe607bc9ab8b1973c6dfb2491e38ec7af1ba0e11e3d2cd9/
* https://bazaar.abuse.ch/sample/a25c2f61baffb62e56e161682a8fae587e2ff853d47c2b4a8d1564fb7ed93327/
* https://bazaar.abuse.ch/sample/dd56d8d92b125dc1cbd12a164274adf032f2053bfa5ac48c39e645fa1b61400f/
* https://bazaar.abuse.ch/sample/fafde0e22150c3eba1eb48ea2a64d6708e9a53f0e9eb1b6eda249deca64a74f9/
* https://bazaar.abuse.ch/sample/ff9199f95e971bb88346a2e6cdff81a7bd89d4b99ea46be005e32ff85606c8da/
* https://github.com/esThreatIntelligence/iocs/blob/main/Koi/iocs_4-4-2024.txt
* https://malware-traffic-analysis.net/2025/01/23/index.html
* https://threatfox.abuse.ch
* https://tria.ge/240901-w33m7aygje
* https://www.malware-traffic-analysis.net/2024/04/04/index.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
