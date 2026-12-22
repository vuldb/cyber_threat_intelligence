# ShadowSyndicate - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [ShadowSyndicate](https://vuldb.com/actor/shadowsyndicate). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/shadowsyndicate](https://vuldb.com/actor/shadowsyndicate)

## Campaigns

The following _campaigns_ are known and can be associated with ShadowSyndicate:

* CVE-2024-23334
* RansomHub

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with ShadowSyndicate:

* [HK](https://vuldb.com/country/hk)
* [NL](https://vuldb.com/country/nl)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of ShadowSyndicate.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [31.216.148.33](https://vuldb.com/ip/31.216.148.33) | 31-216-148-33.ip.dclux.com | RansomHub | High
2 | [46.161.27.151](https://vuldb.com/ip/46.161.27.151) | - | RansomHub | High
3 | [66.203.125.21](https://vuldb.com/ip/66.203.125.21) | - | RansomHub | High
4 | ... | ... | ... | ...

There are 12 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _ShadowSyndicate_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-44, CWE-425 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by ShadowSyndicate. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/skills/design-system/scripts/generate-slide.py` | High
2 | File | `/?explorer/index/zip` | High
3 | File | `/a/file/upload` | High
4 | File | `/action.php` | Medium
5 | File | `/add-computer.php` | High
6 | File | `/add-pass.php` | High
7 | File | `/addmem.php` | Medium
8 | File | `/adds.php` | Medium
9 | File | `/add_query_reserve.php` | High
10 | File | `/add_result.php` | High
11 | File | `/add_student/` | High
12 | File | `/add_to_cart` | Medium
13 | File | `/Adm/OperatorStop` | High
14 | File | `/admin-cp/setting/system/general` | High
15 | File | `/admin-profile.php` | High
16 | File | `/admin.php/addon/index` | High
17 | File | `/admin/activity.php` | High
18 | File | `/admin/add-category.php` | High
19 | File | `/admin/add-customer.php` | High
20 | File | `/admin/add-directory.php` | High
21 | File | `/admin/add-subadmin.php` | High
22 | File | `/admin/add-table.php` | High
23 | File | `/admin/add_admin.php` | High
24 | File | `/admin/add_area.php` | High
25 | File | `/admin/add_cars.php` | High
26 | File | `/admin/add_subject.php` | High
27 | File | `/admin/add_teacher.php` | High
28 | File | `/admin/adminHome.php` | High
29 | File | `/admin/adminprofile.php` | High
30 | File | `/admin/admin_edit_menu.php` | High
31 | File | `/admin/admin_edit_menu_action.php` | High
32 | File | `/admin/admin_index.php` | High
33 | File | `/admin/ajax.php?action=save_application` | High
34 | File | `/admin/ajax_products_list.php` | High
35 | File | `/admin/all-applied-leave.php` | High
36 | File | `/admin/api/config` | High
37 | File | `/admin/app/profile_crud.php` | High
38 | File | `/admin/app/role_crud.php` | High
39 | File | `/admin/app/web_crud.php` | High
40 | File | `/admin/article.php` | High
41 | File | `/admin/auto-taxi-entry-detail.php` | High
42 | File | `/admin/bill.php` | High
43 | File | `/admin/booking-bwdates-reports-details.php` | High
44 | File | `/admin/bwdates-passreports-details.php` | High
45 | File | `/admin/bwdates-report-details.php` | High
46 | File | `/admin/bwdates-reports-details.php` | High
47 | File | `/admin/category_update.php` | High
48 | File | `/admin/cms/material/add` | High
49 | File | `/Admin/Controller/CustomController.class.php` | High
50 | File | `/admin/controller/student_controller.php` | High
51 | File | `/admin/delete.php` | High
52 | File | `/admin/delete_expenses.php` | High
53 | File | `/admin/delete_s1.php` | High
54 | File | `/admin/delete_s4.php` | High
55 | File | `/admin/delete_s8.php` | High
56 | File | `/admin/delete_user.php` | High
57 | File | `/Admin/DetailJob.php` | High
58 | File | `/admin/edit-services.php` | High
59 | File | `/admin/edit-student-profile.php` | High
60 | File | `/admin/edit-user.php` | High
61 | File | `/admin/editposts.php` | High
62 | File | `/admin/edit_member.php` | High
63 | File | `/admin/edit_posts.php` | High
64 | File | `/admin/edit_slider.php` | High
65 | File | `/admin/edit_student_query.php` | High
66 | File | `/admin/edit_user.php` | High
67 | File | `/admin/execedituser.php` | High
68 | File | `/admin/file.php` | High
69 | File | `/admin/filemanager/view` | High
70 | File | `/admin/forgot-password.php` | High
71 | File | `/admin/getmanagerregion.php` | High
72 | File | `/admin/index.php` | High
73 | File | `/Admin/InsertCity.php` | High
74 | File | `/admin/invoiceprint.php` | High
75 | File | `/admin/lastsevendays-reg-users.php` | High
76 | File | `/admin/manage-foreigners-ticket.php` | High
77 | File | `/admin/manage-services.php` | High
78 | File | `/admin/manage_seat.php` | High
79 | File | `/admin/operation/user.php` | High
80 | File | `/admin/operations/travellers.php` | High
81 | File | `/admin/posts.php?source=add_post` | High
82 | File | `/admin/productadd_back.php` | High
83 | File | `/admin/registration.php` | High
84 | File | `/Admin/resultdetails.php` | High
85 | File | `/admin/save_user.php` | High
86 | File | `/admin/search-autoortaxi.php` | High
87 | File | `/admin/search-booking-request.php` | High
88 | File | `/admin/search-pass.php` | High
89 | File | `/admin/search.php` | High
90 | File | `/admin/siteconfig.php` | High
91 | File | `/admin/slide.php` | High
92 | File | `/admin/SysModule/edit.html` | High
93 | File | `/admin/system.php` | High
94 | File | `/admin/system/structure/updateStructure/deflate/Insecure/Staffshinel Ds.jsp?Shine ID=aaa` | High
95 | File | `/admin/testimonials/manage.php` | High
96 | File | `/admin/update_s4.php` | High
97 | File | `/admin/update_s6.php` | High
98 | File | `/admin/update_student.php` | High
99 | File | `/admin/update_user.php` | High
100 | File | `/admin/user.php` | High
101 | File | `/admin/user/index.php?view=edit` | High
102 | File | `/admin/users.php` | High
103 | File | `/admin/usersetting.php` | High
104 | File | `/admin/usersettingdel.php` | High
105 | File | `/admin/view-request.php` | High
106 | File | `/admin/view_vacancy.php` | High
107 | File | `/admin1.php/admin/template/index/path/.%40template%40default%40html%40label.html` | High
108 | File | `/Adminadd.php` | High
109 | File | `/adminapi/export/product_list` | High
110 | File | `/Administrator/PHP/AdminViewSongs.php` | High
111 | File | `/Adminsearch.php` | High
112 | File | `/Adminupdate.php` | High
113 | File | `/admin_class.php` | High
114 | File | `/admin_link.php?action=delall` | High
115 | File | `/admin_search_student.php` | High
116 | File | `/adv_macbypass.php` | High
117 | File | `/ajax.php?action=delete_fees` | High
118 | File | `/ajax.php?action=delete_loan` | High
119 | File | `/ajax.php?action=delete_product` | High
120 | File | `/ajax.php?action=login` | High
121 | File | `/ajax.php?action=save_category` | High
122 | File | `/ajax.php?action=save_position` | High
123 | File | `/ajax.php?action=save_ticket` | High
124 | File | `/analysisProject/pagingQueryData` | High
125 | File | `/api/admin/sys-file/upload` | High
126 | File | `/api/admin/update_account/` | High
127 | File | `/api/article/del` | High
128 | File | `/api/files` | Medium
129 | File | `/api/GylOperator/UpdatePasswordBatch` | High
130 | File | `/api/runscript` | High
131 | File | `/api/stl/actions/dynamic` | High
132 | File | `/api/System.php` | High
133 | File | `/api/system/user/getAvatar` | High
134 | File | `/api/system/user?deptId=1&page=1&size=10` | High
135 | File | `/api/v1/datasource/uploadExcel` | High
136 | File | `/api/v2/serve/awel/flow/import` | High
137 | File | `/app/upload.php` | High
138 | File | `/Applications/Endurance.app/Contents/Library/LaunchServices/com.MagnetismStudios.endurance.helper` | High
139 | File | `/applyleave.php` | High
140 | File | `/ap_ip.cgi` | Medium
141 | File | `/Archive/ErecordManage/uploadFile.html` | High
142 | File | `/AssignmentSection/submission/upload.php` | High
143 | File | `/auth/orderQuery` | High
144 | ... | ... | ...

There are 1284 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://cyble.com/blog/cgsi-probes-shadowsyndicate-groups-possible-exploitation-of-aiohttp-vulnerability-cve-2024-23334/
* https://darktrace.com/blog/ransomhub-ransomware-darktraces-investigation-of-the-newest-tool-in-shadowsyndicates-arsenal

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
