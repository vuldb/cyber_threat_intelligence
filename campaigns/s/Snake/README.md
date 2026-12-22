# Snake - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Snake_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Snake:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [CH](https://vuldb.com/country/ch)
* ...

There are 3 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Snake or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Snake](https://vuldb.com/actor/snake) | High
2 | [Snake Keylogger](https://vuldb.com/actor/snake_keylogger) | High
3 | [Unknown](https://vuldb.com/actor/unknown) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Snake.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [1.254.1.255](https://vuldb.com/ip/1.254.1.255) | - | [Snake](https://vuldb.com/actor/snake) | High
2 | [3.29.17.1](https://vuldb.com/ip/3.29.17.1) | ec2-3-29-17-1.me-central-1.compute.amazonaws.com | [Snake](https://vuldb.com/actor/snake) | Medium
3 | [8.0.1.0](https://vuldb.com/ip/8.0.1.0) | - | [Snake](https://vuldb.com/actor/snake) | High
4 | [31.170.161.136](https://vuldb.com/ip/31.170.161.136) | cpl02.main-hosting.eu | [Snake](https://vuldb.com/actor/snake) | High
5 | [31.170.164.249](https://vuldb.com/ip/31.170.164.249) | ns4.hostinger.com | [Snake](https://vuldb.com/actor/snake) | High
6 | [34.122.197.93](https://vuldb.com/ip/34.122.197.93) | 93.197.122.34.bc.googleusercontent.com | [Snake](https://vuldb.com/actor/snake) | Medium
7 | [37.75.10.148](https://vuldb.com/ip/37.75.10.148) | mail.datamerkezi.com | [Snake](https://vuldb.com/actor/snake) | High
8 | [37.247.114.48](https://vuldb.com/ip/37.247.114.48) | binon3.binon.com.tr | [Snake](https://vuldb.com/actor/snake) | High
9 | [46.175.148.48](https://vuldb.com/ip/46.175.148.48) | mail1.franchlegal.ru | [Snake](https://vuldb.com/actor/snake) | High
10 | ... | ... | ... | ...

There are 38 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Snake. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Snake. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/skills/design-system/scripts/generate-slide.py` | High
2 | File | `/%61dmin/api/logs` | High
3 | File | `/3/ucenter_api/code/register_nodb.php` | High
4 | File | `/academic-calendar` | High
5 | File | `/Account/Login` | High
6 | File | `/accounts/mr-save` | High
7 | File | `/activation.php` | High
8 | File | `/addprojectrent.php` | High
9 | File | `/admin-profile.php` | High
10 | File | `/admin.php/update/getFile.html` | High
11 | File | `/admin/` | Low
12 | File | `/admin/?page=patients/view_patient` | High
13 | File | `/admin/?page=products/view_product` | High
14 | File | `/admin/?page=reminders/view_reminder` | High
15 | File | `/admin/?page=room_types` | High
16 | File | `/admin/aboutus.php` | High
17 | File | `/admin/add-services.php` | High
18 | File | `/admin/add_leave.php` | High
19 | File | `/admin/add_sub_topic.php` | High
20 | File | `/admin/ajax.php?action=get_cart_count` | High
21 | File | `/admin/ajax.php?action=save_category` | High
22 | File | `/admin/ajax.php?action=save_menu` | High
23 | File | `/admin/ajax.php?action=set_appointment` | High
24 | File | `/admin/assign_save.php` | High
25 | File | `/admin/block_status.php` | High
26 | File | `/admin/budget/manage_budget.php` | High
27 | File | `/admin/campsdetails.php` | High
28 | File | `/admin/case-status` | High
29 | File | `/admin/changeimage.php` | High
30 | File | `/admin/chatroom.php` | High
31 | File | `/admin/checklogin.php` | High
32 | File | `/admin/company/index.php` | High
33 | File | `/admin/configuration/cache-management/execute` | High
34 | File | `/admin/del_service.php` | High
35 | File | `/admin/edit-directory.php` | High
36 | File | `/admin/edit_category.php` | High
37 | File | `/admin/edit_exercises.php` | High
38 | File | `/admin/edit_subject.php` | High
39 | File | `/admin/educloud/videobind.html` | High
40 | File | `/admin/fetch_product_details.php` | High
41 | File | `/admin/file/delete.do` | High
42 | File | `/admin/foreigner-search.php` | High
43 | File | `/admin/index.php` | High
44 | File | `/admin/index.php?page=manage_lot` | High
45 | File | `/admin/index.php?r=friendly-link%2Fupdate` | High
46 | File | `/admin/jobs-admins/delete-jobs.php` | High
47 | File | `/admin/login.php` | High
48 | File | `/Admin/login.php` | High
49 | File | `/admin/manage-students.php` | High
50 | File | `/admin/massage.php` | High
51 | File | `/admin/message.php` | High
52 | File | `/admin/modal_add_course1.php` | High
53 | File | `/admin/modules/student/index.php?view=view` | High
54 | File | `/admin/mod_amenities/controller.php?action=add` | High
55 | File | `/admin/mod_amenities/controller.php?action=edit` | High
56 | File | `/admin/mod_room/controller.php?action=add` | High
57 | File | `/admin/mod_users/controller.php?action=edit` | High
58 | File | `/admin/network/diag_traceroute6` | High
59 | File | `/admin/profile.php` | High
60 | File | `/admin/rooms.php` | High
61 | File | `/admin/sales-reports-detail.php` | High
62 | File | `/admin/sales/view_details.php` | High
63 | File | `/admin/search_staff_for_deletion.php` | High
64 | File | `/admin/service_requests/manage_inventory.php` | High
65 | File | `/admin/settings/users/edit/` | High
66 | File | `/admin/sou.php` | High
67 | File | `/admin/template/update` | High
68 | File | `/admin/update_room.php` | High
69 | File | `/admin/user/manage_user.php` | High
70 | File | `/admin/view-foreigner-ticket.php` | High
71 | File | `/admin/view_order.php` | High
72 | File | `/adminapi/system/crontab/save` | High
73 | File | `/Administrator/PHP/AdminEditAlbum.php` | High
74 | File | `/airag/app/debug` | High
75 | File | `/ajax.php` | Medium
76 | File | `/ajax.php?action=delete_category` | High
77 | File | `/ajax.php?action=delete_expired` | High
78 | File | `/ajax.php?action=login` | High
79 | File | `/ajax.php?action=save_receiving` | High
80 | File | `/ajax.php?action=save_type` | High
81 | File | `/ajax.php?action=save_user` | High
82 | File | `/ajax/loadShopInfo.php` | High
83 | File | `/ample/app/ajax/member_data.php` | High
84 | File | `/apartment-visitor/report.php` | High
85 | File | `/apartment-visitor/search-result.php` | High
86 | File | `/api.php` | Medium
87 | File | `/api/articles` | High
88 | File | `/api/data.php` | High
89 | File | `/api/environments/` | High
90 | File | `/api/esps` | Medium
91 | File | `/api/health` | Medium
92 | File | `/api/system/file/upload` | High
93 | File | `/api/users` | Medium
94 | File | `/app/controller/Api.php` | High
95 | File | `/app/saipackage/install/upload` | High
96 | File | `/app/sys1.php` | High
97 | File | `/apply.cgi` | Medium
98 | File | `/attendance-php/index.php` | High
99 | File | `/auth_files/photo/` | High
100 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
101 | File | `/backend/functions/src/cloud-functions/crawler.ts` | High
102 | File | `/base-boot/jmreport/testConnection` | High
103 | File | `/bin/httpd` | Medium
104 | File | `/birthing.php` | High
105 | File | `/Blog/BlogSearch.aspx` | High
106 | File | `/blog/comment` | High
107 | File | `/boaform/admin/formURL` | High
108 | File | `/boaform/formPPPEdit` | High
109 | File | `/boafrm/formFilter` | High
110 | File | `/boafrm/formIMEISetup` | High
111 | File | `/boafrm/formSysCmd` | High
112 | File | `/boafrm/formWsc` | High
113 | File | `/book_edit_do.html` | High
114 | File | `/brains/stu.php` | High
115 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
116 | File | `/callrec/audio.jsp` | High
117 | File | `/callrec/roleAddAction.do` | High
118 | File | `/card_activation.sql` | High
119 | File | `/cdemos/echs/api/v2/` | High
120 | File | `/cdemos/echs/api/v2/patient-records` | High
121 | File | `/cgi-bin/adm.cgi` | High
122 | File | `/cgi-bin/cstecgi.cgi` | High
123 | File | `/cgi-bin/discovery.cgi` | High
124 | File | `/cgi-bin/glc` | Medium
125 | File | `/cgi-bin/koha/catalogue/search.pl` | High
126 | File | `/cgi-bin/login.cgi` | High
127 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
128 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
129 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
130 | File | `/cgi-bin/network_mgr.cgi` | High
131 | File | `/cgi-bin/webfile_mgr.cgi` | High
132 | File | `/cgi-bin/wireless.cgi` | High
133 | File | `/cgi/d.cgi` | Medium
134 | File | `/cgi/file_sharing.cgi` | High
135 | File | `/classes/Master.php` | High
136 | File | `/classes/Master.php?f=delete_product` | High
137 | File | `/classes/Master.php?f=save_medicine` | High
138 | File | `/classes/Master.php?f=save_patient` | High
139 | File | `/classes/SystemSettings.php?f=update_settings` | High
140 | File | `/classes/Users.php?f=save` | High
141 | File | `/com/esafenet/servlet/ajax/NetSecPolicyAjax.java` | High
142 | File | `/com/esafenet/servlet/policy/PrintPolicyService.java` | High
143 | File | `/com/esafenet/servlet/service/processsign/AutoSignService.java` | High
144 | File | `/config/config.yaml` | High
145 | File | `/controller/employee.php` | High
146 | File | `/controllers/updatesettings.php` | High
147 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
148 | File | `/dashboard/admin/updateplan.php` | High
149 | File | `/dashboard?controller=UserCollection::createUser` | High
150 | File | `/dashboard_page/forms/fetch.php` | High
151 | ... | ... | ...

There are 1344 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://1275.ru/ioc/246/snake-keylogger-iocs/
* https://community.blueliv.com/#!/s/60db363c82df413ea934d2d0
* https://urlhaus.abuse.ch/url/3543270/
* https://www.bleepingcomputer.com/news/security/snake-ransomware-is-the-next-threat-targeting-business-networks/
* https://www.fortinet.com/blog/threat-research/deep-analysis-of-snake-keylogger-new-variant
* https://www.fortinet.com/blog/threat-research/fortisandbox-detects-evolving-snake-keylogger-variant
* https://www.malware-traffic-analysis.net/2024/09/16/index.html
* https://www.malware-traffic-analysis.net/2024/09/17/index.html
* https://www.seqrite.com/blog/snakekeylogger-a-multistage-info-stealer-malware-campaign/
* https://www.threat.rip/file/3d114fb14a84d391fbfd10ed3856bd7960ef0d3795d9bc09f0bee9f56c43088d/config
* https://www.threat.rip/file/4bbdc2db8ebd024339f6aed105a8381599191a2568a1b27f2aab6b076df170c9/config
* https://www.threat.rip/file/6cfbe449260364f1b5d2044e27237d6ee0cdb3a96634982b8704039a2f5baf81/config
* https://www.threat.rip/file/7efba5bdd57a190663d38a52ff71b525874b832cce859895adf688e9d5c41d7e/config
* https://www.threat.rip/file/8e0e366fbbec26e52239f27a9ca7ffa95b9edebc97f464484698a34b65b0930d/config
* https://www.threat.rip/file/19fa8248db9c675faf5f0ce3809118a391d9bb8ce253ba31046490c9b10b7e5d/config
* https://www.threat.rip/file/26c564ff055b44c33b8392099102e63ea285e7b92c45c6205d5780b2033f34e4/config
* https://www.threat.rip/file/63e7fe8945be18dcd296c456a4a314d336c3c5c798d5c70066c02e7627861870/config
* https://www.threat.rip/file/133f9f43162a22b1bdcda8215625958c6933bff556990768ee0a53dbf51a6de2/config
* https://www.threat.rip/file/167f1c3cdca7d2542e5e8dca0e24787aad4c8dd2ea3bee530d56075c278a3ed0/config
* https://www.threat.rip/file/2884c42db1220734ad4c474701d49785a0b90f83d5c095923cecdc4c64a2c46c/config
* https://www.threat.rip/file/7330fe1b40667d8ca67394f472d151f08abc0774a6d5b1b064bc6f26463a0244/config
* https://www.threat.rip/file/99652f3ff6a32d7a88a4e73702aca8fe4fb9663ea21ee0914c09d63d54691bd3/config
* https://www.threat.rip/file/b59169914f10a914d135c2617eaf75bf9a9eb3816b3d5eadc3f192d817f2698c/config
* https://www.threat.rip/file/c02c29e0bcd5b9f4110d716846c22e6797083be601b4c4af629b3804ce556d38/config
* https://www.threat.rip/file/d1ba59987dee18f941581a132736559641ea19b060dc5edfc2e17c2f109f5b2a/config
* https://www.threat.rip/file/d3a2900c5043cd6b59e01ddb534ce51b172738527b60430501845b1a42c9308f/config
* https://www.threat.rip/file/deb7046f73f0a4e2d1481e6dbc127af59f6ebdbaa003b852508dc6c612bf7f5f/config
* https://www.threat.rip/file/f32cb2ac264a1c0fbd63adaad340ba4fdb6b48af50ad2ec346e4142c66ef5ae6/config
* https://www.threat.rip/file/fda48b0a6caeff0d71c738ce394f6156d5394d02c0c4d45f54acd9ef57060728/config
* https://www.threatminer.org/report.php?q=snake_whitepaper.pdf&y=2014

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
