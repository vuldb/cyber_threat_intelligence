# Campaign 0 - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Campaign 0_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Campaign 0:

* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)

## Actors

These _actors_ are associated with Campaign 0 or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Kwampirs](https://vuldb.com/actor/kwampirs) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Campaign 0.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [5.13.139.105](https://vuldb.com/ip/5.13.139.105) | 5-13-139-105.residential.rdsnet.ro | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
2 | [5.59.65.104](https://vuldb.com/ip/5.59.65.104) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
3 | [5.108.69.57](https://vuldb.com/ip/5.108.69.57) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
4 | [6.70.116.102](https://vuldb.com/ip/6.70.116.102) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
5 | [6.119.67.75](https://vuldb.com/ip/6.119.67.75) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
6 | [8.47.71.43](https://vuldb.com/ip/8.47.71.43) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
7 | [10.33.44.94](https://vuldb.com/ip/10.33.44.94) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
8 | [10.118.75.18](https://vuldb.com/ip/10.118.75.18) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
9 | [10.143.48.52](https://vuldb.com/ip/10.143.48.52) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
10 | [12.40.29.71](https://vuldb.com/ip/12.40.29.71) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
11 | [13.65.24.145](https://vuldb.com/ip/13.65.24.145) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
12 | [14.47.117.104](https://vuldb.com/ip/14.47.117.104) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
13 | [16.9.79.28](https://vuldb.com/ip/16.9.79.28) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
14 | [16.29.27.126](https://vuldb.com/ip/16.29.27.126) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
15 | [16.95.70.136](https://vuldb.com/ip/16.95.70.136) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
16 | [16.127.81.67](https://vuldb.com/ip/16.127.81.67) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
17 | [16.127.136.51](https://vuldb.com/ip/16.127.136.51) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
18 | [19.140.51.9](https://vuldb.com/ip/19.140.51.9) | - | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
19 | [23.24.92.121](https://vuldb.com/ip/23.24.92.121) | 23-24-92-121-static.hfc.comcastbusiness.net | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
20 | [24.54.58.144](https://vuldb.com/ip/24.54.58.144) | 24-54-58-144.resi.cgocable.ca | [Kwampirs](https://vuldb.com/actor/kwampirs) | High
21 | ... | ... | ... | ...

There are 82 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Campaign 0. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Campaign 0. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?r=recruit/resume/edit&op=status` | High
2 | File | `/a/` | Low
3 | File | `/a/sys/user/save` | High
4 | File | `/abs.php` | Medium
5 | File | `/action.php` | Medium
6 | File | `/add-normal-ticket.php` | High
7 | File | `/addpro.php` | Medium
8 | File | `/add_drive.php` | High
9 | File | `/add_new_supplier.php` | High
10 | File | `/add_personal_details.php` | High
11 | File | `/add_user.php` | High
12 | File | `/admin#article/edit?id=2` | High
13 | File | `/admin.php?id=inbox` | High
14 | File | `/Admin/add-admin.php` | High
15 | File | `/admin/add-category.php` | High
16 | File | `/admin/add-services.php` | High
17 | File | `/admin/add-student.php` | High
18 | File | `/admin/addpackage.php` | High
19 | File | `/admin/addroom.php` | High
20 | File | `/admin/add_candidate_modal.php.` | High
21 | File | `/admin/admin_football.php` | High
22 | File | `/admin/admin_running.php` | High
23 | File | `/admin/allemployees.php` | High
24 | File | `/admin/archives_add.php` | High
25 | File | `/admin/article.php` | High
26 | File | `/admin/booking-search.php` | High
27 | File | `/admin/bwdates-report-result.php` | High
28 | File | `/admin/change-password.php` | High
29 | File | `/admin/combo.php` | High
30 | File | `/admin/comment/list` | High
31 | File | `/admin/contactus.php` | High
32 | File | `/admin/content/book` | High
33 | File | `/Admin/Controller/CustomController.class.php` | High
34 | File | `/Admin/createClass.php` | High
35 | File | `/admin/delete_judge.php` | High
36 | File | `/admin/delete_student.php` | High
37 | File | `/admin/edit-category-detail.php` | High
38 | File | `/admin/edit-user-profile.php` | High
39 | File | `/Admin/EditCity.php` | High
40 | File | `/admin/edit_class.php` | High
41 | File | `/admin/edit_customer.php` | High
42 | File | `/admin/edit_room.php` | High
43 | File | `/admin/educloud/videobind.html` | High
44 | File | `/admin/forgot-password.php` | High
45 | File | `/admin/goods/update` | High
46 | File | `/Admin/Http/Controllers/FileManagerController.php` | High
47 | File | `/admin/index.php` | High
48 | File | `/admin/index.php?r=banner%2Fbanner-create` | High
49 | File | `/admin/login` | Medium
50 | File | `/admin/login.php` | High
51 | File | `/admin/maintenance/manage_department.php` | High
52 | File | `/admin/manage-services.php` | High
53 | File | `/admin/member_save.php` | High
54 | File | `/admin/readenq.php` | High
55 | File | `/admin/registered-users.php` | High
56 | File | `/admin/save_student.php` | High
57 | File | `/admin/search-pass.php` | High
58 | File | `/admin/sms_setting.php` | High
59 | File | `/admin/student-registration.php` | High
60 | File | `/admin/subscriber-csv.php` | High
61 | File | `/admin/sys/admin.html` | High
62 | File | `/admin/twitter.php` | High
63 | File | `/admin/update_room.php` | High
64 | File | `/admin/update_s8.php` | High
65 | File | `/Admin/User.php` | High
66 | File | `/admin/user.php` | High
67 | File | `/admin/userdelete.php` | High
68 | File | `/admin/userlist.php` | High
69 | File | `/admin/view-enquiry.php` | High
70 | File | `/admin/view_unit.php` | High
71 | File | `/admin/voters_delete.php` | High
72 | File | `/Administrator/PHP/AdminDeleteCategory.php` | High
73 | File | `/adplanet/PlanetUser` | High
74 | File | `/adposition/queryAll` | High
75 | File | `/agent/profile/edit` | High
76 | File | `/ajax.php?action=delete_category` | High
77 | File | `/ajax.php?action=delete_product` | High
78 | File | `/ajax.php?action=delete_receiving` | High
79 | File | `/ajax.php?action=delete_user` | High
80 | File | `/ajax.php?action=save_company` | High
81 | File | `/ajax.php?action=save_plan` | High
82 | File | `/ajax/action.php` | High
83 | File | `/api/admin/system/store/order/list` | High
84 | File | `/api/backend/ext/import-data/import-channel` | High
85 | File | `/api/code/upload` | High
86 | File | `/api/easyquery/models/nwind/fetch` | High
87 | File | `/api/front/search/books` | High
88 | File | `/api/login/auth` | High
89 | File | `/api/system/user/getAvatar` | High
90 | File | `/Api/TinyMce/UploadAjax.ashx` | High
91 | File | `/api/users/updateEmail/` | High
92 | File | `/api/v2/open/rowsInfo` | High
93 | File | `/api/v2/open/tablesInfo` | High
94 | File | `/app-api/v1/orders/` | High
95 | File | `/app/admin/controller/Images.php` | High
96 | File | `/app/api/v1/openvpn.py` | High
97 | File | `/app/Http/Controllers/ImageController.php` | High
98 | File | `/app/sys/article/optimize` | High
99 | File | `/application/pay/controller/Index.php` | High
100 | File | `/applyleave.php` | High
101 | File | `/authentication.cgi` | High
102 | File | `/backend/admin/his_admin_register_patient.php` | High
103 | File | `/bank/statements.php` | High
104 | File | `/base/safe_setting/` | High
105 | File | `/billing/test_accesscodelogin.php` | High
106 | File | `/bin/httpd` | Medium
107 | File | `/bmp-account-detail/` | High
108 | File | `/boaform/formPing` | High
109 | File | `/boafrm/formDefRoute` | High
110 | File | `/boafrm/formFilter` | High
111 | File | `/boafrm/formParentControl` | High
112 | File | `/boafrm/formSetLg` | High
113 | ... | ... | ...

There are 997 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://blog.reversinglabs.com/hubfs/Blog/IOC%20list/Campaign_0_IOC.txt

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
