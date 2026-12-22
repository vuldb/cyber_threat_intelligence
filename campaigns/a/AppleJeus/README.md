# AppleJeus - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _AppleJeus_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with AppleJeus:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [UA](https://vuldb.com/country/ua)
* ...

There are 1 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with AppleJeus or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Applejeus](https://vuldb.com/actor/applejeus) | High
2 | [AppleJeus](https://vuldb.com/actor/applejeus) | High
3 | [DPRK](https://vuldb.com/actor/dprk) | High
4 | ... | ...

There are 1 more actor items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of AppleJeus.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [23.254.217.53](https://vuldb.com/ip/23.254.217.53) | client-23-254-217-53.hostwindsdns.com | [Applejeus](https://vuldb.com/actor/applejeus) | High
2 | [45.33.2.79](https://vuldb.com/ip/45.33.2.79) | li956-79.members.linode.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
3 | [45.33.23.183](https://vuldb.com/ip/45.33.23.183) | li977-183.members.linode.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
4 | [45.56.79.23](https://vuldb.com/ip/45.56.79.23) | li929-23.members.linode.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
5 | [45.79.19.196](https://vuldb.com/ip/45.79.19.196) | li1118-196.members.linode.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
6 | [45.199.63.220](https://vuldb.com/ip/45.199.63.220) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
7 | [80.82.64.91](https://vuldb.com/ip/80.82.64.91) | - | [AppleJeus](https://vuldb.com/actor/applejeus) | High
8 | ... | ... | ... | ...

There are 29 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within AppleJeus. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-29, CWE-35 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-269, CWE-270, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 24 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during AppleJeus. This data is unique as it uses our predictive model for actor profiling.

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
23 | File | `/admin/applicants/index.php` | High
24 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/complex_header_2.php` | High
25 | File | `/admin/attachment/download` | High
26 | File | `/admin/booking-bwdates-reports-details.php` | High
27 | File | `/admin/booking-search.php` | High
28 | File | `/admin/bwdates-report-details.php` | High
29 | File | `/admin/category/index.php` | High
30 | File | `/Admin/changepassword.php` | High
31 | File | `/admin/checkout_query.php` | High
32 | File | `/admin/check_availability.php` | High
33 | File | `/admin/create_product.php` | High
34 | File | `/admin/edit-brand.php` | High
35 | File | `/admin/edituser.php` | High
36 | File | `/admin/foreigner-search.php` | High
37 | File | `/admin/index.php` | High
38 | File | `/admin/login.php` | High
39 | File | `/admin/manage-animals.php` | High
40 | File | `/admin/menu_save.php` | High
41 | File | `/admin/modules/class/index.php?view=view` | High
42 | File | `/admin/operations/booking.php` | High
43 | File | `/admin/return_add.php` | High
44 | File | `/admin/robot/approval/list` | High
45 | File | `/admin/search.php` | High
46 | File | `/admin/show.php` | High
47 | File | `/admin/sys/user/list` | High
48 | File | `/admin/template/update` | High
49 | File | `/admin/theme/Upload.html` | High
50 | File | `/admin/update_room.php` | High
51 | File | `/admin/update_s1.php` | High
52 | File | `/admin/view-incomingvehicle-detail.php` | High
53 | File | `/Administrator/PHP/AdminViewSongs.php` | High
54 | File | `/adminPage/conf/saveCmd` | High
55 | File | `/AFLplusplus/tsMuxer_prev/tsMuxer/hevc.cpp` | High
56 | File | `/ajax.php` | Medium
57 | File | `/ajax.php?action=read_msg` | High
58 | File | `/ajax.php?action=save_position` | High
59 | File | `/Android/data/com.myairtelapp/files/` | High
60 | File | `/apartment-visitor/edit-apartment.php` | High
61 | File | `/api/backend/v1/user/create` | High
62 | File | `/api/blade-user/export-user` | High
63 | File | `/api/blocks/{block_id}/execute` | High
64 | File | `/api/code/upload` | High
65 | File | `/api/es/admin/v3/security/user/1` | High
66 | File | `/api/file/upload` | High
67 | File | `/Api/FileUploadApi.ashx` | High
68 | File | `/api/info/long_task` | High
69 | File | `/api/open/forms/` | High
70 | File | `/api/Security/` | High
71 | File | `/api/system/dept/tree?sort=parentId%2Casc&sort=sort%2Casc` | High
72 | File | `/api/v1/getbaseconfig` | High
73 | File | `/api/v2/open/rowsInfo` | High
74 | File | `/api/wechat/app_auth` | High
75 | File | `/app/ajax/search_sales_report.php` | High
76 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
77 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
78 | File | `/approve_lawyer.php` | High
79 | File | `/author_posts.php` | High
80 | File | `/b2b-supermarket/shopping-cart` | High
81 | File | `/bank/show.php` | High
82 | File | `/bidnow.php` | Medium
83 | File | `/bilal final/edit_stud.php` | High
84 | File | `/Blood/A-.php` | High
85 | File | `/boa/formWSC` | Medium
86 | File | `/boafrm/formDdns` | High
87 | File | `/boafrm/formLtefotaUpgradeFibocom` | High
88 | File | `/boafrm/formMapDel` | High
89 | File | `/boafrm/formPortFw` | High
90 | File | `/boafrm/formStaticDHCP` | High
91 | File | `/boafrm/formSysLog` | High
92 | File | `/boafrm/formWsc` | High
93 | File | `/book_car.php` | High
94 | File | `/branch_viewmore.php` | High
95 | File | `/C6/JHSoft.Web.AcceptAip/AcceptShow.aspx/` | High
96 | File | `/c6/Jhsoft.Web.message/ToolBar/DelTemp.aspx` | High
97 | File | `/C6/JHSoft.Web.PlanSummarize/PlanGiveOut.aspx` | High
98 | File | `/card_activation.sql` | High
99 | File | `/catalog/compare` | High
100 | File | `/catcompany.php` | High
101 | File | `/cgi-bin/adm.cgi` | High
102 | File | `/cgi-bin/cstecgi.cgi` | High
103 | ... | ... | ...

There are 907 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://securelist.com/operation-applejeus-sequel/95596/
* https://us-cert.cisa.gov/ncas/alerts/aa21-048a
* https://us-cert.cisa.gov/ncas/analysis-reports/ar21-048c
* https://www.cyber45.com

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
