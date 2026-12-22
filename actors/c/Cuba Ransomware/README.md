# Cuba Ransomware - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Cuba Ransomware](https://vuldb.com/actor/cuba_ransomware). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/cuba_ransomware](https://vuldb.com/actor/cuba_ransomware)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Cuba Ransomware:

* [VN](https://vuldb.com/country/vn)
* [US](https://vuldb.com/country/us)
* [LU](https://vuldb.com/country/lu)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Cuba Ransomware.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [10.13.102.1](https://vuldb.com/ip/10.13.102.1) | - | - | High
2 | [10.13.102.58](https://vuldb.com/ip/10.13.102.58) | - | - | High
3 | [10.14.100.20](https://vuldb.com/ip/10.14.100.20) | - | - | High
4 | [10.133.78.41](https://vuldb.com/ip/10.133.78.41) | - | - | High
5 | [23.160.193.145](https://vuldb.com/ip/23.160.193.145) | server1.wlook.com | - | High
6 | [23.227.198.246](https://vuldb.com/ip/23.227.198.246) | 23-227-198-246.static.hvvc.us | - | High
7 | [31.44.184.84](https://vuldb.com/ip/31.44.184.84) | - | - | High
8 | [31.44.184.100](https://vuldb.com/ip/31.44.184.100) | - | - | High
9 | [31.184.192.44](https://vuldb.com/ip/31.184.192.44) | - | - | High
10 | [31.184.194.42](https://vuldb.com/ip/31.184.194.42) | - | - | High
11 | [31.184.198.74](https://vuldb.com/ip/31.184.198.74) | - | - | High
12 | [31.184.198.80](https://vuldb.com/ip/31.184.198.80) | directingme.com | - | High
13 | [31.184.198.82](https://vuldb.com/ip/31.184.198.82) | harms.directingme.com | - | High
14 | [31.184.198.83](https://vuldb.com/ip/31.184.198.83) | - | - | High
15 | [31.184.198.84](https://vuldb.com/ip/31.184.198.84) | - | - | High
16 | ... | ... | ... | ...

There are 60 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Cuba Ransomware_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-41 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-264, CWE-266, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 26 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Cuba Ransomware. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `.authlie` | Medium
3 | File | `/add-product.php` | High
4 | File | `/admin/?page=reports` | High
5 | File | `/admin/AdminLogin.php` | High
6 | File | `/admin/ajax.php?action=confirm_order` | High
7 | File | `/admin/ajax.php?action=delete_menu` | High
8 | File | `/admin/category/cate-edit-run.php` | High
9 | File | `/admin/content/editor` | High
10 | File | `/admin/customermanagementframework/customers/list` | High
11 | File | `/admin/index.php` | High
12 | File | `/admin/manage_model.php` | High
13 | File | `/admin/network/diag_nslookup` | High
14 | File | `/admin/product/manage.php` | High
15 | File | `/admin/search_staff_to_assign_pc.php` | High
16 | File | `/admin/view-appointment.php` | High
17 | File | `/admin/view-user-queries.php` | High
18 | File | `/admin/view_order.php` | High
19 | File | `/adms/admin/?page=user/manage_user` | High
20 | File | `/ajax.php?action=load_answered` | High
21 | File | `/allreaders.html` | High
22 | File | `/api/events/in` | High
23 | File | `/api/queues` | Medium
24 | File | `/api/search-source/connectors/mcp/test` | High
25 | File | `/api/ZRnetwork/firstSetup_wifi` | High
26 | File | `/api/ZRnetwork/set_passwd` | High
27 | File | `/api/ZRQos/set_online_client` | High
28 | File | `/app/server.js` | High
29 | File | `/application/controllers/admin/Dashboard.php` | High
30 | File | `/apply.cgi` | Medium
31 | File | `/backend/app/plugin/init_app.py` | High
32 | File | `/bin/httpd` | Medium
33 | File | `/Blood/A+.php` | High
34 | File | `/boaform/formLoopBack` | High
35 | File | `/boaform/wlan_basic_set.cgi` | High
36 | File | `/boafrm/formParentControl` | High
37 | File | `/boafrm/formPortFw` | High
38 | File | `/boafrm/formReflashClientTbl` | High
39 | File | `/callrec/audio.jsp` | High
40 | File | `/callrec/userAddAction.do` | High
41 | File | `/CDGServer3/workflowE/useractivate/updateorg.jsp` | High
42 | File | `/cgi-bin/cstecgi.cgi` | High
43 | File | `/cgi-bin/luci/api/auth` | High
44 | File | `/cgi-bin/mainfunction.cgi/uploadlangs` | High
45 | File | `/classes/Users.php?f=save` | High
46 | File | `/collection/` | Medium
47 | File | `/commons/file-editor-save` | High
48 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1` | High
49 | File | `/dayrui/Fcms/View/system_log.html` | High
50 | File | `/dev-api/cms/file/read` | High
51 | File | `/drivers/tty/serial/serial_core.c` | High
52 | File | `/drug_recommender/Admin/change_password` | High
53 | File | `/Easy7/apps/WebService/ImportSystemConfiguration.jsp` | High
54 | File | `/en/player/activex_pal.asp` | High
55 | File | `/etc/passwd` | Medium
56 | File | `/forCYS.php` | Medium
57 | File | `/fos/admin/ajax.php?action=confirm_order` | High
58 | File | `/getTeacherList` | High
59 | File | `/global/code/actions.php` | High
60 | ... | ... | ...

There are 521 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://securelist.com/cuba-ransomware/110533/
* https://www.cisa.gov/uscert/ncas/alerts/aa22-335a

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
