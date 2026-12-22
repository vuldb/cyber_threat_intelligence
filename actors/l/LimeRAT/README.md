# LimeRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [LimeRAT](https://vuldb.com/actor/limerat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/limerat](https://vuldb.com/actor/limerat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with LimeRAT:

* [VN](https://vuldb.com/country/vn)
* [NL](https://vuldb.com/country/nl)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of LimeRAT.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.56.212.39](https://vuldb.com/ip/2.56.212.39) | ip-2-56-212-39-59599.vps.hosted-by-mvps.net | - | High
2 | [3.17.7.232](https://vuldb.com/ip/3.17.7.232) | ec2-3-17-7-232.us-east-2.compute.amazonaws.com | - | Medium
3 | [3.22.30.40](https://vuldb.com/ip/3.22.30.40) | ec2-3-22-30-40.us-east-2.compute.amazonaws.com | - | Medium
4 | [3.124.142.205](https://vuldb.com/ip/3.124.142.205) | ec2-3-124-142-205.eu-central-1.compute.amazonaws.com | - | Medium
5 | [3.125.209.94](https://vuldb.com/ip/3.125.209.94) | ec2-3-125-209-94.eu-central-1.compute.amazonaws.com | - | Medium
6 | [3.131.207.170](https://vuldb.com/ip/3.131.207.170) | ec2-3-131-207-170.us-east-2.compute.amazonaws.com | - | Medium
7 | [3.141.177.1](https://vuldb.com/ip/3.141.177.1) | ec2-3-141-177-1.us-east-2.compute.amazonaws.com | - | Medium
8 | [3.142.81.166](https://vuldb.com/ip/3.142.81.166) | ec2-3-142-81-166.us-east-2.compute.amazonaws.com | - | Medium
9 | [3.142.167.4](https://vuldb.com/ip/3.142.167.4) | ec2-3-142-167-4.us-east-2.compute.amazonaws.com | - | Medium
10 | [13.229.238.144](https://vuldb.com/ip/13.229.238.144) | ec2-13-229-238-144.ap-southeast-1.compute.amazonaws.com | - | Medium
11 | [14.184.40.239](https://vuldb.com/ip/14.184.40.239) | static.vnpt.vn | - | High
12 | [18.158.249.75](https://vuldb.com/ip/18.158.249.75) | ec2-18-158-249-75.eu-central-1.compute.amazonaws.com | - | Medium
13 | [18.192.31.165](https://vuldb.com/ip/18.192.31.165) | ec2-18-192-31-165.eu-central-1.compute.amazonaws.com | - | Medium
14 | [18.229.146.63](https://vuldb.com/ip/18.229.146.63) | ec2-18-229-146-63.sa-east-1.compute.amazonaws.com | - | Medium
15 | [18.229.248.167](https://vuldb.com/ip/18.229.248.167) | ec2-18-229-248-167.sa-east-1.compute.amazonaws.com | - | Medium
16 | [18.231.93.153](https://vuldb.com/ip/18.231.93.153) | ec2-18-231-93-153.sa-east-1.compute.amazonaws.com | - | Medium
17 | [20.199.13.167](https://vuldb.com/ip/20.199.13.167) | - | - | High
18 | [20.231.17.198](https://vuldb.com/ip/20.231.17.198) | - | - | High
19 | ... | ... | ... | ...

There are 74 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _LimeRAT_. This data is unique as it uses our predictive model for actor profiling.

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

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by LimeRAT. This data is unique as it uses our predictive model for actor profiling.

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

* https://bazaar.abuse.ch/sample/5ec2650940db1e24271b84e5553d8454f17a7c99cbb36579aa843aa09798efe3/
* https://bazaar.abuse.ch/sample/93a09a5ecefc75e6fda23d83deffeffddf544da2103a75422e768d26cfe9ee7f/
* https://lab52.io/blog/apt-c-36-from-njrat-to-apt-c-36/
* https://threatfox.abuse.ch
* https://urlhaus.abuse.ch/url/3633645/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
