# Loda - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Loda](https://vuldb.com/actor/loda). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/loda](https://vuldb.com/actor/loda)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Loda:

* [VN](https://vuldb.com/country/vn)
* [US](https://vuldb.com/country/us)
* [SH](https://vuldb.com/country/sh)
* ...

There are 6 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Loda.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.58.56.188](https://vuldb.com/ip/2.58.56.188) | powered.by.rdp.sh | - | High
2 | [3.141.204.47](https://vuldb.com/ip/3.141.204.47) | ec2-3-141-204-47.us-east-2.compute.amazonaws.com | - | Medium
3 | [5.241.95.104](https://vuldb.com/ip/5.241.95.104) | m5-240-95-104.cust.tele2.lv | - | High
4 | [13.40.105.36](https://vuldb.com/ip/13.40.105.36) | ec2-13-40-105-36.eu-west-2.compute.amazonaws.com | - | Medium
5 | [16.170.93.15](https://vuldb.com/ip/16.170.93.15) | ec2-16-170-93-15.eu-north-1.compute.amazonaws.com | - | Medium
6 | [20.93.112.67](https://vuldb.com/ip/20.93.112.67) | - | - | High
7 | [34.174.95.150](https://vuldb.com/ip/34.174.95.150) | 150.95.174.34.bc.googleusercontent.com | - | Medium
8 | [37.0.14.214](https://vuldb.com/ip/37.0.14.214) | - | - | High
9 | [45.155.249.183](https://vuldb.com/ip/45.155.249.183) | - | - | High
10 | ... | ... | ... | ...

There are 38 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Loda_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24, CWE-36 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Loda. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/AcceptZip.ashx` | High
2 | File | `/actuator` | Medium
3 | File | `/add-normal-ticket.php` | High
4 | File | `/add-subadmin.php` | High
5 | File | `/addcategory.php` | High
6 | File | `/addfriend.php` | High
7 | File | `/admin` | Low
8 | File | `/admin.php?&m=Public&a=login` | High
9 | File | `/admin.php?c=upload&f=zip&_noCache=0.1683794968` | High
10 | File | `/admin.php?id=inbox` | High
11 | File | `/Admin/add-admin.php` | High
12 | File | `/admin/add-customer.php` | High
13 | File | `/admin/add_activity.php` | High
14 | File | `/admin/add_room.php` | High
15 | File | `/admin/add_trainers.php` | High
16 | File | `/admin/admin-profile.php` | High
17 | File | `/admin/admin_login_process.php` | High
18 | File | `/admin/admin_running.php` | High
19 | File | `/admin/ajax.php?action=delete_category` | High
20 | File | `/admin/ajax_product.php` | High
21 | File | `/admin/apply.php` | High
22 | File | `/admin/ballot_up.php` | High
23 | File | `/admin/book_add.php` | High
24 | File | `/admin/categories/manage_category.php` | High
25 | File | `/admin/category.php` | High
26 | File | `/admin/check_availability.php` | High
27 | File | `/admin/class%20schedule/delete_batch.php` | High
28 | File | `/admin/clientview.php` | High
29 | File | `/admin/config/list.html` | High
30 | File | `/admin/contactus.php` | High
31 | File | `/admin/course.php` | High
32 | File | `/admin/delete_activity.php` | High
33 | File | `/admin/edit-admin.php` | High
34 | File | `/admin/edit-post.php` | High
35 | File | `/admin/edit-user-profile.php` | High
36 | File | `/admin/edit_admin_query.php` | High
37 | File | `/admin/edit_customer.php` | High
38 | File | `/admin/edit_product.php` | High
39 | File | `/admin/edit_room.php` | High
40 | File | `/admin/edit_title.php?id=1` | High
41 | File | `/admin/email_setup.php` | High
42 | File | `/admin/fields/manage_field.php` | High
43 | File | `/admin/forgot-password.php` | High
44 | File | `/Admin/Http/Controllers/FileManagerController.php` | High
45 | File | `/admin/index.php` | High
46 | File | `/admin/index.php?page=categories` | High
47 | File | `/admin/insert-product.php` | High
48 | File | `/admin/login.php` | High
49 | File | `/admin/manage-pages.php` | High
50 | File | `/admin/Member/index.html` | High
51 | File | `/admin/menu.php` | High
52 | File | `/admin/menus/view_menu.php` | High
53 | File | `/admin/mod_amenities/index.php?view=add` | High
54 | File | `/admin/network/diag_ping6` | High
55 | File | `/admin/Operations/Role.php` | High
56 | File | `/admin/options-theme.php` | High
57 | File | `/admin/overtime_add.php` | High
58 | File | `/admin/pages/update_go.php` | High
59 | File | `/admin/plan/examExportPDF` | High
60 | File | `/admin/profit_report.php` | High
61 | File | `/admin/roomdel.php` | High
62 | File | `/admin/service.php` | High
63 | File | `/admin/service_requests/manage_inventory.php` | High
64 | File | `/Admin/sporttype.php` | High
65 | File | `/admin/student-history.php` | High
66 | File | `/admin/system.php` | High
67 | File | `/admin/tools.php` | High
68 | File | `/admin/update-image1.php` | High
69 | File | `/admin/user-payment.php` | High
70 | File | `/admin/user.php` | High
71 | File | `/admin/user/controller.php` | High
72 | File | `/admin/users` | Medium
73 | File | `/admin/users.php` | High
74 | File | `/admin/view-member-report.php` | High
75 | File | `/admin/view_reserved.php` | High
76 | File | `/administrator/index.php` | High
77 | File | `/adminpanel/admin/facebox_modal/updateCourse.php` | High
78 | File | `/admin_class.php` | High
79 | File | `/ajax.php?action=delete_user` | High
80 | File | `/api` | Low
81 | File | `/api/auth/login` | High
82 | File | `/api/esps` | Medium
83 | File | `/api/job/add/` | High
84 | File | `/api/role` | Medium
85 | File | `/api/Security/` | High
86 | File | `/api/v1/account/reset-password` | High
87 | File | `/api/v1/channels` | High
88 | File | `/api/v1/login` | High
89 | File | `/api/v1/record/buffer/convert` | High
90 | File | `/api/v1/toolbox/device/update/swap` | High
91 | File | `/api/v2/open/rowsInfo` | High
92 | File | `/api/wizard/getCapability` | High
93 | File | `/App/Tpl/Admin/Default/Channel/index.html.Attackers` | High
94 | File | `/appDetail.jsp` | High
95 | File | `/apps/api/views/deploy_api.py` | High
96 | File | `/apps/system/api/user.go` | High
97 | File | `/asn1/ber_encoder.c` | High
98 | File | `/attendance-php/Admin/createClass.php?action=edit` | High
99 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
100 | File | `/bin/httpd` | Medium
101 | File | `/bin/netis.cgi` | High
102 | File | `/boaform/admin/formLogin` | High
103 | File | `/boafrm/formDMZ` | High
104 | File | `/boafrm/formPortFw` | High
105 | File | `/boafrm/formReflashClientTbl` | High
106 | File | `/boafrm/formSaveConfig` | High
107 | File | `/boafrm/formWanConfigSetup` | High
108 | File | `/borrowed_equip_report.php` | High
109 | File | `/c6/Jhsoft.Web.projectmanage/TaskManage/AddTask.aspx/?Type=add` | High
110 | File | `/campaign.php` | High
111 | File | `/cancelorder.php` | High
112 | File | `/cgi-bin/adm.cgi` | High
113 | File | `/cgi-bin/cstecgi.cgi` | High
114 | File | `/cgi-bin/DownloadFlash` | High
115 | File | `/cgi-bin/download_mgr.cgi` | High
116 | ... | ... | ...

There are 1028 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://app.any.run/tasks/0370524d-75ee-4ea2-ad99-01e40a8d6b4a
* https://bazaar.abuse.ch/sample/757060d1a348f54c2fceeb3337e0e8b8a984d3f3001ffc27771dd49f559254e7/
* https://github.com/Cisco-Talos/IOCs/blob/main/2022/11/get-a-loda-this.txt
* https://github.com/rapid7/Rapid7-Labs/blob/main/IOCs/LodaRat/IOC's.txt
* https://threatfox.abuse.ch
* https://www.virustotal.com/gui/file/052fba70767b01cb674b9311a220181a87bdf47161280bb6335c6024e163139c/detection

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
