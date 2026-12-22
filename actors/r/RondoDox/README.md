# RondoDox - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [RondoDox](https://vuldb.com/actor/rondodox). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/rondodox](https://vuldb.com/actor/rondodox)

## Campaigns

The following _campaigns_ are known and can be associated with RondoDox:

* CVE-2024-3721 / CVE-2024-12856
* CVE-2025-55182

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with RondoDox:

* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* ...

There are 16 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of RondoDox.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.231.70.66](https://vuldb.com/ip/5.231.70.66) | - | CVE-2025-55182 | High
2 | [5.255.121.141](https://vuldb.com/ip/5.255.121.141) | - | CVE-2025-55182 | High
3 | [14.103.145.202](https://vuldb.com/ip/14.103.145.202) | - | CVE-2024-3721 / CVE-2024-12856 | High
4 | [14.103.145.211](https://vuldb.com/ip/14.103.145.211) | - | CVE-2024-3721 / CVE-2024-12856 | High
5 | ... | ... | ... | ...

There are 16 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _RondoDox_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by RondoDox. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `- src/main/java/com/rymcu/forest/web/api/user/UserInfoController.java` | High
2 | File | `/#ProductSerie/view/` | High
3 | File | `/addmem.php` | Medium
4 | File | `/addWhiteListDomain.imss` | High
5 | File | `/add_classes.php` | High
6 | File | `/add_new_supplier.php` | High
7 | File | `/add_result.php` | High
8 | File | `/admin.php?p=/Area/index#tab=t2` | High
9 | File | `/admin/` | Low
10 | File | `/admin/Add%20notice/notice.php` | High
11 | File | `/admin/add_unit.php` | High
12 | File | `/Admin/changepassword.php` | High
13 | File | `/admin/emp-profile-avatar.php` | High
14 | File | `/Admin/login.php` | High
15 | File | `/admin/makehtml_freelist_action.php` | High
16 | File | `/admin/pages/update_go.php` | High
17 | File | `/admin/replymsg.php` | High
18 | File | `/admin/search-property.php` | High
19 | File | `/admin/update_s3.php` | High
20 | File | `/admin/view_sendlist.php` | High
21 | File | `/admin79f2ec220c7e.php?c=api&m=demo&name=mobile` | High
22 | File | `/Adminadd.php` | High
23 | File | `/Admindelete.php` | High
24 | File | `/admin_ping.htm` | High
25 | File | `/api.php` | Medium
26 | File | `/api/admin/common/download/templates` | High
27 | File | `/api/baskets/{name}` | High
28 | File | `/api/controllers/admin/app/AppController.php` | High
29 | File | `/api/controllers/admin/app/ComboController.php` | High
30 | File | `/api/controllers/common/UploadsController.php` | High
31 | File | `/api/controllers/merchant/app/ComboController.php` | High
32 | File | `/api/controllers/merchant/design/MaterialController.php` | High
33 | File | `/api/controllers/merchant/shop/PosterController.php` | High
34 | File | `/app/Http/Controllers/ImageController.php` | High
35 | File | `/app/index/controller/Common.php` | High
36 | File | `/application/index/common.php` | High
37 | File | `/application/index/controller/Databasesource.php` | High
38 | File | `/application/index/controller/Datament.php` | High
39 | File | `/application/index/controller/File.php` | High
40 | File | `/application/index/controller/Icon.php` | High
41 | File | `/application/index/controller/Pay.php` | High
42 | File | `/application/index/controller/Screen.php` | High
43 | File | `/application/index/controller/Service.php` | High
44 | File | `/application/index/controller/Unity.php` | High
45 | File | `/application/pay/controller/Api.php` | High
46 | File | `/application/plugins/controller/Upload.php` | High
47 | File | `/application/websocket/controller/Setting.php` | High
48 | File | `/apply/index.php` | High
49 | File | `/apps/login_auth.php` | High
50 | File | `/apps/reg_go.php` | High
51 | File | `/att_add.php` | Medium
52 | File | `/backend/admin/his_admin_account.php` | High
53 | File | `/boaform/formSysCmd` | High
54 | File | `/boafrm/formMapDelDevice` | High
55 | File | `/cart/update/attr` | High
56 | File | `/cgi-bin/adm.cgi` | High
57 | File | `/cgi-bin/cstecgi.cgi` | High
58 | File | `/cgi-bin/gui_mgr.cgi` | High
59 | File | `/cgi-bin/main.cgi` | High
60 | File | `/cgi-bin/nas_sharing.cgi` | High
61 | File | `/cgi-bin/wlogin.cgi` | High
62 | File | `/cgi/timepro.cgi` | High
63 | File | `/checkcheckout.php` | High
64 | File | `/classes/Master.php` | High
65 | File | `/classes/Users.php?f=save` | High
66 | File | `/com/esafenet/servlet/system/PrintScreenListService.java` | High
67 | File | `/common/info.cgi` | High
68 | File | `/config/getuser` | High
69 | File | `/connect/authorize` | High
70 | File | `/core/config-revisions` | High
71 | File | `/cov/triggerEnvCov` | High
72 | File | `/currentsetting.htm` | High
73 | File | `/curvus2/signup.php` | High
74 | File | `/dashboard/admin/submit_payments.php` | High
75 | File | `/dataSet/testTransform;swagger-ui` | High
76 | File | `/db/hcpms.sql` | High
77 | File | `/debuginfo.htm` | High
78 | File | `/devinfo` | Medium
79 | File | `/diagsystem/PACS/atualatendimento_jpeg.php` | High
80 | File | `/ext/collect/filter_text.do` | High
81 | File | `/ext/collect/find_text.do` | High
82 | File | `/filex/proxy-download` | High
83 | ... | ... | ...

There are 728 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://beelzebub.ai/blog/rondo-dox-v2/
* https://hunt.io/blog/china-hosting-malware-c2-infrastructure
* https://hunt.io/blog/middle-east-malicious-infrastructure-report
* https://urlhaus.abuse.ch/url/3610576/
* https://urlhaus.abuse.ch/url/3736092/
* https://www.cloudsek.com/blog/rondodox-botnet-weaponizes-react2shell
* https://www.fortinet.com/blog/threat-research/rondobox-unveiled-breaking-down-a-botnet-threat

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
