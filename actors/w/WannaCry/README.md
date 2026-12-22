# WannaCry - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [WannaCry](https://vuldb.com/actor/wannacry). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/wannacry](https://vuldb.com/actor/wannacry)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with WannaCry:

* [US](https://vuldb.com/country/us)
* [SE](https://vuldb.com/country/se)
* [RU](https://vuldb.com/country/ru)
* ...

There are 15 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of WannaCry.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.3.69.209](https://vuldb.com/ip/2.3.69.209) | lfbn-cle-1-223-209.w2-3.abo.wanadoo.fr | - | High
2 | [5.35.251.247](https://vuldb.com/ip/5.35.251.247) | rs209896.rs.hosteurope.de | - | High
3 | [23.254.167.231](https://vuldb.com/ip/23.254.167.231) | hwsrv-985873.hostwindsdns.com | - | High
4 | [38.229.72.16](https://vuldb.com/ip/38.229.72.16) | - | - | High
5 | [46.101.166.19](https://vuldb.com/ip/46.101.166.19) | - | - | High
6 | [50.7.161.218](https://vuldb.com/ip/50.7.161.218) | - | - | High
7 | [62.210.124.124](https://vuldb.com/ip/62.210.124.124) | leavenged.best | - | High
8 | ... | ... | ... | ...

There are 27 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _WannaCry_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-425 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by WannaCry. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/.env` | Low
3 | File | `/?page=reports` | High
4 | File | `/aboutadd.php` | High
5 | File | `/academic-calendar` | High
6 | File | `/add-book.php` | High
7 | File | `/add-product.php` | High
8 | File | `/add_judge.php` | High
9 | File | `/add_student/` | High
10 | File | `/add_student_grade.php` | High
11 | File | `/adicionar-cliente.php` | High
12 | File | `/admin-profile.php` | High
13 | File | `/admin.php/addon/index` | High
14 | File | `/admin/` | Low
15 | File | `/admin/?page=inventory/view_inventory&id=2` | High
16 | File | `/admin/?page=products/view_product` | High
17 | File | `/admin/aboutus.php` | High
18 | File | `/admin/action/delete-vaccine.php` | High
19 | File | `/admin/addgiving.php` | High
20 | File | `/admin/addTithes.php` | High
21 | File | `/admin/admin-profile.php` | High
22 | File | `/admin/adminprofile.php` | High
23 | File | `/admin/admin_login.php` | High
24 | File | `/admin/admin_user.php` | High
25 | File | `/admin/ajax.php?action=delete_menu` | High
26 | File | `/admin/ajax.php?action=save_area` | High
27 | File | `/admin/all_users.php` | High
28 | File | `/admin/announcement/index.php?view=add` | High
29 | File | `/Admin/assets/backend/seller/add_seller.php` | High
30 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/dymanic_table.php` | High
31 | File | `/admin/between-date-complaintreport.php` | High
32 | File | `/admin/blood/update/B+.php` | High
33 | File | `/admin/candidates_delete.php` | High
34 | File | `/admin/categories/manage_category.php` | High
35 | File | `/admin/category.php` | High
36 | File | `/admin/category/cate-edit-run.php` | High
37 | File | `/admin/checklogin.php` | High
38 | File | `/admin/config_Anticrack.php` | High
39 | File | `/admin/course_action.php` | High
40 | File | `/admin/delete_file.php` | High
41 | File | `/admin/department/add` | High
42 | File | `/admin/display-teacher.php` | High
43 | File | `/admin/doctor-specilization.php` | High
44 | File | `/admin/edit-admin.php` | High
45 | File | `/admin/edit-ambulance.php` | High
46 | File | `/admin/edit-brand.php` | High
47 | File | `/admin/edit-course.php` | High
48 | File | `/admin/edit-guard-detail.php` | High
49 | File | `/admin/edit-nurse.php` | High
50 | File | `/admin/edit_supplier.php` | High
51 | File | `/admin/emp-profile-avatar.php` | High
52 | File | `/admin/index.php` | High
53 | File | `/admin/index.php?r=banner%2Fbanner-create` | High
54 | File | `/admin/manage-normal-ticket.php` | High
55 | File | `/admin/manage_academic.php` | High
56 | File | `/admin/manage_model.php` | High
57 | File | `/admin/member_save.php` | High
58 | File | `/admin/modules/class/index.php?view=view` | High
59 | File | `/admin/network/diag_iperf` | High
60 | File | `/admin/network/diag_nslookup` | High
61 | File | `/admin/new-requests.php` | High
62 | File | `/admin/normal-bwdates-reports-details.php` | High
63 | File | `/admin/Operations/Role.php` | High
64 | File | `/admin/plugin.php` | High
65 | File | `/admin/print.php` | High
66 | File | `/admin/redirect.php` | High
67 | File | `/admin/reg.php` | High
68 | File | `/admin/registration.php` | High
69 | File | `/admin/search-report-details.php` | High
70 | File | `/admin/setup.cgi` | High
71 | File | `/admin/subject/controller.php` | High
72 | File | `/admin/system/dict/add.json?sqlid=system.dict.save` | High
73 | File | `/admin/sys_sql_query.php` | High
74 | File | `/admin/time-table.php` | High
75 | File | `/admin/update_main_topic_img.php?topic_id=529` | High
76 | File | `/admin/upload.php` | High
77 | File | `/admin/upload/upimage.html` | High
78 | File | `/admin/user-search.php` | High
79 | File | `/admin/useragentdelete.php` | High
80 | File | `/admin/v1/link/edit` | High
81 | File | `/admin/vacancy/index.php` | High
82 | File | `/admin/view-request.php` | High
83 | File | `/admin/view-user-queries.php` | High
84 | File | `/admin_pic.php` | High
85 | File | `/admin_single_student_update.php` | High
86 | File | `/adms/admin/?page=user/manage_user` | High
87 | File | `/aim/storage/query.py` | High
88 | File | `/ajax.php?action=calculate_payroll` | High
89 | File | `/ajax.php?action=save_category` | High
90 | File | `/ajax.php?action=save_plan` | High
91 | File | `/ajax.php?action=update_account` | High
92 | File | `/allreaders.html` | High
93 | File | `/apartment-visitor/edit-apartment.php` | High
94 | File | `/api/admin/common/download/templates` | High
95 | File | `/api/file/` | Medium
96 | File | `/api/process.php` | High
97 | File | `/api/search-source/connectors/mcp/test` | High
98 | File | `/api/sys/ng-alain/getDictItemsByTable/` | High
99 | File | `/api/system/file/upload` | High
100 | File | `/api/system/user/getAvatar` | High
101 | File | `/Api/TinyMce/UploadAjax.ashx` | High
102 | File | `/api/user` | Medium
103 | File | `/api/v1/serve/awel/flow/import` | High
104 | File | `/api/wizard/getNetworkConf` | High
105 | File | `/api/wizard/getWifiNeighbour` | High
106 | File | `/api/wizard/networkSetup` | High
107 | File | `/api/ZRnetwork/firstSetup_wifi` | High
108 | File | `/api/ZRnetwork/set_passwd` | High
109 | File | `/api/ZRQos/set_online_client` | High
110 | File | `/app/controller/Upload.php` | High
111 | File | `/app/exam/controller/exams.master.php` | High
112 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
113 | File | `/application/controllers/admin/Dashboard.php` | High
114 | File | `/Applications/MAMP/htdocs/core-php-admin-panel-master/customers.php` | High
115 | File | `/apply.cgi` | Medium
116 | File | `/Archive/ErecordManage/uploadFile.html` | High
117 | File | `/archive4.php` | High
118 | File | `/auth/user/all.api` | High
119 | File | `/backend/app/api/v1/module_common/file/controller.py` | High
120 | File | `/base-boot/actuator` | High
121 | File | `/bbms.php` | Medium
122 | File | `/billing.php` | Medium
123 | File | `/bin/ate` | Medium
124 | File | `/blog/bContent/save` | High
125 | File | `/boaform/formLoopBack` | High
126 | File | `/boaform/formSamba` | High
127 | File | `/boaform/formWanRedirect` | High
128 | File | `/boaform/voip_other_set` | High
129 | File | `/boafrm/formDateReboot` | High
130 | File | `/boafrm/formIpQoS` | High
131 | File | `/boafrm/formNtp` | High
132 | File | `/boafrm/formPortFw` | High
133 | File | `/boafrm/formUSSDSetup` | High
134 | File | `/boafrm/formWlWds` | High
135 | File | `/boafrm/formWsc` | High
136 | File | `/book_list.php` | High
137 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
138 | File | `/C6/JHSoft.Web.PlanSummarize/UserSel.aspx` | High
139 | File | `/cart/update/quantity` | High
140 | File | `/category.php` | High
141 | File | `/categoryvalue.php` | High
142 | File | `/cgAutoListController.do?datagrid` | High
143 | File | `/cgformTemplateController.do?doAdd` | High
144 | File | `/cgi-bin/account_mgr.cgi?cmd=cgi_user_add` | High
145 | File | `/cgi-bin/adm.cgi` | High
146 | File | `/cgi-bin/app_mgr.cgi` | High
147 | ... | ... | ...

There are 1312 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://1275.ru/ioc/212/wannacry-ransomware-iocs/
* https://www.cyber45.com

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
