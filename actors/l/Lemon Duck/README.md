# Lemon Duck - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Lemon Duck](https://vuldb.com/actor/lemon_duck). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/lemon_duck](https://vuldb.com/actor/lemon_duck)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Lemon Duck:

* [VN](https://vuldb.com/country/vn)
* [CN](https://vuldb.com/country/cn)
* [SA](https://vuldb.com/country/sa)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Lemon Duck.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [1.202.15.246](https://vuldb.com/ip/1.202.15.246) | 246.15.202.1.static.bjtelecom.net | - | High
2 | [27.195.157.70](https://vuldb.com/ip/27.195.157.70) | - | - | High
3 | [36.48.94.254](https://vuldb.com/ip/36.48.94.254) | - | - | High
4 | [36.110.1.222](https://vuldb.com/ip/36.110.1.222) | 222.1.110.36.static.bjtelecom.net | - | High
5 | [40.68.42.171](https://vuldb.com/ip/40.68.42.171) | - | - | High
6 | [42.7.4.88](https://vuldb.com/ip/42.7.4.88) | - | - | High
7 | [42.7.31.243](https://vuldb.com/ip/42.7.31.243) | - | - | High
8 | [42.176.133.183](https://vuldb.com/ip/42.176.133.183) | - | - | High
9 | [49.71.208.124](https://vuldb.com/ip/49.71.208.124) | - | - | High
10 | [49.147.72.67](https://vuldb.com/ip/49.147.72.67) | dsl.49.148.72.67.pldt.net | - | High
11 | [51.36.170.221](https://vuldb.com/ip/51.36.170.221) | - | - | High
12 | [58.56.135.198](https://vuldb.com/ip/58.56.135.198) | - | - | High
13 | [58.62.125.245](https://vuldb.com/ip/58.62.125.245) | - | - | High
14 | [58.221.24.178](https://vuldb.com/ip/58.221.24.178) | - | - | High
15 | [58.251.2.115](https://vuldb.com/ip/58.251.2.115) | reverse.gdsz.cncnet.net | - | High
16 | [59.111.181.116](https://vuldb.com/ip/59.111.181.116) | - | - | High
17 | [59.175.154.97](https://vuldb.com/ip/59.175.154.97) | - | - | High
18 | [60.10.56.169](https://vuldb.com/ip/60.10.56.169) | hebei.10.60.in-addr.arpa | - | High
19 | [60.10.134.93](https://vuldb.com/ip/60.10.134.93) | hebei.10.60.in-addr.arpa | - | High
20 | [60.19.236.50](https://vuldb.com/ip/60.19.236.50) | - | - | High
21 | ... | ... | ... | ...

There are 78 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Lemon Duck_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-41 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 23 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Lemon Duck. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `.authlie` | Medium
3 | File | `/action.php` | Medium
4 | File | `/add-book.php` | High
5 | File | `/addelidetails.php` | High
6 | File | `/admin.php` | Medium
7 | File | `/admin/` | Low
8 | File | `/admin/about-us.php` | High
9 | File | `/admin/add-art-medium.php` | High
10 | File | `/admin/add_staff.php` | High
11 | File | `/admin/all-appointment.php` | High
12 | File | `/admin/app/service_crud.php` | High
13 | File | `/admin/booking-search.php` | High
14 | File | `/admin/booktime.php` | High
15 | File | `/admin/bwdates-report-details.php` | High
16 | File | `/admin/bwdates-reports-details.php` | High
17 | File | `/admin/candidates.php` | High
18 | File | `/admin/category_save.php` | High
19 | File | `/admin/check_availability.php` | High
20 | File | `/admin/cms/category/addtitle` | High
21 | File | `/admin/comment/list` | High
22 | File | `/admin/controller/delete_group_student.php` | High
23 | File | `/admin/customermanagementframework/customers/list` | High
24 | File | `/admin/deleteroom.php` | High
25 | File | `/admin/del_category.php` | High
26 | File | `/admin/display-teacher.php` | High
27 | File | `/admin/edit-team.php` | High
28 | File | `/admin/equipment-entry.php` | High
29 | File | `/admin/forgot-password.php` | High
30 | File | `/admin/index.php` | High
31 | File | `/admin/indexConfigs/save` | High
32 | File | `/admin/list_localuser.php` | High
33 | File | `/admin/login` | Medium
34 | File | `/admin/login.php` | High
35 | File | `/Admin/login.php` | High
36 | File | `/admin/manage-normal-ticket.php` | High
37 | File | `/admin/manage-scdetails.php` | High
38 | File | `/admin/manage_movie.php` | High
39 | File | `/admin/mensproductdeletequery.php` | High
40 | File | `/admin/network/diag_iperf` | High
41 | File | `/admin/product/manage.php` | High
42 | File | `/admin/sales/manage_sale.php` | High
43 | File | `/admin/search_staff_to_assign_pc.php` | High
44 | File | `/admin/sensitive_word/list` | High
45 | File | `/admin/services/view_service.php` | High
46 | File | `/admin/singlelogin.php?submit=1` | High
47 | File | `/admin/siteconfig.php` | High
48 | File | `/admin/sou.php` | High
49 | File | `/admin/student-registration.php` | High
50 | File | `/admin/subcategory.php` | High
51 | File | `/admin/topic/list` | High
52 | File | `/admin/user.php` | High
53 | File | `/adminpanel/admin/query/addCourseExe.php` | High
54 | File | `/adminpanel/admin/query/loginExe.php` | High
55 | File | `/ajax-api.php` | High
56 | File | `/ajax.php?action=load_answered` | High
57 | File | `/api/backend/ext/import-data/import-channel` | High
58 | File | `/api/code/upload` | High
59 | File | `/api/events/in` | High
60 | File | `/api/users_handler.php` | High
61 | File | `/api/v1/login` | High
62 | File | `/api/v2/maps` | Medium
63 | File | `/app-api/v1/orders/` | High
64 | File | `/app/controller/share.class.php` | High
65 | File | `/app/login` | Medium
66 | File | `/app/server.js` | High
67 | File | `/App/Tpl/Admin/Default/Log/index.html` | High
68 | File | `/application/index/controller/Icon.php` | High
69 | File | `/apps/meteor/app/irc/server/servers/RFC2813/parseMessage.js` | High
70 | File | `/attendance-php/Admin/createClass.php?action=edit` | High
71 | File | `/auth/delete_project/` | High
72 | File | `/auth/login` | Medium
73 | File | `/authentication.cgi` | High
74 | File | `/bank/mnotice.php` | High
75 | File | `/bin/httpd` | Medium
76 | File | `/bin/main` | Medium
77 | File | `/Blood/A+.php` | High
78 | File | `/boafrm/formFilter` | High
79 | File | `/boafrm/formNtp` | High
80 | File | `/boafrm/formParentControl` | High
81 | File | `/boafrm/formReflashClientTbl` | High
82 | File | `/boafrm/formWlSiteSurvey` | High
83 | File | `/callrec/audio.jsp` | High
84 | File | `/callrec/userAddAction.do` | High
85 | File | `/category.php` | High
86 | File | `/CDGServer3/workflowE/useractivate/updateorg.jsp` | High
87 | File | `/cgi-bin/cstecgi.cgi` | High
88 | File | `/cgi-bin/hd_config.cgi` | High
89 | File | `/cgi-bin/luci/admin/network/wireless/config/` | High
90 | File | `/cgi-bin/network_mgr.cgi` | High
91 | File | `/cgi-bin/photocenter_mgr.cgi` | High
92 | File | `/cgi-bin/s3.cgi` | High
93 | File | `/cgi-bin/widget_api.cgi` | High
94 | File | `/cgi-bin/wireless.cgi` | High
95 | File | `/check_availability.php` | High
96 | File | `/classes/Login.php` | High
97 | File | `/classes/Users.php` | High
98 | File | `/classes/Users.php?f=save` | High
99 | ... | ... | ...

There are 880 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/2020/10/lemon-duck-brings-cryptocurrency-miners.html
* https://github.com/guardicore/labs_campaigns/tree/master/Lemon_Duck

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
