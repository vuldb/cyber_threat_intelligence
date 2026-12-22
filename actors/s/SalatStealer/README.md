# SalatStealer - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [SalatStealer](https://vuldb.com/actor/salatstealer). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/salatstealer](https://vuldb.com/actor/salatstealer)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with SalatStealer:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [CO](https://vuldb.com/country/co)
* ...

There are 15 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of SalatStealer.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.59.219.233](https://vuldb.com/ip/2.59.219.233) | zvzvgoida.cn | - | High
2 | [5.34.211.125](https://vuldb.com/ip/5.34.211.125) | - | - | High
3 | [5.252.21.239](https://vuldb.com/ip/5.252.21.239) | vm4914119.example.com | - | High
4 | [31.77.168.180](https://vuldb.com/ip/31.77.168.180) | kvm-8816.hosted-by.qwins.co | - | High
5 | [45.38.20.114](https://vuldb.com/ip/45.38.20.114) | - | - | High
6 | [45.86.62.54](https://vuldb.com/ip/45.86.62.54) | - | - | High
7 | [45.137.201.200](https://vuldb.com/ip/45.137.201.200) | lain.45.137.201.200.aluy.net | - | High
8 | [45.141.117.162](https://vuldb.com/ip/45.141.117.162) | lain.45.141.117.162.aluy.net | - | High
9 | [46.151.182.233](https://vuldb.com/ip/46.151.182.233) | - | - | High
10 | [46.151.182.238](https://vuldb.com/ip/46.151.182.238) | - | - | High
11 | [46.173.27.15](https://vuldb.com/ip/46.173.27.15) | - | - | High
12 | ... | ... | ... | ...

There are 43 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _SalatStealer_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | T1068 | CWE-250, CWE-264, CWE-269, CWE-272, CWE-284 | Execution with Unnecessary Privileges | High
6 | ... | ... | ... | ...

There are 18 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by SalatStealer. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?page=reports` | High
2 | File | `/aboutedit.php` | High
3 | File | `/addQuestion.php` | High
4 | File | `/admin/?page=system_info/contact_info` | High
5 | File | `/admin/addadvertisement.php` | High
6 | File | `/admin/admin-profile.php` | High
7 | File | `/admin/edit_review.php` | High
8 | File | `/admin/maintenance/view_designation.php` | High
9 | File | `/admin/pages/yearlevel.php` | High
10 | File | `/admin/regester.php` | High
11 | File | `/admin/save_user.php` | High
12 | File | `/admin/upload/img` | High
13 | File | `/aim/storage/query.py` | High
14 | File | `/api/` | Low
15 | File | `/api/upload-resource` | High
16 | File | `/api/v1/chat.getThreadsList` | High
17 | File | `/api/v4/teams/{team_id}/channels/ids` | High
18 | File | `/app/checkout/delete.php` | High
19 | File | `/app/controller/share.class.php` | High
20 | File | `/bin/ate` | Medium
21 | File | `/boafrm/formNewSchedule` | High
22 | File | `/boafrm/formParentControl` | High
23 | File | `/boafrm/formWirelessTbl` | High
24 | File | `/boafrm/formWlwds` | High
25 | File | `/building/backmgr/urlpage/mobileurl/configfile/jx2_config.ini` | High
26 | File | `/category.php` | High
27 | File | `/cgi-bin/cstecgi.cgi` | High
28 | File | `/cgi-bin/luci/admin/network/wireless/config/` | High
29 | File | `/check_availability.php` | High
30 | File | `/classes/Master.php` | High
31 | File | `/classes/Master.php?f=delete_category` | High
32 | File | `/cms/classes/Users.php?f=delete_client` | High
33 | File | `/comfy/utils.py` | High
34 | File | `/core/kernels/ctc_decoder_ops.cc` | High
35 | File | `/csms/?page=contact_us` | High
36 | File | `/dashboard/createblog` | High
37 | File | `/data/edit_laundry.php` | High
38 | File | `/detail.php` | Medium
39 | ... | ... | ...

There are 338 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://app.any.run/tasks/38e08767-cf1b-4ec8-bd1a-5f64c99dccff
* https://app.any.run/tasks/98583476-f0bb-499c-90ba-48f55f2b04c6
* https://bazaar.abuse.ch/sample/08f817d399bbad41fac3eee9a4df7c83b9eb30208b2aa55b69b05b0413c92ecc/
* https://bazaar.abuse.ch/sample/15ad5ded80d667fde36461bc9a4d30301c1257af539346e43a5303d2d456d2d3/
* https://bazaar.abuse.ch/sample/78dabf87fa776fc41cbe743b86784961010c9e1db5c6a33c14a1363875341d17/
* https://bazaar.abuse.ch/sample/531540654836a5e5add5fe08432bc17c3582c1b0692b411278b1c96a3e5fe8db/
* https://threatfox.abuse.ch
* https://tria.ge/261026-wvzxbsvw4q
* https://tria.ge/261027-zq62magx6j
* https://tria.ge/261029-dayjnagy2t
* https://urlhaus.abuse.ch/url/3616566/
* https://urlhaus.abuse.ch/url/3622680/
* https://urlhaus.abuse.ch/url/3651089/
* https://urlhaus.abuse.ch/url/3666168/
* https://urlhaus.abuse.ch/url/3679294/
* https://urlhaus.abuse.ch/url/3682710/
* https://urlhaus.abuse.ch/url/3704457/
* https://urlhaus.abuse.ch/url/3736897/
* https://urlhaus.abuse.ch/url/3745399/
* https://urlhaus.abuse.ch/url/3749517/
* https://urlhaus.abuse.ch/url/3749518/
* https://urlhaus.abuse.ch/url/3754458/
* https://urlhaus.abuse.ch/url/3766548/
* https://urlhaus.abuse.ch/url/3772488/
* https://urlhaus.abuse.ch/url/3790629/
* https://urlhaus.abuse.ch/url/3799680/
* https://urlhaus.abuse.ch/url/3801549/
* https://urlhaus.abuse.ch/url/3801961/
* https://urlhaus.abuse.ch/url/3802083/
* https://urlhaus.abuse.ch/url/3822151/
* https://urlhaus.abuse.ch/url/3839672/
* https://urlhaus.abuse.ch/url/3846788/
* https://urlhaus.abuse.ch/url/3855583/
* https://urlhaus.abuse.ch/url/3862121/
* https://urlhaus.abuse.ch/url/3862122/
* https://urlhaus.abuse.ch/url/3885794/
* https://urlhaus.abuse.ch/url/3891412/
* https://urlhaus.abuse.ch/url/3899931/
* https://urlhaus.abuse.ch/url/3902625/
* https://urlhaus.abuse.ch/url/3917793/
* https://urlhaus.abuse.ch/url/3926035/
* https://urlhaus.abuse.ch/url/4047750/
* https://www.shodan.io/host/2.59.219.233#80
* https://www.shodan.io/host/185.213.240.179#80
* https://www.threat.rip/file/772ac7c83243cdcdea829d7b0f09caa388aa696927e64238a7d84a58e9d52621/config
* https://www.virustotal.com/gui/file/9a26460e4f8605210d681aebf623588644e9db425ae5d8500c24f2af8aadb506
* https://www.virustotal.com/gui/file/32db4595652db96810710a1c79ecb11d83acd4a4d8ae661e8a430b64a661e14c

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
