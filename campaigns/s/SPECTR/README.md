# SPECTR - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _SPECTR_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with SPECTR:

* [US](https://vuldb.com/country/us)
* [CH](https://vuldb.com/country/ch)
* [RU](https://vuldb.com/country/ru)
* ...

There are 17 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with SPECTR or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Spectre](https://vuldb.com/actor/spectre) | High
2 | [Vermin](https://vuldb.com/actor/vermin) | High
3 | [Spectre Rat](https://vuldb.com/actor/spectre_rat) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of SPECTR.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [38.180.147.18](https://vuldb.com/ip/38.180.147.18) | - | [Spectre Rat](https://vuldb.com/actor/spectre_rat) | High
2 | [87.120.112.242](https://vuldb.com/ip/87.120.112.242) | - | [Spectre Rat](https://vuldb.com/actor/spectre_rat) | High
3 | [91.92.240.40](https://vuldb.com/ip/91.92.240.40) | - | [Spectre](https://vuldb.com/actor/spectre) | High
4 | [91.92.241.187](https://vuldb.com/ip/91.92.241.187) | - | [Spectre](https://vuldb.com/actor/spectre) | High
5 | [91.92.243.158](https://vuldb.com/ip/91.92.243.158) | - | [Spectre](https://vuldb.com/actor/spectre) | High
6 | ... | ... | ... | ...

There are 19 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within SPECTR. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-35, CWE-36, CWE-425 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-266, CWE-269, CWE-274, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during SPECTR. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `//proc/kcore` | Medium
2 | File | `/?explorer/index/zip` | High
3 | File | `/add-subadmin.php` | High
4 | File | `/add_new_invoice.php` | High
5 | File | `/add_user.php` | High
6 | File | `/admin/` | Low
7 | File | `/admin/?page=zone` | High
8 | File | `/admin/aboutus.php` | High
9 | File | `/admin/action/delete-vaccine.php` | High
10 | File | `/admin/actions/check-attendance.php` | High
11 | File | `/admin/add-table.php` | High
12 | File | `/admin/admin_running.php` | High
13 | File | `/Admin/akun_edit.php` | High
14 | File | `/admin/apply.php` | High
15 | File | `/admin/changeimage.php` | High
16 | File | `/Admin/changepassword.php` | High
17 | File | `/admin/completed-requests.php` | High
18 | File | `/admin/content/editor` | High
19 | File | `/admin/create-package.php` | High
20 | File | `/admin/delete_s6.php` | High
21 | File | `/admin/delete_user.php` | High
22 | File | `/admin/doAdminAction.php?act=addCate` | High
23 | File | `/admin/edit-art-product-detail.php?editid=2` | High
24 | File | `/admin/edit-brand.php` | High
25 | File | `/admin/edit-post.php` | High
26 | File | `/admin/edit-user.php` | High
27 | File | `/admin/edit_room.php` | High
28 | File | `/admin/includes/edit_post.php` | High
29 | File | `/admin/index.php?page=user-profile` | High
30 | File | `/admin/index2.html` | High
31 | File | `/admin/login.php` | High
32 | File | `/Admin/login.php` | High
33 | File | `/admin/mechanics/manage_mechanic.php` | High
34 | File | `/admin/modules/room/index.php` | High
35 | File | `/admin/profile.php` | High
36 | File | `/Admin/Proses_Edit_Akun.php` | High
37 | File | `/admin/robot.php` | High
38 | File | `/admin/search-invoices.php` | High
39 | File | `/admin/suppliers/view_details.php` | High
40 | File | `/admin/tags/save` | High
41 | File | `/admin/twitter.php` | High
42 | File | `/admin/user-bookings.php` | High
43 | File | `/admin/user/index.php?view=edit` | High
44 | File | `/admin/yesterday-reg-users.php` | High
45 | File | `/adminapi/system/file/openfile` | High
46 | File | `/administrator/addcategory.php` | High
47 | File | `/Administrator/PHP/AdminUpdateUser.php` | High
48 | File | `/ajax.php?action=save_payroll` | High
49 | File | `/ajax.php?Ajax=GetModal_Sensor_Graph` | High
50 | File | `/ajax/getBasicInfo.php` | High
51 | File | `/alphaware/summary.php` | High
52 | File | `/api/File/downloadFile` | High
53 | File | `/api/settings` | High
54 | File | `/api/sys/login` | High
55 | File | `/api/wizard/getCapability` | High
56 | File | `/api/wizard/setLanguage` | High
57 | File | `/app/api/controller/collect.php` | High
58 | File | `/app/api/v1/openvpn.py` | High
59 | File | `/app/controller/Api.php` | High
60 | File | `/app/index/controller/Common.php` | High
61 | File | `/app/register.php?action=reg` | High
62 | File | `/app/sys1.php` | High
63 | File | `/applications/core/modules/admin/editor/toolbar.php` | High
64 | File | `/Applications/Google\ Drive.app/Contents/MacOS` | High
65 | File | `/applications/nexus/modules/front/store/store.php` | High
66 | File | `/assetsGroupReport/assetsService.j%73p` | High
67 | File | `/auth.asp` | Medium
68 | File | `/backend/doc/his_doc_update-account.php` | High
69 | File | `/be/erpc.php` | Medium
70 | File | `/be/rpc.php` | Medium
71 | File | `/bin/httpd` | Medium
72 | File | `/bitrix/admin/ldap_server_edit.php` | High
73 | File | `/biurl_grou` | Medium
74 | File | `/boaform/formSysCmd` | High
75 | File | `/boafrm/formDMZ` | High
76 | File | `/boafrm/formTmultiAP` | High
77 | File | `/borrow.php` | Medium
78 | File | `/browse.php` | Medium
79 | File | `/cgi-bin-sdb/` | High
80 | File | `/cgi-bin/apkg_mgr.cgi` | High
81 | File | `/cgi-bin/cstecgi.cgi` | High
82 | File | `/cgi-bin/nas_sharing.cgi` | High
83 | File | `/cgi-bin/photocenter_mgr.cgi` | High
84 | File | `/cgi-bin/supervisor/CloudSetup.cgi` | High
85 | File | `/cgi-bin/system_mgr.cgi` | High
86 | File | `/cgi-bin/wlogin.cgi` | High
87 | ... | ... | ...

There are 767 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://cert.gov.ua/article/37815
* https://medium.com/walmartglobaltech/spectre-spc-v9-campaigns-and-upda
* https://threatfox.abuse.ch

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
