# Salesforce Experience Cloud Site - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Salesforce Experience Cloud Site_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Salesforce Experience Cloud Site:

* [VN](https://vuldb.com/country/vn)
* [SG](https://vuldb.com/country/sg)
* [RU](https://vuldb.com/country/ru)

## Actors

These _actors_ are associated with Salesforce Experience Cloud Site or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Salesforce Experience Cloud Site.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [54.251.184.9](https://vuldb.com/ip/54.251.184.9) | ec2-54-251-184-9.ap-southeast-1.compute.amazonaws.com | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | Medium
2 | [88.216.68.137](https://vuldb.com/ip/88.216.68.137) | ip-88-216-68-137.010.ptr.cherryservers.net | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | High
3 | [138.199.60.10](https://vuldb.com/ip/138.199.60.10) | - | [ShinyHunters](https://vuldb.com/actor/shinyhunters) | High
4 | ... | ... | ... | ...

There are 1 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Salesforce Experience Cloud Site. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 23 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Salesforce Experience Cloud Site. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?explorer/upload/serverDownload` | High
2 | File | `/add-subject.php` | High
3 | File | `/addclient1.php` | High
4 | File | `/admin` | Low
5 | File | `/admin.php` | Medium
6 | File | `/admin/?page=user/manage_user&id=3` | High
7 | File | `/admin/ajax.php?action=get_cart_items` | High
8 | File | `/admin/bookings/view_booking.php` | High
9 | File | `/admin/cms/material/add` | High
10 | File | `/admin/content/editor` | High
11 | File | `/admin/delete_members.php` | High
12 | File | `/admin/edit-category.php` | High
13 | File | `/admin/home.php?con=add` | High
14 | File | `/admin/maintenance/manage_category.php` | High
15 | File | `/admin/manage-art-medium.php` | High
16 | File | `/admin/modules/student/index.php` | High
17 | File | `/admin/orders/view_order.php` | High
18 | File | `/admin/pages/list` | High
19 | File | `/admin/templets_one_edit.php` | High
20 | File | `/admin/update_s3.php` | High
21 | File | `/admin/vacancy/index.php` | High
22 | File | `/administrator/index.php` | High
23 | File | `/adms/admin/?page=user/manage_user` | High
24 | File | `/api/ce/submit` | High
25 | File | `/api/chat/completions` | High
26 | File | `/api/controllers/admin/app/ComboController.php` | High
27 | File | `/api/debug/pprof/*` | High
28 | File | `/api/language` | High
29 | File | `/api/smartfilters/testexecutions` | High
30 | File | `/api/social_post_attachments` | High
31 | File | `/api/system/upload-logo` | High
32 | File | `/app/admin-notices/features/class-view.php` | High
33 | File | `/app/admin/controller/file/File.php` | High
34 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
35 | File | `/attribute/queryAll` | High
36 | File | `/auth/saml/callback` | High
37 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
38 | File | `/bin/goahead` | Medium
39 | File | `/bin/ioos` | Medium
40 | File | `/bishe/register` | High
41 | File | `/boafrm/formRoute` | High
42 | File | `/boafrm/formSysCmd` | High
43 | File | `/boafrm/formWirelessTbl` | High
44 | File | `/boafrm/formWsc` | High
45 | File | `/booking/show_bookings/` | High
46 | File | `/BSIT2.php` | Medium
47 | File | `/business/qnaire/upload.jsp` | High
48 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
49 | File | `/categoryvalue.php` | High
50 | File | `/centrosnet/ultralogin.php` | High
51 | File | `/cgi-bin/adm.cgi` | High
52 | File | `/cgi-bin/admin/testserver.cgi` | High
53 | File | `/cgi-bin/app_mgr.cgi` | High
54 | File | `/cgi-bin/cstecgi.cgi` | High
55 | File | `/cgi-bin/login.cgi` | High
56 | File | `/cgi-bin/logs_smtp.cgi` | High
57 | File | `/cgi-bin/network_mgr.cgi` | High
58 | File | `/cgi-bin/settings-firewall.cgi` | High
59 | File | `/cgi-bin/wireless.cgi` | High
60 | File | `/classes/Master.php?f=delete_inquiry` | High
61 | File | `/cloudstore/ecode/setup/ecology_dev.zip` | High
62 | File | `/config/getuser` | High
63 | File | `/connect/authorize` | High
64 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1` | High
65 | File | `/dashboard/admin/change_s_pwd.php` | High
66 | File | `/details.php` | Medium
67 | File | `/dev/random` | Medium
68 | File | `/Doctor/delete_user_appointment_request.php` | High
69 | File | `/download/.metube/cookies.txt` | High
70 | ... | ... | ...

There are 615 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.reco.ai/blog/inside-the-shinyhunters-experience-cloud-campaign-iocs-detection-logic-and-whats-at-risk

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
