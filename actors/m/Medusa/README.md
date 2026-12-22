# Medusa - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Medusa](https://vuldb.com/actor/medusa). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/medusa](https://vuldb.com/actor/medusa)

## Campaigns

The following _campaigns_ are known and can be associated with Medusa:

* SimpleHelp

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Medusa:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [CN](https://vuldb.com/country/cn)
* ...

There are 21 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Medusa.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.42.78.61](https://vuldb.com/ip/5.42.78.61) | - | - | High
2 | [5.61.49.177](https://vuldb.com/ip/5.61.49.177) | - | - | High
3 | [5.182.87.27](https://vuldb.com/ip/5.182.87.27) | - | - | High
4 | [8.217.23.144](https://vuldb.com/ip/8.217.23.144) | - | - | High
5 | [20.0.25.177](https://vuldb.com/ip/20.0.25.177) | - | - | High
6 | [31.220.45.120](https://vuldb.com/ip/31.220.45.120) | rhel9-satellite.vincenzomele.it | - | High
7 | [45.15.157.16](https://vuldb.com/ip/45.15.157.16) | scientific-group.aeza.network | - | High
8 | [45.61.185.34](https://vuldb.com/ip/45.61.185.34) | - | - | High
9 | [45.145.167.117](https://vuldb.com/ip/45.145.167.117) | hms16304.hostmyservers.me | - | High
10 | [45.150.65.121](https://vuldb.com/ip/45.150.65.121) | vm1757649.stark-industries.solutions | - | High
11 | [64.52.80.13](https://vuldb.com/ip/64.52.80.13) | - | - | High
12 | ... | ... | ... | ...

There are 45 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Medusa_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-294 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Medusa. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/add-book.php` | High
2 | File | `/admin` | Low
3 | File | `/admin/action/delete-vaccine.php` | High
4 | File | `/admin/admin-profile.php` | High
5 | File | `/admin/app/product.php` | High
6 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
7 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/dymanic_table.php` | High
8 | File | `/admin/conferences/list/` | High
9 | File | `/admin/doctor-specilization.php` | High
10 | File | `/admin/edit-card-detail.php` | High
11 | File | `/Admin/EditCategory` | High
12 | File | `/admin/edit_area.php` | High
13 | File | `/admin/home.php?con=add` | High
14 | File | `/admin/index.php` | High
15 | File | `/admin/index2.html` | High
16 | File | `/admin/inquiries/view_inquiry.php` | High
17 | File | `/admin/manage-normal-ticket.php` | High
18 | File | `/admin/manage_user.php` | High
19 | File | `/admin/normal-bwdates-reports-details.php` | High
20 | File | `/admin/notes/create` | High
21 | File | `/admin/pages/list` | High
22 | File | `/admin/product.php` | High
23 | File | `/admin/reg.php` | High
24 | File | `/admin/sales/view_details.php` | High
25 | File | `/admin/settings/users/edit/` | High
26 | File | `/admin/subscriber-csv.php` | High
27 | File | `/admin/update_room.php` | High
28 | File | `/admin/usersettingdel.php` | High
29 | File | `/admin_class.php` | High
30 | File | `/alphaware/summary.php` | High
31 | File | `/api/baskets/{name}` | High
32 | File | `/api/dept` | Medium
33 | File | `/api/swaggerui/static` | High
34 | File | `/api/v1/serve/awel/flow/import` | High
35 | File | `/api /v3/auth` | High
36 | File | `/Applications/Endurance.app/Contents/Library/LaunchServices/com.MagnetismStudios.endurance.helper` | High
37 | File | `/apply.cgi` | Medium
38 | File | `/App_Resource/UEditor/server/upload.aspx` | High
39 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
40 | File | `/backend/admin/his_admin_register_patient.php` | High
41 | File | `/book_list.php` | High
42 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
43 | File | `/category.php` | High
44 | File | `/cgAutoListController.do?datagrid` | High
45 | File | `/cgi-bin/cstecgi.cgi` | High
46 | File | `/cgi-bin/cstecgi.cgi?action=login` | High
47 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
48 | File | `/cgi-bin/login_action.cgi` | High
49 | File | `/cgi-bin/R19.9/easy1350.pl` | High
50 | File | `/cgi-bin/tosei_kikai.php` | High
51 | File | `/checkout/ConfirmOrder/` | High
52 | File | `/classes/Master.php` | High
53 | File | `/classes/Master.php?f=delete_category` | High
54 | File | `/classes/SystemSettings.php?f=update_settings` | High
55 | File | `/collection/all` | High
56 | File | `/com/esafenet/policy/action/PolicyPushControlAction.java` | High
57 | File | `/com/esafenet/servlet/policy/PrintPolicyService.java` | High
58 | File | `/command_port.ini` | High
59 | File | `/cupseasylive/countrymodify.php` | High
60 | File | `/cupseasylive/taxstructurelist.php` | High
61 | File | `/dcim/rack/` | Medium
62 | File | `/deal/{note_id}/note` | High
63 | File | `/decoration/admin/update_image.php` | High
64 | File | `/edit_upatient.php` | High
65 | File | `/endpoint/add-user.php` | High
66 | File | `/endpoint/delete-expense.php` | High
67 | File | `/endpoint/update-bookmark.php` | High
68 | File | `/file/delete.php` | High
69 | ... | ... | ...

There are 601 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/talos-ir-ransomware-engagements-and-the-significance-of-timeliness-in-incident-response/
* https://cyble.com/blog/new-medusa-botnet-emerging-via-mirai-botnet-targeting-linux-users/
* https://threatfox.abuse.ch
* https://tracker.viriback.com/index.php?q=5.42.78.61
* https://tracker.viriback.com/index.php?q=5.61.49.177
* https://tracker.viriback.com/index.php?q=45.15.157.16
* https://tracker.viriback.com/index.php?q=64.52.80.13
* https://tracker.viriback.com/index.php?q=77.105.146.254
* https://tracker.viriback.com/index.php?q=77.105.147.1
* https://tracker.viriback.com/index.php?q=77.105.147.136
* https://tracker.viriback.com/index.php?q=79.137.199.199
* https://tracker.viriback.com/index.php?q=79.137.202.24
* https://tracker.viriback.com/index.php?q=79.137.207.226
* https://tracker.viriback.com/index.php?q=85.192.63.65
* https://tracker.viriback.com/index.php?q=89.185.85.34
* https://tracker.viriback.com/index.php?q=89.185.85.132
* https://tracker.viriback.com/index.php?q=89.208.103.72
* https://tracker.viriback.com/index.php?q=89.208.107.158
* https://tracker.viriback.com/index.php?q=95.181.173.8
* https://tracker.viriback.com/index.php?q=95.181.173.233
* https://tracker.viriback.com/index.php?q=95.181.173.235
* https://tracker.viriback.com/index.php?q=146.70.161.13
* https://tracker.viriback.com/index.php?q=162.33.179.114
* https://tracker.viriback.com/index.php?q=185.46.46.133
* https://tracker.viriback.com/index.php?q=185.106.94.31
* https://tracker.viriback.com/index.php?q=185.112.83.36
* https://tracker.viriback.com/index.php?q=193.233.133.81
* https://tracker.viriback.com/index.php?q=193.233.133.97
* https://tracker.viriback.com/index.php?q=193.233.133.153
* https://tracker.viriback.com/index.php?q=193.233.133.198
* https://tracker.viriback.com/index.php?q=193.233.133.243
* https://tracker.viriback.com/index.php?q=212.113.116.56
* https://twitter.com/Jane_0sint/status/1670048531665518592
* https://www.bitdefender.com/blog/businessinsights/medusa-ransomware-a-growing-threat-with-a-bold-online-presence/
* https://www.darktrace.com/blog/under-medusas-gaze-how-darktrace-uncovers-rmm-abuse-in-ransomware-campaigns
* https://www.f5.com/labs/articles/weekly-threat-bulletin-june-3rd-2026

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
