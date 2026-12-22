# Fortra GoAnywhere - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Fortra GoAnywhere_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Fortra GoAnywhere:

* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* [CA](https://vuldb.com/country/ca)
* ...

There are 4 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Fortra GoAnywhere or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Clop](https://vuldb.com/actor/clop) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Fortra GoAnywhere.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [3.101.53.11](https://vuldb.com/ip/3.101.53.11) | ec2-3-101-53-11.us-west-1.compute.amazonaws.com | [Clop](https://vuldb.com/actor/clop) | Medium
2 | [5.34.178.28](https://vuldb.com/ip/5.34.178.28) | s41.friendhosting.net | [Clop](https://vuldb.com/actor/clop) | High
3 | [5.34.178.30](https://vuldb.com/ip/5.34.178.30) | dedic-hghdgsjhdgjhgdj67tyu687uy-1209043.hosted-by-itldc.com | [Clop](https://vuldb.com/actor/clop) | High
4 | [5.34.178.31](https://vuldb.com/ip/5.34.178.31) | free.ds | [Clop](https://vuldb.com/actor/clop) | High
5 | [5.34.180.48](https://vuldb.com/ip/5.34.180.48) | mail.tube-plant.com | [Clop](https://vuldb.com/actor/clop) | High
6 | [15.235.13.184](https://vuldb.com/ip/15.235.13.184) | gollum.utwb.net | [Clop](https://vuldb.com/actor/clop) | High
7 | [15.235.83.73](https://vuldb.com/ip/15.235.83.73) | web0.meritusedu.ca | [Clop](https://vuldb.com/actor/clop) | High
8 | [20.47.120.195](https://vuldb.com/ip/20.47.120.195) | - | [Clop](https://vuldb.com/actor/clop) | High
9 | [24.3.132.168](https://vuldb.com/ip/24.3.132.168) | c-24-3-132-168.hsd1.pa.comcast.net | [Clop](https://vuldb.com/actor/clop) | High
10 | ... | ... | ... | ...

There are 34 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Fortra GoAnywhere. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-27, CWE-36 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74, CWE-643 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Fortra GoAnywhere. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/account.php?q=quiz` | High
2 | File | `/action.php` | Medium
3 | File | `/addprojectsale.php` | High
4 | File | `/add_overtime.php` | High
5 | File | `/add_personal_details.php` | High
6 | File | `/admin-cp/theme/editor/default` | High
7 | File | `/admin/` | Low
8 | File | `/admin/?page=borrow/view_borrow` | High
9 | File | `/admin/?page=user/list` | High
10 | File | `/admin/add-services.php` | High
11 | File | `/admin/addgiving.php` | High
12 | File | `/admin/add_sundaysch.php` | High
13 | File | `/admin/admin-add-employee.php` | High
14 | File | `/admin/admin-profile.php` | High
15 | File | `/admin/adminHome.php` | High
16 | File | `/admin/admin_login_process.php` | High
17 | File | `/admin/admin_user.php` | High
18 | File | `/admin/ajax.php?action=set_appointment` | High
19 | File | `/admin/applicants/controller.php` | High
20 | File | `/admin/article/article-add.php` | High
21 | File | `/admin/categories/save` | High
22 | File | `/admin/categories/update` | High
23 | File | `/Admin/Category.php` | High
24 | File | `/admin/category/add.do` | High
25 | File | `/admin/category_save.php` | High
26 | File | `/admin/chart1.php` | High
27 | File | `/admin/class.php?dowhat=modifyclass` | High
28 | File | `/admin/cms_content.php` | High
29 | File | `/admin/combo.php` | High
30 | File | `/admin/contactus.php` | High
31 | File | `/admin/content/editor` | High
32 | File | `/admin/controller/JobLogController.java` | High
33 | File | `/admin/course.php` | High
34 | File | `/admin/customers/login-as-customer/` | High
35 | File | `/admin/del_service.php` | High
36 | File | `/admin/edit-admin.php` | High
37 | File | `/admin/featured.php` | High
38 | File | `/admin/file/list.do` | High
39 | File | `/admin/file/rename.do` | High
40 | File | `/admin/foreigner-bwdates-reports-details.php` | High
41 | File | `/admin/foreigner-search.php` | High
42 | File | `/admin/forms/option_lists/edit.php` | High
43 | File | `/admin/get_balance.php` | High
44 | File | `/admin/home.php?con=add` | High
45 | File | `/admin/index.php` | High
46 | File | `/admin/index.php/web/ajax_all_lists` | High
47 | File | `/admin/index.php?page=manage_product` | High
48 | File | `/admin/index.php?page=site_settings` | High
49 | File | `/admin/index.php?r=banner%2Fbanner-create` | High
50 | File | `/admin/login.php` | High
51 | File | `/admin/login_process.php` | High
52 | File | `/admin/manage_user.php` | High
53 | File | `/admin/modal_add_course.php` | High
54 | File | `/admin/modal_add_course1.php` | High
55 | File | `/admin/modal_add_course2.php` | High
56 | File | `/admin/modal_add_product.php` | High
57 | File | `/admin/mod_amenities/controller.php?action=edit` | High
58 | File | `/admin/mod_room/controller.php?action=add` | High
59 | File | `/admin/mod_users/controller.php?action=add` | High
60 | File | `/admin/mod_users/controller.php?action=edit` | High
61 | File | `/admin/profile.php` | High
62 | File | `/admin/receipt.php` | High
63 | File | `/admin/report.php` | High
64 | File | `/admin/reports/index.php` | High
65 | File | `/admin/rooms.php` | High
66 | File | `/admin/service.php` | High
67 | File | `/admin/session.php` | High
68 | File | `/admin/system/structure/updateStructure/deflate/Insecure/Staffshinel Ds.jsp?Shine ID=aaa` | High
69 | File | `/admin/twitter.php` | High
70 | File | `/admin/update-rooms.php` | High
71 | File | `/admin/user-search.php` | High
72 | File | `/admin/userproductdeletequery.php` | High
73 | File | `/admin/userprofile.php` | High
74 | File | `/adminapi/system/file/openfile` | High
75 | File | `/adminpanel/admin/facebox_modal/updateExaminee.php` | High
76 | File | `/adminpanel/admin/query/deleteExamExe.php` | High
77 | File | `/admin_class.php` | High
78 | File | `/adms/admin/?page=user/manage_user` | High
79 | File | `/airag/chat/send` | High
80 | File | `/ajax.php?action=delete_category` | High
81 | File | `/ajax.php?action=delete_plan` | High
82 | File | `/ajax.php?action=save_establishment` | High
83 | File | `/ajax.php?Ajax=GetModal_Sensor_Graph` | High
84 | File | `/ajaxmedicine.php` | High
85 | File | `/apartment-visitor/report.php` | High
86 | File | `/apartment-visitor/visitor-entry.php` | High
87 | File | `/api/admin/store/product/save` | High
88 | File | `/api/ai-session/` | High
89 | File | `/api/Common/uploadFile` | High
90 | File | `/api/deploy/upload` | High
91 | File | `/api/deploy/upload /api/database/upload` | High
92 | File | `/api/dwsurvey/app/survey/up-survey-status.do` | High
93 | File | `/api/esps` | Medium
94 | File | `/api/file/` | Medium
95 | File | `/api/file/downloadfile` | High
96 | File | `/api/file/multiDownload` | High
97 | File | `/api/mjkj-chat/chat/ai/delete/chat` | High
98 | File | `/api/semantic/database/testConnect` | High
99 | File | `/api/studentPWD` | High
100 | File | `/api/system/other` | High
101 | File | `/api/system/sys/dept/page` | High
102 | File | `/api/users_handler.php` | High
103 | File | `/api/v1/payment/withdraw/review?action=approve` | High
104 | File | `/api/v1/users/` | High
105 | File | `/api/wizard/networkSetup` | High
106 | File | `/app/api/controller/default/File.php` | High
107 | File | `/app/saipackage/install/upload` | High
108 | File | `/application/controller/Pengeluaran.php` | High
109 | File | `/application/install/index.php` | High
110 | File | `/appointmentapproval.php` | High
111 | File | `/appointmentdetail.php` | High
112 | File | `/archive.php` | Medium
113 | File | `/article/api/post` | High
114 | File | `/assets/uploadImage/Profile/` | High
115 | File | `/auth.asp` | Medium
116 | File | `/backend/functions/src/cloud-functions/crawler.ts` | High
117 | File | `/Base/BaseService.asmx/DataService` | High
118 | File | `/billaction.php` | High
119 | File | `/bin/gpio` | Medium
120 | File | `/Blood/A+.php` | High
121 | File | `/boaform/formLogin` | High
122 | File | `/boaform/formWlanSetup` | High
123 | File | `/boafrm/formDMZ` | High
124 | File | `/boafrm/formLtefotaUpgradeFibocom` | High
125 | File | `/boafrm/formSaveConfig` | High
126 | File | `/boafrm/formSiteSurveyProfile` | High
127 | File | `/boarders.php` | High
128 | File | `/boat-details.php` | High
129 | File | `/BRS_top.html` | High
130 | File | `/C6/JHSoft.Web.NetDisk/NetDiskProperty.aspx` | High
131 | File | `/callrec/sendlogfile` | High
132 | File | `/cap.js` | Low
133 | File | `/cart_add.php` | High
134 | File | `/category.php` | High
135 | File | `/CDGServer3/ukey/usbkey;logindojojs` | High
136 | File | `/cgi-bin/adm.cgi` | High
137 | File | `/cgi-bin/admin/set_time.cgi` | High
138 | File | `/cgi-bin/cstecgi.cgi` | High
139 | File | `/cgi-bin/cstecgi.cgi?action=login` | High
140 | File | `/cgi-bin/glc` | Medium
141 | File | `/cgi-bin/iscsi_mgr.cgi` | High
142 | File | `/cgi-bin/isomount_mgr.cgi` | High
143 | File | `/cgi-bin/luci` | High
144 | File | `/cgi-bin/luci/api/cmd` | High
145 | File | `/cgi-bin/remote_backup.cgi` | High
146 | File | `/cgi-bin/virtual_vol.cgi` | High
147 | File | `/cgi-bin/widget_api.cgi` | High
148 | ... | ... | ...

There are 1320 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-158a

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
