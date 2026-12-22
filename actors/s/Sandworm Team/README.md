# Sandworm Team - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Sandworm Team](https://vuldb.com/actor/sandworm_team). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/sandworm_team](https://vuldb.com/actor/sandworm_team)

## Campaigns

The following _campaigns_ are known and can be associated with Sandworm Team:

* BlackEnergy
* Ukraine

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Sandworm Team:

* [MY](https://vuldb.com/country/my)
* [LA](https://vuldb.com/country/la)
* [US](https://vuldb.com/country/us)
* ...

There are 14 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Sandworm Team.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.9.32.230](https://vuldb.com/ip/5.9.32.230) | static.230.32.9.5.clients.your-server.de | BlackEnergy | High
2 | [5.61.38.31](https://vuldb.com/ip/5.61.38.31) | - | BlackEnergy | High
3 | [5.79.80.166](https://vuldb.com/ip/5.79.80.166) | - | BlackEnergy | High
4 | [5.133.8.46](https://vuldb.com/ip/5.133.8.46) | d8046.artnet.gda.pl | - | High
5 | [5.149.254.114](https://vuldb.com/ip/5.149.254.114) | mail1.auditoriavanzada.info | BlackEnergy | High
6 | [5.255.87.39](https://vuldb.com/ip/5.255.87.39) | - | BlackEnergy | High
7 | [31.210.111.154](https://vuldb.com/ip/31.210.111.154) | . | BlackEnergy | High
8 | [37.220.34.56](https://vuldb.com/ip/37.220.34.56) | - | BlackEnergy | High
9 | [45.56.93.83](https://vuldb.com/ip/45.56.93.83) | li895-83.members.linode.com | Ukraine | High
10 | ... | ... | ... | ...

There are 34 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Sandworm Team_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-35, CWE-37, CWE-41 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Sandworm Team. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/.well-known/oauth-authorization-server` | High
2 | File | `/370project/process/eprocess.php` | High
3 | File | `/?page=user` | Medium
4 | File | `/action.php` | Medium
5 | File | `/add-new-officer.php` | High
6 | File | `/add-office.php` | High
7 | File | `/addCandidate.php` | High
8 | File | `/addmem.php` | Medium
9 | File | `/addProduct.php` | High
10 | File | `/addrecord.php` | High
11 | File | `/add_librarian.php` | High
12 | File | `/add_member.php` | High
13 | File | `/add_query_reserve.php` | High
14 | File | `/add_to_cart` | Medium
15 | File | `/admin.php` | Medium
16 | File | `/admin.php?id=inbox` | High
17 | File | `/admin/` | Low
18 | File | `/admin/?page=city` | High
19 | File | `/admin/?page=establishment` | High
20 | File | `/admin/?page=people` | High
21 | File | `/admin/?page=state` | High
22 | File | `/admin/?page=system_info` | High
23 | File | `/admin/?page=user` | High
24 | File | `/admin/?page=zone` | High
25 | File | `/admin/add-module.php` | High
26 | File | `/Admin/additems.php` | High
27 | File | `/admin/add_account.php` | High
28 | File | `/admin/add_admin.php` | High
29 | File | `/admin/add_area.php` | High
30 | File | `/admin/add_category.php` | High
31 | File | `/admin/add_distributor.php` | High
32 | File | `/admin/add_payroll.php` | High
33 | File | `/admin/add_product.php` | High
34 | File | `/admin/add_retailer.php` | High
35 | File | `/admin/add_unit.php` | High
36 | File | `/admin/admin_feature.php` | High
37 | File | `/admin/admin_football.php` | High
38 | File | `/admin/admin_index.php` | High
39 | File | `/admin/admin_product.ph` | High
40 | File | `/admin/admin_running.php` | High
41 | File | `/admin/app/login_crud.php` | High
42 | File | `/admin/archives_add.php` | High
43 | File | `/admin/articles/add` | High
44 | File | `/admin/blog/comment/create` | High
45 | File | `/admin/bwdates-reports-details.php` | High
46 | File | `/Admin/changepassword.php` | High
47 | File | `/admin/checklogin.php` | High
48 | File | `/admin/cms/category/addtitle` | High
49 | File | `/admin/cms/material/add` | High
50 | File | `/Admin/Controller/CustomController.class.php` | High
51 | File | `/admin/customer-list.php` | High
52 | File | `/admin/deletemanager.php` | High
53 | File | `/admin/deletemanagerclinic.php` | High
54 | File | `/admin/Delete_product.php` | High
55 | File | `/admin/delete_student.php` | High
56 | File | `/admin/delete_user.php` | High
57 | File | `/admin/edit-guard-detail.php` | High
58 | File | `/admin/editsite.php` | High
59 | File | `/admin/edit_account.php` | High
60 | File | `/admin/edit_admin_query.php` | High
61 | File | `/admin/file_manager/export` | High
62 | File | `/admin/freelist_main.php` | High
63 | File | `/admin/index.php` | High
64 | File | `/admin/index.php/advtext/add` | High
65 | File | `/admin/index.php/datafile/delfile` | High
66 | File | `/admin/index.php/datafile/download` | High
67 | File | `/admin/index2.html` | High
68 | File | `/admin/invoiceprint.php` | High
69 | File | `/admin/login.php` | High
70 | File | `/admin/login_query.php` | High
71 | File | `/admin/manage-users.php` | High
72 | File | `/admin/newsletter1.php` | High
73 | File | `/admin/newsletterdel.php` | High
74 | File | `/admin/products/index.php?view=add` | High
75 | File | `/admin/products/index.php?view=edit` | High
76 | File | `/admin/quesadd.php` | High
77 | File | `/admin/receipt.php` | High
78 | File | `/admin/reservation.php` | High
79 | File | `/admin/reset-password.php` | High
80 | File | `/admin/roombook.php` | High
81 | File | `/admin/roomdel.php` | High
82 | File | `/admin/save_student.php` | High
83 | File | `/admin/save_user.php` | High
84 | File | `/admin/search-invoices.php` | High
85 | File | `/admin/search.php` | High
86 | File | `/admin/search1.php` | High
87 | File | `/admin/siteconfig.php` | High
88 | File | `/admin/spec_add.php` | High
89 | File | `/admin/stateadd.php` | High
90 | File | `/admin/templets_one_edit.php` | High
91 | File | `/admin/update-progress.php` | High
92 | File | `/admin/update_student.php` | High
93 | File | `/admin/update_user.php` | High
94 | File | `/admin/user-bookings.php` | High
95 | File | `/admin/user/index.php?view=edit` | High
96 | File | `/admin/useragentdelete.php` | High
97 | File | `/admin/userbuilderdelete.php` | High
98 | File | `/admin/userdelete.php` | High
99 | File | `/admin/usersetting.php` | High
100 | File | `/admin/usersettingdel.php` | High
101 | File | `/admin/view-appointment.php` | High
102 | File | `/admin/view-member-report.php` | High
103 | File | `/admin/view-progress-report.php` | High
104 | File | `/admin/view_products.php` | High
105 | ... | ... | ...

There are 930 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.google/threat-analysis-group/ukraine-remains-russias-biggest-cyber-focus-in-2023/
* https://ddanchev.blogspot.com/2022/06/exclusive-exposing-grus-unit-74455.html
* https://media.defense.gov/2020/May/28/2002306626/-1/-1/0/CSA%20Sandworm%20Actors%20Exploiting%20Vulnerability%20in%20Exim%20Transfer%20Agent%2020200528.pdf
* https://otx.alienvault.com/pulse/62552abdd7e44d9aba08636d
* https://www.threatminer.org/report.php?q=BlackEnergy2_Plugins_Router.pdf&y=2014
* https://www.welivesecurity.com/2016/01/03/blackenergy-sshbeardoor-details-2015-attacks-ukrainian-news-media-electric-industry/
* https://www.welivesecurity.com/2016/12/13/rise-telebots-analyzing-disruptive-killdisk-attacks/
* https://www.welivesecurity.com/2017/06/30/telebots-back-supply-chain-attacks-against-ukraine/
* https://www.welivesecurity.com/2018/10/11/new-telebots-backdoor-linking-industroyer-notpetya/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
