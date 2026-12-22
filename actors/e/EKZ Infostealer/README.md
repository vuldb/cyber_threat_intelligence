# EKZ Infostealer - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [EKZ Infostealer](https://vuldb.com/actor/ekz_infostealer). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/ekz_infostealer](https://vuldb.com/actor/ekz_infostealer)

## Campaigns

The following _campaigns_ are known and can be associated with EKZ Infostealer:

* CVE-2026-35616

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with EKZ Infostealer:

* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* [CN](https://vuldb.com/country/cn)
* ...

There are 1 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of EKZ Infostealer.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [83.138.53.110](https://vuldb.com/ip/83.138.53.110) | - | CVE-2026-35616 | High
2 | [185.220.101.15](https://vuldb.com/ip/185.220.101.15) | berlin01.tor-exit.artikel10.org | CVE-2026-35616 | High
3 | [192.42.116.14](https://vuldb.com/ip/192.42.116.14) | this-is-a-tor-exit-node-hviv114.hviv.nl | CVE-2026-35616 | High

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _EKZ Infostealer_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by EKZ Infostealer. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/3/ucenter_api/code/register_nodb.php` | High
2 | File | `/?r=recruit/resume/edit&op=status` | High
3 | File | `/abs.php` | Medium
4 | File | `/account/forgotpassword` | High
5 | File | `/accounts_con/register_account` | High
6 | File | `/action/upload_file` | High
7 | File | `/add-category.php` | High
8 | File | `/add-lockertype.php` | High
9 | File | `/addcustind.php` | High
10 | File | `/addpayment.php` | High
11 | File | `/admin#article/edit?id=2` | High
12 | File | `/admin-api/mp/material/upload-news-image` | High
13 | File | `/admin-page.php` | High
14 | File | `/admin/` | Low
15 | File | `/admin/?action=home&do=shop:index&keyword=&kind=all` | High
16 | File | `/admin/?page=reports` | High
17 | File | `/admin/aboutus.php` | High
18 | File | `/admin/admin_user.php` | High
19 | File | `/admin/ad_list.php?action=pass` | High
20 | File | `/admin/ajax.php?action=login` | High
21 | File | `/admin/app/product.php` | High
22 | File | `/admin/app/service_crud.php` | High
23 | File | `/admin/app/web_crud.php` | High
24 | File | `/admin/article/list` | High
25 | File | `/admin/assign_save.php` | High
26 | File | `/admin/ballot_up.php` | High
27 | File | `/admin/bookings/view_details.php` | High
28 | File | `/admin/check_admin_login.php` | High
29 | File | `/admin/contact-us.php` | High
30 | File | `/admin/del_category.php` | High
31 | File | `/admin/department.php` | High
32 | File | `/admin/department/add` | High
33 | File | `/admin/edit-admin.php` | High
34 | File | `/admin/edit-propertytype.php` | High
35 | File | `/admin/edit_admin_details.php?id=admin` | High
36 | File | `/admin/edit_product.php` | High
37 | File | `/admin/eligibility.php` | High
38 | File | `/admin/expense-type` | High
39 | File | `/admin/expense_report.php` | High
40 | File | `/admin/fetch_product_details.php` | High
41 | File | `/admin/forms/add/step2.php?submission_type=direct` | High
42 | File | `/admin/includes/checklogin.php` | High
43 | File | `/admin/index.php` | High
44 | File | `/admin/key.php` | High
45 | File | `/admin/login.php` | High
46 | File | `/admin/maintenance/manage_department.php` | High
47 | File | `/admin/manage-students.php` | High
48 | File | `/admin/manage_model.php` | High
49 | File | `/admin/modal_add_course2.php` | High
50 | File | `/admin/mod_room/controller.php?action=add` | High
51 | File | `/admin/network/diag_pinginterface` | High
52 | File | `/admin/Operations/Role.php` | High
53 | File | `/admin/orders/view_order.php` | High
54 | File | `/admin/pages/update_go.php` | High
55 | File | `/admin/profile.php` | High
56 | File | `/admin/sales/invoices/mass-update/state` | High
57 | File | `/admin/session.php` | High
58 | File | `/admin/system.php` | High
59 | File | `/admin/team_update.php` | High
60 | File | `/admin/vacancy/index.php` | High
61 | File | `/adminPage/main/autoUpdate` | High
62 | File | `/adms/admin/?page=vehicles/view_transaction` | High
63 | File | `/ajax.php?action=load_answered` | High
64 | File | `/ajax.php?action=login` | High
65 | File | `/ajax.php?action=save_establishment` | High
66 | File | `/ample/app/action/edit_product.php` | High
67 | File | `/api/comment/add` | High
68 | File | `/api/connections` | High
69 | File | `/api/files/recipepictures/` | High
70 | File | `/api/usage/token/` | High
71 | File | `/api/user/update` | High
72 | File | `/api/v1/snapshots` | High
73 | File | `/api/v2/schema` | High
74 | File | `/api/ZRFirmware/set_time_zone` | High
75 | File | `/api/ZRnetwork/firstLogin` | High
76 | File | `/api/ZRnetwork/ping` | High
77 | File | `/api/ZRnetwork/set_syslog` | High
78 | File | `/api/ZRQos/set_online_client` | High
79 | File | `/app/api/controller/caiji.php` | High
80 | File | `/app/Domain/Dashboard/Templates/show.blade.php` | High
81 | File | `/approve_lawyer.php` | High
82 | File | `/ap_ip.cgi` | Medium
83 | File | `/article/DelectArticleById/` | High
84 | File | `/AssignmentSection/submission/upload.php` | High
85 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
86 | File | `/authenticate.php` | High
87 | File | `/base/api/v1.0/systemSettings/db_migrate_setting/` | High
88 | File | `/bin/boa` | Medium
89 | File | `/bin/httpd` | Medium
90 | File | `/birthing.php` | High
91 | File | `/birthing_print.php` | High
92 | File | `/boaform/admin/formgponConf` | High
93 | File | `/boafrm/formDiskCreateShare` | High
94 | File | `/boafrm/formIpQoS` | High
95 | File | `/boafrm/formPortFw` | High
96 | File | `/boafrm/formWlAc` | High
97 | File | `/bookingconfirm.php` | High
98 | File | `/callrec/roleAddAction.do` | High
99 | File | `/callrec/searchAction.do` | High
100 | File | `/callrec/userAddAction.do` | High
101 | File | `/cancel.php` | Medium
102 | File | `/CDGServer3/workflowE/useractivate/updateorg.jsp` | High
103 | File | `/cgi-bin/cstecgi.cgi` | High
104 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
105 | File | `/cgi-bin/ExportAllSettings.cgi` | High
106 | File | `/cgi-bin/json.cgi?PingTest` | High
107 | File | `/cgi-bin/koha/opac-MARCdetail.pl` | High
108 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
109 | File | `/cgi-bin/net_tr.cgi` | High
110 | File | `/cgi-bin/usb_device.cgi` | High
111 | File | `/change_pass/forgot_password_sql.php` | High
112 | File | `/check_availability.php` | High
113 | File | `/class/edit/edit` | High
114 | File | `/classes/Master.php?f=delete_service` | High
115 | File | `/classes/Master.php?f=save_enrollment` | High
116 | File | `/classes/Master.php?f=save_position` | High
117 | File | `/classes/Users.php?f=save` | High
118 | File | `/CMSInstall/install.aspx` | High
119 | File | `/College/login.php` | High
120 | File | `/com/esafenet/servlet/service/processsign/AutoSignService.java` | High
121 | File | `/com/esafenet/servlet/system/EncryptPolicyTypeService.java` | High
122 | File | `/common/sysFile/list` | High
123 | File | `/contact.php` | Medium
124 | File | `/contactus.php` | High
125 | File | `/controllers/control.php` | High
126 | File | `/create_profile` | High
127 | File | `/crm/login.php` | High
128 | File | `/dashboard/admin/saveroutine.php` | High
129 | File | `/dayrui/Fcms/View/system_log.html` | High
130 | File | `/dayrui/My/View/main.html` | High
131 | File | `/ddns.asp` | Medium
132 | File | `/delete_requirement.php` | High
133 | File | `/delete_user.php` | High
134 | File | `/department_viewmore.php` | High
135 | File | `/dets/index.php` | High
136 | File | `/dev-api/cms/file/upload` | High
137 | File | `/doc.html` | Medium
138 | File | `/Doctor/user_appointment.php` | High
139 | File | `/drug_recommender/Admin/edit_user.php` | High
140 | File | `/druid/index.html` | High
141 | File | `/Duty/AjaxHandle/UpLoadFloodPlanFile.ashx` | High
142 | File | `/Edit/php/upload_json.php` | High
143 | File | `/editmyeducation.php` | High
144 | File | `/editor/index.php` | High
145 | File | `/employee_gatepass/classes/Master.php?f=delete_department` | High
146 | File | `/employee_gatepass/classes/Users.php?f=ssave` | High
147 | File | `/employer/login.php` | High
148 | ... | ... | ...

There are 1315 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://arcticwolf.com/resources/blog/forticlient-ems-exploited-via-cve-2026-35616-to-deliver-ekz-infostealer-disguised-as-a-fortinet-patch/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
