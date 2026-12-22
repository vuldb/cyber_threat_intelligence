# zgRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [zgRAT](https://vuldb.com/actor/zgrat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/zgrat](https://vuldb.com/actor/zgrat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with zgRAT:

* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* [FR](https://vuldb.com/country/fr)
* ...

There are 10 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of zgRAT.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [45.15.156.186](https://vuldb.com/ip/45.15.156.186) | - | - | High
2 | [45.81.39.182](https://vuldb.com/ip/45.81.39.182) | - | - | High
3 | [45.88.66.118](https://vuldb.com/ip/45.88.66.118) | - | - | High
4 | [45.128.96.133](https://vuldb.com/ip/45.128.96.133) | - | - | High
5 | ... | ... | ... | ...

There are 15 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _zgRAT_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-425 | Path Traversal | High
2 | T1059 | CWE-94 | Argument Injection | High
3 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
4 | ... | ... | ... | ...

There are 12 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by zgRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/+CSCOE+/logon.html` | High
2 | File | `/about.php` | Medium
3 | File | `/act/ActDao.xml` | High
4 | File | `/admin` | Low
5 | File | `/admin/?page=user/manage_user&id=3` | High
6 | File | `/admin/admin.php` | High
7 | File | `/Admin/createClass.php` | High
8 | File | `/admin/edit_product.php` | High
9 | File | `/admin/products/manage_product.php` | High
10 | File | `/admin/products/view_product.php` | High
11 | File | `/api/RecordingList/DownloadRecord?file=` | High
12 | File | `/auth_files/photo/` | High
13 | File | `/config/myfield/test.php` | High
14 | File | `/eclime/manufacturers.php` | High
15 | File | `/forum/away.php` | High
16 | File | `/horde/util/go.php` | High
17 | File | `/index.php` | Medium
18 | File | `/index.php?app=main&func=passport&action=login` | High
19 | File | `/librarian/bookdetails.php` | High
20 | File | `/manage-apartment.php` | High
21 | File | `/multi-vendor-shopping-script/product-list.php` | High
22 | File | `/Noxen-master/users.php` | High
23 | File | `/pages/animals.php` | High
24 | File | `/products/view_product.php` | High
25 | File | `/reports/rwservlet` | High
26 | File | `/reviewer/system/system/admins/manage/users/user-update.php` | High
27 | File | `/see_more_details.php` | High
28 | File | `/Service/ImageStationDataService.asmx` | High
29 | File | `/Side.php` | Medium
30 | File | `/staff/bookdetails.php` | High
31 | File | `/student/bookdetails.php` | High
32 | File | `/version.js` | Medium
33 | File | `/wp-admin/options-general.php` | High
34 | File | `/wp-content/plugins/woocommerce/templates/emails/plain/` | High
35 | File | `act.php` | Low
36 | ... | ... | ...

There are 309 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://app.any.run/tasks/2a222e24-d4ac-47fe-9504-c2f8a3ec642b
* https://app.any.run/tasks/6a23e4c0-1a85-4e9f-a322-19e10dd7d346
* https://app.any.run/tasks/6cee07ce-6197-4507-bd68-5928b8247843
* https://app.any.run/tasks/6741cc8c-2fb4-43da-be3e-19f682f42496
* https://bazaar.abuse.ch/sample/4acddc15352051552d4684fff6d07d18305cf7276d208adf7e2f59c5a70c909a/
* https://bazaar.abuse.ch/sample/87053d0ad81ac3367ef5e6305f4cf4eec11776e94971f3f54bc66eaddf756eb5/
* https://bazaar.abuse.ch/sample/97175f477ed70cb8ab8e64165325586111a3946433bbae9e03b8273ac0602e3e/
* https://bazaar.abuse.ch/sample/cfa592b0128bc126fbf3fb66c551a8d87223b196f5e0cd87e60b88bdc688c6e0/
* https://blog.sekoia.io/webdav-as-a-service-uncovering-the-infrastructure-behind-emmenhtal-loader-distribution/
* https://threatfox.abuse.ch
* https://tria.ge/231112-thxkbsgg3s/behavioral2
* https://www.threat.rip/file/1d5bea0ae5facf0159f35ea0bead65369ceb83942cc7073cb459ff06c6f82f0b/config
* https://www.threat.rip/file/ba0f1caf90fba4aba5c7115a3c42a8bb82da21dedb1c426be3b4473c4bfecd12/config
* https://www.threat.rip/file/f85b3bc20eea1d11586d8c856e9b61065203df2fbfb008c5b6e5c7c8ae76b0cb/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
