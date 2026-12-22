# GoatRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [GoatRAT](https://vuldb.com/actor/goatrat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/goatrat](https://vuldb.com/actor/goatrat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with GoatRAT:

* [US](https://vuldb.com/country/us)
* [FI](https://vuldb.com/country/fi)
* [DE](https://vuldb.com/country/de)
* ...

There are 9 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of GoatRAT.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [31.133.1.108](https://vuldb.com/ip/31.133.1.108) | unused-31-133-1-108.hosteam.pl | - | High
2 | [51.81.56.136](https://vuldb.com/ip/51.81.56.136) | ns1001063.ip-51-81-56.us | - | High
3 | [51.81.93.37](https://vuldb.com/ip/51.81.93.37) | ns1003996.ip-51-81-93.us | - | High
4 | [51.148.150.203](https://vuldb.com/ip/51.148.150.203) | 51-148-150-203.dsl.in-addr.zen.co.uk | - | High
5 | [80.241.214.102](https://vuldb.com/ip/80.241.214.102) | tor.kroell.net | - | High
6 | [81.7.16.177](https://vuldb.com/ip/81.7.16.177) | tor.blue.kundencontroller.de | - | High
7 | ... | ... | ... | ...

There are 22 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _GoatRAT_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-36 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | T1078.001 | CWE-259 | Use of Hard-coded Password | High
7 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by GoatRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- src/main/java/com/rymcu/forest/web/api/user/UserInfoController.java` | High
2 | File | `.github/workflows/comment.yml` | High
3 | File | `.github/workflows/prettier-on-automerge.yml` | High
4 | File | `/370project/process/eprocess.php` | High
5 | File | `/?page=manage_reservation` | High
6 | File | `/?Page=Node&OBJ=/System/AdvancedSettings/DeviceSettings/MiscSettings` | High
7 | File | `/?\_route=pool/add` | High
8 | File | `/academic-calendar` | High
9 | File | `/academy/tutor/filter` | High
10 | File | `/account/orders/create` | High
11 | File | `/accounts/mr-save` | High
12 | File | `/add.php` | Medium
13 | File | `/addpatient.php` | High
14 | File | `/add_sales_print.php` | High
15 | File | `/add_user.php` | High
16 | File | `/admi.php/admin/addon/add.html` | High
17 | File | `/admin/` | Low
18 | File | `/admin/?page=inventory/view_inventory&id=2` | High
19 | File | `/admin/add-ambulance.php` | High
20 | File | `/admin/addTithes.php` | High
21 | File | `/admin/admin-profile.php` | High
22 | File | `/admin/adminHome.ph` | High
23 | File | `/admin/adminHome.php` | High
24 | File | `/admin/admin_action.php` | High
25 | File | `/admin/admin_class_novo.php` | High
26 | File | `/admin/admin_edit_employee.php` | High
27 | File | `/admin/admin_running.php` | High
28 | File | `/admin/ajax.php` | High
29 | File | `/admin/ajax.php?action=add_to_cart` | High
30 | File | `/admin/ajax.php?action=delete_user` | High
31 | File | `/admin/ajax.php?action=login2` | High
32 | File | `/admin/ajax.php?action=save_category` | High
33 | File | `/admin/ajax.php?action=save_order` | High
34 | File | `/admin/app/soulwinning_crud.php` | High
35 | File | `/admin/between-date-complaintreport.php` | High
36 | File | `/admin/bwdates-passreports-details.php` | High
37 | File | `/admin/bwdates-report-result.php` | High
38 | File | `/admin/code/tce_edit_group.php` | High
39 | File | `/admin/confirm.php` | High
40 | File | `/admin/courses.php` | High
41 | File | `/admin/doctor-specilization.php` | High
42 | File | `/admin/doctor_action.php` | High
43 | File | `/admin/edit-doctor.php` | High
44 | File | `/admin/edit_teacher.php` | High
45 | File | `/admin/eligibility.php` | High
46 | File | `/admin/enquiry` | High
47 | File | `/admin/file/list.do` | High
48 | File | `/admin/index.php` | High
49 | File | `/admin/index.php?r=banner%2Fbanner-create` | High
50 | File | `/admin/index/index.html#/admin/mall.goods/index.html` | High
51 | File | `/admin/login.php` | High
52 | File | `/Admin/login.php` | High
53 | File | `/admin/manage-animals.php` | High
54 | File | `/admin/Member/index.html` | High
55 | File | `/admin/modal_add_room.php` | High
56 | File | `/admin/network/diag_traceroute` | High
57 | File | `/admin/pages/edit_chicken.php` | High
58 | File | `/admin/plan/examExportPDF` | High
59 | File | `/admin/products/manage_product.php` | High
60 | File | `/admin/robot.php` | High
61 | File | `/admin/rooms.php` | High
62 | File | `/admin/salary_slip.php` | High
63 | File | `/admin/search_staff_for_updation.php` | High
64 | File | `/admin/student-fee.php` | High
65 | File | `/admin/students/manage.php` | High
66 | File | `/admin/students/view_student.php` | High
67 | File | `/admin/transaction/deposit` | High
68 | File | `/admin/update_fst.php` | High
69 | File | `/admin/update_s2.php` | High
70 | File | `/admin/update_s5.php` | High
71 | File | `/admin/update_s6.php` | High
72 | File | `/admin/update_s7.php` | High
73 | File | `/admin/user/manage_user.php` | High
74 | File | `/admin/view_sendlist.php` | High
75 | File | `/Adminadd.php` | High
76 | File | `/adminapi/system/crontab/save` | High
77 | File | `/adpweb/a/base/barcodeDetail/import` | High
78 | File | `/ajax.php?action=delete_customer` | High
79 | File | `/ajax.php?action=login` | High
80 | File | `/ajax.php?action=save_customer` | High
81 | File | `/apartment-visitor/add-apartment.php` | High
82 | File | `/api/controllers/admin/app/AppController.php` | High
83 | File | `/api/controllers/common/UploadsController.php` | High
84 | File | `/api/esps` | Medium
85 | File | `/api/file/downloadUrl` | High
86 | File | `/api/security/quick-setup` | High
87 | File | `/api/sys/set_passwd` | High
88 | File | `/api/System.php` | High
89 | File | `/api/upload` | Medium
90 | File | `/api/users` | Medium
91 | File | `/api/v1/report/summary/` | High
92 | File | `/api/v1/serve/awel/flow/import` | High
93 | File | `/api/v1/snapshots` | High
94 | File | `/api/vanna/v2/` | High
95 | File | `/api/wizard/getDualbandSync` | High
96 | File | `/api/wizard/getNetworkConf` | High
97 | File | `/api/wizard/getNetworkStatus` | High
98 | File | `/api/wizard/getssidname` | High
99 | File | `/api/wizard/getWifiNeighbour` | High
100 | File | `/api/ZRnetwork/firstSetup_wifi` | High
101 | File | `/api/ZRnetwork/set_syslog` | High
102 | File | `/app/controller/share.class.php` | High
103 | File | `/app/controller/systemMember.class.php` | High
104 | File | `/application/controller/Pengeluaran.php` | High
105 | File | `/application/controllers/admin/Report.php` | High
106 | File | `/aqpg/users/login.php` | High
107 | File | `/ass.php` | Medium
108 | File | `/AssignmentSection/submission/upload.php` | High
109 | File | `/assoc_table.php` | High
110 | File | `/attendance-php/Admin/createClass.php` | High
111 | File | `/att_add.php` | Medium
112 | File | `/auth/user/all.api` | High
113 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
114 | File | `/Base/BaseHandler.ashx` | High
115 | File | `/bilal/normal/delete_stud.php` | High
116 | File | `/bilal/normal/pay_report.php` | High
117 | File | `/bin/httpd` | Medium
118 | File | `/birthing_record.php` | High
119 | File | `/Blog/BlogSearch.aspx` | High
120 | File | `/boaform/admin/formIPv6Routing` | High
121 | File | `/boaform/formDOMAINBLK` | High
122 | File | `/boaform/formIPv6Routing` | High
123 | File | `/boaform/formLogin` | High
124 | File | `/boaform/voip_other_set` | High
125 | File | `/boafrm/formDosCfg` | High
126 | File | `/boafrm/formIpQoS` | High
127 | File | `/boafrm/formMultiAP` | High
128 | File | `/boafrm/formNewSchedule` | High
129 | File | `/boafrm/formParentControl` | High
130 | File | `/boafrm/formWdsEncrypt` | High
131 | File | `/boafrm/formWlAc` | High
132 | File | `/boafrm/formWlanRedirect` | High
133 | File | `/boafrm/formWsc` | High
134 | File | `/book/searchByPage` | High
135 | File | `/BSIT2.php` | Medium
136 | File | `/callrec/userAddAction.do` | High
137 | File | `/cancelar-enturmacao-em-lote/` | High
138 | File | `/cas/logout` | Medium
139 | File | `/cgi-bin/adm.cgi` | High
140 | File | `/cgi-bin/cstecgi.cgi` | High
141 | File | `/cgi-bin/ExportIbmsConfig.sh` | High
142 | File | `/cgi-bin/firewall.cgi` | High
143 | File | `/cgi-bin/internet.cgi` | High
144 | File | `/cgi-bin/luci` | High
145 | File | `/cgi-bin/luci/rpc` | High
146 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
147 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
148 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_macaddress` | High
149 | File | `/cgi-bin/network_mgr.cgi` | High
150 | ... | ... | ...

There are 1339 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://ddanchev.blogspot.com/2024/01/whos-behind-goatrat.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
