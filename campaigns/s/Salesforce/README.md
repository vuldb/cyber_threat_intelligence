# Salesforce - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Salesforce_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Salesforce:

* [US](https://vuldb.com/country/us)
* [VN](https://vuldb.com/country/vn)
* [CH](https://vuldb.com/country/ch)
* ...

There are 4 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Salesforce or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | High
2 | [UNC6040](https://vuldb.com/actor/unc6040) | High
3 | [UNC6395](https://vuldb.com/actor/unc6395) | High
4 | ... | ...

There are 1 more actor items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Salesforce.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [44.215.108.109](https://vuldb.com/ip/44.215.108.109) | ec2-44-215-108-109.compute-1.amazonaws.com | [UNC6395](https://vuldb.com/actor/unc6395) | Medium
2 | [54.251.184.9](https://vuldb.com/ip/54.251.184.9) | ec2-54-251-184-9.ap-southeast-1.compute.amazonaws.com | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | Medium
3 | [88.216.68.137](https://vuldb.com/ip/88.216.68.137) | ip-88-216-68-137.010.ptr.cherryservers.net | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | High
4 | [109.70.100.68](https://vuldb.com/ip/109.70.100.68) | tor-exit-anonymizer.appliedprivacy.net | [UNC6040](https://vuldb.com/actor/unc6040) | High
5 | [109.70.100.71](https://vuldb.com/ip/109.70.100.71) | tor-exit-anonymizer.appliedprivacy.net | [UNC6040](https://vuldb.com/actor/unc6040) | High
6 | ... | ... | ... | ...

There are 21 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Salesforce. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Salesforce. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/3/ucenter_api/code/register_nodb.php` | High
2 | File | `/?Page=Node&OBJ=/System/AdvancedSettings/DeviceSettings/MiscSettings` | High
3 | File | `/abs.php` | Medium
4 | File | `/academy/tutor/filter` | High
5 | File | `/account/forgotpassword` | High
6 | File | `/accounts_con/register_account` | High
7 | File | `/add-category.php` | High
8 | File | `/addpayment.php` | High
9 | File | `/admin/` | Low
10 | File | `/admin/?page=inventory/view_inventory&id=2` | High
11 | File | `/admin/?page=reports` | High
12 | File | `/admin/aboutus.php` | High
13 | File | `/admin/admin_user.php` | High
14 | File | `/admin/ad_list.php?action=pass` | High
15 | File | `/admin/ajax.php?action=login` | High
16 | File | `/admin/app/service_crud.php` | High
17 | File | `/admin/app/soulwinning_crud.php` | High
18 | File | `/admin/app/web_crud.php` | High
19 | File | `/admin/article/list` | High
20 | File | `/admin/assign_save.php` | High
21 | File | `/admin/ballot_up.php` | High
22 | File | `/admin/bookings/view_details.php` | High
23 | File | `/admin/bwdates-passreports-details.php` | High
24 | File | `/admin/confirm.php` | High
25 | File | `/admin/department/add` | High
26 | File | `/admin/edit_teacher.php` | High
27 | File | `/admin/eligibility.php` | High
28 | File | `/admin/expense_report.php` | High
29 | File | `/admin/fetch_product_details.php` | High
30 | File | `/admin/index.php` | High
31 | File | `/admin/key.php` | High
32 | File | `/admin/maintenance/manage_department.php` | High
33 | File | `/admin/manage-art-medium.php` | High
34 | File | `/admin/pages/list` | High
35 | File | `/admin/profile.php` | High
36 | File | `/admin/sales/invoices/mass-update/state` | High
37 | File | `/admin/system.php` | High
38 | File | `/adminPage/main/autoUpdate` | High
39 | File | `/adms/admin/?page=vehicles/view_transaction` | High
40 | File | `/ajax.php?action=save_establishment` | High
41 | File | `/ample/app/action/edit_product.php` | High
42 | File | `/api/front/search/books` | High
43 | File | `/api/language` | High
44 | File | `/api/system/upload-logo` | High
45 | File | `/api/user/update` | High
46 | File | `/api/v1/report/summary/` | High
47 | File | `/api/v1/snapshots` | High
48 | File | `/api/v2/schema` | High
49 | File | `/api/ZRFirmware/set_time_zone` | High
50 | File | `/api/ZRnetwork/firstLogin` | High
51 | File | `/api/ZRnetwork/firstSetup_wifi` | High
52 | File | `/api/ZRnetwork/ping` | High
53 | File | `/api/ZRnetwork/set_syslog` | High
54 | File | `/api/ZRQos/set_online_client` | High
55 | File | `/app/Domain/Dashboard/Templates/show.blade.php` | High
56 | File | `/ap_ip.cgi` | Medium
57 | File | `/article/DelectArticleById/` | High
58 | File | `/AssignmentSection/submission/upload.php` | High
59 | File | `/auth/realms/default/protocol/openid-connect/logout` | High
60 | File | `/auth/user/all.api` | High
61 | File | `/authenticate.php` | High
62 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
63 | File | `/base/api/v1.0/systemSettings/db_migrate_setting/` | High
64 | File | `/bilal/normal/delete_stud.php` | High
65 | File | `/bilal/normal/pay_report.php` | High
66 | File | `/bin/boa` | Medium
67 | File | `/bin/httpd` | Medium
68 | File | `/birthing_print.php` | High
69 | File | `/boafrm/formDiskCreateShare` | High
70 | File | `/boafrm/formIpQoS` | High
71 | File | `/boafrm/formPortFw` | High
72 | File | `/boafrm/formWlAc` | High
73 | File | `/callrec/searchAction.do` | High
74 | File | `/callrec/userAddAction.do` | High
75 | File | `/cancel.php` | Medium
76 | File | `/cgi-bin/app_mgr.cgi` | High
77 | File | `/cgi-bin/cstecgi.cgi` | High
78 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
79 | File | `/cgi-bin/ExportAllSettings.cgi` | High
80 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
81 | File | `/cgi-bin/uploadVpn.cgi` | High
82 | File | `/change_pass/forgot_password_sql.php` | High
83 | File | `/class/edit/edit` | High
84 | File | `/classes/Master.php?f=delete_service` | High
85 | File | `/classes/Master.php?f=save_enrollment` | High
86 | File | `/classes/Master.php?f=save_position` | High
87 | File | `/classes/Users.php?f=save` | High
88 | File | `/cloudstore/ecode/setup/ecology_dev.zip` | High
89 | File | `/College/login.php` | High
90 | File | `/com/esafenet/servlet/service/processsign/AutoSignService.java` | High
91 | File | `/com/esafenet/servlet/system/EncryptPolicyTypeService.java` | High
92 | File | `/config/getuser` | High
93 | File | `/contact.php` | Medium
94 | File | `/control/activate.php` | High
95 | File | `/control/register_case.php` | High
96 | File | `/controllers/control.php` | High
97 | File | `/create_profile` | High
98 | File | `/crm/login.php` | High
99 | File | `/dashboard/admin/submit_payments.php` | High
100 | File | `/dayrui/My/View/main.html` | High
101 | File | `/ddns.asp` | Medium
102 | File | `/department_viewmore.php` | High
103 | File | `/dets/index.php` | High
104 | File | `/dev-api/cms/file/upload` | High
105 | File | `/doc.html` | Medium
106 | File | `/download/image` | High
107 | File | `/drug_recommender/Admin/edit_user.php` | High
108 | File | `/druid/index.html` | High
109 | File | `/dws/api/` | Medium
110 | File | `/Edit/php/upload_json.php` | High
111 | File | `/editbrand.php` | High
112 | File | `/editor/index.php` | High
113 | File | `/endpoint/add-guest.php` | High
114 | File | `/endpoint/add-task.php` | High
115 | File | `/endpoint/delete-mark.php` | High
116 | File | `/endpoint/update-tracker.php` | High
117 | File | `/event/admin/?page=user/list` | High
118 | File | `/exchange/attachment/upload` | High
119 | ... | ... | ...

There are 1051 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://blog.cloudflare.com/response-to-salesloft-drift-incident/
* https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift/
* https://www.reco.ai/blog/inside-the-shinyhunters-experience-cloud-campaign-iocs-detection-logic-and-whats-at-risk
* https://www.recordedfuture.com/blog/salesforce-gainsight-security-incident

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
