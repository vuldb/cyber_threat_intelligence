# N-W0rm - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [N-W0rm](https://vuldb.com/actor/n-w0rm). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/n-w0rm](https://vuldb.com/actor/n-w0rm)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with N-W0rm:

* [VN](https://vuldb.com/country/vn)
* [TR](https://vuldb.com/country/tr)
* [DE](https://vuldb.com/country/de)
* ...

There are 4 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of N-W0rm.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.56.254.54](https://vuldb.com/ip/2.56.254.54) | - | - | High
2 | [5.128.28.134](https://vuldb.com/ip/5.128.28.134) | l5-128-28-134.novotelecom.ru | - | High
3 | [5.188.159.44](https://vuldb.com/ip/5.188.159.44) | - | - | High
4 | [14.241.58.222](https://vuldb.com/ip/14.241.58.222) | static.vnpt.vn | - | High
5 | [20.9.134.18](https://vuldb.com/ip/20.9.134.18) | - | - | High
6 | [20.48.21.149](https://vuldb.com/ip/20.48.21.149) | - | - | High
7 | [23.7.53.229](https://vuldb.com/ip/23.7.53.229) | a23-7-53-229.deploy.static.akamaitechnologies.com | - | High
8 | [23.8.82.173](https://vuldb.com/ip/23.8.82.173) | a23-8-82-173.deploy.static.akamaitechnologies.com | - | High
9 | [23.9.169.37](https://vuldb.com/ip/23.9.169.37) | a23-9-169-37.deploy.static.akamaitechnologies.com | - | High
10 | [23.133.4.2](https://vuldb.com/ip/23.133.4.2) | indoctum.weadesign.com | - | High
11 | [23.204.189.35](https://vuldb.com/ip/23.204.189.35) | a23-204-189-35.deploy.static.akamaitechnologies.com | - | High
12 | [35.83.156.201](https://vuldb.com/ip/35.83.156.201) | ec2-35-83-156-201.us-west-2.compute.amazonaws.com | - | Medium
13 | [35.168.183.178](https://vuldb.com/ip/35.168.183.178) | ec2-35-168-183-178.compute-1.amazonaws.com | - | Medium
14 | [37.113.171.12](https://vuldb.com/ip/37.113.171.12) | dynamicip-37-113-171-12.pppoe.chel.ertelecom.ru | - | High
15 | [37.120.141.147](https://vuldb.com/ip/37.120.141.147) | - | - | High
16 | [37.120.141.190](https://vuldb.com/ip/37.120.141.190) | - | - | High
17 | [37.139.129.243](https://vuldb.com/ip/37.139.129.243) | - | - | High
18 | [42.157.128.69](https://vuldb.com/ip/42.157.128.69) | - | - | High
19 | [43.248.98.121](https://vuldb.com/ip/43.248.98.121) | - | - | High
20 | [43.248.129.34](https://vuldb.com/ip/43.248.129.34) | - | - | High
21 | [43.248.129.49](https://vuldb.com/ip/43.248.129.49) | - | - | High
22 | [43.248.130.253](https://vuldb.com/ip/43.248.130.253) | - | - | High
23 | [43.249.193.230](https://vuldb.com/ip/43.249.193.230) | - | - | High
24 | [45.14.165.18](https://vuldb.com/ip/45.14.165.18) | - | - | High
25 | ... | ... | ... | ...

There are 95 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _N-W0rm_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24, CWE-36 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by N-W0rm. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- src/main/java/com/rymcu/forest/web/api/user/UserInfoController.java` | High
2 | File | `/?explorer/index/zip` | High
3 | File | `/?\_route=customers/edit/` | High
4 | File | `/Account/EditProfile` | High
5 | File | `/ad/queryAll` | Medium
6 | File | `/add-book.php` | High
7 | File | `/add-phlebotomist.php` | High
8 | File | `/add-teacher.php` | High
9 | File | `/addCatController.php` | High
10 | File | `/addcustind.php` | High
11 | File | `/addelidetails.php` | High
12 | File | `/addprojectsale.php` | High
13 | File | `/adduser-exec.php` | High
14 | File | `/admin` | Low
15 | File | `/admin#links` | Medium
16 | File | `/admin-api/bpm/model/deploy` | High
17 | File | `/admin-cp/imports` | High
18 | File | `/admin-page.php` | High
19 | File | `/admin-profile.php` | High
20 | File | `/admin.php/accessory/filesdel.html` | High
21 | File | `/admin.php?mod=brand&act=del` | High
22 | File | `/admin/` | Low
23 | File | `/admin/?page=back_order/view_bo` | High
24 | File | `/admin/?page=patients/view_patient` | High
25 | File | `/admin/?page=product/manage_product&id=2` | High
26 | File | `/admin/?page=purchase_order/view_po` | High
27 | File | `/admin/?page=return/view_return` | High
28 | File | `/admin/?page=user` | High
29 | File | `/admin/?page=user/manage_user` | High
30 | File | `/admin/aboutus.php` | High
31 | File | `/admin/actions/check-attendance.php` | High
32 | File | `/Admin/add-fee.php` | High
33 | File | `/admin/add-module.php` | High
34 | File | `/admin/add-subadmin.php` | High
35 | File | `/admin/add_room.php` | High
36 | File | `/admin/add_student.php` | High
37 | File | `/admin/admin-profile.php` | High
38 | File | `/admin/admin_class.php` | High
39 | File | `/admin/admin_login_process.php` | High
40 | File | `/admin/app/login_crud.php` | High
41 | File | `/admin/app/product.php` | High
42 | File | `/admin/app/service_crud.php` | High
43 | File | `/admin/ballot_down.php` | High
44 | File | `/admin/between-date-userreport.php` | High
45 | File | `/admin/between-dates-application-report.php` | High
46 | File | `/admin/blog/comment/create` | High
47 | File | `/admin/bwdates-reports-details.php` | High
48 | File | `/admin/campsdetails.php` | High
49 | File | `/admin/category.php` | High
50 | File | `/admin/category_save.php` | High
51 | File | `/admin/category_update.php` | High
52 | File | `/admin/check_admin.php` | High
53 | File | `/admin/cms/category/addtitle` | High
54 | File | `/admin/controller/delete_group_student.php` | High
55 | File | `/admin/delete-session.php` | High
56 | File | `/admin/delete_activity.php` | High
57 | File | `/admin/delete_s1.php` | High
58 | File | `/admin/display-teacher.php` | High
59 | File | `/admin/edit-accepted-appointment.php` | High
60 | File | `/admin/edit-art-product-detail.php?editid=2` | High
61 | File | `/admin/edit-category.php` | High
62 | File | `/admin/edit-user.php` | High
63 | File | `/admin/edit_activity_query.php` | High
64 | File | `/admin/edit_admin.php` | High
65 | File | `/admin/gallery.php` | High
66 | File | `/admin/index.php` | High
67 | File | `/Admin/InsertCategory.php` | High
68 | File | `/admin/invoice.php` | High
69 | File | `/admin/link/edit.do` | High
70 | File | `/admin/login` | Medium
71 | File | `/admin/login-back.php` | High
72 | File | `/admin/login.php` | High
73 | File | `/admin/login_query.php` | High
74 | File | `/admin/manage-admins.php` | High
75 | File | `/admin/manage-teams.php` | High
76 | File | `/admin/manage-tickets.php` | High
77 | File | `/admin/member_update.php` | High
78 | File | `/admin/model/addOrUpdate` | High
79 | File | `/admin/mod_users/controller.php?action=edit` | High
80 | File | `/Admin/NewsReport.php` | High
81 | File | `/admin/pages/edit_chicken.php` | High
82 | File | `/admin/php/crud.php` | High
83 | File | `/admin/products/index.php?view=edit` | High
84 | File | `/admin/receipt.php` | High
85 | File | `/admin/role` | Medium
86 | File | `/admin/rooms.php` | High
87 | File | `/admin/rules.php` | High
88 | File | `/admin/search-invoices.php` | High
89 | File | `/admin/search-maid.php` | High
90 | File | `/admin/search-medicalcard.php` | High
91 | File | `/admin/search-vehicle.php` | High
92 | File | `/admin/search_student.php` | High
93 | File | `/admin/services/view_service.php` | High
94 | File | `/admin/siteconfig.php` | High
95 | File | `/admin/state.php` | High
96 | File | `/admin/subcategory.php` | High
97 | File | `/admin/subject/controller.php` | High
98 | File | `/admin/tag/save` | High
99 | File | `/admin/tour_reserves.php` | High
100 | File | `/admin/user/controller.php` | High
101 | File | `/admin/user/edit.do` | High
102 | File | `/admin/users` | Medium
103 | File | `/admin/usersettingdel.php` | High
104 | File | `/admin/voters_edit.php` | High
105 | File | `/admin/workin-progress-requests.php` | High
106 | File | `/admin79f2ec220c7e.php?c=api&m=demo&name=mobile` | High
107 | File | `/administrator` | High
108 | File | `/adminpanel/admin/query/addCourseExe.php` | High
109 | File | `/adminprofile.php` | High
110 | File | `/adminSQL` | Medium
111 | File | `/Admin_dashboard/edit_profile` | High
112 | File | `/admin_info.php` | High
113 | File | `/admin_single_student_update.php` | High
114 | File | `/ajax-api.php` | High
115 | File | `/ajax.php` | Medium
116 | File | `/ajax.php?action=delete_course` | High
117 | File | `/ajax.php?action=save_deductions` | High
118 | File | `/ajax.php?action=save_supplier` | High
119 | File | `/ajax/getBasicInfo.php` | High
120 | File | `/allocated_rooms.php` | High
121 | File | `/ample/app/ajax/member_data.php` | High
122 | File | `/api/admin/common/download/templates` | High
123 | File | `/api/backend/ext/import-data/import-channel` | High
124 | File | `/api/client/editemedia.php` | High
125 | File | `/api/file/multiDownload` | High
126 | File | `/api/log/killJob` | High
127 | File | `/api/v1/attack/falco` | High
128 | File | `/api/v2/maps` | Medium
129 | File | `/api/v2/open/rowsInfo` | High
130 | File | `/app/controller/Upload.php` | High
131 | File | `/app/login` | Medium
132 | File | `/app/platform/controllers/ResetpwdController.php` | High
133 | File | `/app/xml_cdr/xml_cdr_details.php` | High
134 | File | `/article/app/post` | High
135 | File | `/article/DelectArticleById/` | High
136 | File | `/auth/userkey/logout.php` | High
137 | File | `/auto_reboot.asp` | High
138 | File | `/bank/mnotice.php` | High
139 | File | `/billing/test_accesscodelogin.php` | High
140 | File | `/boaform/formDOMAINBLK` | High
141 | File | `/boaform/formPing6` | High
142 | File | `/boaform/formWlanSetup` | High
143 | File | `/boafrm/formFilter` | High
144 | File | `/boafrm/formIpQoS` | High
145 | File | `/boafrm/formIPv6Addr` | High
146 | File | `/boafrm/formIpv6Setup` | High
147 | File | `/boafrm/formMultiAP` | High
148 | File | `/boafrm/formMultiAPVLAN` | High
149 | File | `/boafrm/formNtp` | High
150 | File | `/boafrm/formParentControl` | High
151 | File | `/boafrm/formPortFw` | High
152 | File | `/boafrm/formSaveConfig` | High
153 | ... | ... | ...

There are 1363 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://bazaar.abuse.ch/sample/3e0429ba1bb7bb27751b7bf7d1f6c9561ffe5dcd41dd9ef7ef6d17f0b0a29b90/
* https://threatfox.abuse.ch
* https://urlhaus.abuse.ch/url/3602383/
* https://urlhaus.abuse.ch/url/3607222/
* https://urlhaus.abuse.ch/url/3607417/
* https://www.threat.rip/file/55b60e27eae1f9fdd63470a9553dc0a3e0750c0ff8d079a016663c1e8db78b55/config
* https://www.threat.rip/file/963128c607f8fed1d3a1b4c7872afed7d34e8a0ddfdac9d1a631d5294aacf5e9/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
