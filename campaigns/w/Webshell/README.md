# Webshell - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Webshell_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Webshell:

* [US](https://vuldb.com/country/us)
* [CH](https://vuldb.com/country/ch)
* [CN](https://vuldb.com/country/cn)
* ...

There are 24 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Webshell or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Unknown](https://vuldb.com/actor/unknown) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Webshell.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [20.48.232.178](https://vuldb.com/ip/20.48.232.178) | - | [Unknown](https://vuldb.com/actor/unknown) | High
2 | [20.215.65.23](https://vuldb.com/ip/20.215.65.23) | - | [Unknown](https://vuldb.com/actor/unknown) | High
3 | [45.135.229.179](https://vuldb.com/ip/45.135.229.179) | ipcore3.example.com | [Unknown](https://vuldb.com/actor/unknown) | High
4 | ... | ... | ... | ...

There are 10 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Webshell. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 19 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Webshell. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- src/main/java/com/rymcu/forest/web/api/user/UserInfoController.java` | High
2 | File | `.FBCIndex` | Medium
3 | File | `/.ssh/authorized_keys` | High
4 | File | `/add_result.php` | High
5 | File | `/add_student/` | High
6 | File | `/admin/yesterday-reg-users.php` | High
7 | File | `/anony/mjpg.cgi` | High
8 | File | `/api/` | Low
9 | File | `/api/backend/ext/import-data/import-channel` | High
10 | File | `/api/monitor-api/alarm/previewData` | High
11 | File | `/api/RecordingList/DownloadRecord?file=` | High
12 | File | `/api/smartfilters/testexecutions` | High
13 | File | `/application/models/Crud_model.php` | High
14 | File | `/authenticate.php` | High
15 | File | `/bin.rar` | Medium
16 | File | `/bin/httpd` | Medium
17 | File | `/boaform/formgponConf` | High
18 | File | `/boaform/formLoopBack` | High
19 | File | `/boaform/formPing` | High
20 | File | `/boaform/formPing6` | High
21 | File | `/boaform/formSamba` | High
22 | File | `/boaform/formWlanSetup` | High
23 | File | `/boafrm/formBridgeVlan` | High
24 | File | `/boafrm/formDateReboot` | High
25 | File | `/boafrm/formDhcpv6s` | High
26 | File | `/boafrm/formIpQoS` | High
27 | File | `/boafrm/formLteSetup` | High
28 | File | `/boafrm/formNewSchedule` | High
29 | File | `/boafrm/formOpMode` | High
30 | File | `/boafrm/formVpnConfigSetup` | High
31 | File | `/boafrm/formWlAc` | High
32 | File | `/boafrm/formWlEncrypt` | High
33 | File | `/boafrm/formWsc` | High
34 | File | `/C6/Jhsoft.Web.officesupply/OfficeSupplyTypeRight.aspx` | High
35 | File | `/cache/backup/` | High
36 | File | `/cameras/XXXX/clips` | High
37 | File | `/category.php` | High
38 | File | `/cgi-bin` | Medium
39 | File | `/cgi-bin/monitor.php` | High
40 | File | `/cgi-bin/UploadCfg` | High
41 | File | `/ConcertTicketReservationSystem-master/login.php` | High
42 | File | `/ConcertTicketReservationSystem-master/process_search.php` | High
43 | File | `/connect/authorize` | High
44 | File | `/cp/available.php` | High
45 | File | `/cwp_{SESSION_HASH}/admin/loader_ajax.php` | High
46 | File | `/data/vendor/tcl` | High
47 | File | `/dayrui/My/View/main.html` | High
48 | File | `/debug/pprof` | Medium
49 | File | `/defUser/pageUser` | High
50 | File | `/delmemberinfo.php` | High
51 | File | `/device.rsp?opt=sys&cmd=___S_O_S_T_R_E_A_MAX___` | High
52 | File | `/DLSnap` | Low
53 | File | `/etc/postfix/sender_login` | High
54 | File | `/exec/` | Low
55 | File | `/fs` | Low
56 | File | `/goform/CertLocalPrecreate` | High
57 | File | `/goform/ConfigExceptMSN` | High
58 | File | `/goform/formNatStaticMap` | High
59 | File | `/goform/formRemoteControl` | High
60 | File | `/goform/GstDhcpSetSer` | High
61 | ... | ... | ...

There are 535 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://isc.sans.edu/diary/32874
* https://us-cert.cisa.gov/ncas/analysis-reports/ar21-055a

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
