# ShinyHunters - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [ShinyHunters](https://vuldb.com/actor/shinyhunters). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/shinyhunters](https://vuldb.com/actor/shinyhunters)

## Campaigns

The following _campaigns_ are known and can be associated with ShinyHunters:

* CVE-2026-35273
* Oracle PeopleSoft
* Salesforce Experience Cloud Site

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with ShinyHunters:

* [CH](https://vuldb.com/country/ch)
* [VN](https://vuldb.com/country/vn)
* [DE](https://vuldb.com/country/de)
* ...

There are 8 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of ShinyHunters.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.47.87.202](https://vuldb.com/ip/5.47.87.202) | - | - | High
2 | [37.19.210.21](https://vuldb.com/ip/37.19.210.21) | unn-37-19-210-21.datapacket.com | - | High
3 | [37.19.210.34](https://vuldb.com/ip/37.19.210.34) | unn-37-19-210-34.datapacket.com | - | High
4 | [45.86.221.146](https://vuldb.com/ip/45.86.221.146) | - | - | High
5 | [45.134.140.144](https://vuldb.com/ip/45.134.140.144) | unn-45-134-140-144.datapacket.com | - | High
6 | [45.134.142.200](https://vuldb.com/ip/45.134.142.200) | unn-45-134-142-200.datapacket.com | - | High
7 | [45.155.91.99](https://vuldb.com/ip/45.155.91.99) | - | - | High
8 | [54.251.184.9](https://vuldb.com/ip/54.251.184.9) | ec2-54-251-184-9.ap-southeast-1.compute.amazonaws.com | Salesforce Experience Cloud Site | Medium
9 | [66.63.167.147](https://vuldb.com/ip/66.63.167.147) | 66.63.167.147.static.quadranet.com | - | High
10 | [66.115.189.247](https://vuldb.com/ip/66.115.189.247) | - | - | High
11 | [79.127.217.44](https://vuldb.com/ip/79.127.217.44) | unn-79-127-217-44.datapacket.com | - | High
12 | [87.249.134.11](https://vuldb.com/ip/87.249.134.11) | unn-87-249-134-11.datapacket.com | - | High
13 | [88.216.68.137](https://vuldb.com/ip/88.216.68.137) | ip-88-216-68-137.010.ptr.cherryservers.net | Salesforce Experience Cloud Site | High
14 | [93.115.0.49](https://vuldb.com/ip/93.115.0.49) | - | - | High
15 | [94.154.32.160](https://vuldb.com/ip/94.154.32.160) | - | - | High
16 | [94.156.167.237](https://vuldb.com/ip/94.156.167.237) | - | - | High
17 | [96.44.191.140](https://vuldb.com/ip/96.44.191.140) | 96.44.191.140.static.quadranet.com | - | High
18 | ... | ... | ... | ...

There are 67 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _ShinyHunters_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80, CWE-87 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by ShinyHunters. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?explorer/upload/serverDownload` | High
2 | File | `/admin` | Low
3 | File | `/admin.php` | Medium
4 | File | `/admin/ajax.php?action=get_cart_items` | High
5 | File | `/admin/mensproductdeletequery.php` | High
6 | File | `/admin/templets_one_edit.php` | High
7 | File | `/adplanet/PlanetUser` | High
8 | File | `/api/ce/submit` | High
9 | File | `/api/chat/completions` | High
10 | File | `/api/debug/pprof/*` | High
11 | File | `/api/entries/bazarlist` | High
12 | File | `/api/icon/getDynamicIcon` | High
13 | File | `/api/query/sql` | High
14 | File | `/api/tools/ogc/sld` | High
15 | File | `/api/v1/notification` | High
16 | File | `/api/v1/read` | Medium
17 | File | `/api/v1/server` | High
18 | File | `/app/admin/controller/file/File.php` | High
19 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
20 | File | `/auth/saml/callback` | High
21 | File | `/auth/signup` | Medium
22 | File | `/bin/httpd` | Medium
23 | File | `/bin/ioos` | Medium
24 | File | `/boaform/formSamba` | High
25 | File | `/boafrm/formIMEISetup` | High
26 | File | `/business/qnaire/upload.jsp` | High
27 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
28 | File | `/centrosnet/ultralogin.php` | High
29 | File | `/cgi-bin/admin/testserver.cgi` | High
30 | File | `/cgi-bin/cgiServer.exx` | High
31 | File | `/cgi-bin/cstecgi.cgi` | High
32 | File | `/cgi-bin/logs_smtp.cgi` | High
33 | File | `/cgi-bin/sysconf.cgi` | High
34 | File | `/cgi-bin/system_mgr.cgi` | High
35 | File | `/clientApi/order/detail` | High
36 | File | `/details.php` | Medium
37 | File | `/dev/random` | Medium
38 | File | `/endpoint/delete-mark.php` | High
39 | File | `/etc/frr` | Medium
40 | File | `/files/` | Low
41 | File | `/fs` | Low
42 | File | `/fs2/bin/iscm` | High
43 | File | `/general/address/private/address/query/delete.php` | High
44 | File | `/git-hooks/pre-commit` | High
45 | File | `/goform/change_password_process` | High
46 | File | `/goform/form2WlanBasicSetup.cgi` | High
47 | File | `/goform/formWlSiteSurvey` | High
48 | ... | ... | ...

There are 414 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://cloud.google.com/blog/topics/threat-intelligence/shinyhunters-targets-education-sector-oracle-exploit/
* https://exchange.xforce.ibmcloud.com/report/details/guid:c4d6e4ae5d464babbd3c0bdbed2861d9
* https://www.decryptiondigest.com/blog/shinyhunters-medtronic-adt-vishing-salesforce-breach
* https://www.microsoft.com/en-us/security/blog/2026/07/13/defending-saas-based-applications-against-shinyhunters-oauth-abuse/
* https://www.reco.ai/blog/inside-the-shinyhunters-experience-cloud-campaign-iocs-detection-logic-and-whats-at-risk
* https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/threat-advisory-snowflake-data-breach-impacts-its-clients/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
