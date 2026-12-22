# Handala Hack - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Handala Hack_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Handala Hack:

* [US](https://vuldb.com/country/us)
* [IQ](https://vuldb.com/country/iq)
* [IL](https://vuldb.com/country/il)
* ...

There are 39 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Handala Hack or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Void Manticore](https://vuldb.com/actor/void_manticore) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Handala Hack.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [31.57.35.223](https://vuldb.com/ip/31.57.35.223) | - | [Void Manticore](https://vuldb.com/actor/void_manticore) | High
2 | [82.25.35.25](https://vuldb.com/ip/82.25.35.25) | - | [Void Manticore](https://vuldb.com/actor/void_manticore) | High
3 | [107.189.19.52](https://vuldb.com/ip/107.189.19.52) | 52.19.189.107.static.cloudzy.com | [Void Manticore](https://vuldb.com/actor/void_manticore) | High
4 | ... | ... | ... | ...

There are 5 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Handala Hack. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-29, CWE-36, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Handala Hack. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/?page=tracks` | High
3 | File | `/account/forgotpassword` | High
4 | File | `/Account/login.php` | High
5 | File | `/account/ResetPassword` | High
6 | File | `/add-computer.php` | High
7 | File | `/add-course.php` | High
8 | File | `/addclient1.php` | High
9 | File | `/add_reference_to_local_model` | High
10 | File | `/admin` | Low
11 | File | `/admin-api/system/mail-log/page` | High
12 | File | `/admin/` | Low
13 | File | `/Admin/additems.php` | High
14 | File | `/admin/addpackage.php` | High
15 | File | `/admin/add_postlogin.php` | High
16 | File | `/admin/admin_action.php` | High
17 | File | `/admin/ajax.php?action=delete_recruitment_status` | High
18 | File | `/admin/ajax.php?action=login` | High
19 | File | `/admin/ajax.php?action=save_settings` | High
20 | File | `/admin/announcement/index.php?view=add` | High
21 | File | `/admin/article.php` | High
22 | File | `/admin/booking-search.php` | High
23 | File | `/admin/checkout_query.php` | High
24 | File | `/admin/class.php` | High
25 | File | `/Admin/detail.php` | High
26 | File | `/admin/edit-accepted-appointment.php` | High
27 | File | `/admin/edit_categories.php` | High
28 | File | `/admin/filemanager/view` | High
29 | File | `/admin/index.php` | High
30 | File | `/admin/index2.html` | High
31 | File | `/admin/inventory/manage_stock.php` | High
32 | File | `/admin/maintenance/view_designation.php` | High
33 | File | `/admin/manage-admins.php` | High
34 | File | `/admin/manage-pages.php` | High
35 | File | `/admin/receipt.php` | High
36 | File | `/admin/reg-users.php` | High
37 | File | `/admin/reminders/manage_reminder.php` | High
38 | File | `/admin/student.php` | High
39 | File | `/admin/update_user.php` | High
40 | File | `/admin/view-enquiry-detail.php` | High
41 | File | `/adminapi/system/file/openfile` | High
42 | File | `/adminSQL` | Medium
43 | File | `/airag/knowledge/doc/edit` | High
44 | File | `/ajax.php?action=delete_deductions` | High
45 | File | `/ajax.php?action=login` | High
46 | File | `/ajax.php?action=save_deductions` | High
47 | File | `/ajax.php?action=save_supplier` | High
48 | File | `/api.php` | Medium
49 | File | `/api.php?method=protectedMethod` | High
50 | File | `/api/ce/submit` | High
51 | File | `/Api/FileUploadApi.ashx` | High
52 | File | `/api/timeline` | High
53 | File | `/api/v1/contenttype` | High
54 | File | `/api/v1/initialization/embedding/test` | High
55 | File | `/api/wizard/getsyncpppoecfg` | High
56 | File | `/api/wizard/getWifiNeighbour` | High
57 | File | `/app/checkout/update.php` | High
58 | File | `/app/fax/fax_view.php` | High
59 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
60 | File | `/backup.pl` | Medium
61 | File | `/bbdms/admin/update-contactinfo.php` | High
62 | File | `/bin/gpio` | Medium
63 | File | `/bin/httpd` | Medium
64 | File | `/Bloodgroop_process.php` | High
65 | File | `/boaform/admin/formLogin` | High
66 | File | `/boaform/formWlanSetup` | High
67 | File | `/boafrm/formDebugDiagnosticRun` | High
68 | File | `/boafrm/formFilter` | High
69 | File | `/boafrm/formIpQoS` | High
70 | File | `/boafrm/formWsc` | High
71 | File | `/categories.php` | High
72 | File | `/category.php` | High
73 | File | `/cgi-bin/` | Medium
74 | File | `/cgi-bin/account_mgr.cgi?cmd=cgi_user_add` | High
75 | File | `/cgi-bin/cstecgi.cgi` | High
76 | File | `/cgi-bin/login.cgi` | High
77 | File | `/cgi-bin/webfile_mgr.cgi` | High
78 | File | `/cgi-bin/wlogin.cgi` | High
79 | File | `/chat/group/send` | High
80 | File | `/check_student.php` | High
81 | File | `/classes/Login.php` | High
82 | File | `/classes/Master.php?f=delete_category` | High
83 | File | `/classes/Master.php?f=delete_payment` | High
84 | File | `/classes/SystemSettings.php?f=update_settings` | High
85 | File | `/ClickAndBanexDemo/admin/admin_dblayers.asp` | High
86 | File | `/com/esafenet/servlet/policy/PrintPolicyService.java` | High
87 | File | `/common/info.cgi` | High
88 | File | `/contact.php` | Medium
89 | File | `/crm/contact/transfer` | High
90 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1&related_module=Singin` | High
91 | File | `/cusfindphar2.php` | High
92 | File | `/customer_add_action.php` | High
93 | File | `/ddns.asp?opt=add` | High
94 | File | `/Default.aspx` | High
95 | File | `/deletefile.php` | High
96 | File | `/Digital-Infrastructure-9.6.7/y9-digitalbase-webapp/y9-module-filemanager/risenet-y9boot-webapp-filemanager/src/main/java/net/risesoft/y9public/controller/Y9FileController.java` | High
97 | File | `/doctor/deleteappointment.php` | High
98 | ... | ... | ...

There are 864 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://research.checkpoint.com/2026/handala-hack-unveiling-groups-modus-operandi/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
