# Cactus - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Cactus](https://vuldb.com/actor/cactus). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/cactus](https://vuldb.com/actor/cactus)

## Campaigns

The following _campaigns_ are known and can be associated with Cactus:

* CVE-2023-38035
* CVE-2023-41266 / CVE-2023-41265 / CVE-2023-48365
* CVE-2023–38035

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Cactus:

* [US](https://vuldb.com/country/us)
* [ES](https://vuldb.com/country/es)
* [PT](https://vuldb.com/country/pt)
* ...

There are 1 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Cactus.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [23.227.203.210](https://vuldb.com/ip/23.227.203.210) | 23-227-203-210.static.hvvc.us | - | High
2 | [45.61.136.79](https://vuldb.com/ip/45.61.136.79) | - | CVE-2023-38035 | High
3 | [45.61.136.127](https://vuldb.com/ip/45.61.136.127) | - | CVE-2023-38035 | High
4 | [45.61.137.65](https://vuldb.com/ip/45.61.137.65) | - | - | High
5 | [45.61.138.99](https://vuldb.com/ip/45.61.138.99) | - | CVE-2023-38035 | High
6 | [45.61.147.176](https://vuldb.com/ip/45.61.147.176) | - | - | High
7 | ... | ... | ... | ...

There are 26 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Cactus_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24 | Path Traversal | High
2 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
3 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
4 | T1068 | CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
5 | T1078.001 | CWE-259 | Use of Hard-coded Password | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Cactus. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/settings.json` | High
2 | File | `/?g=route_ispinfo_export_save` | High
3 | File | `/?Page=Node&OBJ=/System/AdvancedSettings/DeviceSettings/MiscSettings` | High
4 | File | `/?r=recruit/resume/edit&op=status` | High
5 | File | `/abs.php` | Medium
6 | File | `/academy/tutor/filter` | High
7 | File | `/account/forgotpassword` | High
8 | File | `/activation.php` | High
9 | File | `/add-category.php` | High
10 | File | `/add-lockertype.php` | High
11 | File | `/add_user.php` | High
12 | File | `/admin#article/edit?id=2` | High
13 | File | `/admin.php/update/getFile.html` | High
14 | File | `/admin/` | Low
15 | File | `/admin/?page=inventory/view_inventory&id=2` | High
16 | File | `/admin/?page=products/view_product` | High
17 | File | `/admin/?page=reports` | High
18 | File | `/admin/aboutus.php` | High
19 | File | `/admin/add-ambulance.php` | High
20 | File | `/admin/admin_action.php` | High
21 | File | `/admin/ajax.php?action=save_category` | High
22 | File | `/admin/app/product.php` | High
23 | File | `/admin/app/soulwinning_crud.php` | High
24 | File | `/admin/bookings/view_details.php` | High
25 | File | `/admin/bwdates-passreports-details.php` | High
26 | File | `/admin/check_admin_login.php` | High
27 | File | `/admin/configuration/cache-management/execute` | High
28 | File | `/admin/confirm.php` | High
29 | File | `/admin/contact-us.php` | High
30 | File | `/admin/customers/search` | High
31 | File | `/admin/del_category.php` | High
32 | File | `/admin/department/add` | High
33 | File | `/admin/edit_admin_details.php?id=admin` | High
34 | File | `/admin/edit_category.php` | High
35 | File | `/admin/edit_product.php` | High
36 | File | `/admin/edit_teacher.php` | High
37 | File | `/admin/eligibility.php` | High
38 | File | `/admin/employee/index.php` | High
39 | File | `/admin/fetch_product_details.php` | High
40 | File | `/admin/includes/checklogin.php` | High
41 | File | `/admin/index.php` | High
42 | File | `/admin/index/index.html#/admin/mall.goods/index.html` | High
43 | File | `/admin/login.php` | High
44 | File | `/Admin/login.php` | High
45 | File | `/admin/login1.php` | High
46 | File | `/admin/maintenance/manage_department.php` | High
47 | File | `/admin/manage-students.php` | High
48 | File | `/admin/member_save.php` | High
49 | File | `/admin/modal_add_course1.php` | High
50 | File | `/admin/modal_add_course2.php` | High
51 | File | `/admin/modal_add_product.php` | High
52 | File | `/admin/modal_add_room.php` | High
53 | File | `/admin/network/diag_pinginterface` | High
54 | File | `/admin/network/diag_traceroute6` | High
55 | File | `/admin/orders/view_order.php` | High
56 | File | `/admin/sales/manage_sale.php` | High
57 | File | `/admin/service_requests/manage_inventory.php` | High
58 | File | `/admin/session.php` | High
59 | File | `/admin/sou.php` | High
60 | File | `/admin/students/update_status.php` | High
61 | File | `/admin/team_update.php` | High
62 | File | `/adminapi/system/crontab/save` | High
63 | File | `/adminPage/main/autoUpdate` | High
64 | File | `/admin_transaction.php` | High
65 | File | `/ajax.php?action=delete_voting` | High
66 | File | `/ajax.php?action=login` | High
67 | File | `/ajax.php?action=save_user` | High
68 | File | `/ajax/get_patient_history.php` | High
69 | File | `/api.php` | Medium
70 | File | `/api/auth/login` | High
71 | File | `/api/connections` | High
72 | File | `/api/controllers/admin/app/AppController.php` | High
73 | File | `/api/files/recipepictures/` | High
74 | File | `/api/iam/tenant/resource` | High
75 | File | `/api/search-source/connectors/mcp/test` | High
76 | File | `/api/security/quick-setup` | High
77 | File | `/api/v1/report/summary/` | High
78 | File | `/api/v1/snapshots` | High
79 | File | `/api/vendors_handler.php` | High
80 | File | `/api/ZRFirmware/set_time_zone` | High
81 | File | `/api/ZRnetwork/firstLogin` | High
82 | File | `/api/ZRnetwork/firstSetup_wifi` | High
83 | File | `/api/ZRnetwork/ping` | High
84 | File | `/api/ZRnetwork/set_syslog` | High
85 | File | `/application/controllers/admin/Report.php` | High
86 | File | `/appointment.php` | High
87 | File | `/ap_ip.cgi` | Medium
88 | File | `/ass.php` | Medium
89 | File | `/AssignmentSection/submission/upload.php` | High
90 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
91 | File | `/auth/user/all.api` | High
92 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
93 | File | `/base/api/systemSettings` | High
94 | File | `/bilal/normal/delete_stud.php` | High
95 | File | `/bilal/normal/pay_report.php` | High
96 | File | `/bin/httpd` | Medium
97 | File | `/birthing.php` | High
98 | File | `/birthing_print.php` | High
99 | File | `/boaform/admin/formIPv6Routing` | High
100 | File | `/boaform/admin/formURL` | High
101 | File | `/boaform/formLogin` | High
102 | File | `/boaform/formWlanSetup` | High
103 | File | `/boafrm/formDiskCreateShare` | High
104 | File | `/boafrm/formIpQoS` | High
105 | File | `/boafrm/formNewSchedule` | High
106 | File | `/boafrm/formWsc` | High
107 | File | `/bookingconfirm.php` | High
108 | File | `/BSIT2.php` | Medium
109 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
110 | File | `/callrec/roleAddAction.do` | High
111 | File | `/callrec/searchAction.do` | High
112 | File | `/callrec/userAddAction.do` | High
113 | File | `/cancel.php` | Medium
114 | File | `/card_activation.sql` | High
115 | File | `/cgi-bin/addon_center.cgi` | High
116 | File | `/cgi-bin/admin.cgi` | High
117 | File | `/cgi-bin/cstecgi.cgi` | High
118 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
119 | File | `/cgi-bin/discovery.cgi` | High
120 | File | `/cgi-bin/json.cgi?PingTest` | High
121 | File | `/cgi-bin/luci` | High
122 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
123 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
124 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
125 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_macaddress` | High
126 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
127 | File | `/cgi-bin/usb_device.cgi` | High
128 | File | `/cgi/file_sharing.cgi` | High
129 | File | `/change_pass/forgot_password_sql.php` | High
130 | File | `/check_availability.php` | High
131 | File | `/classes/Master.php` | High
132 | File | `/classes/Master.php?f=delete_service` | High
133 | File | `/classes/Master.php?f=save_service` | High
134 | File | `/classes/Users.php?f=save` | High
135 | File | `/common/function/system.func.php` | High
136 | File | `/common/sysFile/list` | High
137 | File | `/commons/file-editor-save` | High
138 | File | `/control/activate.php` | High
139 | File | `/control/register_case.php` | High
140 | File | `/controller/company/Index.php#sendCompanyLogo` | High
141 | File | `/controllers/updatesettings.php` | High
142 | File | `/corefuzzer_deps/free5gc/NFs/amf/internal/gmm/handler.go` | High
143 | File | `/crm/login.php` | High
144 | File | `/customer/register` | High
145 | File | `/cwms/admin/?page=articles/view_article/` | High
146 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
147 | File | `/dashboard/admin/submit_payments.php` | High
148 | File | `/dataSet/resolveSql` | High
149 | File | `/delete.php` | Medium
150 | File | `/delete_requirement.php` | High
151 | ... | ... | ...

There are 1347 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.talosintelligence.com/introducing-toymaker-an-initial-access-broker/
* https://northwave-cybersecurity.com/whitepapers-articles/pricksense-how-cactus-exploits-qlik-sense
* https://www.arcticwolf.com/resources/blog/qlik-sense-exploited-in-cactus-ransomware-campaign/
* https://www.bitdefender.com/blog/businessinsights/cactus-analyzing-a-coordinated-ransomware-attack-on-corporate-networks/
* https://www.trellix.com/blogs/research/cactus-ransomware-new-strain-in-the-market/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
