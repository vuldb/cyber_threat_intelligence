# Medusa - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Medusa_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Medusa:

* [US](https://vuldb.com/country/us)
* [PL](https://vuldb.com/country/pl)
* [PT](https://vuldb.com/country/pt)

## Actors

These _actors_ are associated with Medusa or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Medusa](https://vuldb.com/actor/medusa) | High
2 | [MedusaHTTP](https://vuldb.com/actor/medusahttp) | High
3 | [MedusaLocker](https://vuldb.com/actor/medusalocker) | High
4 | ... | ...

There are 2 more actor items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Medusa.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [3.29.17.1](https://vuldb.com/ip/3.29.17.1) | ec2-3-29-17-1.me-central-1.compute.amazonaws.com | [Medusalocker](https://vuldb.com/actor/medusalocker) | Medium
2 | [5.42.78.61](https://vuldb.com/ip/5.42.78.61) | - | [Medusa](https://vuldb.com/actor/medusa) | High
3 | [5.61.49.177](https://vuldb.com/ip/5.61.49.177) | - | [Medusa](https://vuldb.com/actor/medusa) | High
4 | [5.182.87.27](https://vuldb.com/ip/5.182.87.27) | - | [Medusa](https://vuldb.com/actor/medusa) | High
5 | [8.217.23.144](https://vuldb.com/ip/8.217.23.144) | - | [Medusa](https://vuldb.com/actor/medusa) | High
6 | [20.0.25.177](https://vuldb.com/ip/20.0.25.177) | - | [Medusa](https://vuldb.com/actor/medusa) | High
7 | [23.27.124.228](https://vuldb.com/ip/23.27.124.228) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
8 | [23.27.140.49](https://vuldb.com/ip/23.27.140.49) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
9 | [23.27.140.135](https://vuldb.com/ip/23.27.140.135) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
10 | [23.27.140.228](https://vuldb.com/ip/23.27.140.228) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
11 | [31.220.45.120](https://vuldb.com/ip/31.220.45.120) | rhel9-satellite.vincenzomele.it | [Medusa](https://vuldb.com/actor/medusa) | High
12 | [40.92.90.105](https://vuldb.com/ip/40.92.90.105) | mail-vi1eur05olkn2105.outbound.protection.outlook.com | [MedusaLocker](https://vuldb.com/actor/medusalocker) | High
13 | [45.15.157.16](https://vuldb.com/ip/45.15.157.16) | scientific-group.aeza.network | [Medusa](https://vuldb.com/actor/medusa) | High
14 | [45.61.185.34](https://vuldb.com/ip/45.61.185.34) | - | [Medusa](https://vuldb.com/actor/medusa) | High
15 | [45.145.167.117](https://vuldb.com/ip/45.145.167.117) | hms16304.hostmyservers.me | [Medusa](https://vuldb.com/actor/medusa) | High
16 | [45.146.164.141](https://vuldb.com/ip/45.146.164.141) | - | [MedusaLocker](https://vuldb.com/actor/medusalocker) | High
17 | [45.150.65.121](https://vuldb.com/ip/45.150.65.121) | vm1757649.stark-industries.solutions | [Medusa](https://vuldb.com/actor/medusa) | High
18 | ... | ... | ... | ...

There are 70 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Medusa. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-294 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Medusa. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/settings.json` | High
2 | File | `/3/ucenter_api/code/register_nodb.php` | High
3 | File | `/?g=route_ispinfo_export_save` | High
4 | File | `/?r=recruit/resume/edit&op=status` | High
5 | File | `/abs.php` | Medium
6 | File | `/academic-calendar` | High
7 | File | `/account/forgotpassword` | High
8 | File | `/Account/Login` | High
9 | File | `/activation.php` | High
10 | File | `/add-category.php` | High
11 | File | `/add-lockertype.php` | High
12 | File | `/admin#article/edit?id=2` | High
13 | File | `/admin.php/update/getFile.html` | High
14 | File | `/admin/` | Low
15 | File | `/admin/?page=products/view_product` | High
16 | File | `/admin/?page=reminders/view_reminder` | High
17 | File | `/admin/?page=reports` | High
18 | File | `/admin/aboutus.php` | High
19 | File | `/admin/ajax.php?action=save_category` | High
20 | File | `/admin/ajax.php?action=set_appointment` | High
21 | File | `/admin/app/product.php` | High
22 | File | `/admin/bookings/view_details.php` | High
23 | File | `/admin/check_admin_login.php` | High
24 | File | `/admin/configuration/cache-management/execute` | High
25 | File | `/admin/contact-us.php` | High
26 | File | `/admin/customers/search` | High
27 | File | `/admin/del_category.php` | High
28 | File | `/admin/del_service.php` | High
29 | File | `/admin/department/add` | High
30 | File | `/admin/edit-directory.php` | High
31 | File | `/admin/edit_admin_details.php?id=admin` | High
32 | File | `/admin/edit_category.php` | High
33 | File | `/admin/edit_product.php` | High
34 | File | `/admin/educloud/videobind.html` | High
35 | File | `/admin/eligibility.php` | High
36 | File | `/admin/employee/index.php` | High
37 | File | `/admin/fetch_product_details.php` | High
38 | File | `/admin/foreigner-search.php` | High
39 | File | `/admin/includes/checklogin.php` | High
40 | File | `/admin/index.php` | High
41 | File | `/admin/index.php?r=friendly-link%2Fupdate` | High
42 | File | `/admin/login.php` | High
43 | File | `/Admin/login.php` | High
44 | File | `/admin/login1.php` | High
45 | File | `/admin/maintenance/manage_department.php` | High
46 | File | `/admin/manage-students.php` | High
47 | File | `/admin/massage.php` | High
48 | File | `/admin/member_save.php` | High
49 | File | `/admin/modal_add_course1.php` | High
50 | File | `/admin/modal_add_course2.php` | High
51 | File | `/admin/modal_add_product.php` | High
52 | File | `/admin/network/diag_pinginterface` | High
53 | File | `/admin/network/diag_traceroute6` | High
54 | File | `/admin/orders/view_order.php` | High
55 | File | `/admin/profile.php` | High
56 | File | `/admin/sales/manage_sale.php` | High
57 | File | `/admin/service_requests/manage_inventory.php` | High
58 | File | `/admin/session.php` | High
59 | File | `/admin/sou.php` | High
60 | File | `/admin/students/update_status.php` | High
61 | File | `/admin/sys/user/list` | High
62 | File | `/admin/system/structure/updateStructure/deflate/Insecure/Staffshinel Ds.jsp?Shine ID=aaa` | High
63 | File | `/admin/team_update.php` | High
64 | File | `/admin/template/update` | High
65 | File | `/admin/user/manage_user.php` | High
66 | File | `/adminapi/system/crontab/save` | High
67 | File | `/adminPage/main/autoUpdate` | High
68 | File | `/admin_transaction.php` | High
69 | File | `/ajax.php` | Medium
70 | File | `/ajax.php?action=delete_voting` | High
71 | File | `/ajax.php?action=login` | High
72 | File | `/ajax.php?action=save_user` | High
73 | File | `/ajax/get_patient_history.php` | High
74 | File | `/api.php` | Medium
75 | File | `/api/auth/login` | High
76 | File | `/api/connections` | High
77 | File | `/api/controllers/common/UploadsController.php` | High
78 | File | `/api/esps` | Medium
79 | File | `/api/files/recipepictures/` | High
80 | File | `/api/iam/tenant/resource` | High
81 | File | `/api/search-source/connectors/mcp/test` | High
82 | File | `/api/system/sys/dept/page` | High
83 | File | `/api/vendors_handler.php` | High
84 | File | `/api/ZRFirmware/set_time_zone` | High
85 | File | `/api/ZRnetwork/firstLogin` | High
86 | File | `/api/ZRnetwork/ping` | High
87 | File | `/api/ZRnetwork/set_syslog` | High
88 | File | `/app/saipackage/install/upload` | High
89 | File | `/appointment.php` | High
90 | File | `/ap_ip.cgi` | Medium
91 | File | `/AssignmentSection/submission/upload.php` | High
92 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
93 | File | `/auth_files/photo/` | High
94 | File | `/backend/functions/src/cloud-functions/crawler.ts` | High
95 | File | `/base/api/systemSettings` | High
96 | File | `/bilal final/login.php` | High
97 | File | `/bin/httpd` | Medium
98 | File | `/birthing.php` | High
99 | File | `/birthing_print.php` | High
100 | File | `/blog/comment` | High
101 | File | `/boaform/admin/formURL` | High
102 | File | `/boaform/formWlanSetup` | High
103 | File | `/boafrm/formDiskCreateShare` | High
104 | File | `/boafrm/formIpQoS` | High
105 | File | `/boafrm/formSysCmd` | High
106 | File | `/bookingconfirm.php` | High
107 | File | `/BSIS.php` | Medium
108 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
109 | File | `/callrec/roleAddAction.do` | High
110 | File | `/callrec/searchAction.do` | High
111 | File | `/callrec/userAddAction.do` | High
112 | File | `/cancel.php` | Medium
113 | File | `/card_activation.sql` | High
114 | File | `/category.php` | High
115 | File | `/cgi-bin/addon_center.cgi` | High
116 | File | `/cgi-bin/admin.cgi` | High
117 | File | `/cgi-bin/cstecgi.cgi` | High
118 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
119 | File | `/cgi-bin/discovery.cgi` | High
120 | File | `/cgi-bin/glc` | Medium
121 | File | `/cgi-bin/json.cgi?PingTest` | High
122 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
123 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
124 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
125 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
126 | File | `/cgi-bin/usb_device.cgi` | High
127 | File | `/cgi/d.cgi` | Medium
128 | File | `/cgi/file_sharing.cgi` | High
129 | File | `/change_pass/forgot_password_sql.php` | High
130 | File | `/check_availability.php` | High
131 | File | `/classes/Master.php` | High
132 | File | `/classes/Master.php?f=delete_img` | High
133 | File | `/classes/master.php?f=delete_order` | High
134 | File | `/classes/Master.php?f=delete_product` | High
135 | File | `/classes/Master.php?f=delete_service` | High
136 | File | `/classes/Master.php?f=save_service` | High
137 | File | `/classes/Users.php?f=save` | High
138 | File | `/com/esafenet/servlet/ajax/NetSecPolicyAjax.java` | High
139 | File | `/common/function/system.func.php` | High
140 | File | `/common/sysFile/list` | High
141 | File | `/commons/file-editor-save` | High
142 | File | `/control/activate_case.php` | High
143 | File | `/controller/employee.php` | High
144 | File | `/controllers/updatesettings.php` | High
145 | File | `/corefuzzer_deps/free5gc/NFs/amf/internal/gmm/handler.go` | High
146 | File | `/crm/login.php` | High
147 | File | `/cwms/admin/?page=articles/view_article/` | High
148 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
149 | File | `/dashboard/admin/updateplan.php` | High
150 | File | `/dataSet/resolveSql` | High
151 | File | `/decoration/admin/update_image.php` | High
152 | File | `/decoration/admin/user_permission.php` | High
153 | File | `/delete.php` | Medium
154 | ... | ... | ...

There are 1374 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://blog.talosintelligence.com/talos-ir-ransomware-engagements-and-the-significance-of-timeliness-in-incident-response/
* https://cyble.com/blog/new-medusa-botnet-emerging-via-mirai-botnet-targeting-linux-users/
* https://isc.sans.edu/forums/diary/Recent+example+of+MedusaHTTP+malware/25234/
* https://threatfox.abuse.ch
* https://tracker.viriback.com/index.php?q=5.42.78.61
* https://tracker.viriback.com/index.php?q=5.61.49.177
* https://tracker.viriback.com/index.php?q=45.15.157.16
* https://tracker.viriback.com/index.php?q=64.52.80.13
* https://tracker.viriback.com/index.php?q=77.105.146.254
* https://tracker.viriback.com/index.php?q=77.105.147.1
* https://tracker.viriback.com/index.php?q=77.105.147.136
* https://tracker.viriback.com/index.php?q=79.137.199.199
* https://tracker.viriback.com/index.php?q=79.137.202.24
* https://tracker.viriback.com/index.php?q=79.137.207.226
* https://tracker.viriback.com/index.php?q=85.192.63.65
* https://tracker.viriback.com/index.php?q=89.185.85.34
* https://tracker.viriback.com/index.php?q=89.185.85.132
* https://tracker.viriback.com/index.php?q=89.208.103.72
* https://tracker.viriback.com/index.php?q=89.208.107.158
* https://tracker.viriback.com/index.php?q=95.181.173.8
* https://tracker.viriback.com/index.php?q=95.181.173.233
* https://tracker.viriback.com/index.php?q=95.181.173.235
* https://tracker.viriback.com/index.php?q=146.70.161.13
* https://tracker.viriback.com/index.php?q=162.33.179.114
* https://tracker.viriback.com/index.php?q=185.46.46.133
* https://tracker.viriback.com/index.php?q=185.106.94.31
* https://tracker.viriback.com/index.php?q=185.112.83.36
* https://tracker.viriback.com/index.php?q=193.233.133.81
* https://tracker.viriback.com/index.php?q=193.233.133.97
* https://tracker.viriback.com/index.php?q=193.233.133.153
* https://tracker.viriback.com/index.php?q=193.233.133.198
* https://tracker.viriback.com/index.php?q=193.233.133.243
* https://tracker.viriback.com/index.php?q=212.113.116.56
* https://twitter.com/Jane_0sint/status/1670048531665518592
* https://www.bitdefender.com/blog/businessinsights/medusa-ransomware-a-growing-threat-with-a-bold-online-presence/
* https://www.bleepingcomputer.com/news/security/medusalocker-ransomware-wants-its-share-of-your-money/
* https://www.cisa.gov/uscert/ncas/alerts/aa22-181a
* https://www.darktrace.com/blog/under-medusas-gaze-how-darktrace-uncovers-rmm-abuse-in-ransomware-campaigns
* https://www.f5.com/labs/articles/weekly-threat-bulletin-june-3rd-2026
* https://www.security.com/threat-intelligence/lazarus-medusa-ransomware

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
