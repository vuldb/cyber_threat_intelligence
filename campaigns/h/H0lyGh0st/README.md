# H0lyGh0st - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _H0lyGh0st_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with H0lyGh0st:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [UA](https://vuldb.com/country/ua)
* ...

There are 1 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with H0lyGh0st or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [DEV-0530](https://vuldb.com/actor/dev-0530) | High
2 | [H0lyGh0st](https://vuldb.com/actor/h0lygh0st) | High
3 | [North Korea Unknown](https://vuldb.com/actor/north_korea_unknown) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of H0lyGh0st.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [127.0.0.1](https://vuldb.com/ip/127.0.0.1) | localhost | [H0lyGh0st](https://vuldb.com/actor/h0lygh0st) | High
2 | [193.56.29.123](https://vuldb.com/ip/193.56.29.123) | - | [North Korea Unknown](https://vuldb.com/actor/north_korea_unknown) | High

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within H0lyGh0st. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-29, CWE-35 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-269, CWE-270, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 25 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during H0lyGh0st. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/.well-known/oauth-authorization-server` | High
3 | File | `/academy/home/courses` | High
4 | File | `/Actions.php?a=login` | High
5 | File | `/add-company.php` | High
6 | File | `/adduser-exec.php` | High
7 | File | `/admin` | Low
8 | File | `/admin-api/mp/material/upload-permanent` | High
9 | File | `/admin-cp/media` | High
10 | File | `/admin.php` | Medium
11 | File | `/admin.php?&m=Public&a=login` | High
12 | File | `/admin.php?id=inbox` | High
13 | File | `/admin/?page=product/manage_product&id=2` | High
14 | File | `/admin/?page=reminders/view_reminder` | High
15 | File | `/admin/?page=sales/view_sale` | High
16 | File | `/admin/aboutus.php` | High
17 | File | `/admin/add-art-medium.php` | High
18 | File | `/admin/add-team.php` | High
19 | File | `/admin/add_product.php` | High
20 | File | `/admin/admin-profile.php` | High
21 | File | `/admin/admin_action.php` | High
22 | File | `/admin/ajax.php?action=save_category` | High
23 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
24 | File | `/admin/attachment/download` | High
25 | File | `/admin/booking-bwdates-reports-details.php` | High
26 | File | `/admin/booking-search.php` | High
27 | File | `/admin/bwdates-report-details.php` | High
28 | File | `/admin/category/index.php` | High
29 | File | `/Admin/changepassword.php` | High
30 | File | `/admin/checkout_query.php` | High
31 | File | `/admin/check_availability.php` | High
32 | File | `/admin/create_product.php` | High
33 | File | `/admin/edit-brand.php` | High
34 | File | `/admin/edituser.php` | High
35 | File | `/admin/foreigner-search.php` | High
36 | File | `/admin/index.php` | High
37 | File | `/admin/login.php` | High
38 | File | `/admin/manage-animals.php` | High
39 | File | `/admin/menu_save.php` | High
40 | File | `/admin/modules/class/index.php?view=view` | High
41 | File | `/admin/operations/booking.php` | High
42 | File | `/admin/return_add.php` | High
43 | File | `/admin/robot/approval/list` | High
44 | File | `/admin/search.php` | High
45 | File | `/admin/show.php` | High
46 | File | `/admin/sys/user/list` | High
47 | File | `/admin/template/update` | High
48 | File | `/admin/theme/Upload.html` | High
49 | File | `/admin/update_room.php` | High
50 | File | `/admin/update_s1.php` | High
51 | File | `/admin/view-incomingvehicle-detail.php` | High
52 | File | `/Administrator/PHP/AdminViewSongs.php` | High
53 | File | `/adminPage/conf/saveCmd` | High
54 | File | `/AFLplusplus/tsMuxer_prev/tsMuxer/hevc.cpp` | High
55 | File | `/ajax.php` | Medium
56 | File | `/ajax.php?action=read_msg` | High
57 | File | `/ajax.php?action=save_position` | High
58 | File | `/Android/data/com.myairtelapp/files/` | High
59 | File | `/apartment-visitor/edit-apartment.php` | High
60 | File | `/api/backend/v1/user/create` | High
61 | File | `/api/blade-user/export-user` | High
62 | File | `/api/blocks/{block_id}/execute` | High
63 | File | `/api/code/upload` | High
64 | File | `/api/es/admin/v3/security/user/1` | High
65 | File | `/api/file/upload` | High
66 | File | `/Api/FileUploadApi.ashx` | High
67 | File | `/api/open/forms/` | High
68 | File | `/api/Security/` | High
69 | File | `/api/system/dept/tree?sort=parentId%2Casc&sort=sort%2Casc` | High
70 | File | `/api/v1/getbaseconfig` | High
71 | File | `/api/v2/open/rowsInfo` | High
72 | File | `/api/wechat/app_auth` | High
73 | File | `/app/ajax/search_sales_report.php` | High
74 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
75 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
76 | File | `/approve_lawyer.php` | High
77 | File | `/author_posts.php` | High
78 | File | `/b2b-supermarket/shopping-cart` | High
79 | File | `/bank/show.php` | High
80 | File | `/bidnow.php` | Medium
81 | File | `/bilal final/edit_stud.php` | High
82 | File | `/Blood/A-.php` | High
83 | File | `/boa/formWSC` | Medium
84 | File | `/boafrm/formDdns` | High
85 | File | `/boafrm/formLtefotaUpgradeFibocom` | High
86 | File | `/boafrm/formMapDel` | High
87 | File | `/boafrm/formPortFw` | High
88 | File | `/boafrm/formStaticDHCP` | High
89 | File | `/boafrm/formSysLog` | High
90 | File | `/boafrm/formWsc` | High
91 | File | `/book_car.php` | High
92 | File | `/branch_viewmore.php` | High
93 | File | `/C6/JHSoft.Web.AcceptAip/AcceptShow.aspx/` | High
94 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
95 | File | `/C6/JHSoft.Web.PlanSummarize/PlanGiveOut.aspx` | High
96 | File | `/card_activation.sql` | High
97 | File | `/catalog/compare` | High
98 | File | `/catcompany.php` | High
99 | File | `/cgi-bin/adm.cgi` | High
100 | File | `/cgi-bin/cstecgi.cgi` | High
101 | ... | ... | ...

There are 897 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://community.blueliv.com/#!/s/62d1143282df41552632f957
* https://www.microsoft.com/en-us/security/blog/2022/07/14/north-korean-threat-actor-targets-small-and-midsize-businesses-with-h0lygh0st-ransomware/
* https://www.microsoft.com/security/blog/2022/07/14/north-korean-threat-actor-targets-small-and-midsize-businesses-with-h0lygh0st-ransomware/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
