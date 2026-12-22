# GCleaner - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [GCleaner](https://vuldb.com/actor/gcleaner). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/gcleaner](https://vuldb.com/actor/gcleaner)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with GCleaner:

* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* [CN](https://vuldb.com/country/cn)
* ...

There are 11 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of GCleaner.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [3.16.105.95](https://vuldb.com/ip/3.16.105.95) | ec2-3-16-105-95.us-east-2.compute.amazonaws.com | - | Medium
2 | [3.137.123.63](https://vuldb.com/ip/3.137.123.63) | ec2-3-137-123-63.us-east-2.compute.amazonaws.com | - | Medium
3 | [5.12.253.98](https://vuldb.com/ip/5.12.253.98) | 5-12-253-98.residential.rdsnet.ro | - | High
4 | [5.42.64.56](https://vuldb.com/ip/5.42.64.56) | - | - | High
5 | [5.42.65.64](https://vuldb.com/ip/5.42.65.64) | - | - | High
6 | [5.252.21.239](https://vuldb.com/ip/5.252.21.239) | vm4914119.example.com | - | High
7 | [8.8.4.4](https://vuldb.com/ip/8.8.4.4) | dns.google | - | High
8 | [23.27.176.10](https://vuldb.com/ip/23.27.176.10) | - | - | High
9 | [37.0.8.39](https://vuldb.com/ip/37.0.8.39) | bbcust-no-rdns-yet.corebroadband.co.uk | - | High
10 | [38.60.217.149](https://vuldb.com/ip/38.60.217.149) | - | - | High
11 | [45.9.20.13](https://vuldb.com/ip/45.9.20.13) | google-po1.core2.thn.asn212109.net | - | High
12 | [45.12.253.51](https://vuldb.com/ip/45.12.253.51) | - | - | High
13 | [45.12.253.56](https://vuldb.com/ip/45.12.253.56) | - | - | High
14 | [45.12.253.72](https://vuldb.com/ip/45.12.253.72) | - | - | High
15 | [45.12.253.74](https://vuldb.com/ip/45.12.253.74) | - | - | High
16 | [45.12.253.75](https://vuldb.com/ip/45.12.253.75) | - | - | High
17 | [45.12.253.98](https://vuldb.com/ip/45.12.253.98) | - | - | High
18 | [45.91.200.135](https://vuldb.com/ip/45.91.200.135) | 45-91-200-135.netherlands-2.vps.ac | - | High
19 | ... | ... | ... | ...

There are 72 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _GCleaner_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24, CWE-37 | Path Traversal | High
2 | T1040 | CWE-294 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | ... | ... | ... | ...

There are 14 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by GCleaner. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `../mtd/Config/Sha1Account1` | High
2 | File | `/?page=manage_reservation` | High
3 | File | `/actuator/heapdump` | High
4 | File | `/add-subadmin.php` | High
5 | File | `/Add_reciver.php` | High
6 | File | `/add_to_cart` | Medium
7 | File | `/admin` | Low
8 | File | `/admin#themes` | High
9 | File | `/admin/` | Low
10 | File | `/admin/?page=system_info/contact_info` | High
11 | File | `/admin/?page=user/manage` | High
12 | File | `/admin/add_postlogin.php` | High
13 | File | `/admin/ajax.php?action=save_recruitment_status` | High
14 | File | `/admin/campsdetails.php` | High
15 | File | `/admin/contacts/organizations/edit/2` | High
16 | File | `/admin/delete_s3.php` | High
17 | File | `/admin/delete_user.php` | High
18 | File | `/admin/edit-course.php` | High
19 | File | `/admin/edit-subcategory.php` | High
20 | File | `/admin/edit_state.php` | High
21 | File | `/admin/googleads.php` | High
22 | File | `/admin/login.php` | High
23 | File | `/admin/manage-ambulance.php` | High
24 | File | `/admin/post-avehical.php` | High
25 | File | `/admin/profile.php` | High
26 | File | `/admin/reports/index.php` | High
27 | File | `/admin/role/list` | High
28 | File | `/admin/sn_package/sn_https` | High
29 | File | `/admin/suppliers/view_details.php` | High
30 | File | `/admin/update_fst.php` | High
31 | File | `/admin/update_s2.php` | High
32 | File | `/admin/vacancy/index.php` | High
33 | File | `/admin/view_all_posts.php` | High
34 | File | `/Adminsearch.php` | High
35 | File | `/admin_members.php?ac=editsave` | High
36 | File | `/ajax.php` | Medium
37 | File | `/ajax/check_medicine_name.php` | High
38 | File | `/ajax/getBasicInfo.php` | High
39 | File | `/api/deploy/upload` | High
40 | File | `/apply.cgi` | Medium
41 | File | `/author/list?limit=10&offset=0&order=desc` | High
42 | File | `/b2c/package-information` | High
43 | File | `/boaform/admin/formLogin` | High
44 | File | `/boaform/formSamba` | High
45 | File | `/boafrm/formMapDel` | High
46 | File | `/boafrm/formMapDelDevice` | High
47 | File | `/boafrm/formSaveConfig` | High
48 | File | `/boafrm/formSysCmd` | High
49 | File | `/campaign.php` | High
50 | File | `/carbon/ndatasource/validateconnection/ajaxprocessor.jsp` | High
51 | File | `/catalog/admin/categories.php?cPath=&action=new_product` | High
52 | File | `/category.php` | High
53 | File | `/cgi-bin/cstecgi.cgi` | High
54 | File | `/cgi-bin/firewall.cgi` | High
55 | File | `/cgi-bin/login.cgi` | High
56 | File | `/cgi-bin/photocenter_mgr.cgi` | High
57 | ... | ... | ...

There are 501 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://app.any.run/tasks/18e8a2e2-b2f5-4ca3-af48-05807b85c704
* https://app.any.run/tasks/58ec95c8-b47e-4fa1-9434-c270e0864e9b
* https://app.any.run/tasks/2158cd68-31fe-4fd7-afcb-3bc0ebf527c2
* https://bazaar.abuse.ch/sample/0b17198dfde8bc47f1f903dfe0a33b57abf6cbca31292ee1d526a3143a11d648/
* https://bazaar.abuse.ch/sample/a1004a4aefac2b7b38236925192a22c9419113c942f4e90ec3735d86e91aab12/
* https://bazaar.abuse.ch/sample/dee97c0c3d5ec6b18d68104fb7703b0457157751ee999ae44f388db055b854a7/
* https://bazaar.abuse.ch/sample/f17fc1bdd97412cd4cb1e8a032930d7b511a44ef331a30024cf4b10d52fb12de/
* https://threatfox.abuse.ch
* https://tria.ge/241212-x272ysvlby
* https://twitter.com/crep1x/status/1630992258584518656
* https://urlhaus.abuse.ch/url/3518567/
* https://urlhaus.abuse.ch/url/3519117/
* https://urlhaus.abuse.ch/url/3519210/
* https://urlhaus.abuse.ch/url/3526462/
* https://urlhaus.abuse.ch/url/3536059/
* https://urlhaus.abuse.ch/url/3538346/
* https://urlhaus.abuse.ch/url/3540269/
* https://urlhaus.abuse.ch/url/3542101/
* https://urlhaus.abuse.ch/url/3570663/
* https://urlhaus.abuse.ch/url/3573995/
* https://urlhaus.abuse.ch/url/3590307/
* https://urlhaus.abuse.ch/url/3594018/
* https://urlhaus.abuse.ch/url/3607219/
* https://urlhaus.abuse.ch/url/3607394/
* https://urlhaus.abuse.ch/url/3617792/
* https://urlhaus.abuse.ch/url/3743700/
* https://urlhaus.abuse.ch/url/3794624/
* https://urlhaus.abuse.ch/url/3801551/
* https://urlhaus.abuse.ch/url/3804746/
* https://urlhaus.abuse.ch/url/3805914/
* https://urlhaus.abuse.ch/url/3862897/
* https://urlhaus.abuse.ch/url/3913054/
* https://urlhaus.abuse.ch/url/4049541/
* https://www.threat.rip/file/0e75b34b784b03ec6e7cd7ac341577ad6cbd949068ec1bf3954d645617d25f8c/config
* https://www.threat.rip/file/1a3af553659746b2068c87cd45eabd4d01147342f20339b80afe01d0697cf857/config
* https://www.threat.rip/file/3f432d2353e56a69760a93b50594a3a924c706dd597b6ce66ea88af857a50c89/config
* https://www.threat.rip/file/6eac8fcff7aa0c2620c031d2a9cd7f0adaa477b831f1ff9bbda4303415fcec07/config
* https://www.threat.rip/file/7e10356e1973aa9a143df94e849d2e4a15a700ebb47f2e6177b6e527e5c9acaa/config
* https://www.threat.rip/file/51b75e29d01f4e045dc478bf0e24ad13f8b08ebadfc5a3d301ec24a3e877abc2/config
* https://www.threat.rip/file/55d548d1a4de0cd463dadeb1f39fe842ff4c10396979d6568fac8b378763a7d3/config
* https://www.threat.rip/file/61ec677d742f1f9d7bd8e6d389700c8cb6a07219fedac3c47e44d1f6815421a6/config
* https://www.threat.rip/file/71a5caa56145081aa4982c82b660176ed21ace48a93daec955179b4199513bd0/config
* https://www.threat.rip/file/92ecceb3cc69a7118279d2595114dac0c4915235320042add23f28e51e214480/config
* https://www.threat.rip/file/93e58a581fb7d8255acb59225be980d5e45c41e23840f6826946dbfc72bed743/config
* https://www.threat.rip/file/93f739b675520ba69cc39e7c066383e53161b7d9d03e7b287ca52ee4c146b3ed/config
* https://www.threat.rip/file/ad582716454da86dbd26b7b7d137096338d09863196dec2a0c4033ce35dd2216/config
* https://www.threat.rip/file/bcf861959397a661a780bc7e78cacab7e820405eb9e9afe11b685b91b08a0c02/config
* https://www.threat.rip/file/c9cd9bff62d98b9e6629375af0795cdd403ef7cc2d166440254116f23f6015d3/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
