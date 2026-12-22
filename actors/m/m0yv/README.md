# m0yv - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [m0yv](https://vuldb.com/actor/m0yv). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/m0yv](https://vuldb.com/actor/m0yv)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with m0yv:

* [RU](https://vuldb.com/country/ru)
* [US](https://vuldb.com/country/us)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of m0yv.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [23.52.180.35](https://vuldb.com/ip/23.52.180.35) | a23-52-180-35.deploy.static.akamaitechnologies.com | - | High
2 | [37.58.62.199](https://vuldb.com/ip/37.58.62.199) | - | - | High
3 | [37.77.150.171](https://vuldb.com/ip/37.77.150.171) | - | - | High
4 | [44.244.22.128](https://vuldb.com/ip/44.244.22.128) | ec2-44-244-22-128.us-west-2.compute.amazonaws.com | - | Medium
5 | [51.77.180.235](https://vuldb.com/ip/51.77.180.235) | ip235.ip-51-77-180.eu | - | High
6 | ... | ... | ... | ...

There are 18 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _m0yv_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-28, CWE-29, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 20 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by m0yv. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/abs.php` | Medium
2 | File | `/academy/tutor/filter` | High
3 | File | `/add-students.php` | High
4 | File | `/addcategory.php` | High
5 | File | `/addclient1.php` | High
6 | File | `/addcustcom.php` | High
7 | File | `/addcustind.php` | High
8 | File | `/addproduct.php` | High
9 | File | `/addstock.php` | High
10 | File | `/add_new_invoice.php` | High
11 | File | `/admin/?page=reports` | High
12 | File | `/admin/add_teacher.php` | High
13 | File | `/admin/admin_cl.php?mudi=revPwd` | High
14 | File | `/admin/bwdates-report-details.php` | High
15 | File | `/admin/card-bwdates-reports-details.php` | High
16 | File | `/admin/categories/view_category.php` | High
17 | File | `/admin/checklogin.php` | High
18 | File | `/admin/create_product.php` | High
19 | File | `/admin/delete_activity.php` | High
20 | File | `/admin/home.php?con=add` | High
21 | File | `/admin/index.php` | High
22 | File | `/admin/judge` | Medium
23 | File | `/admin/subcategory.php` | High
24 | File | `/admin/system.html` | High
25 | File | `/admin/system.php` | High
26 | File | `/admin/tag.php` | High
27 | File | `/admin/theme-edit.php` | High
28 | File | `/admin/view-card-detail.php` | High
29 | File | `/adminapi/system/crud` | High
30 | File | `/administrator` | High
31 | File | `/Administrator/PHP/AdminUpdateUser.php` | High
32 | File | `/ajax.php?action=login` | High
33 | File | `/ajax.php?action=save_deductions` | High
34 | File | `/ajax/getBasicInfo.php` | High
35 | File | `/animalsupdate.php` | High
36 | File | `/api/dept/build` | High
37 | File | `/api/esps` | Medium
38 | File | `/api/login/auth` | High
39 | File | `/api/wizard/getBasicInfo` | High
40 | File | `/api/wizard/getDualbandSync` | High
41 | File | `/api/wizard/getLanguage` | High
42 | File | `/api/wizard/getNetworkConf` | High
43 | File | `/api/wizard/getNetworkStatus` | High
44 | File | `/api/wizard/getSpecs` | High
45 | File | `/api/wizard/getssidname` | High
46 | File | `/api/wizard/getWifiNeighbour` | High
47 | File | `/api/wizard/networkSetup` | High
48 | File | `/api/wizard/setLanguage` | High
49 | File | `/api/wizard/setsyncpppoecfg` | High
50 | File | `/application/pay/controller/Api.php` | High
51 | File | `/apply.cgi` | Medium
52 | File | `/apply/index.php` | High
53 | File | `/attendancelist.php` | High
54 | File | `/boafrm/formDdns` | High
55 | File | `/boafrm/formFilter` | High
56 | File | `/boafrm/formFirewallAdv` | High
57 | File | `/boafrm/formPingDiagnosticRun` | High
58 | File | `/boafrm/formVpnConfigSetup` | High
59 | File | `/boafrm/formWlEncrypt` | High
60 | File | `/building/backmgr/urlpage/mobileurl/configfile/jx2_config.ini` | High
61 | File | `/catalog/all-products` | High
62 | File | `/cgi-bin/` | Medium
63 | File | `/cgi-bin/adm.cgi` | High
64 | File | `/cgi-bin/apkg_mgr.cgi` | High
65 | File | `/cgi-bin/app_mgr.cgi` | High
66 | File | `/cgi-bin/cstecgi.cgi` | High
67 | File | `/cgi-bin/cstecgi.cgi?action=save&setting` | High
68 | File | `/cgi-bin/firewall.cgi` | High
69 | File | `/cgi-bin/gui_mgr.cgi` | High
70 | File | `/cgi-bin/hd_config.cgi` | High
71 | File | `/cgi-bin/login.cgi` | High
72 | File | `/cgi-bin/mainfunction.cgi/apmcfgupload` | High
73 | File | `/cgi-bin/mbox-config?method=SET&section=ntp_timezone` | High
74 | File | `/cgi-bin/myMusic.cgi` | High
75 | File | `/cgi-bin/nas.cgi` | High
76 | File | `/cgi-bin/nas_sharing.cgi` | High
77 | File | `/cgi-bin/p1_ftpserver.php` | High
78 | File | `/cgi-bin/photocenter_mgr.cgi` | High
79 | File | `/cgi-bin/s3.cgi` | High
80 | File | `/cgi-bin/vitogate.cgi` | High
81 | File | `/cgi-bin/webdav_mgr.cgi` | High
82 | File | `/cgi-bin/webfile_mgr.cgi` | High
83 | File | `/cgi-bin/wireless.cgi` | High
84 | File | `/classes/Master.php` | High
85 | File | `/classes/Master.php?f=delete_category` | High
86 | File | `/classes/Master.php?f=load_registration` | High
87 | File | `/classes/Master.php?f=save_medicine` | High
88 | File | `/classes/SystemSettings.php?f=update_settings` | High
89 | File | `/classes/Users.php?f=save` | High
90 | File | `/classes/Users.php?f=save_client` | High
91 | File | `/cms/collect/getArticle` | High
92 | File | `/com/esafenet/servlet/ajax/UsbKeyAjax.java` | High
93 | File | `/com/esafenet/servlet/client/DecryptApplicationService.java` | High
94 | File | `/crm/weixinmp/index.php?userid=123&module=Users&usid=1&action=UsersAjax&minipro_const_type=1&related_module=Singin` | High
95 | ... | ... | ...

There are 840 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://www.threat.rip/file/0cd2c1945efb55d737c9be277f7c7e7a2ccb593d414f0b32686e9ff0512571e5/config
* https://www.threat.rip/file/0f8bb1275e05b901b061baeb5393de346ba9592118e2c216bb3fc83d10c1fe34/config
* https://www.threat.rip/file/05891a576ec28b663938ef47254547d7aa29278387abe2d388c39687df47ac74/config
* https://www.threat.rip/file/1a3504c27993b6c50e355fe7e46343457bdda53d6fc0fe6e6d1dce176dc8efe7/config
* https://www.threat.rip/file/4d0ae2dcd594f77b8c7a6fd20411140d691b043b57e5fd05504b23edd04ad2f8/config
* https://www.threat.rip/file/6d861864fdbbb8752e90fccb3faea3d1a5d5c54634ea8071d90344f2b7735699/config
* https://www.threat.rip/file/7dba251ac2e4561c6b2a7f3050d42814b9c025c1eaff5ce60263a0ccc82f8f72/config
* https://www.threat.rip/file/9a7be674987d5dc03b08e51fb910f94f4e76122ba649c8cefe96d2d53fd17eff/config
* https://www.threat.rip/file/9cecbcc080724913a3621c72e36ff686a79b6b74c5bb8f4b48556afb00432d21/config
* https://www.threat.rip/file/48ec04a70be8dfe3bd9d73a3b3e3e9316afb3b084afac82b609d3155c1e4ebf0/config
* https://www.threat.rip/file/387e9ba979c46f49276e3585b78698af9a5a1a48e498297991cb2f828af5c906/config
* https://www.threat.rip/file/563f171621e9722d328d0fb551a329e15837271c586aa3dd7e33d8477ad73d41/config
* https://www.threat.rip/file/1447dff66ca16e45bd504b30eb763b753c8f67119743e3a02a7f371514351295/config
* https://www.threat.rip/file/a164fb5b9306b2126976bb9f051bd60a50d237cc9e8bbedc17558c79ad95ae74/config
* https://www.threat.rip/file/a35448c0b5e618829452e065f8f47698487b3bf23334aac5518fb28ca951165f/config
* https://www.threat.rip/file/c6b1612205c50f01657ef4aa40654b527896f0ab3df86a45aec3046606e0545a/config
* https://www.threat.rip/file/d87c0eca8c20483e74645f790ec1b7b21b67964e97573cd3c42a9b22e472d7d1/config
* https://www.threat.rip/file/e898ad7bbc4c2ab07d5e8b2eec210490738a693f8ba71e209f622a0018627435/config
* https://www.threat.rip/file/e4774a8471959135a3739fea218ca62052d219ec0e7708e52d8ea0174fdbd023/config
* https://www.threat.rip/file/ebfb3bec8727b298ccacce616f99746fb142911efcdadfe9283000d5c2eedd0b/config
* https://www.threat.rip/file/fb8fe7b9f7ac3ebc6e30e4a146f7ef2763725616cc1a97a152127730924f6474/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
