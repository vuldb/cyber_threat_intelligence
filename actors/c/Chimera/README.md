# Chimera - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Chimera](https://vuldb.com/actor/chimera). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/chimera](https://vuldb.com/actor/chimera)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Chimera:

* [VN](https://vuldb.com/country/vn)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Chimera.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [1.3.35.342](https://vuldb.com/ip/1.3.35.342) | - | - | High
2 | [5.254.64.234](https://vuldb.com/ip/5.254.64.234) | - | - | High
3 | [5.254.112.226](https://vuldb.com/ip/5.254.112.226) | - | - | High
4 | [14.229.140.66](https://vuldb.com/ip/14.229.140.66) | static.vnpt.vn | - | High
5 | ... | ... | ... | ...

There are 16 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Chimera_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-266, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Chimera. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin#themes` | High
2 | File | `/admin.php` | Medium
3 | File | `/admin/?page=bike` | High
4 | File | `/admin/about-us.php` | High
5 | File | `/admin/article.php?a=mod` | High
6 | File | `/admin/change-image.php` | High
7 | File | `/admin/controller/student_controller.php` | High
8 | File | `/admin/delete-user.php` | High
9 | File | `/Admin/mode.php` | High
10 | File | `/admin/patient_action.php` | High
11 | File | `/admin/plugin.php` | High
12 | File | `/admin/product/combinations/update` | High
13 | File | `/admin/singlelogin.php?submit=1` | High
14 | File | `/adminPage/www/addOver` | High
15 | File | `/admin_class.php` | High
16 | File | `/admin_ping.htm` | High
17 | File | `/adposition/queryAll` | High
18 | File | `/ample/app/action/edit_product.php` | High
19 | File | `/api/agents` | Medium
20 | File | `/api/esps` | Medium
21 | File | `/api/log` | Medium
22 | File | `/api/products_handler.php?action=save` | High
23 | File | `/api/server/shutdown` | High
24 | File | `/api/v1/askPMI` | High
25 | File | `/api/v2/serve/awel/flow/import` | High
26 | File | `/App/Tpl/Admin/Default/Channel/index.html.Attackers` | High
27 | File | `/authz/users` | Medium
28 | File | `/bidnow.php` | Medium
29 | File | `/book_edit_do.html` | High
30 | File | `/BRS_top.html` | High
31 | File | `/c6/Jhsoft.Web.projectmanage/TaskManage/AddTask.aspx/?Type=add` | High
32 | File | `/cart.php` | Medium
33 | File | `/cgi-bin/cstecgi.cgi` | High
34 | File | `/cgi-bin/dispatcher.cgi` | High
35 | File | `/cgi-bin/logs_smtp.cgi` | High
36 | File | `/cgi-bin/mainfunction.cgi` | High
37 | File | `/cgi-bin/mainfunction.cgi/uploadlangs` | High
38 | File | `/cgi-bin/uplinkeditor.cgi` | High
39 | File | `/cgi/iux_set.cgi` | High
40 | File | `/cgi/timepro.cgi` | High
41 | File | `/client/api/json/v2/nfareports/compareReport` | High
42 | File | `/cluster/local/config` | High
43 | File | `/cms/collect/getPages` | High
44 | File | `/customer/` | Medium
45 | File | `/download/` | Medium
46 | File | `/edit-photo` | Medium
47 | File | `/en-US/static/` | High
48 | File | `/etc/emDaemon/mosquitto.conf` | High
49 | File | `/etc/shadow` | Medium
50 | File | `/EXCU_SHELL` | Medium
51 | ... | ... | ...

There are 448 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://cycraft.com/download/%5BTLP-White%5D20200415%20Chimera_V4.1.pdf
* https://vxug.fakedoma.in/archive/APTs/2021/2021.01.12/Chimera.pdf

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
