# DarkVNC - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _DarkVNC_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with DarkVNC:

* [RU](https://vuldb.com/country/ru)
* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* ...

There are 3 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with DarkVNC or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [DarkVNC](https://vuldb.com/actor/darkvnc) | High
2 | [TA551](https://vuldb.com/actor/ta551) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of DarkVNC.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [2.152.208.135](https://vuldb.com/ip/2.152.208.135) | 2.152.208.135.dyn.user.ono.com | [DarkVNC](https://vuldb.com/actor/darkvnc) | High
2 | [20.211.121.138](https://vuldb.com/ip/20.211.121.138) | - | [DarkVNC](https://vuldb.com/actor/darkvnc) | High
3 | [23.27.49.106](https://vuldb.com/ip/23.27.49.106) | - | [DarkVNC](https://vuldb.com/actor/darkvnc) | High
4 | [31.59.220.26](https://vuldb.com/ip/31.59.220.26) | - | [DarkVNC](https://vuldb.com/actor/darkvnc) | High
5 | ... | ... | ... | ...

There are 15 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within DarkVNC. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94 | Argument Injection | High
4 | ... | ... | ... | ...

There are 12 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during DarkVNC. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/index.php` | High
2 | File | `/admin/index2.html` | High
3 | File | `/api/programs/orgUnits?programs` | High
4 | File | `/cimom` | Low
5 | File | `/config/` | Medium
6 | File | `/device.rsp?opt=sys&cmd=___S_O_S_T_R_E_A_MAX___` | High
7 | File | `/doc/index.php` | High
8 | File | `/jeecg-boot/sys/common/upload` | High
9 | File | `/members/index.php` | High
10 | File | `/my_photo_gallery/image.php` | High
11 | File | `/product.php` | Medium
12 | File | `/reps/classes/Users.php?f=delete_agent` | High
13 | File | `/s/` | Low
14 | File | `/services/details.asp` | High
15 | File | `/thruk/#cgi-bin/extinfo.cgi?type=2` | High
16 | File | `/trackedEntityInstances` | High
17 | File | `/var/www/xms/xmsdb/default.db` | High
18 | File | `389/tcp` | Low
19 | File | `12122006-djtest.doc` | High
20 | File | `abf_js.php` | Medium
21 | File | `abitwhizzy.php` | High
22 | File | `about.mgm.php` | High
23 | File | `acc.php` | Low
24 | File | `acc_verify.php` | High
25 | File | `activate.php` | Medium
26 | File | `activenews_search.asp` | High
27 | File | `add.php` | Low
28 | File | `addadmin.asp` | Medium
29 | File | `addguest.cgi` | Medium
30 | File | `addpost1.asp` | Medium
31 | File | `addpost1.php` | Medium
32 | File | `addressbook.update.php` | High
33 | File | `addshowsform.php` | High
34 | File | `addweblog.php` | High
35 | File | `add_go.php` | Medium
36 | File | `add_post.php3` | High
37 | File | `admin.a6mambocredits.php` | High
38 | File | `admin.loudmouth.php` | High
39 | File | `admin.lurm_constructor.php` | High
40 | File | `admin.php` | Medium
41 | File | `admin.pl` | Medium
42 | File | `admin/haber_ekle.asp` | High
43 | File | `admin/index.php` | High
44 | File | `admin/main.asp` | High
45 | File | `admin/modules_data.php` | High
46 | File | `admin/specials.php` | High
47 | File | `admin_default.asp` | High
48 | File | `admin_events.php` | High
49 | File | `agencyprofile.asp` | High
50 | File | `agenda.php3` | Medium
51 | File | `agent_links.pl` | High
52 | File | `agent_subaffiliates.pl` | High
53 | File | `akocomment.php` | High
54 | File | `anjel.index.php` | High
55 | File | `api.php` | Low
56 | File | `articleview.php` | High
57 | File | `ascan_6.asp` | Medium
58 | File | `ashnews.php` | Medium
59 | File | `attributes_preview.php` | High
60 | File | `auth.cookie.inc.php` | High
61 | File | `authent.php4` | Medium
62 | File | `authfiles/login.asp` | High
63 | File | `authldap.php` | Medium
64 | File | `authuser.php` | Medium
65 | File | `bad_link.php` | Medium
66 | File | `BaseLoader.php` | High
67 | File | `bengine.exe` | Medium
68 | File | `bigdump.php` | Medium
69 | File | `bigshow.php` | Medium
70 | File | `bin/ftp` | Low
71 | File | `blog.php` | Medium
72 | File | `board.php` | Medium
73 | File | `bottom.php` | Medium
74 | File | `calendar.php` | Medium
75 | File | `calendar_new.asp` | High
76 | File | `cat.asp` | Low
77 | File | `catalog.php` | Medium
78 | File | `catalogue.asp` | High
79 | File | `change_pass.php` | High
80 | File | `chan_skinny.c` | High
81 | File | `check.php` | Medium
82 | File | `checkprofile.asp` | High
83 | File | `claro_init_global.inc.php` | High
84 | File | `class` | Low
85 | File | `class.definition.php` | High
86 | File | `class.forumposts.php` | High
87 | File | `class.inputfilter.php` | High
88 | File | `class.novaAdmin.mysql.php` | High
89 | File | `class_template.php` | High
90 | File | `client.php` | Medium
91 | File | `clients.php` | Medium
92 | File | `clspack.exe` | Medium
93 | File | `cmpro_header.inc.php` | High
94 | File | `comadd.php` | Medium
95 | File | `comment.php` | Medium
96 | File | `common.php` | Medium
97 | ... | ... | ...

There are 860 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://bazaar.abuse.ch/sample/2fcf553b9656523b3207c08cdf16f7be9a25e55cf8c29f5caf933151c9214367/
* https://github.com/esThreatIntelligence/iocs/blob/main/DarkVNC/darkvnc_iocs-1-9-2024.txt
* https://isc.sans.edu/diary/28884
* https://isc.sans.edu/diary/28934
* https://isc.sans.edu/diary/IcedID+%28Bokbot%29+with+Dark+VNC+and+Cobalt+Strike/28884
* https://threatfox.abuse.ch
* https://twitter.com/fr0s7_/status/1712788618824106443
* https://twitter.com/unit42_intel/status/1541888192802181120
* https://twitter.com/Unit42_Intel/status/1587463493300719616
* https://www.virustotal.com/gui/file/78bf839b8dbb956925e0d3a3f72ad939143310fd8db627f6df8f509070e81a03/detection

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
