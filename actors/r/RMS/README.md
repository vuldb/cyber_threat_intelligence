# RMS - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [RMS](https://vuldb.com/actor/rms). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/rms](https://vuldb.com/actor/rms)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with RMS:

* [RU](https://vuldb.com/country/ru)
* [DE](https://vuldb.com/country/de)
* [FI](https://vuldb.com/country/fi)
* ...

There are 6 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of RMS.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.133.65.53](https://vuldb.com/ip/5.133.65.53) | - | - | High
2 | [37.18.37.70](https://vuldb.com/ip/37.18.37.70) | - | - | High
3 | [37.58.60.5](https://vuldb.com/ip/37.58.60.5) | hosted-by.zenex5.com | - | High
4 | [43.255.175.215](https://vuldb.com/ip/43.255.175.215) | - | - | High
5 | [45.82.71.172](https://vuldb.com/ip/45.82.71.172) | cathost.io | - | High
6 | [45.144.30.30](https://vuldb.com/ip/45.144.30.30) | polzovatel.com | - | High
7 | [45.144.52.44](https://vuldb.com/ip/45.144.52.44) | 107343.h2.nexus | - | High
8 | [45.150.32.137](https://vuldb.com/ip/45.150.32.137) | - | - | High
9 | [50.240.232.117](https://vuldb.com/ip/50.240.232.117) | 50-240-232-117-static.hfc.comcastbusiness.net | - | High
10 | [51.83.171.208](https://vuldb.com/ip/51.83.171.208) | hosted.by.majorcore.com | - | High
11 | [51.83.171.223](https://vuldb.com/ip/51.83.171.223) | hosted.by.majorcore.com | - | High
12 | [52.208.217.243](https://vuldb.com/ip/52.208.217.243) | ec2-52-208-217-243.eu-west-1.compute.amazonaws.com | - | Medium
13 | [54.188.107.146](https://vuldb.com/ip/54.188.107.146) | ec2-54-188-107-146.us-west-2.compute.amazonaws.com | - | Medium
14 | [65.0.5.240](https://vuldb.com/ip/65.0.5.240) | ec2-65-0-5-240.ap-south-1.compute.amazonaws.com | - | Medium
15 | [66.23.226.254](https://vuldb.com/ip/66.23.226.254) | - | - | High
16 | [66.208.244.253](https://vuldb.com/ip/66.208.244.253) | sbs.heraldtech.net | - | High
17 | [77.161.25.182](https://vuldb.com/ip/77.161.25.182) | 77-161-25-182.fixed.kpn.net | - | High
18 | [77.223.119.187](https://vuldb.com/ip/77.223.119.187) | - | - | High
19 | [77.223.124.210](https://vuldb.com/ip/77.223.124.210) | - | - | High
20 | ... | ... | ... | ...

There are 75 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _RMS_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24, CWE-28, CWE-36, CWE-425 | Path Traversal | High
2 | T1059 | CWE-94 | Argument Injection | High
3 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
4 | T1068 | CWE-269, CWE-274, CWE-284 | Execution with Unnecessary Privileges | High
5 | ... | ... | ... | ...

There are 15 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by RMS. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/?p=products` | Medium
3 | File | `/?r=email/api/mark&op=delFromSend` | High
4 | File | `/?r=report/api/getlist` | High
5 | File | `/account.php` | Medium
6 | File | `/account.php?q=quiz&step=2` | High
7 | File | `/addCatController.php` | High
8 | File | `/add_achievement_details.php` | High
9 | File | `/add_personal_details.php` | High
10 | File | `/add_user.php` | High
11 | File | `/admin.php/accessory/filesdel.html` | High
12 | File | `/admin.php/appcenter/local.html?type=addon` | High
13 | File | `/admin.php/update/getFile.html` | High
14 | File | `/admin.php?c=upload&f=zip&_noCache=0.1683794968` | High
15 | File | `/admin/?page=maintenance/brand` | High
16 | File | `/admin/?page=product/manage_product&id=2` | High
17 | File | `/admin/?page=reminders/view_reminder` | High
18 | File | `/admin/?page=system_info` | High
19 | File | `/admin/?page=user` | High
20 | File | `/admin/?page=user/list` | High
21 | File | `/admin/?page=user/manage` | High
22 | File | `/admin/aboutus.php` | High
23 | File | `/admin/add-customer-services.php` | High
24 | File | `/admin/add-new.php` | High
25 | File | `/admin/add-property.php` | High
26 | File | `/admin/add-propertytype.php` | High
27 | File | `/admin/admin-profile.php` | High
28 | File | `/admin/admin.php` | High
29 | File | `/admin/admin_action.php` | High
30 | File | `/admin/admin_login.php` | High
31 | File | `/admin/admin_members.php?ac=search` | High
32 | File | `/admin/ajax.php` | High
33 | File | `/admin/ajax.php?action=save_area` | High
34 | File | `/admin/all_users.php` | High
35 | File | `/admin/article.php` | High
36 | File | `/admin/article.php?action=upload_cover` | High
37 | File | `/admin/assign/assign.php` | High
38 | File | `/admin/attendance_action.php` | High
39 | File | `/admin/attendance_row.php` | High
40 | File | `/admin/ballot_down.php` | High
41 | File | `/admin/ballot_up.php` | High
42 | File | `/admin/bookings/manage_booking.php` | High
43 | File | `/admin/bookings/view_booking.php` | High
44 | File | `/admin/bookings/view_details.php` | High
45 | File | `/admin/budget/manage_budget.php` | High
46 | File | `/admin/candidates_row.php` | High
47 | File | `/admin/casedetails.php` | High
48 | File | `/admin/cashadvance_row.php` | High
49 | File | `/admin/categories/manage_category.php` | High
50 | File | `/admin/categories/view_category.php` | High
51 | File | `/admin/category.php` | High
52 | File | `/admin/chatroom.php` | High
53 | File | `/admin/check_admin_login.php` | High
54 | File | `/admin/configurations/userInfo` | High
55 | File | `/admin/config_save.php` | High
56 | File | `/admin/contacts/organizations/edit/2` | High
57 | File | `/admin/contactus.php` | High
58 | File | `/admin/content/book` | High
59 | File | `/admin/content/editor` | High
60 | File | `/admin/content/index` | High
61 | File | `/admin/course_action.php` | High
62 | File | `/admin/create_product.php` | High
63 | File | `/admin/curriculum/view_curriculum.php` | High
64 | File | `/admin/customermanagementframework/customers/list` | High
65 | File | `/admin/deduction_edit.php` | High
66 | File | `/admin/deduction_row.php` | High
67 | File | `/admin/departments/view_department.php` | High
68 | File | `/admin/doctors.php` | High
69 | File | `/admin/edit-category.php` | High
70 | File | `/admin/edit-doc.php` | High
71 | File | `/admin/edit-propertytype.php` | High
72 | File | `/admin/edit-user.php` | High
73 | File | `/admin/editorder.php` | High
74 | File | `/admin/edit_subject.php` | High
75 | File | `/admin/employee_add.php` | High
76 | File | `/admin/employee_edit.php` | High
77 | File | `/admin/employee_row.php` | High
78 | File | `/admin/faculty_action.php` | High
79 | File | `/admin/fields/manage_field.php` | High
80 | File | `/admin/forgot-password.php` | High
81 | File | `/admin/getallarticleinfo` | High
82 | File | `/admin/index.php` | High
83 | File | `/admin/index3.php` | High
84 | File | `/admin/info_deal.php` | High
85 | File | `/admin/inquiries/view_inquiry.php` | High
86 | File | `/admin/inventory/manage_stock.php` | High
87 | File | `/admin/link.php` | High
88 | File | `/admin/login.php` | High
89 | File | `/admin/maintenance/brand.php` | High
90 | File | `/admin/maintenance/manage_category.php` | High
91 | File | `/admin/maintenance/view_designation.php` | High
92 | File | `/admin/manage_academic.php` | High
93 | File | `/admin/mechanics/manage_mechanic.php` | High
94 | File | `/admin/modal_add_product.php` | High
95 | File | `/admin/newsletter.php` | High
96 | File | `/admin/offenses/view_details.php` | High
97 | File | `/admin/orders/update_status.php` | High
98 | File | `/admin/patient.php` | High
99 | File | `/admin/plugin.php` | High
100 | File | `/admin/positions_add.php` | High
101 | File | `/admin/positions_delete.php` | High
102 | File | `/admin/positions_row.php` | High
103 | File | `/admin/product/manage.php` | High
104 | File | `/admin/products/index.php` | High
105 | File | `/admin/products/manage_product.php` | High
106 | File | `/admin/products/view_product.php` | High
107 | File | `/admin/profile.php` | High
108 | File | `/admin/property-details.php` | High
109 | File | `/admin/quote-details.php` | High
110 | File | `/admin/registration.php` | High
111 | File | `/admin/reminders/manage_reminder.php` | High
112 | File | `/admin/report.php` | High
113 | File | `/admin/report/index.php` | High
114 | File | `/admin/reports/index.php` | High
115 | File | `/admin/reportupload.aspx` | High
116 | File | `/admin/robot/approval/list` | High
117 | File | `/admin/sales/index.php` | High
118 | File | `/admin/sales/manage_sale.php` | High
119 | File | `/admin/sales/view_details.php` | High
120 | File | `/admin/save_teacher.php` | High
121 | File | `/admin/search-booking-request.php` | High
122 | File | `/admin/search-maid.php` | High
123 | File | `/admin/search-property.php` | High
124 | File | `/admin/service.php` | High
125 | File | `/admin/services/manage_service.php` | High
126 | File | `/admin/services/view_service.php` | High
127 | File | `/admin/service_requests/manage_inventory.php` | High
128 | File | `/admin/state.php` | High
129 | File | `/admin/store.php` | High
130 | File | `/admin/students/view_details.php` | High
131 | File | `/admin/student_action.php` | High
132 | File | `/admin/suppliers/view_details.php` | High
133 | File | `/admin/tag.php` | High
134 | File | `/admin/transactions/track_shipment.php` | High
135 | File | `/admin/twitter.php` | High
136 | File | `/admin/update_room.php` | High
137 | File | `/admin/update_s6.php` | High
138 | File | `/admin/update_user.php` | High
139 | File | `/admin/update_users.php` | High
140 | File | `/admin/upload` | High
141 | File | `/admin/user.php` | High
142 | File | `/admin/user/manage_user.php` | High
143 | File | `/admin/userprofile.php` | High
144 | File | `/admin/voters_row.php` | High
145 | File | `/admin?do=admin:user:editPost` | High
146 | File | `/admin_system/api.php` | High
147 | File | `/adms/admin/?page=user/manage_user` | High
148 | File | `/adms/admin/?page=vehicles/sell_vehicle` | High
149 | File | `/adms/admin/?page=vehicles/view_transaction` | High
150 | File | `/adms/classes/Users.php` | High
151 | File | `/ajax.php?action=read_msg` | High
152 | File | `/ajax.php?action=save_company` | High
153 | File | `/alphaware/summary.php` | High
154 | File | `/analysisProject/pagingQueryData` | High
155 | File | `/api/admin/store/product/list` | High
156 | File | `/api/admin/store/product/save` | High
157 | File | `/api/admin/system/store/order/list` | High
158 | File | `/api/job/add/` | High
159 | File | `/api/stl/actions/search` | High
160 | File | `/api/upload` | Medium
161 | File | `/app/api/controller/Site.php` | High
162 | File | `/APR/login.php` | High
163 | File | `/APR/signup.php` | High
164 | File | `/author/list?limit=10&offset=0&order=desc` | High
165 | File | `/backup.pl` | Medium
166 | ... | ... | ...

There are 1475 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://bazaar.abuse.ch/sample/de7fab866e4ec43a9421d6f98ee5d37ab55c0d341261eb93b564d39786b882ae/
* https://threatfox.abuse.ch

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
