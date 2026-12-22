# CastleRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _CastleRAT_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with CastleRAT:

* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* [RU](https://vuldb.com/country/ru)
* ...

There are 9 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with CastleRAT or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [CastleRAT](https://vuldb.com/actor/castlerat) | High
2 | [GrayBravo](https://vuldb.com/actor/graybravo) | High
3 | [MuddyWater](https://vuldb.com/actor/muddywater) | High
4 | ... | ...

There are 1 more actor items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of CastleRAT.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [5.35.44.176](https://vuldb.com/ip/5.35.44.176) | v348180.hosted-by-vdsina.com | [GrayBravo](https://vuldb.com/actor/graybravo) | High
2 | [23.94.145.120](https://vuldb.com/ip/23.94.145.120) | 23-94-145-120-host.colocrossing.com | [MuddyWater](https://vuldb.com/actor/muddywater) | High
3 | [31.58.50.160](https://vuldb.com/ip/31.58.50.160) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
4 | [31.58.87.132](https://vuldb.com/ip/31.58.87.132) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
5 | [34.72.90.40](https://vuldb.com/ip/34.72.90.40) | 40.90.72.34.bc.googleusercontent.com | [GrayBravo](https://vuldb.com/actor/graybravo) | Medium
6 | [45.11.180.174](https://vuldb.com/ip/45.11.180.174) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
7 | [45.11.180.198](https://vuldb.com/ip/45.11.180.198) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
8 | [45.11.181.59](https://vuldb.com/ip/45.11.181.59) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
9 | [45.11.183.19](https://vuldb.com/ip/45.11.183.19) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
10 | [45.11.183.45](https://vuldb.com/ip/45.11.183.45) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
11 | [45.11.183.165](https://vuldb.com/ip/45.11.183.165) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
12 | [45.32.69.11](https://vuldb.com/ip/45.32.69.11) | 45.32.69.11.vultrusercontent.com | [GrayBravo](https://vuldb.com/actor/graybravo) | Medium
13 | [45.61.136.81](https://vuldb.com/ip/45.61.136.81) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
14 | [45.134.26.41](https://vuldb.com/ip/45.134.26.41) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
15 | [45.135.232.149](https://vuldb.com/ip/45.135.232.149) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
16 | [45.144.53.62](https://vuldb.com/ip/45.144.53.62) | 137397.h2.nexus | [GrayBravo](https://vuldb.com/actor/graybravo) | High
17 | [45.155.249.121](https://vuldb.com/ip/45.155.249.121) | - | [GrayBravo](https://vuldb.com/actor/graybravo) | High
18 | [46.28.67.22](https://vuldb.com/ip/46.28.67.22) | vds1514425.hosted-by-itldc.com | [GrayBravo](https://vuldb.com/actor/graybravo) | High
19 | ... | ... | ... | ...

There are 74 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within CastleRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during CastleRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/about.php` | High
2 | File | `/admin/aboutus.php` | High
3 | File | `/admin/add-customer-services.php` | High
4 | File | `/admin/admin-profile.php` | High
5 | File | `/Admin/adminlogin.php` | High
6 | File | `/admin/ajax.php?action=save_settings` | High
7 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
8 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/deferred_table.php` | High
9 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/dom_data.php` | High
10 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/dymanic_table.php` | High
11 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/html_table.php` | High
12 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/js_data.php` | High
13 | File | `/admin/change-emailid.php` | High
14 | File | `/admin/contact-us.php` | High
15 | File | `/admin/contactus.php` | High
16 | File | `/admin/customer-list.php` | High
17 | File | `/admin/delete_pending.php` | High
18 | File | `/admin/edit-admin.php` | High
19 | File | `/admin/edit-brand.php` | High
20 | File | `/admin/edit-student-profile.php` | High
21 | File | `/admin/edit-user.php` | High
22 | File | `/admin/editsite.php` | High
23 | File | `/admin/execedituser.php` | High
24 | File | `/admin/index2.html` | High
25 | File | `/admin/ipAddPost.php` | High
26 | File | `/admin/login` | Medium
27 | File | `/admin/nav/update` | High
28 | File | `/admin/quote-details.php` | High
29 | File | `/admin/sales-reports-detail.php` | High
30 | File | `/admin/search-pass.php` | High
31 | File | `/admin/search-property.php` | High
32 | File | `/admin/state.php` | High
33 | File | `/admin/student-registration.php` | High
34 | File | `/admin/user-bookings.php` | High
35 | File | `/admind45f74adbd95.php?c=email&m=add` | High
36 | File | `/api/v1/admin/` | High
37 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
38 | File | `/bbdms/admin/update-contactinfo.php` | High
39 | File | `/binutils/debug.c` | High
40 | File | `/boafrm/formDdns` | High
41 | File | `/cgi-bin/cstecgi.cgi` | High
42 | File | `/cgi-bin/downloadFile.cgi` | High
43 | File | `/cgi-bin/widget_api.cgi` | High
44 | ... | ... | ...

There are 384 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://bazaar.abuse.ch/sample/8d2e77912e2e1d9d8cafb76d4562686cfaad556ca1df1919bfba304b31193402/
* https://bazaar.abuse.ch/sample/c39bc5b30eef8eb76a89a9686476c73b43989487b5adccd2c0d0044c5a23e919/
* https://threatfox.abuse.ch
* https://tria.ge/251120-emp9gszkhy/behavioral2
* https://urlhaus.abuse.ch/url/3765491/
* https://urlhaus.abuse.ch/url/3822173/
* https://www.darktrace.com/blog/castleloader-castlerat-behind-tag150s-modular-malware-delivery-system
* https://www.jumpsec.com/guides/chainshell-muddywater-russian-criminal-infrastructure/
* https://www.recordedfuture.com/research/graybravos-castleloader-activity-clusters-target-multiple-industries
* https://www.threatdown.com/blog/castlerat-cyber-attack-is-the-first-to-abuse-deno-javascript-runtime-to-evade-enterprise-security/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
