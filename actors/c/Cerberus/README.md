# Cerberus - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Cerberus](https://vuldb.com/actor/cerberus). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/cerberus](https://vuldb.com/actor/cerberus)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Cerberus:

* [NL](https://vuldb.com/country/nl)
* [KE](https://vuldb.com/country/ke)
* [US](https://vuldb.com/country/us)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Cerberus.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [1.5.0.9](https://vuldb.com/ip/1.5.0.9) | - | - | High
2 | [91.210.169.114](https://vuldb.com/ip/91.210.169.114) | 490023-cc75354.tmweb.ru | - | High
3 | [161.117.85.153](https://vuldb.com/ip/161.117.85.153) | - | - | High
4 | ... | ... | ... | ...

There are 2 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Cerberus_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-294 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
5 | ... | ... | ... | ...

There are 17 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Cerberus. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.travis.yml` | Medium
2 | File | `/.env` | Low
3 | File | `/admin.php` | Medium
4 | File | `/admin/subnets/ripe-query.php` | High
5 | File | `/api/front/search/books` | High
6 | File | `/api/mjkj-chat/chat/mng/update/questionCou` | High
7 | File | `/application/index/controller/Screen.php` | High
8 | File | `/apply.cgi` | Medium
9 | File | `/core/conditions/AbstractWrapper.java` | High
10 | File | `/debug/pprof` | Medium
11 | File | `/export` | Low
12 | File | `/file?action=download&file` | High
13 | File | `/goform/aspForm` | High
14 | File | `/hardware` | Medium
15 | File | `/librarian/bookdetails.php` | High
16 | File | `/medical/inventories.php` | High
17 | File | `/monitoring` | Medium
18 | File | `/opt/zimbra/jetty/webapps/zimbra/public` | High
19 | File | `/plugin/LiveChat/getChat.json.php` | High
20 | File | `/plugins/servlet/audit/resource` | High
21 | File | `/plugins/servlet/project-config/PROJECT/roles` | High
22 | File | `/replication` | Medium
23 | File | `/RestAPI` | Medium
24 | File | `/tmp/speedtest_urls.xml` | High
25 | File | `/tmp/zarafa-vacation-*` | High
26 | File | `/uncpath/` | Medium
27 | ... | ... | ...

There are 227 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://bazaar.abuse.ch/sample/a52d2105d680d029f9cc5c9c77f639e47ae520e41ce7294bbad77b8f2931796a/
* https://research.checkpoint.com/2020/mobile-as-attack-vector-using-mdm/
* https://www.anomali.com/blog/leashing-cerberus#When:15:16:00Z
* https://www.threat.rip/file/dc750d8034b44e722bb268691ad91b5274f382299c09f70b4022c6151d6a8d99/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
