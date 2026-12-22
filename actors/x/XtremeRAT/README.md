# XtremeRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [XtremeRAT](https://vuldb.com/actor/xtremerat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/xtremerat](https://vuldb.com/actor/xtremerat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with XtremeRAT:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [ES](https://vuldb.com/country/es)
* ...

There are 4 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of XtremeRAT.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.81.154.116](https://vuldb.com/ip/2.81.154.116) | bl20-154-116.dsl.telepac.pt | - | High
2 | [5.79.71.205](https://vuldb.com/ip/5.79.71.205) | - | - | High
3 | [13.107.21.200](https://vuldb.com/ip/13.107.21.200) | - | - | High
4 | [20.36.253.92](https://vuldb.com/ip/20.36.253.92) | - | - | High
5 | [20.72.235.82](https://vuldb.com/ip/20.72.235.82) | - | - | High
6 | [23.7.178.157](https://vuldb.com/ip/23.7.178.157) | a23-7-178-157.deploy.static.akamaitechnologies.com | - | High
7 | [23.32.81.118](https://vuldb.com/ip/23.32.81.118) | a23-32-81-118.deploy.static.akamaitechnologies.com | - | High
8 | [23.62.7.138](https://vuldb.com/ip/23.62.7.138) | a23-62-7-138.deploy.static.akamaitechnologies.com | - | High
9 | [23.62.230.159](https://vuldb.com/ip/23.62.230.159) | a23-62-230-159.deploy.static.akamaitechnologies.com | - | High
10 | [23.202.2.105](https://vuldb.com/ip/23.202.2.105) | a23-202-2-105.deploy.static.akamaitechnologies.com | - | High
11 | [23.202.81.150](https://vuldb.com/ip/23.202.81.150) | a23-202-81-150.deploy.static.akamaitechnologies.com | - | High
12 | [52.8.126.80](https://vuldb.com/ip/52.8.126.80) | ec2-52-8-126-80.us-west-1.compute.amazonaws.com | - | Medium
13 | [62.90.21.54](https://vuldb.com/ip/62.90.21.54) | 62-90-21-54.barak.net.il | - | High
14 | [64.29.151.221](https://vuldb.com/ip/64.29.151.221) | hostedc40.carrierzone.com | - | High
15 | [65.55.44.109](https://vuldb.com/ip/65.55.44.109) | - | - | High
16 | ... | ... | ... | ...

There are 61 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _XtremeRAT_. This data is unique as it uses our predictive model for actor profiling.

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

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by XtremeRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/.well-known/oauth-authorization-server` | High
3 | File | `/Actions.php?a=login` | High
4 | File | `/add-company.php` | High
5 | File | `/admin` | Low
6 | File | `/admin-api/mp/material/upload-permanent` | High
7 | File | `/admin-cp/media` | High
8 | File | `/admin.php` | Medium
9 | File | `/admin.php?&m=Public&a=login` | High
10 | File | `/admin.php?id=inbox` | High
11 | File | `/admin/?page=product/manage_product&id=2` | High
12 | File | `/admin/?page=sales/view_sale` | High
13 | File | `/admin/aboutus.php` | High
14 | File | `/admin/add-art-medium.php` | High
15 | File | `/admin/add-team.php` | High
16 | File | `/admin/add_product.php` | High
17 | File | `/admin/admin-profile.php` | High
18 | File | `/admin/admin_action.php` | High
19 | File | `/admin/ajax.php?action=save_category` | High
20 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
21 | File | `/admin/attachment/download` | High
22 | File | `/admin/booking-bwdates-reports-details.php` | High
23 | File | `/admin/booking-search.php` | High
24 | File | `/admin/bwdates-report-details.php` | High
25 | File | `/admin/category/index.php` | High
26 | File | `/Admin/changepassword.php` | High
27 | File | `/admin/checkout_query.php` | High
28 | File | `/admin/check_availability.php` | High
29 | File | `/admin/create_product.php` | High
30 | File | `/admin/deleteitem.php` | High
31 | File | `/admin/edit-brand.php` | High
32 | File | `/admin/edituser.php` | High
33 | File | `/admin/index.php` | High
34 | File | `/admin/index.php?act=reset_admin_psw` | High
35 | File | `/admin/login.php` | High
36 | File | `/admin/manage-animals.php` | High
37 | File | `/admin/menu_save.php` | High
38 | File | `/admin/modules/class/index.php?view=view` | High
39 | File | `/admin/operations/booking.php` | High
40 | File | `/admin/return_add.php` | High
41 | File | `/admin/robot/approval/list` | High
42 | File | `/admin/search.php` | High
43 | File | `/admin/show.php` | High
44 | File | `/admin/sys/user/list` | High
45 | File | `/admin/template/update` | High
46 | File | `/admin/theme/Upload.html` | High
47 | File | `/admin/update_room.php` | High
48 | File | `/admin/update_s1.php` | High
49 | File | `/admin/view-incomingvehicle-detail.php` | High
50 | File | `/Administrator/PHP/AdminViewSongs.php` | High
51 | File | `/adminPage/conf/saveCmd` | High
52 | File | `/AFLplusplus/tsMuxer_prev/tsMuxer/hevc.cpp` | High
53 | File | `/ajax.php` | Medium
54 | File | `/ajax.php?action=read_msg` | High
55 | File | `/ajax.php?action=save_position` | High
56 | File | `/Android/data/com.myairtelapp/files/` | High
57 | File | `/apartment-visitor/edit-apartment.php` | High
58 | File | `/api/backend/v1/user/create` | High
59 | File | `/api/blocks/{block_id}/execute` | High
60 | File | `/api/code/upload` | High
61 | File | `/api/es/admin/v3/security/user/1` | High
62 | File | `/api/file/upload` | High
63 | File | `/Api/FileUploadApi.ashx` | High
64 | File | `/api/open/forms/` | High
65 | File | `/api/Security/` | High
66 | File | `/api/system/dept/tree?sort=parentId%2Casc&sort=sort%2Casc` | High
67 | File | `/api/users/{id}/preferences` | High
68 | File | `/api/v1/getbaseconfig` | High
69 | File | `/api/v1/text-to-speech/generate` | High
70 | File | `/api/v2/open/rowsInfo` | High
71 | File | `/api/wechat/app_auth` | High
72 | File | `/app/ajax/search_sales_report.php` | High
73 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
74 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
75 | File | `/approve_lawyer.php` | High
76 | File | `/author_posts.php` | High
77 | File | `/b2b-supermarket/shopping-cart` | High
78 | File | `/bank/show.php` | High
79 | File | `/bidnow.php` | Medium
80 | File | `/bilal final/edit_stud.php` | High
81 | File | `/bin/httpd` | Medium
82 | File | `/Blood/A-.php` | High
83 | File | `/boa/formWSC` | Medium
84 | File | `/boafrm/formDdns` | High
85 | File | `/boafrm/formMapDel` | High
86 | File | `/boafrm/formPortFw` | High
87 | File | `/boafrm/formStaticDHCP` | High
88 | File | `/boafrm/formSysLog` | High
89 | File | `/boafrm/formWsc` | High
90 | File | `/book_car.php` | High
91 | File | `/branch_viewmore.php` | High
92 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
93 | File | `/C6/JHSoft.Web.PlanSummarize/PlanGiveOut.aspx` | High
94 | File | `/catalog/compare` | High
95 | ... | ... | ...

There are 840 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/2019/07/threat-roundup-0712-0719.html
* https://blog.talosintelligence.com/2019/07/threat-roundup-0719-0726.html
* https://blog.talosintelligence.com/2019/09/threat-roundup-0913-0920.html
* https://blog.talosintelligence.com/2020/05/threat-roundup-0424-0501.html
* https://blog.talosintelligence.com/2022/03/threat-roundup-0225-0304.html
* https://blog.talosintelligence.com/2022/05/threat-roundup-0429-0506.html
* https://blog.talosintelligence.com/2022/08/threat-roundup-0819-0826.html
* https://blog.talosintelligence.com/threat-roundup-0127-0203/
* https://blog.talosintelligence.com/threat-roundup-0407-0414/
* https://blog.talosintelligence.com/threat-roundup-0428-0505/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
