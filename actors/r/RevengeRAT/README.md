# RevengeRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [RevengeRAT](https://vuldb.com/actor/revengerat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/revengerat](https://vuldb.com/actor/revengerat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with RevengeRAT:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)
* ...

There are 3 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of RevengeRAT.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [6.43.51.17](https://vuldb.com/ip/6.43.51.17) | - | - | High
2 | [10.0.2.15](https://vuldb.com/ip/10.0.2.15) | - | - | High
3 | [38.132.101.45](https://vuldb.com/ip/38.132.101.45) | - | - | High
4 | [45.147.230.231](https://vuldb.com/ip/45.147.230.231) | - | - | High
5 | ... | ... | ... | ...

There are 14 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _RevengeRAT_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-29 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-269, CWE-270, CWE-284 | Execution with Unnecessary Privileges | High
6 | T1078.001 | CWE-259 | Use of Hard-coded Password | High
7 | ... | ... | ... | ...

There are 23 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by RevengeRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/.well-known/oauth-authorization-server` | High
3 | File | `/Actions.php?a=login` | High
4 | File | `/add-book.php` | High
5 | File | `/add-company.php` | High
6 | File | `/addcompany.php` | High
7 | File | `/admin` | Low
8 | File | `/admin-api/mp/material/upload-permanent` | High
9 | File | `/admin-cp/media` | High
10 | File | `/admin-inbox.php` | High
11 | File | `/admin.php` | Medium
12 | File | `/admin.php?&m=Public&a=login` | High
13 | File | `/admin.php?id=inbox` | High
14 | File | `/admin/?page=product/manage_product&id=2` | High
15 | File | `/admin/?page=sales/view_sale` | High
16 | File | `/admin/aboutus.php` | High
17 | File | `/admin/add-art-medium.php` | High
18 | File | `/admin/add-doctor.php` | High
19 | File | `/admin/add-normal-ticket.php` | High
20 | File | `/admin/add-team.php` | High
21 | File | `/admin/add_product.php` | High
22 | File | `/admin/admin-profile.php` | High
23 | File | `/admin/adminprofile.php` | High
24 | File | `/admin/admin_action.php` | High
25 | File | `/admin/ajax.php?action=save_category` | High
26 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
27 | File | `/admin/attachment/download` | High
28 | File | `/admin/booking-bwdates-reports-details.php` | High
29 | File | `/admin/booking-search.php` | High
30 | File | `/admin/bwdates-report-details.php` | High
31 | File | `/admin/candidates_add.php` | High
32 | File | `/admin/category/index.php` | High
33 | File | `/Admin/changepassword.php` | High
34 | File | `/admin/checkout_query.php` | High
35 | File | `/admin/check_availability.php` | High
36 | File | `/admin/core/update_student.php` | High
37 | File | `/admin/create_product.php` | High
38 | File | `/admin/delete-row.php` | High
39 | File | `/admin/edit-brand.php` | High
40 | File | `/admin/edituser.php` | High
41 | File | `/admin/email_setup.php` | High
42 | File | `/admin/forget-password.php` | High
43 | File | `/admin/home/index.html` | High
44 | File | `/admin/index.php` | High
45 | File | `/admin/index.php?act=reset_admin_psw` | High
46 | File | `/admin/login.php` | High
47 | File | `/admin/manage-animals.php` | High
48 | File | `/admin/manage-category.php` | High
49 | File | `/admin/member_save.php` | High
50 | File | `/admin/menu_save.php` | High
51 | File | `/admin/modules/class/index.php?view=view` | High
52 | File | `/admin/operations/booking.php` | High
53 | File | `/admin/return_add.php` | High
54 | File | `/admin/robot/approval/list` | High
55 | File | `/admin/search.php` | High
56 | File | `/admin/show.php` | High
57 | File | `/admin/sys/user/list` | High
58 | File | `/admin/tags/save` | High
59 | File | `/admin/template/update` | High
60 | File | `/admin/theme/Upload.html` | High
61 | File | `/admin/topic/list` | High
62 | File | `/admin/update_room.php` | High
63 | File | `/admin/update_s1.php` | High
64 | File | `/admin/view-incomingvehicle-detail.php` | High
65 | File | `/Administrator/PHP/AdminViewSongs.php` | High
66 | File | `/adminPage/conf/saveCmd` | High
67 | File | `/AFLplusplus/tsMuxer_prev/tsMuxer/hevc.cpp` | High
68 | File | `/ajax.php` | Medium
69 | File | `/ajax.php?action=read_msg` | High
70 | File | `/ajax.php?action=save_position` | High
71 | File | `/ajax.php?action=save_schedule` | High
72 | File | `/Android/data/com.myairtelapp/files/` | High
73 | File | `/apartment-visitor/edit-apartment.php` | High
74 | File | `/api/backend/v1/user/create` | High
75 | File | `/api/blocks/{block_id}/execute` | High
76 | File | `/api/code/upload` | High
77 | File | `/api/es/admin/v3/security/user/1` | High
78 | File | `/api/file/upload` | High
79 | File | `/Api/FileUploadApi.ashx` | High
80 | File | `/api/open/forms/` | High
81 | File | `/api/Security/` | High
82 | File | `/api/system/dept/tree?sort=parentId%2Casc&sort=sort%2Casc` | High
83 | File | `/api/v1/getbaseconfig` | High
84 | File | `/api/v1/text-to-speech/generate` | High
85 | File | `/api/v2/open/rowsInfo` | High
86 | File | `/api/wechat/app_auth` | High
87 | File | `/app/ajax/search_sales_report.php` | High
88 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
89 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
90 | File | `/appointment.php` | High
91 | File | `/approve_lawyer.php` | High
92 | File | `/author_posts.php` | High
93 | File | `/b2b-supermarket/shopping-cart` | High
94 | File | `/bank/show.php` | High
95 | File | `/bidnow.php` | Medium
96 | File | `/bilal final/edit_stud.php` | High
97 | File | `/bill/add_bill.php` | High
98 | File | `/Blood/A-.php` | High
99 | File | `/boa/formWSC` | Medium
100 | File | `/boafrm/formDdns` | High
101 | File | `/boafrm/formMapDel` | High
102 | File | `/boafrm/formPortFw` | High
103 | ... | ... | ...

There are 915 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://1275.ru/ioc/149/revengerat-iocs/
* https://blog.talosintelligence.com/2019/07/threat-roundup-0628-0705.html
* https://blog.talosintelligence.com/2019/08/rat-ratatouille-revrat-orcus.html
* https://blog.talosintelligence.com/threat-roundup-0616-0623-2/
* https://www.fortinet.com/blog/threat-research/malware-analysis-revenge-rat-sample.html
* https://www.proofpoint.com/us/blog/threat-insight/reservations-requested-ta558-targets-hospitality-and-travel

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
