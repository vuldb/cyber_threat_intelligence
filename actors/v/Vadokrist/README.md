# Vadokrist - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Vadokrist](https://vuldb.com/actor/vadokrist). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/vadokrist](https://vuldb.com/actor/vadokrist)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Vadokrist:

* [BR](https://vuldb.com/country/br)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Vadokrist.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [104.41.26.216](https://vuldb.com/ip/104.41.26.216) | - | - | High
2 | [104.41.41.216](https://vuldb.com/ip/104.41.41.216) | - | - | High
3 | [104.41.47.53](https://vuldb.com/ip/104.41.47.53) | - | - | High
4 | ... | ... | ... | ...

There are 7 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Vadokrist_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-37, CWE-44 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80, CWE-87 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-267, CWE-269, CWE-272, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 25 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Vadokrist. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.claude/settings.json` | High
2 | File | `/acp` | Low
3 | File | `/admin/edit_posts.php` | High
4 | File | `/admin/index2.html` | High
5 | File | `/api/global/users` | High
6 | File | `/api/localsend/v2/prepare-upload` | High
7 | File | `/api/queries/preview` | High
8 | File | `/api/smartfilters/testexecutions` | High
9 | File | `/api/v1/challenges//solves` | High
10 | File | `/api/v1/serve/awel/flow/import` | High
11 | File | `/api/v1/teams/{team_id}/members` | High
12 | File | `/api/w/{workspace}/workspaces/get_settings` | High
13 | File | `/api/wizard/getDualbandSync` | High
14 | File | `/backend/app/api/v1/module_common/file/controller.py` | High
15 | File | `/bin/httpd` | Medium
16 | File | `/boafrm/formNtp` | High
17 | File | `/boafrm/formPortFw` | High
18 | File | `/cgi-bin/cstecgi.cgi` | High
19 | File | `/cgi-bin/DownloadCfg/RouterCfm.jpg` | High
20 | File | `/cgi-bin/local_backup_mgr.cgi` | High
21 | File | `/config/compare///show` | High
22 | File | `/daily-attendance-report.php` | High
23 | File | `/database?action=GetDatabaseAccess` | High
24 | File | `/delete` | Low
25 | File | `/DXR.axd` | Medium
26 | File | `/engines/_configure` | High
27 | File | `/fs` | Low
28 | File | `/func3.php` | Medium
29 | File | `/geoserver/wms` | High
30 | File | `/goform/CertLocalPrecreate` | High
31 | ... | ... | ...

There are 266 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://github.com/eset/malware-ioc/tree/master/vadokrist

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
