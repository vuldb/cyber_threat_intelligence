# B1txor20 - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [B1txor20](https://vuldb.com/actor/b1txor20). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/b1txor20](https://vuldb.com/actor/b1txor20)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with B1txor20:

* [US](https://vuldb.com/country/us)
* [LU](https://vuldb.com/country/lu)
* [SE](https://vuldb.com/country/se)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of B1txor20.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.2.69.50](https://vuldb.com/ip/5.2.69.50) | - | - | High
2 | [23.129.64.216](https://vuldb.com/ip/23.129.64.216) | - | - | High
3 | [23.154.177.4](https://vuldb.com/ip/23.154.177.4) | - | - | High
4 | [45.13.104.179](https://vuldb.com/ip/45.13.104.179) | nosoignons.cust.milkywan.net | - | High
5 | [45.61.185.90](https://vuldb.com/ip/45.61.185.90) | MiamiTor4.us | - | High
6 | [45.154.255.147](https://vuldb.com/ip/45.154.255.147) | cust-147.keff.org | - | High
7 | [46.166.139.111](https://vuldb.com/ip/46.166.139.111) | - | - | High
8 | [51.15.43.205](https://vuldb.com/ip/51.15.43.205) | 205-43-15-51.instances.scw.cloud | - | High
9 | [62.102.148.68](https://vuldb.com/ip/62.102.148.68) | - | - | High
10 | [62.102.148.69](https://vuldb.com/ip/62.102.148.69) | - | - | High
11 | ... | ... | ... | ...

There are 40 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _B1txor20_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by B1txor20. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/settings.json` | High
2 | File | `/?g=route_ispinfo_export_save` | High
3 | File | `/?r=recruit/resume/edit&op=status` | High
4 | File | `/abs.php` | Medium
5 | File | `/account/forgotpassword` | High
6 | File | `/action.php` | Medium
7 | File | `/activation.php` | High
8 | File | `/add-category.php` | High
9 | File | `/add-lockertype.php` | High
10 | File | `/add-product.php` | High
11 | File | `/addproduct.php` | High
12 | File | `/admin#article/edit?id=2` | High
13 | File | `/admin.php/update/getFile.html` | High
14 | File | `/admin/` | Low
15 | File | `/admin/?page=products/view_product` | High
16 | File | `/admin/?page=reports` | High
17 | File | `/admin/aboutus.php` | High
18 | File | `/admin/admin-profile.php` | High
19 | File | `/admin/admin_login.php` | High
20 | File | `/admin/ajax.php?action=delete_menu` | High
21 | File | `/admin/ajax.php?action=save_category` | High
22 | File | `/admin/app/product.php` | High
23 | File | `/admin/bookings/view_details.php` | High
24 | File | `/admin/bwdates-report-details.php` | High
25 | File | `/admin/category/cate-edit-run.php` | High
26 | File | `/admin/check_admin_login.php` | High
27 | File | `/admin/configuration/cache-management/execute` | High
28 | File | `/admin/contact-us.php` | High
29 | File | `/admin/customers/search` | High
30 | File | `/admin/del_category.php` | High
31 | File | `/admin/department/add` | High
32 | File | `/admin/edit_admin_details.php?id=admin` | High
33 | File | `/admin/edit_category.php` | High
34 | File | `/admin/edit_product.php` | High
35 | File | `/admin/eligibility.php` | High
36 | File | `/admin/employee/index.php` | High
37 | File | `/admin/fetch_product_details.php` | High
38 | File | `/admin/includes/checklogin.php` | High
39 | File | `/admin/index.php` | High
40 | File | `/admin/login.php` | High
41 | File | `/Admin/login.php` | High
42 | File | `/admin/maintenance/manage_department.php` | High
43 | File | `/admin/manage-students.php` | High
44 | File | `/admin/manage_academic.php` | High
45 | File | `/admin/manage_model.php` | High
46 | File | `/admin/modal_add_course1.php` | High
47 | File | `/admin/modal_add_course2.php` | High
48 | File | `/admin/modal_add_product.php` | High
49 | File | `/admin/modal_add_room.php` | High
50 | File | `/admin/network/diag_nslookup` | High
51 | File | `/admin/network/diag_pinginterface` | High
52 | File | `/admin/network/diag_traceroute6` | High
53 | File | `/admin/normal-search.php` | High
54 | File | `/admin/orders/view_order.php` | High
55 | File | `/admin/reservation_view.php` | High
56 | File | `/admin/sales/manage_sale.php` | High
57 | File | `/admin/service_requests/manage_inventory.php` | High
58 | File | `/admin/session.php` | High
59 | File | `/admin/sou.php` | High
60 | File | `/admin/system/dict/add.json?sqlid=system.dict.save` | High
61 | File | `/admin/team_update.php` | High
62 | File | `/admin/update_main_topic_img.php?topic_id=529` | High
63 | File | `/admin/vacancy/index.php` | High
64 | File | `/admin/view-user-queries.php` | High
65 | File | `/adminapi/system/crontab/save` | High
66 | File | `/adminPage/main/autoUpdate` | High
67 | File | `/admin_transaction.php` | High
68 | File | `/adms/admin/?page=user/manage_user` | High
69 | File | `/ajax.php?action=delete_voting` | High
70 | File | `/ajax.php?action=login` | High
71 | File | `/ajax.php?action=save_user` | High
72 | File | `/ajax/get_patient_history.php` | High
73 | File | `/allreaders.html` | High
74 | File | `/animalsadd.php` | High
75 | File | `/api.php` | Medium
76 | File | `/api/auth/login` | High
77 | File | `/api/connections` | High
78 | File | `/api/file/` | Medium
79 | File | `/api/files/recipepictures/` | High
80 | File | `/api/iam/tenant/resource` | High
81 | File | `/api/search-source/connectors/mcp/test` | High
82 | File | `/api/v1/bait/set` | High
83 | File | `/api/vendors_handler.php` | High
84 | File | `/api/ZRFirmware/set_time_zone` | High
85 | File | `/api/ZRnetwork/firstLogin` | High
86 | File | `/api/ZRnetwork/firstSetup_wifi` | High
87 | File | `/api/ZRnetwork/ping` | High
88 | File | `/api/ZRnetwork/set_passwd` | High
89 | File | `/api/ZRnetwork/set_syslog` | High
90 | File | `/api/ZRQos/set_online_client` | High
91 | File | `/App/Tpl/Admin/Default/Channel/index.html.Attackers` | High
92 | File | `/appDetail.jsp` | High
93 | File | `/application/controllers/admin/Dashboard.php` | High
94 | File | `/apply.cgi` | Medium
95 | File | `/appointment.php` | High
96 | File | `/ap_ip.cgi` | Medium
97 | File | `/article/app/post` | High
98 | File | `/AssignmentSection/submission/upload.php` | High
99 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
100 | File | `/bin/httpd` | Medium
101 | File | `/birthing.php` | High
102 | File | `/birthing_print.php` | High
103 | File | `/boaform/admin/formURL` | High
104 | File | `/boaform/formLoopBack` | High
105 | File | `/boaform/formWanRedirect` | High
106 | File | `/boaform/formWlanSetup` | High
107 | File | `/boafrm/formDiskCreateShare` | High
108 | File | `/boafrm/formIpQoS` | High
109 | File | `/boafrm/formPortFw` | High
110 | File | `/boafrm/formWlWds` | High
111 | File | `/bookingconfirm.php` | High
112 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
113 | File | `/callrec/roleAddAction.do` | High
114 | File | `/callrec/searchAction.do` | High
115 | File | `/callrec/userAddAction.do` | High
116 | File | `/cancel.php` | Medium
117 | File | `/card_activation.sql` | High
118 | File | `/cart/update/quantity` | High
119 | File | `/cgi-bin/addon_center.cgi` | High
120 | File | `/cgi-bin/admin.cgi` | High
121 | File | `/cgi-bin/cstecgi.cgi` | High
122 | File | `/cgi-bin/cstecgi.cgi?action=exportOvpn&type=user` | High
123 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
124 | File | `/cgi-bin/discovery.cgi` | High
125 | File | `/cgi-bin/json.cgi?PingTest` | High
126 | File | `/cgi-bin/luci/api/auth` | High
127 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
128 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
129 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
130 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_ssid` | High
131 | File | `/cgi-bin/usb_device.cgi` | High
132 | File | `/cgi/file_sharing.cgi` | High
133 | File | `/chaincity/user/ticket/create` | High
134 | File | `/change_pass/forgot_password_sql.php` | High
135 | File | `/check_availability.php` | High
136 | File | `/classes/Master.php` | High
137 | File | `/classes/Master.php?f=delete_service` | High
138 | File | `/classes/Master.php?f=save_service` | High
139 | File | `/classes/Users.php?f=save` | High
140 | File | `/common/sysFile/list` | High
141 | File | `/commons/file-editor-save` | High
142 | File | `/controllers/updatesettings.php` | High
143 | File | `/corefuzzer_deps/free5gc/NFs/amf/internal/gmm/handler.go` | High
144 | File | `/crm/login.php` | High
145 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1` | High
146 | File | `/customer/account/rma/update-status` | High
147 | File | `/Daily-Expense-Manager/exp_ak.sql` | High
148 | File | `/dataSet/resolveSql` | High
149 | File | `/debuginfo.htm` | High
150 | File | `/delete.php` | Medium
151 | File | `/delete_faculty1.php` | High
152 | File | `/delete_requirement.php` | High
153 | ... | ... | ...

There are 1362 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.netlab.360.com/b1txor20-use-of-dns-tunneling_cn/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
