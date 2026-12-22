# Prophet Spider - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Prophet Spider](https://vuldb.com/actor/prophet_spider). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/prophet_spider](https://vuldb.com/actor/prophet_spider)

## Campaigns

The following _campaigns_ are known and can be associated with Prophet Spider:

* CVE-2022-21587
* Log4Shell

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Prophet Spider:

* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* [PT](https://vuldb.com/country/pt)
* ...

There are 2 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Prophet Spider.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.157.38.50](https://vuldb.com/ip/5.157.38.50) | - | Log4Shell | High
2 | [23.95.44.214](https://vuldb.com/ip/23.95.44.214) | 23-95-44-214-host.colocrossing.com | CVE-2022-21587 | High
3 | [23.129.64.218](https://vuldb.com/ip/23.129.64.218) | - | Log4Shell | High
4 | [23.236.146.162](https://vuldb.com/ip/23.236.146.162) | - | Log4Shell | High
5 | [45.61.136.188](https://vuldb.com/ip/45.61.136.188) | - | CVE-2022-21587 | High
6 | [45.61.146.242](https://vuldb.com/ip/45.61.146.242) | - | Log4Shell | High
7 | [45.146.165.168](https://vuldb.com/ip/45.146.165.168) | - | Log4Shell | High
8 | [45.154.255.147](https://vuldb.com/ip/45.154.255.147) | cust-147.keff.org | Log4Shell | High
9 | ... | ... | ... | ...

There are 34 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Prophet Spider_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-425 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Prophet Spider. This data is unique as it uses our predictive model for actor profiling.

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
9 | File | `/action.php` | Medium
10 | File | `/activation.php` | High
11 | File | `/add-category.php` | High
12 | File | `/add-lockertype.php` | High
13 | File | `/admin#article/edit?id=2` | High
14 | File | `/admin.php/update/getFile.html` | High
15 | File | `/admin/` | Low
16 | File | `/admin/?page=products/view_product` | High
17 | File | `/admin/?page=reminders/view_reminder` | High
18 | File | `/admin/?page=reports` | High
19 | File | `/admin/aboutus.php` | High
20 | File | `/admin/ajax.php?action=save_category` | High
21 | File | `/admin/ajax.php?action=set_appointment` | High
22 | File | `/admin/app/product.php` | High
23 | File | `/admin/bookings/view_details.php` | High
24 | File | `/admin/check_admin_login.php` | High
25 | File | `/admin/configuration/cache-management/execute` | High
26 | File | `/admin/contact-us.php` | High
27 | File | `/admin/customers/search` | High
28 | File | `/admin/del_category.php` | High
29 | File | `/admin/department/add` | High
30 | File | `/admin/edit-directory.php` | High
31 | File | `/admin/edit_admin_details.php?id=admin` | High
32 | File | `/admin/edit_category.php` | High
33 | File | `/admin/edit_product.php` | High
34 | File | `/admin/educloud/videobind.html` | High
35 | File | `/admin/eligibility.php` | High
36 | File | `/admin/employee/index.php` | High
37 | File | `/admin/fetch_product_details.php` | High
38 | File | `/admin/includes/checklogin.php` | High
39 | File | `/admin/index.php` | High
40 | File | `/admin/index.php?r=friendly-link%2Fupdate` | High
41 | File | `/admin/login.php` | High
42 | File | `/Admin/login.php` | High
43 | File | `/admin/login1.php` | High
44 | File | `/admin/maintenance/manage_department.php` | High
45 | File | `/admin/manage-students.php` | High
46 | File | `/admin/member_save.php` | High
47 | File | `/admin/modal_add_course1.php` | High
48 | File | `/admin/modal_add_course2.php` | High
49 | File | `/admin/modal_add_product.php` | High
50 | File | `/admin/network/diag_pinginterface` | High
51 | File | `/admin/network/diag_traceroute6` | High
52 | File | `/admin/normal-search.php` | High
53 | File | `/admin/orders/view_order.php` | High
54 | File | `/admin/sales/manage_sale.php` | High
55 | File | `/admin/service_requests/manage_inventory.php` | High
56 | File | `/admin/session.php` | High
57 | File | `/admin/sou.php` | High
58 | File | `/admin/students/update_status.php` | High
59 | File | `/admin/sys/user/list` | High
60 | File | `/admin/system/structure/updateStructure/deflate/Insecure/Staffshinel Ds.jsp?Shine ID=aaa` | High
61 | File | `/admin/team_update.php` | High
62 | File | `/adminapi/system/crontab/save` | High
63 | File | `/adminPage/main/autoUpdate` | High
64 | File | `/admin_transaction.php` | High
65 | File | `/ajax.php` | Medium
66 | File | `/ajax.php?action=delete_voting` | High
67 | File | `/ajax.php?action=login` | High
68 | File | `/ajax.php?action=save_user` | High
69 | File | `/ajax/get_patient_history.php` | High
70 | File | `/api.php` | Medium
71 | File | `/api/auth/login` | High
72 | File | `/api/connections` | High
73 | File | `/api/controllers/common/UploadsController.php` | High
74 | File | `/api/esps` | Medium
75 | File | `/api/files/recipepictures/` | High
76 | File | `/api/iam/tenant/resource` | High
77 | File | `/api/search-source/connectors/mcp/test` | High
78 | File | `/api/system/sys/dept/page` | High
79 | File | `/api/vendors_handler.php` | High
80 | File | `/api/ZRFirmware/set_time_zone` | High
81 | File | `/api/ZRnetwork/firstLogin` | High
82 | File | `/api/ZRnetwork/ping` | High
83 | File | `/api/ZRnetwork/set_syslog` | High
84 | File | `/app/saipackage/install/upload` | High
85 | File | `/App/Tpl/Admin/Default/Channel/index.html.Attackers` | High
86 | File | `/appDetail.jsp` | High
87 | File | `/appointment.php` | High
88 | File | `/ap_ip.cgi` | Medium
89 | File | `/AssignmentSection/submission/upload.php` | High
90 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
91 | File | `/auth_files/photo/` | High
92 | File | `/backend/functions/src/cloud-functions/crawler.ts` | High
93 | File | `/base/api/systemSettings` | High
94 | File | `/bilal final/login.php` | High
95 | File | `/bin/httpd` | Medium
96 | File | `/birthing.php` | High
97 | File | `/birthing_print.php` | High
98 | File | `/blog/comment` | High
99 | File | `/boaform/admin/formURL` | High
100 | File | `/boaform/formWlanSetup` | High
101 | File | `/boafrm/formDiskCreateShare` | High
102 | File | `/boafrm/formIpQoS` | High
103 | File | `/boafrm/formSysCmd` | High
104 | File | `/bookingconfirm.php` | High
105 | File | `/BSIS.php` | Medium
106 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
107 | File | `/callrec/roleAddAction.do` | High
108 | File | `/callrec/searchAction.do` | High
109 | File | `/callrec/userAddAction.do` | High
110 | File | `/cancel.php` | Medium
111 | File | `/card_activation.sql` | High
112 | File | `/category.php` | High
113 | File | `/cgi-bin/addon_center.cgi` | High
114 | File | `/cgi-bin/admin.cgi` | High
115 | File | `/cgi-bin/cstecgi.cgi` | High
116 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
117 | File | `/cgi-bin/discovery.cgi` | High
118 | File | `/cgi-bin/glc` | Medium
119 | File | `/cgi-bin/json.cgi?PingTest` | High
120 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
121 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
122 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
123 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
124 | File | `/cgi-bin/usb_device.cgi` | High
125 | File | `/cgi/d.cgi` | Medium
126 | File | `/cgi/file_sharing.cgi` | High
127 | File | `/change_pass/forgot_password_sql.php` | High
128 | File | `/check_availability.php` | High
129 | File | `/classes/Master.php` | High
130 | File | `/classes/Master.php?f=delete_img` | High
131 | File | `/classes/master.php?f=delete_order` | High
132 | File | `/classes/Master.php?f=delete_product` | High
133 | File | `/classes/Master.php?f=delete_service` | High
134 | File | `/classes/Master.php?f=save_service` | High
135 | File | `/classes/Users.php?f=save` | High
136 | File | `/com/esafenet/servlet/ajax/NetSecPolicyAjax.java` | High
137 | File | `/common/function/system.func.php` | High
138 | File | `/common/sysFile/list` | High
139 | File | `/commons/file-editor-save` | High
140 | File | `/controller/employee.php` | High
141 | File | `/controllers/updatesettings.php` | High
142 | File | `/corefuzzer_deps/free5gc/NFs/amf/internal/gmm/handler.go` | High
143 | File | `/crm/login.php` | High
144 | File | `/cwms/admin/?page=articles/view_article/` | High
145 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
146 | File | `/dataSet/resolveSql` | High
147 | File | `/decoration/admin/update_image.php` | High
148 | File | `/decoration/admin/user_permission.php` | High
149 | File | `/delete.php` | Medium
150 | File | `/deleteanimal.php` | High
151 | File | `/delete_faculty1.php` | High
152 | File | `/delete_requirement.php` | High
153 | ... | ... | ...

There are 1362 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blogs.blackberry.com/en/2022/01/log4u-shell4me
* https://exchange.xforce.ibmcloud.com/report/details/guid:83252d980b8ff3736f528d0afbea7eba

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
