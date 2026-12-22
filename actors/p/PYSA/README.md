# PYSA - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [PYSA](https://vuldb.com/actor/pysa). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/pysa](https://vuldb.com/actor/pysa)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with PYSA:

* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* [FR](https://vuldb.com/country/fr)
* ...

There are 10 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of PYSA.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [23.129.64.190](https://vuldb.com/ip/23.129.64.190) | - | - | High
2 | [45.147.231.210](https://vuldb.com/ip/45.147.231.210) | - | - | High
3 | [185.220.100.240](https://vuldb.com/ip/185.220.100.240) | tor-exit-13.zbau.f3netze.de | - | High
4 | ... | ... | ... | ...

There are 9 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _PYSA_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-35, CWE-425 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-266, CWE-269, CWE-272, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by PYSA. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `.claude/settings.json` | High
3 | File | `/?g=route_ispinfo_export_save` | High
4 | File | `/account.php` | Medium
5 | File | `/account.php?q=quiz&step=2` | High
6 | File | `/accounts/chart-save` | High
7 | File | `/action.php` | Medium
8 | File | `/add-book.php` | High
9 | File | `/add-customer.php` | High
10 | File | `/add_achievement_details.php` | High
11 | File | `/admin-api/mp/material/upload-permanent` | High
12 | File | `/admin/` | Low
13 | File | `/admin/?page=musics/manage_music` | High
14 | File | `/admin/aboutus.php` | High
15 | File | `/admin/accepted-appointment.php` | High
16 | File | `/admin/add-art-medium.php` | High
17 | File | `/admin/add-category.php` | High
18 | File | `/admin/add-single-student-results.php` | High
19 | File | `/admin/add_course.php` | High
20 | File | `/admin/add_leave.php` | High
21 | File | `/admin/add_sub_topic.php` | High
22 | File | `/admin/add_tour.php` | High
23 | File | `/admin/admin-profile.php` | High
24 | File | `/admin/admin_football.php` | High
25 | File | `/admin/ajax.php?action=login` | High
26 | File | `/admin/ajax.php?action=login2` | High
27 | File | `/admin/ajax.php?action=save_menu` | High
28 | File | `/admin/all_users.php` | High
29 | File | `/admin/article.php` | High
30 | File | `/admin/article.php?action=upload_cover` | High
31 | File | `/admin/auto-taxi-entry-detail.php` | High
32 | File | `/admin/ballot_down.php` | High
33 | File | `/admin/booking-search.php` | High
34 | File | `/admin/book_add.php` | High
35 | File | `/admin/category.php` | High
36 | File | `/admin/chatroom.php` | High
37 | File | `/admin/check_studid.php` | High
38 | File | `/admin/confirm.php` | High
39 | File | `/admin/contact-list.php` | High
40 | File | `/admin/contactus.php` | High
41 | File | `/admin/content/book` | High
42 | File | `/admin/core/import_users.php` | High
43 | File | `/admin/create_product.php` | High
44 | File | `/admin/customers/search` | High
45 | File | `/admin/delete-appointment.php` | High
46 | File | `/admin/delete-session.php` | High
47 | File | `/admin/deleteproduct.php` | High
48 | File | `/admin/delete_member.php` | High
49 | File | `/admin/edit-course.php` | High
50 | File | `/admin/edit-directory.php` | High
51 | File | `/admin/edit-propertytype.php` | High
52 | File | `/admin/edit-subcategory.php` | High
53 | File | `/admin/edit_admin.php` | High
54 | File | `/admin/employee/index.php` | High
55 | File | `/admin/faculty_action.php` | High
56 | File | `/admin/index.php` | High
57 | File | `/admin/login.php` | High
58 | File | `/admin/maintenance/manage_department.php` | High
59 | File | `/admin/mensproductdeletequery.php` | High
60 | File | `/admin/modules/lesson/index.php` | High
61 | File | `/admin/network/ajax_getChannelList` | High
62 | File | `/admin/normal-search.php` | High
63 | File | `/admin/pagerole.php&action=edit` | High
64 | File | `/admin/print.php` | High
65 | File | `/admin/productedit.php` | High
66 | File | `/admin/products/manage_product.php` | High
67 | File | `/admin/profile.php` | High
68 | File | `/admin/property-details.php` | High
69 | File | `/admin/registration.php` | High
70 | File | `/admin/report.php` | High
71 | File | `/admin/reservations.php` | High
72 | File | `/admin/subjects.php` | High
73 | File | `/admin/sys/user/list` | High
74 | File | `/admin/SysModule/edit.html` | High
75 | File | `/admin/system/structure/updateStructure/deflate/Insecure/Staffshinel Ds.jsp?Shine ID=aaa` | High
76 | File | `/admin/time-table.php` | High
77 | File | `/admin/update_fst.php` | High
78 | File | `/admin/update_room.php` | High
79 | File | `/admin/update_s4.php` | High
80 | File | `/admin/update_s8.php` | High
81 | File | `/admin/update_user.php` | High
82 | File | `/admin/user.php` | High
83 | File | `/admin/user/edit.do` | High
84 | File | `/admin/users.php` | High
85 | File | `/admin/view-outgoingvehicle-detail.php` | High
86 | File | `/admin/voters_add.php` | High
87 | File | `/admin/voters_delete.php` | High
88 | File | `/Administrator/PHP/AdminDeleteUser.php` | High
89 | File | `/Administrator/PHP/AdminEditCategory.php` | High
90 | File | `/adminpanel/admin/facebox_modal/updateExaminee.php` | High
91 | File | `/adminprofile.php` | High
92 | File | `/Adminupdate.php` | High
93 | File | `/admin_transaction.php` | High
94 | File | `/ajax.php?action=save_student` | High
95 | File | `/ajax/get_patient_history.php` | High
96 | File | `/all-tickets.php` | High
97 | File | `/apartment-visitor/edit-apartment.php` | High
98 | File | `/api/article/del` | High
99 | File | `/api/auth/login` | High
100 | File | `/api/controllers/common/UploadsController.php` | High
101 | File | `/api/esps` | Medium
102 | File | `/api/events/in` | High
103 | File | `/api/file/download` | High
104 | File | `/api/front/search/books` | High
105 | File | `/api/iam/tenant/resource` | High
106 | File | `/api/login/modify` | High
107 | File | `/api/search-source/connectors/mcp/test` | High
108 | File | `/api/system/dashboard/getCount` | High
109 | File | `/api/system/dept/update` | High
110 | File | `/api/system/sys/dept/page` | High
111 | File | `/api/user` | Medium
112 | File | `/api/vendors_handler.php` | High
113 | File | `/api/wizard/getCapability` | High
114 | File | `/api/wizard/getCapabilityWeb` | High
115 | File | `/api/wizard/getDualbandSync` | High
116 | File | `/api/wizard/getNetworkStatus` | High
117 | File | `/api/wizard/getsyncpppoecfg` | High
118 | File | `/api/ZRnetwork/ping` | High
119 | File | `/app/controller/Upload.php` | High
120 | File | `/App/Tpl/Admin/Default/Channel/index.html.Attackers` | High
121 | File | `/appDetail.jsp` | High
122 | File | `/application/admin/logic/FilemanagerLogic.php` | High
123 | File | `/appointment.php` | High
124 | File | `/Archive/ErecordManage/uploadFile.html` | High
125 | File | `/att_single_view.php` | High
126 | File | `/auth/list_projects` | High
127 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
128 | File | `/backend/app/api/v1/module_system/user/controller.py` | High
129 | File | `/bank/transfer.php` | High
130 | File | `/bilal final/login.php` | High
131 | File | `/billaction.php` | High
132 | File | `/birthing_record.php` | High
133 | File | `/blog/bContent/save` | High
134 | File | `/boaform/formPing` | High
135 | File | `/boaform/formTracert` | High
136 | File | `/boaform/formWlanSetup` | High
137 | File | `/boafrm/formDosCfg` | High
138 | File | `/boafrm/formFilter` | High
139 | File | `/boafrm/formFirewallAdv` | High
140 | File | `/boafrm/formLtefotaUpgradeQuectel` | High
141 | File | `/boafrm/formNtp` | High
142 | File | `/boafrm/formOpMode` | High
143 | File | `/boafrm/formPortFw` | High
144 | File | `/boafrm/formSysLog` | High
145 | File | `/boafrm/formWsc` | High
146 | File | `/book_car.php` | High
147 | ... | ... | ...

There are 1311 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://1275.ru/ioc/120/pysa-ransomware-iocs/
* https://thedfirreport.com/2020/11/23/pysa-mespinoza-ransomware/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
