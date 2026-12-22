# Salesforce Salesloft Drift - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Salesforce Salesloft Drift_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Salesforce Salesloft Drift:

* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* [CN](https://vuldb.com/country/cn)
* ...

There are 2 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Salesforce Salesloft Drift or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [UNC6395](https://vuldb.com/actor/unc6395) | High
2 | [GRUB1](https://vuldb.com/actor/grub1) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Salesforce Salesloft Drift.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [44.215.108.109](https://vuldb.com/ip/44.215.108.109) | ec2-44-215-108-109.compute-1.amazonaws.com | [UNC6395](https://vuldb.com/actor/unc6395) | Medium
2 | [154.41.95.2](https://vuldb.com/ip/154.41.95.2) | - | [UNC6395](https://vuldb.com/actor/unc6395) | High
3 | [176.65.149.100](https://vuldb.com/ip/176.65.149.100) | hosted-by.pfcloud.io | [UNC6395](https://vuldb.com/actor/unc6395) | High
4 | [179.43.159.198](https://vuldb.com/ip/179.43.159.198) | hostedby.privatelayer.com | [UNC6395](https://vuldb.com/actor/unc6395) | High
5 | ... | ... | ... | ...

There are 16 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Salesforce Salesloft Drift. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1059 | CWE-88, CWE-94 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | ... | ... | ... | ...

There are 17 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Salesforce Salesloft Drift. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/3/ucenter_api/code/register_nodb.php` | High
2 | File | `/?r=recruit/resume/edit&op=status` | High
3 | File | `/account/forgotpassword` | High
4 | File | `/accounts_con/register_account` | High
5 | File | `/action/upload_file` | High
6 | File | `/add-category.php` | High
7 | File | `/add-lockertype.php` | High
8 | File | `/addcustind.php` | High
9 | File | `/admin#article/edit?id=2` | High
10 | File | `/admin-api/mp/material/upload-news-image` | High
11 | File | `/admin-page.php` | High
12 | File | `/admin.php/update/getFile.html` | High
13 | File | `/admin/` | Low
14 | File | `/admin/?action=home&do=shop:index&keyword=&kind=all` | High
15 | File | `/admin/aboutus.php` | High
16 | File | `/admin/admin-profile.php` | High
17 | File | `/admin/admin_user.php` | High
18 | File | `/admin/ajax.php?action=login` | High
19 | File | `/admin/ajax.php?action=save_category` | High
20 | File | `/admin/app/product.php` | High
21 | File | `/admin/app/service_crud.php` | High
22 | File | `/admin/app/web_crud.php` | High
23 | File | `/admin/article/list` | High
24 | File | `/admin/ballot_up.php` | High
25 | File | `/admin/check_admin_login.php` | High
26 | File | `/admin/combo.php` | High
27 | File | `/admin/configuration/cache-management/execute` | High
28 | File | `/admin/contact-us.php` | High
29 | File | `/admin/customers/login-as-customer/` | High
30 | File | `/admin/del_category.php` | High
31 | File | `/admin/department.php` | High
32 | File | `/admin/edit-admin.php` | High
33 | File | `/admin/edit-propertytype.php` | High
34 | File | `/admin/edit_admin_details.php?id=admin` | High
35 | File | `/admin/edit_category.php` | High
36 | File | `/admin/edit_product.php` | High
37 | File | `/admin/eligibility.php` | High
38 | File | `/admin/expense-type` | High
39 | File | `/admin/expense_report.php` | High
40 | File | `/admin/forms/add/step2.php?submission_type=direct` | High
41 | File | `/admin/includes/checklogin.php` | High
42 | File | `/admin/index.php` | High
43 | File | `/admin/login.php` | High
44 | File | `/admin/maintenance/manage_department.php` | High
45 | File | `/admin/manage-students.php` | High
46 | File | `/admin/manage_model.php` | High
47 | File | `/admin/manage_user.php` | High
48 | File | `/admin/modal_add_course.php` | High
49 | File | `/admin/modal_add_course1.php` | High
50 | File | `/admin/modal_add_course2.php` | High
51 | File | `/admin/modal_add_product.php` | High
52 | File | `/admin/mod_room/controller.php?action=add` | High
53 | File | `/admin/network/diag_pinginterface` | High
54 | File | `/admin/Operations/Role.php` | High
55 | File | `/admin/orders/view_order.php` | High
56 | File | `/admin/pages/update_go.php` | High
57 | File | `/admin/profile.php` | High
58 | File | `/admin/reports/index.php` | High
59 | File | `/admin/sales/manage_sale.php` | High
60 | File | `/admin/service.php` | High
61 | File | `/admin/session.php` | High
62 | File | `/admin/system.php` | High
63 | File | `/admin/team_update.php` | High
64 | File | `/admin/update-rooms.php` | High
65 | File | `/admin/userprofile.php` | High
66 | File | `/admin/vacancy/index.php` | High
67 | File | `/adminapi/system/crontab/save` | High
68 | File | `/adminPage/main/autoUpdate` | High
69 | File | `/ajax.php?action=delete_category` | High
70 | File | `/ajax.php?action=delete_voting` | High
71 | File | `/ajax.php?action=load_answered` | High
72 | File | `/ajax.php?action=login` | High
73 | File | `/ajax.php?action=save_establishment` | High
74 | File | `/ajax.php?action=save_user` | High
75 | File | `/ample/app/action/edit_product.php` | High
76 | File | `/api.php` | Medium
77 | File | `/api/ai-session/` | High
78 | File | `/api/comment/add` | High
79 | File | `/api/connections` | High
80 | File | `/api/file/` | Medium
81 | File | `/api/files/recipepictures/` | High
82 | File | `/api/front/search/books` | High
83 | File | `/api/iam/tenant/resource` | High
84 | File | `/api/usage/token/` | High
85 | File | `/api/user/update` | High
86 | File | `/api/v2/schema` | High
87 | File | `/api/ZRFirmware/set_time_zone` | High
88 | File | `/api/ZRnetwork/firstLogin` | High
89 | File | `/api/ZRnetwork/ping` | High
90 | File | `/api/ZRnetwork/set_syslog` | High
91 | File | `/api/ZRQos/set_online_client` | High
92 | File | `/app/api/controller/caiji.php` | High
93 | File | `/app/api/controller/default/File.php` | High
94 | File | `/app/Domain/Dashboard/Templates/show.blade.php` | High
95 | File | `/approve_lawyer.php` | High
96 | File | `/ap_ip.cgi` | Medium
97 | File | `/article/DelectArticleById/` | High
98 | File | `/AssignmentSection/submission/upload.php` | High
99 | File | `/auth.asp` | Medium
100 | File | `/billaction.php` | High
101 | File | `/bin/boa` | Medium
102 | File | `/bin/httpd` | Medium
103 | File | `/birthing.php` | High
104 | File | `/birthing_print.php` | High
105 | File | `/boaform/admin/formgponConf` | High
106 | File | `/boaform/admin/formURL` | High
107 | File | `/boaform/formLogin` | High
108 | File | `/boaform/formWlanSetup` | High
109 | File | `/boafrm/formDiskCreateShare` | High
110 | File | `/boafrm/formLtefotaUpgradeFibocom` | High
111 | File | `/boafrm/formPortFw` | High
112 | File | `/boafrm/formSiteSurveyProfile` | High
113 | File | `/boafrm/formWlAc` | High
114 | File | `/boarders.php` | High
115 | File | `/bookingconfirm.php` | High
116 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
117 | File | `/callrec/roleAddAction.do` | High
118 | File | `/callrec/userAddAction.do` | High
119 | File | `/card_activation.sql` | High
120 | File | `/CDGServer3/workflowE/useractivate/updateorg.jsp` | High
121 | File | `/cgi-bin/addon_center.cgi` | High
122 | File | `/cgi-bin/admin/set_time.cgi` | High
123 | File | `/cgi-bin/cstecgi.cgi` | High
124 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
125 | File | `/cgi-bin/discovery.cgi` | High
126 | File | `/cgi-bin/iscsi_mgr.cgi` | High
127 | File | `/cgi-bin/isomount_mgr.cgi` | High
128 | File | `/cgi-bin/json.cgi?PingTest` | High
129 | File | `/cgi-bin/koha/opac-MARCdetail.pl` | High
130 | File | `/cgi-bin/mbox-config?method=SET&section=ptest_channel` | High
131 | File | `/cgi-bin/net_tr.cgi` | High
132 | File | `/cgi-bin/usb_device.cgi` | High
133 | File | `/cgi-bin/virtual_vol.cgi` | High
134 | File | `/cgi/file_sharing.cgi` | High
135 | File | `/change_pass/forgot_password_sql.php` | High
136 | File | `/chat/group/send` | High
137 | File | `/check_availability.php` | High
138 | File | `/class/edit/edit` | High
139 | File | `/classes/Master.php?f=delete_service` | High
140 | File | `/classes/Master.php?f=save_enrollment` | High
141 | File | `/classes/Master.php?f=save_position` | High
142 | File | `/classes/Master.php?f=save_service` | High
143 | File | `/classes/Users.php?f=delete` | High
144 | File | `/classes/Users.php?f=save` | High
145 | File | `/CMSInstall/install.aspx` | High
146 | File | `/College/login.php` | High
147 | File | `/com/esafenet/servlet/system/EncryptPolicyTypeService.java` | High
148 | File | `/common/sysFile/list` | High
149 | ... | ... | ...

There are 1322 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://blog.cloudflare.com/response-to-salesloft-drift-incident/
* https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
