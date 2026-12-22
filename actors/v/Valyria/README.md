# Valyria - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Valyria](https://vuldb.com/actor/valyria). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/valyria](https://vuldb.com/actor/valyria)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Valyria:

* [US](https://vuldb.com/country/us)
* [PT](https://vuldb.com/country/pt)
* [PL](https://vuldb.com/country/pl)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Valyria.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [8.248.159.254](https://vuldb.com/ip/8.248.159.254) | - | - | High
2 | [8.249.221.254](https://vuldb.com/ip/8.249.221.254) | - | - | High
3 | [8.253.45.248](https://vuldb.com/ip/8.253.45.248) | - | - | High
4 | [8.253.131.111](https://vuldb.com/ip/8.253.131.111) | - | - | High
5 | [12.139.45.113](https://vuldb.com/ip/12.139.45.113) | - | - | High
6 | [23.3.13.154](https://vuldb.com/ip/23.3.13.154) | a23-3-13-154.deploy.static.akamaitechnologies.com | - | High
7 | [45.60.22.20](https://vuldb.com/ip/45.60.22.20) | - | - | High
8 | [50.62.26.129](https://vuldb.com/ip/50.62.26.129) | ip-50-62-26-129.ip.secureserver.net | - | High
9 | [54.164.54.19](https://vuldb.com/ip/54.164.54.19) | ec2-54-164-54-19.compute-1.amazonaws.com | - | Medium
10 | [64.185.227.155](https://vuldb.com/ip/64.185.227.155) | 64-185-227-155.static.webnx.com | - | High
11 | ... | ... | ... | ...

There are 39 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Valyria_. This data is unique as it uses our predictive model for actor profiling.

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

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Valyria. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/3/ucenter_api/code/register_nodb.php` | High
2 | File | `/?r=recruit/resume/edit&op=status` | High
3 | File | `/abs.php` | Medium
4 | File | `/academic-calendar` | High
5 | File | `/account/forgotpassword` | High
6 | File | `/Account/Login` | High
7 | File | `/activation.php` | High
8 | File | `/add-category.php` | High
9 | File | `/add-lockertype.php` | High
10 | File | `/addprojectrent.php` | High
11 | File | `/admin#article/edit?id=2` | High
12 | File | `/admin.php/update/getFile.html` | High
13 | File | `/admin/` | Low
14 | File | `/admin/?page=products/view_product` | High
15 | File | `/admin/?page=reminders/view_reminder` | High
16 | File | `/admin/?page=reports` | High
17 | File | `/admin/aboutus.php` | High
18 | File | `/admin/add-services.php` | High
19 | File | `/admin/ajax.php?action=save_category` | High
20 | File | `/admin/ajax.php?action=set_appointment` | High
21 | File | `/admin/app/product.php` | High
22 | File | `/admin/assign_save.php` | High
23 | File | `/admin/bookings/view_details.php` | High
24 | File | `/admin/chatroom.php` | High
25 | File | `/admin/check_admin_login.php` | High
26 | File | `/admin/company/index.php` | High
27 | File | `/admin/configuration/cache-management/execute` | High
28 | File | `/admin/contact-us.php` | High
29 | File | `/admin/del_category.php` | High
30 | File | `/admin/del_service.php` | High
31 | File | `/admin/department/add` | High
32 | File | `/admin/edit_admin_details.php?id=admin` | High
33 | File | `/admin/edit_category.php` | High
34 | File | `/admin/edit_product.php` | High
35 | File | `/admin/edit_subject.php` | High
36 | File | `/admin/educloud/videobind.html` | High
37 | File | `/admin/eligibility.php` | High
38 | File | `/admin/fetch_product_details.php` | High
39 | File | `/admin/file/delete.do` | High
40 | File | `/admin/foreigner-search.php` | High
41 | File | `/admin/includes/checklogin.php` | High
42 | File | `/admin/index.php` | High
43 | File | `/admin/index.php?page=manage_lot` | High
44 | File | `/admin/index.php?r=friendly-link%2Fupdate` | High
45 | File | `/admin/login.php` | High
46 | File | `/Admin/login.php` | High
47 | File | `/admin/login1.php` | High
48 | File | `/admin/maintenance/manage_department.php` | High
49 | File | `/admin/manage-students.php` | High
50 | File | `/admin/massage.php` | High
51 | File | `/admin/member_save.php` | High
52 | File | `/admin/modal_add_course1.php` | High
53 | File | `/admin/modal_add_course2.php` | High
54 | File | `/admin/modal_add_product.php` | High
55 | File | `/admin/mod_users/controller.php?action=edit` | High
56 | File | `/admin/network/diag_pinginterface` | High
57 | File | `/admin/network/diag_traceroute6` | High
58 | File | `/admin/orders/view_order.php` | High
59 | File | `/admin/profile.php` | High
60 | File | `/admin/rooms.php` | High
61 | File | `/admin/sales/manage_sale.php` | High
62 | File | `/admin/sales/view_details.php` | High
63 | File | `/admin/service_requests/manage_inventory.php` | High
64 | File | `/admin/session.php` | High
65 | File | `/admin/sou.php` | High
66 | File | `/admin/students/update_status.php` | High
67 | File | `/admin/team_update.php` | High
68 | File | `/admin/template/update` | High
69 | File | `/admin/user/manage_user.php` | High
70 | File | `/adminapi/system/crontab/save` | High
71 | File | `/adminPage/main/autoUpdate` | High
72 | File | `/ajax.php` | Medium
73 | File | `/ajax.php?action=delete_voting` | High
74 | File | `/ajax.php?action=login` | High
75 | File | `/ajax.php?action=save_user` | High
76 | File | `/ample/app/ajax/member_data.php` | High
77 | File | `/apartment-visitor/report.php` | High
78 | File | `/apartment-visitor/search-result.php` | High
79 | File | `/api.php` | Medium
80 | File | `/api/articles` | High
81 | File | `/api/connections` | High
82 | File | `/api/data.php` | High
83 | File | `/api/environments/` | High
84 | File | `/api/esps` | Medium
85 | File | `/api/files/recipepictures/` | High
86 | File | `/api/iam/tenant/resource` | High
87 | File | `/api/system/file/upload` | High
88 | File | `/api/users` | Medium
89 | File | `/api/ZRFirmware/set_time_zone` | High
90 | File | `/api/ZRnetwork/firstLogin` | High
91 | File | `/api/ZRnetwork/set_syslog` | High
92 | File | `/app/controller/Api.php` | High
93 | File | `/app/saipackage/install/upload` | High
94 | File | `/ap_ip.cgi` | Medium
95 | File | `/AssignmentSection/submission/upload.php` | High
96 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
97 | File | `/auth_files/photo/` | High
98 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
99 | File | `/backend/functions/src/cloud-functions/crawler.ts` | High
100 | File | `/bin/httpd` | Medium
101 | File | `/birthing.php` | High
102 | File | `/birthing_print.php` | High
103 | File | `/blog/comment` | High
104 | File | `/boaform/admin/formURL` | High
105 | File | `/boafrm/formDiskCreateShare` | High
106 | File | `/boafrm/formIpQoS` | High
107 | File | `/boafrm/formSysCmd` | High
108 | File | `/bookingconfirm.php` | High
109 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
110 | File | `/callrec/audio.jsp` | High
111 | File | `/callrec/roleAddAction.do` | High
112 | File | `/callrec/searchAction.do` | High
113 | File | `/callrec/userAddAction.do` | High
114 | File | `/cancel.php` | Medium
115 | File | `/card_activation.sql` | High
116 | File | `/cgi-bin/addon_center.cgi` | High
117 | File | `/cgi-bin/cstecgi.cgi` | High
118 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
119 | File | `/cgi-bin/discovery.cgi` | High
120 | File | `/cgi-bin/glc` | Medium
121 | File | `/cgi-bin/json.cgi?PingTest` | High
122 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
123 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
124 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
125 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
126 | File | `/cgi-bin/wireless.cgi` | High
127 | File | `/cgi/d.cgi` | Medium
128 | File | `/cgi/file_sharing.cgi` | High
129 | File | `/change_pass/forgot_password_sql.php` | High
130 | File | `/check_availability.php` | High
131 | File | `/classes/Master.php` | High
132 | File | `/classes/Master.php?f=delete_product` | High
133 | File | `/classes/Master.php?f=delete_service` | High
134 | File | `/classes/SystemSettings.php?f=update_settings` | High
135 | File | `/classes/Users.php?f=save` | High
136 | File | `/com/esafenet/servlet/ajax/NetSecPolicyAjax.java` | High
137 | File | `/com/esafenet/servlet/policy/PrintPolicyService.java` | High
138 | File | `/common/function/system.func.php` | High
139 | File | `/common/sysFile/list` | High
140 | File | `/controller/employee.php` | High
141 | File | `/controllers/updatesettings.php` | High
142 | File | `/crm/login.php` | High
143 | File | `/cwms/admin/?page=articles/view_article/` | High
144 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
145 | File | `/dashboard/admin/updateplan.php` | High
146 | File | `/dataSet/resolveSql` | High
147 | File | `/decoration/admin/update_image.php` | High
148 | File | `/delbaptism.php` | High
149 | File | `/deleteanimal.php` | High
150 | File | `/delete_requirement.php` | High
151 | File | `/delete_user.php` | High
152 | File | `/detail.php` | Medium
153 | ... | ... | ...

There are 1366 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/2018/09/threat-roundup-0907-0914.html
* https://blog.talosintelligence.com/2018/10/threat-roundup-0928-1005.html
* https://blog.talosintelligence.com/2018/10/threat-roundup-1005-1012.html
* https://blog.talosintelligence.com/2018/12/threat-roundup-1214-1221.html
* https://blog.talosintelligence.com/2019/01/threat-roundup-0118-0125.html
* https://blog.talosintelligence.com/2019/02/threat-roundup-0208-0215.html
* https://blog.talosintelligence.com/2020/02/threat-roundup-0221-0228.html
* https://blog.talosintelligence.com/2020/10/threat-roundup-0925-1002.html
* https://blog.talosintelligence.com/threat-roundup-0505-0512-3/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
