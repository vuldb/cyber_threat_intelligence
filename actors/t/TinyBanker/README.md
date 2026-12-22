# TinyBanker - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [TinyBanker](https://vuldb.com/actor/tinybanker). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/tinybanker](https://vuldb.com/actor/tinybanker)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with TinyBanker:

* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* [CN](https://vuldb.com/country/cn)
* ...

There are 1 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of TinyBanker.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [13.32.207.78](https://vuldb.com/ip/13.32.207.78) | server-13-32-207-78.iad66.r.cloudfront.net | - | High
2 | [78.108.118.108](https://vuldb.com/ip/78.108.118.108) | g2wmcs22-3-isp1.fra.expertcity.com | - | High
3 | [78.108.118.118](https://vuldb.com/ip/78.108.118.118) | g2wmcs26-1-isp1.fra.expertcity.com | - | High
4 | ... | ... | ... | ...

There are 5 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _TinyBanker_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by TinyBanker. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/3/ucenter_api/code/register_nodb.php` | High
2 | File | `/accounts_con/register_account` | High
3 | File | `/action.php` | Medium
4 | File | `/action/upload_file` | High
5 | File | `/addcustind.php` | High
6 | File | `/addpayment.php` | High
7 | File | `/add_overtime.php` | High
8 | File | `/admin-api/mp/material/upload-news-image` | High
9 | File | `/admin-page.php` | High
10 | File | `/admin/` | Low
11 | File | `/admin/?action=home&do=shop:index&keyword=&kind=all` | High
12 | File | `/admin/admin-profile.php` | High
13 | File | `/admin/adminHome.php` | High
14 | File | `/admin/admin_login_process.php` | High
15 | File | `/admin/admin_user.php` | High
16 | File | `/admin/ad_list.php?action=pass` | High
17 | File | `/admin/ajax.php?action=login` | High
18 | File | `/admin/app/service_crud.php` | High
19 | File | `/admin/app/web_crud.php` | High
20 | File | `/admin/article/list` | High
21 | File | `/admin/assign_save.php` | High
22 | File | `/admin/ballot_up.php` | High
23 | File | `/admin/categories/update` | High
24 | File | `/admin/category_save.php` | High
25 | File | `/admin/chart1.php` | High
26 | File | `/admin/class.php?dowhat=modifyclass` | High
27 | File | `/admin/cms_content.php` | High
28 | File | `/admin/combo.php` | High
29 | File | `/admin/contactus.php` | High
30 | File | `/admin/controller/JobLogController.java` | High
31 | File | `/admin/customers/login-as-customer/` | High
32 | File | `/admin/del_service.php` | High
33 | File | `/admin/department.php` | High
34 | File | `/admin/edit-admin.php` | High
35 | File | `/admin/edit-propertytype.php` | High
36 | File | `/admin/expense-type` | High
37 | File | `/admin/expense_report.php` | High
38 | File | `/admin/file/rename.do` | High
39 | File | `/admin/forms/add/step2.php?submission_type=direct` | High
40 | File | `/admin/home.php?con=add` | High
41 | File | `/admin/index.php` | High
42 | File | `/admin/index.php?page=manage_product` | High
43 | File | `/admin/index.php?page=site_settings` | High
44 | File | `/admin/key.php` | High
45 | File | `/admin/login.php` | High
46 | File | `/admin/login_process.php` | High
47 | File | `/admin/manage-students.php` | High
48 | File | `/admin/manage_model.php` | High
49 | File | `/admin/manage_user.php` | High
50 | File | `/admin/modal_add_course.php` | High
51 | File | `/admin/modal_add_course1.php` | High
52 | File | `/admin/modal_add_course2.php` | High
53 | File | `/admin/modal_add_product.php` | High
54 | File | `/admin/mod_room/controller.php?action=add` | High
55 | File | `/admin/Operations/Role.php` | High
56 | File | `/admin/pages/update_go.php` | High
57 | File | `/admin/profile.php` | High
58 | File | `/admin/reports/index.php` | High
59 | File | `/admin/sales/invoices/mass-update/state` | High
60 | File | `/admin/service.php` | High
61 | File | `/admin/session.php` | High
62 | File | `/admin/system.php` | High
63 | File | `/admin/twitter.php` | High
64 | File | `/admin/update-rooms.php` | High
65 | File | `/admin/user-search.php` | High
66 | File | `/admin/userproductdeletequery.php` | High
67 | File | `/admin/userprofile.php` | High
68 | File | `/admin/vacancy/index.php` | High
69 | File | `/adminpanel/admin/query/deleteExamExe.php` | High
70 | File | `/adms/admin/?page=user/manage_user` | High
71 | File | `/adms/admin/?page=vehicles/view_transaction` | High
72 | File | `/airag/chat/send` | High
73 | File | `/ajax.php?action=delete_category` | High
74 | File | `/ajax.php?action=delete_plan` | High
75 | File | `/ajax.php?action=load_answered` | High
76 | File | `/ajax.php?action=save_establishment` | High
77 | File | `/ajax.php?Ajax=GetModal_Sensor_Graph` | High
78 | File | `/ample/app/action/edit_product.php` | High
79 | File | `/api/ai-session/` | High
80 | File | `/api/comment/add` | High
81 | File | `/api/Common/uploadFile` | High
82 | File | `/api/file/` | Medium
83 | File | `/api/semantic/database/testConnect` | High
84 | File | `/api/studentPWD` | High
85 | File | `/api/system/other` | High
86 | File | `/api/system/sys/dept/page` | High
87 | File | `/api/usage/token/` | High
88 | File | `/api/user/update` | High
89 | File | `/api/v1/payment/withdraw/review?action=approve` | High
90 | File | `/api/v1/snapshots` | High
91 | File | `/api/v2/schema` | High
92 | File | `/api/ZRnetwork/firstLogin` | High
93 | File | `/api/ZRnetwork/ping` | High
94 | File | `/api/ZRQos/set_online_client` | High
95 | File | `/app/api/controller/caiji.php` | High
96 | File | `/app/api/controller/default/File.php` | High
97 | File | `/app/Domain/Dashboard/Templates/show.blade.php` | High
98 | File | `/approve_lawyer.php` | High
99 | File | `/article/api/post` | High
100 | File | `/article/DelectArticleById/` | High
101 | File | `/assets/uploadImage/Profile/` | High
102 | File | `/auth.asp` | Medium
103 | File | `/authenticate.php` | High
104 | File | `/base/api/v1.0/systemSettings/db_migrate_setting/` | High
105 | File | `/billaction.php` | High
106 | File | `/bin/boa` | Medium
107 | File | `/Blood/A+.php` | High
108 | File | `/boaform/admin/formgponConf` | High
109 | File | `/boaform/formLogin` | High
110 | File | `/boaform/formWlanSetup` | High
111 | File | `/boafrm/formIpQoS` | High
112 | File | `/boafrm/formLtefotaUpgradeFibocom` | High
113 | File | `/boafrm/formPortFw` | High
114 | File | `/boafrm/formSiteSurveyProfile` | High
115 | File | `/boafrm/formWlAc` | High
116 | File | `/boarders.php` | High
117 | File | `/BRS_top.html` | High
118 | File | `/callrec/userAddAction.do` | High
119 | File | `/CDGServer3/ukey/usbkey;logindojojs` | High
120 | File | `/CDGServer3/workflowE/useractivate/updateorg.jsp` | High
121 | File | `/cgi-bin/admin/set_time.cgi` | High
122 | File | `/cgi-bin/cstecgi.cgi` | High
123 | File | `/cgi-bin/cstecgi.cgi?action=login` | High
124 | File | `/cgi-bin/ExportAllSettings.cgi` | High
125 | File | `/cgi-bin/glc` | Medium
126 | File | `/cgi-bin/iscsi_mgr.cgi` | High
127 | File | `/cgi-bin/isomount_mgr.cgi` | High
128 | File | `/cgi-bin/koha/opac-MARCdetail.pl` | High
129 | File | `/cgi-bin/luci` | High
130 | File | `/cgi-bin/net_tr.cgi` | High
131 | File | `/cgi-bin/remote_backup.cgi` | High
132 | File | `/cgi-bin/uploadVpn.cgi` | High
133 | File | `/cgi-bin/usb_device.cgi` | High
134 | File | `/cgi-bin/virtual_vol.cgi` | High
135 | File | `/chat/group/send` | High
136 | File | `/checkout.php` | High
137 | File | `/class.php` | Medium
138 | File | `/class/edit/edit` | High
139 | File | `/classes/Master.php?f=delete_item` | High
140 | File | `/classes/Master.php?f=save_cargo_type` | High
141 | File | `/classes/Master.php?f=save_enrollment` | High
142 | File | `/classes/Master.php?f=save_position` | High
143 | File | `/classes/Master.php?f=save_service` | High
144 | File | `/classes/Master.php?f=save_sub_category` | High
145 | File | `/classes/Users.php` | High
146 | File | `/classes/Users.php?f=delete` | High
147 | File | `/classes/Users.php?f=save` | High
148 | File | `/CMSInstall/install.aspx` | High
149 | File | `/College/login.php` | High
150 | File | `/com/esafenet/servlet/service/processsign/AutoSignService.java` | High
151 | File | `/com/esafenet/servlet/system/EncryptPolicyTypeService.java` | High
152 | File | `/common/sysFile/list` | High
153 | ... | ... | ...

There are 1364 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/2021/04/threat-roundup-0326-0402.html
* https://blog.talosintelligence.com/2021/04/threat-roundup-0409-0416.html
* https://blog.talosintelligence.com/2021/07/threat-roundup-for-july-9-to-july-16.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
