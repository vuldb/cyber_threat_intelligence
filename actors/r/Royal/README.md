# Royal - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Royal](https://vuldb.com/actor/royal). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/royal](https://vuldb.com/actor/royal)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Royal:

* [VN](https://vuldb.com/country/vn)
* [CH](https://vuldb.com/country/ch)
* [FR](https://vuldb.com/country/fr)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Royal.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.44.42.20](https://vuldb.com/ip/5.44.42.20) | 4SER-1678212226.ip-ptr.tech | - | High
2 | [5.181.234.58](https://vuldb.com/ip/5.181.234.58) | - | - | High
3 | [5.188.86.195](https://vuldb.com/ip/5.188.86.195) | - | - | High
4 | [23.111.114.52](https://vuldb.com/ip/23.111.114.52) | - | - | High
5 | [41.97.65.51](https://vuldb.com/ip/41.97.65.51) | - | - | High
6 | [41.100.55.97](https://vuldb.com/ip/41.100.55.97) | - | - | High
7 | [41.107.77.67](https://vuldb.com/ip/41.107.77.67) | - | - | High
8 | [41.109.11.80](https://vuldb.com/ip/41.109.11.80) | - | - | High
9 | [41.251.121.35](https://vuldb.com/ip/41.251.121.35) | - | - | High
10 | [42.189.12.36](https://vuldb.com/ip/42.189.12.36) | - | - | High
11 | [45.8.158.104](https://vuldb.com/ip/45.8.158.104) | - | - | High
12 | ... | ... | ... | ...

There are 42 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Royal_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-36 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Royal. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- src/main/java/com/rymcu/forest/web/api/user/UserInfoController.java` | High
2 | File | `/?explorer/index/zip` | High
3 | File | `/?\_route=customers/edit/` | High
4 | File | `/Account/EditProfile` | High
5 | File | `/action.php` | Medium
6 | File | `/ad/queryAll` | Medium
7 | File | `/add-book.php` | High
8 | File | `/add-phlebotomist.php` | High
9 | File | `/add-teacher.php` | High
10 | File | `/addCatController.php` | High
11 | File | `/addcustind.php` | High
12 | File | `/addelidetails.php` | High
13 | File | `/addprojectsale.php` | High
14 | File | `/adduser-exec.php` | High
15 | File | `/admin` | Low
16 | File | `/admin-api/bpm/model/deploy` | High
17 | File | `/admin-cp/imports` | High
18 | File | `/admin-profile.php` | High
19 | File | `/admin.php` | Medium
20 | File | `/admin/` | Low
21 | File | `/admin/?page=back_order/view_bo` | High
22 | File | `/admin/?page=patients/view_patient` | High
23 | File | `/admin/?page=product/manage_product&id=2` | High
24 | File | `/admin/?page=purchase_order/view_po` | High
25 | File | `/admin/?page=user` | High
26 | File | `/admin/?page=user/manage_user` | High
27 | File | `/admin/about-us.php` | High
28 | File | `/admin/aboutus.php` | High
29 | File | `/admin/actions/check-attendance.php` | High
30 | File | `/admin/add-art-medium.php` | High
31 | File | `/Admin/add-fee.php` | High
32 | File | `/admin/add-module.php` | High
33 | File | `/admin/add-subadmin.php` | High
34 | File | `/admin/add_room.php` | High
35 | File | `/admin/add_student.php` | High
36 | File | `/admin/admin-profile.php` | High
37 | File | `/admin/admin_class.php` | High
38 | File | `/admin/admin_login_process.php` | High
39 | File | `/admin/app/login_crud.php` | High
40 | File | `/admin/app/service_crud.php` | High
41 | File | `/admin/ballot_down.php` | High
42 | File | `/admin/between-date-userreport.php` | High
43 | File | `/admin/blog/comment/create` | High
44 | File | `/admin/booking-search.php` | High
45 | File | `/admin/booktime.php` | High
46 | File | `/admin/bwdates-reports-details.php` | High
47 | File | `/admin/campsdetails.php` | High
48 | File | `/admin/candidates.php` | High
49 | File | `/admin/category.php` | High
50 | File | `/admin/category_save.php` | High
51 | File | `/admin/category_update.php` | High
52 | File | `/admin/check_admin.php` | High
53 | File | `/admin/cms/category/addtitle` | High
54 | File | `/admin/comment/list` | High
55 | File | `/admin/controller/delete_group_student.php` | High
56 | File | `/admin/delete-session.php` | High
57 | File | `/admin/deleteroom.php` | High
58 | File | `/admin/delete_activity.php` | High
59 | File | `/admin/delete_s1.php` | High
60 | File | `/admin/display-teacher.php` | High
61 | File | `/admin/edit-accepted-appointment.php` | High
62 | File | `/admin/edit-art-product-detail.php?editid=2` | High
63 | File | `/admin/edit-category.php` | High
64 | File | `/admin/edit-team.php` | High
65 | File | `/admin/edit-user.php` | High
66 | File | `/admin/edit_activity_query.php` | High
67 | File | `/admin/edit_admin.php` | High
68 | File | `/admin/forgot-password.php` | High
69 | File | `/admin/gallery.php` | High
70 | File | `/admin/index.php` | High
71 | File | `/Admin/InsertCategory.php` | High
72 | File | `/admin/invoice.php` | High
73 | File | `/admin/link/edit.do` | High
74 | File | `/admin/list_localuser.php` | High
75 | File | `/admin/login` | Medium
76 | File | `/admin/login-back.php` | High
77 | File | `/admin/login.php` | High
78 | File | `/Admin/login.php` | High
79 | File | `/admin/login_query.php` | High
80 | File | `/admin/manage-admins.php` | High
81 | File | `/admin/manage-teams.php` | High
82 | File | `/admin/manage-tickets.php` | High
83 | File | `/admin/manage_movie.php` | High
84 | File | `/admin/member_update.php` | High
85 | File | `/admin/mensproductdeletequery.php` | High
86 | File | `/admin/model/addOrUpdate` | High
87 | File | `/admin/mod_users/controller.php?action=edit` | High
88 | File | `/admin/network/diag_iperf` | High
89 | File | `/Admin/NewsReport.php` | High
90 | File | `/admin/php/crud.php` | High
91 | File | `/admin/products/index.php?view=edit` | High
92 | File | `/admin/receipt.php` | High
93 | File | `/admin/role` | Medium
94 | File | `/admin/rooms.php` | High
95 | File | `/admin/rules.php` | High
96 | File | `/admin/search-maid.php` | High
97 | File | `/admin/search-medicalcard.php` | High
98 | File | `/admin/search-vehicle.php` | High
99 | File | `/admin/search_student.php` | High
100 | File | `/admin/services/view_service.php` | High
101 | File | `/admin/singlelogin.php?submit=1` | High
102 | File | `/admin/siteconfig.php` | High
103 | File | `/admin/state.php` | High
104 | File | `/admin/student-registration.php` | High
105 | File | `/admin/subcategory.php` | High
106 | File | `/admin/subject/controller.php` | High
107 | File | `/admin/tag/save` | High
108 | File | `/admin/tour_reserves.php` | High
109 | File | `/admin/user/edit.do` | High
110 | File | `/admin/users` | Medium
111 | File | `/admin/usersettingdel.php` | High
112 | File | `/admin/voters_edit.php` | High
113 | File | `/admin/workin-progress-requests.php` | High
114 | File | `/admin79f2ec220c7e.php?c=api&m=demo&name=mobile` | High
115 | File | `/administrator` | High
116 | File | `/adminpanel/admin/query/addCourseExe.php` | High
117 | File | `/adminpanel/admin/query/loginExe.php` | High
118 | File | `/adminSQL` | Medium
119 | File | `/Admin_dashboard/edit_profile` | High
120 | File | `/admin_info.php` | High
121 | File | `/admin_single_student_update.php` | High
122 | File | `/ajax-api.php` | High
123 | File | `/ajax.php` | Medium
124 | File | `/ajax.php?action=delete_course` | High
125 | File | `/ajax.php?action=save_deductions` | High
126 | File | `/ajax/getBasicInfo.php` | High
127 | File | `/allocated_rooms.php` | High
128 | File | `/ample/app/ajax/member_data.php` | High
129 | File | `/api/admin/common/download/templates` | High
130 | File | `/api/backend/ext/import-data/import-channel` | High
131 | File | `/api/file/multiDownload` | High
132 | File | `/api/log/killJob` | High
133 | File | `/api/users_handler.php` | High
134 | File | `/api/v1/attack/falco` | High
135 | File | `/api/v1/login` | High
136 | File | `/api/v2/maps` | Medium
137 | File | `/api/v2/open/rowsInfo` | High
138 | File | `/app-api/v1/orders/` | High
139 | File | `/app/controller/Upload.php` | High
140 | File | `/app/login` | Medium
141 | File | `/app/platform/controllers/ResetpwdController.php` | High
142 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
143 | File | `/app/xml_cdr/xml_cdr_details.php` | High
144 | File | `/application/index/controller/Icon.php` | High
145 | File | `/apps/meteor/app/irc/server/servers/RFC2813/parseMessage.js` | High
146 | File | `/auth/delete_project/` | High
147 | File | `/auth/userkey/logout.php` | High
148 | File | `/bank/mnotice.php` | High
149 | File | `/billing/test_accesscodelogin.php` | High
150 | File | `/boaform/formDOMAINBLK` | High
151 | ... | ... | ...

There are 1343 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-061a

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
