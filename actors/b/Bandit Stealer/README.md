# Bandit Stealer - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Bandit Stealer](https://vuldb.com/actor/bandit_stealer). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/bandit_stealer](https://vuldb.com/actor/bandit_stealer)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Bandit Stealer:

* [SH](https://vuldb.com/country/sh)
* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* ...

There are 9 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Bandit Stealer.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [3.92.209.204](https://vuldb.com/ip/3.92.209.204) | ec2-3-92-209-204.compute-1.amazonaws.com | - | Medium
2 | [20.102.80.176](https://vuldb.com/ip/20.102.80.176) | - | - | High
3 | [20.150.218.195](https://vuldb.com/ip/20.150.218.195) | - | - | High
4 | [24.199.107.85](https://vuldb.com/ip/24.199.107.85) | - | - | High
5 | [41.216.183.23](https://vuldb.com/ip/41.216.183.23) | - | - | High
6 | [41.216.183.94](https://vuldb.com/ip/41.216.183.94) | - | - | High
7 | [45.42.45.10](https://vuldb.com/ip/45.42.45.10) | web9-redirect.me | - | High
8 | ... | ... | ... | ...

There are 30 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Bandit Stealer_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-425 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Bandit Stealer. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- yudao-module-digitalcourse/yudao-module-digitalcourse-biz/src/main/java/cn/iocoder/yudao/module/digitalcourse/util/PPTUtil.java` | High
2 | File | `/99/ImportSQLTable` | High
3 | File | `/accomodation.php` | High
4 | File | `/action.php` | Medium
5 | File | `/add-pig.php` | Medium
6 | File | `/add.home.php` | High
7 | File | `/addCandidate.php` | High
8 | File | `/addmem.php` | Medium
9 | File | `/addtime.php` | Medium
10 | File | `/add_book.php` | High
11 | File | `/add_librarian.php` | High
12 | File | `/add_member.php` | High
13 | File | `/add_query_reserve.php` | High
14 | File | `/add_result.php` | High
15 | File | `/add_stock.php` | High
16 | File | `/add_to_cart` | Medium
17 | File | `/admin-api/mp/material/upload-news-image` | High
18 | File | `/admin-api/system/tenant/get-by-website` | High
19 | File | `/admin.php` | Medium
20 | File | `/admin/?page=city` | High
21 | File | `/admin/?page=establishment` | High
22 | File | `/admin/?page=people` | High
23 | File | `/admin/?page=state` | High
24 | File | `/admin/?page=system_info/contact_info` | High
25 | File | `/admin/about.php` | High
26 | File | `/admin/aboutus.php` | High
27 | File | `/admin/add-artist.php` | High
28 | File | `/admin/add-category.php` | High
29 | File | `/admin/add-customer.php` | High
30 | File | `/admin/addpackage.php` | High
31 | File | `/admin/add_content.php` | High
32 | File | `/admin/add_product.php` | High
33 | File | `/admin/add_unit.php` | High
34 | File | `/admin/admin-profile.php` | High
35 | File | `/admin/admin_edit_menu_action.php` | High
36 | File | `/admin/admin_forum/search_result.php` | High
37 | File | `/admin/admin_product.ph` | High
38 | File | `/admin/admin_running.php` | High
39 | File | `/admin/ajax.php?action=delete_category` | High
40 | File | `/admin/ajax.php?action=login2` | High
41 | File | `/admin/ajax.php?action=save_menu` | High
42 | File | `/admin/ajax.php?action=save_recruitment_status` | High
43 | File | `/admin/ajax.php?action=save_user` | High
44 | File | `/admin/ajax_represent.php` | High
45 | File | `/admin/all-applied-leave.php` | High
46 | File | `/admin/api/workspace/default/tool/debug` | High
47 | File | `/admin/article.php?a=mod` | High
48 | File | `/admin/bwdates-reports-details.php` | High
49 | File | `/admin/candidates_edit.php` | High
50 | File | `/Admin/changepassword.php` | High
51 | File | `/admin/checklogin.php` | High
52 | File | `/admin/cms/material/add` | High
53 | File | `/admin/code/tce_edit_group.php` | High
54 | File | `/admin/contactus.php` | High
55 | File | `/admin/controller/faculty_controller.php` | High
56 | File | `/admin/customer-list.php` | High
57 | File | `/admin/deletemanager.php` | High
58 | File | `/admin/delete_file.php` | High
59 | File | `/admin/delete_s1.php` | High
60 | File | `/admin/delete_s3.php` | High
61 | File | `/admin/delete_user.php` | High
62 | File | `/admin/department.php` | High
63 | File | `/admin/de_activate.php` | High
64 | File | `/admin/edit-category.php` | High
65 | File | `/admin/edit-teacher-detail.php` | High
66 | File | `/admin/edit_account.php` | High
67 | File | `/admin/edit_class.php` | High
68 | File | `/admin/edit_expenses.php` | High
69 | File | `/admin/edit_member.php` | High
70 | File | `/admin/edit_product.php` | High
71 | File | `/admin/edit_student.php` | High
72 | File | `/admin/edit_teacher.php` | High
73 | File | `/admin/edit_user.php` | High
74 | File | `/admin/extend/list.html` | High
75 | File | `/admin/fetch_product_details.php` | High
76 | File | `/admin/index.php` | High
77 | File | `/admin/inv-print.php` | High
78 | File | `/admin/login.php` | High
79 | File | `/admin/manage-admins.php` | High
80 | File | `/admin/manage-foreigners-ticket.php` | High
81 | File | `/admin/manage-users.php` | High
82 | File | `/admin/manage_movie.php` | High
83 | File | `/admin/modules/class/index.php` | High
84 | File | `/admin/navbar.php` | High
85 | File | `/admin/new-autoortaxi-entry-form.php` | High
86 | File | `/admin/operation/user.php` | High
87 | File | `/admin/patients/view_history.php` | High
88 | File | `/admin/positions.php` | High
89 | File | `/admin/print-payment.php` | High
90 | File | `/admin/print1.php` | High
91 | File | `/admin/print_inv.php` | High
92 | File | `/admin/products/index.php?view=edit` | High
93 | File | `/admin/profile.php` | High
94 | File | `/admin/receipt.php` | High
95 | File | `/admin/registration.php` | High
96 | File | `/admin/reset-password.php` | High
97 | File | `/admin/rooms.php` | High
98 | File | `/admin/save_user.php` | High
99 | File | `/admin/search-report-details.php` | High
100 | File | `/admin/send_message.php` | High
101 | File | `/admin/show.php` | High
102 | File | `/admin/teacher-attendance.php` | High
103 | File | `/admin/teachers.php` | High
104 | File | `/admin/update-image1.php` | High
105 | File | `/admin/update-progress.php` | High
106 | File | `/admin/update_main_topic_img.php?topic_id=529` | High
107 | File | `/admin/update_s6.php` | High
108 | File | `/admin/update_s7.php` | High
109 | File | `/admin/update_student.php` | High
110 | File | `/admin/user/index.php?view=edit` | High
111 | File | `/admin/view_payorder.php` | High
112 | File | `/admin/wangkan_list.php` | High
113 | File | `/admin/yesterday-reg-users.php` | High
114 | File | `/administrator/bidlist.php` | High
115 | File | `/administrator/bidupdate.php` | High
116 | File | `/administrator/remove.php` | High
117 | File | `/administrator/wew.php` | High
118 | File | `/administrator/weweee.php` | High
119 | File | `/adminLogin.php` | High
120 | File | `/adminPage/conf/check` | High
121 | File | `/admin_cron.php` | High
122 | File | `/admin_members.php?ac=editsave` | High
123 | File | `/advancesearch.php` | High
124 | File | `/agent/profile/edit` | High
125 | File | `/ajax.php?action=delete_category` | High
126 | File | `/ajax.php?action=delete_product` | High
127 | File | `/ajax.php?action=delete_receiving` | High
128 | File | `/ajax.php?action=delete_user` | High
129 | File | `/ajax.php?action=login` | High
130 | File | `/ajax.php?action=save_category` | High
131 | File | `/ajax.php?action=save_product` | High
132 | ... | ... | ...

There are 1174 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://search.censys.io/hosts/41.216.183.23
* https://search.censys.io/hosts/41.216.183.94
* https://search.censys.io/hosts/45.42.45.10
* https://threatfox.abuse.ch

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
