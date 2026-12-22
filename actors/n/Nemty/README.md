# Nemty - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Nemty](https://vuldb.com/actor/nemty). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/nemty](https://vuldb.com/actor/nemty)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Nemty:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [KR](https://vuldb.com/country/kr)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Nemty.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [3.234.181.234](https://vuldb.com/ip/3.234.181.234) | ec2-3-234-181-234.compute-1.amazonaws.com | - | Medium
2 | [6.43.51.17](https://vuldb.com/ip/6.43.51.17) | - | - | High
3 | [13.107.42.12](https://vuldb.com/ip/13.107.42.12) | 1drv.ms | - | High
4 | [23.20.239.12](https://vuldb.com/ip/23.20.239.12) | ec2-23-20-239-12.compute-1.amazonaws.com | - | Medium
5 | [23.21.50.37](https://vuldb.com/ip/23.21.50.37) | ec2-23-21-50-37.compute-1.amazonaws.com | - | Medium
6 | [31.220.121.73](https://vuldb.com/ip/31.220.121.73) | - | - | High
7 | ... | ... | ... | ...

There are 22 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Nemty_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-29 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-269, CWE-270, CWE-284 | Execution with Unnecessary Privileges | High
6 | T1078.001 | CWE-259 | Use of Hard-coded Password | High
7 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Nemty. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/.well-known/oauth-authorization-server` | High
3 | File | `/Actions.php?a=login` | High
4 | File | `/add-company.php` | High
5 | File | `/addcat.php` | Medium
6 | File | `/admin` | Low
7 | File | `/admin-api/mp/material/upload-permanent` | High
8 | File | `/admin-cp/media` | High
9 | File | `/admin.php` | Medium
10 | File | `/admin.php?&m=Public&a=login` | High
11 | File | `/admin.php?id=inbox` | High
12 | File | `/admin/?page=product/manage_product&id=2` | High
13 | File | `/admin/?page=sales/view_sale` | High
14 | File | `/admin/aboutus.php` | High
15 | File | `/admin/add-art-medium.php` | High
16 | File | `/admin/add-team.php` | High
17 | File | `/admin/add_product.php` | High
18 | File | `/admin/admin-profile.php` | High
19 | File | `/admin/admin_action.php` | High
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
31 | File | `/admin/departments/view_department.php` | High
32 | File | `/admin/edit-brand.php` | High
33 | File | `/admin/edituser.php` | High
34 | File | `/admin/home.php` | High
35 | File | `/admin/index.php` | High
36 | File | `/admin/index.php?act=reset_admin_psw` | High
37 | File | `/admin/login.php` | High
38 | File | `/admin/manage-animals.php` | High
39 | File | `/admin/menu_save.php` | High
40 | File | `/admin/modules/class/index.php?view=view` | High
41 | File | `/admin/operations/booking.php` | High
42 | File | `/admin/return_add.php` | High
43 | File | `/admin/robot/approval/list` | High
44 | File | `/admin/search.php` | High
45 | File | `/admin/sys/user/list` | High
46 | File | `/admin/template/update` | High
47 | File | `/admin/theme/Upload.html` | High
48 | File | `/admin/update-user.php` | High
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
61 | File | `/api/blocks/{block_id}/execute` | High
62 | File | `/api/code/upload` | High
63 | File | `/api/es/admin/v3/security/user/1` | High
64 | File | `/api/file/upload` | High
65 | File | `/Api/FileUploadApi.ashx` | High
66 | File | `/api/open/forms/` | High
67 | File | `/api/Security/` | High
68 | File | `/api/system/dept/tree?sort=parentId%2Casc&sort=sort%2Casc` | High
69 | File | `/api/users/{id}/preferences` | High
70 | File | `/api/v1/getbaseconfig` | High
71 | File | `/api/v1/text-to-speech/generate` | High
72 | File | `/api/v2/open/rowsInfo` | High
73 | File | `/api/wechat/app_auth` | High
74 | File | `/app/ajax/search_sales_report.php` | High
75 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
76 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
77 | File | `/approve_lawyer.php` | High
78 | File | `/author_posts.php` | High
79 | File | `/b2b-supermarket/shopping-cart` | High
80 | File | `/bank/show.php` | High
81 | File | `/bidnow.php` | Medium
82 | File | `/bilal final/edit_stud.php` | High
83 | File | `/bin/httpd` | Medium
84 | File | `/Blood/A-.php` | High
85 | File | `/boafrm/formDdns` | High
86 | File | `/boafrm/formMapDel` | High
87 | File | `/boafrm/formPortFw` | High
88 | File | `/boafrm/formStaticDHCP` | High
89 | File | `/boafrm/formSysLog` | High
90 | File | `/boafrm/formWsc` | High
91 | File | `/book_car.php` | High
92 | File | `/branch_viewmore.php` | High
93 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
94 | File | `/C6/JHSoft.Web.PlanSummarize/PlanGiveOut.aspx` | High
95 | ... | ... | ...

There are 844 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/2020/03/threat-roundup-0228-0306.html
* https://s.tencent.com/research/report/793
* https://www.fortinet.com/blog/threat-research/nemty-ransomware-early-stage-threat.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
