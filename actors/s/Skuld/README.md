# Skuld - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Skuld](https://vuldb.com/actor/skuld). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/skuld](https://vuldb.com/actor/skuld)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Skuld:

* [IR](https://vuldb.com/country/ir)
* [US](https://vuldb.com/country/us)
* [RU](https://vuldb.com/country/ru)
* ...

There are 5 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Skuld.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [23.128.248.46](https://vuldb.com/ip/23.128.248.46) | - | - | High
2 | [34.83.46.130](https://vuldb.com/ip/34.83.46.130) | 130.46.83.34.bc.googleusercontent.com | - | Medium
3 | [34.85.253.170](https://vuldb.com/ip/34.85.253.170) | 170.253.85.34.bc.googleusercontent.com | - | Medium
4 | [34.105.0.27](https://vuldb.com/ip/34.105.0.27) | 27.0.105.34.bc.googleusercontent.com | - | Medium
5 | [34.105.183.68](https://vuldb.com/ip/34.105.183.68) | 68.183.105.34.bc.googleusercontent.com | - | Medium
6 | ... | ... | ... | ...

There are 19 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Skuld_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24, CWE-35 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-266, CWE-269, CWE-272, CWE-274, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 23 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Skuld. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/account/delivery` | High
2 | File | `/ad-list` | Medium
3 | File | `/admin.php` | Medium
4 | File | `/admin/add-art-type.php` | High
5 | File | `/admin/admin.php` | High
6 | File | `/admin/admin_user.php` | High
7 | File | `/admin/ajax.php?action=save_settings` | High
8 | File | `/Admin/edit-photo.php` | High
9 | File | `/admin/form/save` | High
10 | File | `/admin/makehtml_freelist_action.php` | High
11 | File | `/admin/modal_add_product.php` | High
12 | File | `/admin/nav/save` | High
13 | File | `/admin/slide/update` | High
14 | File | `/ample/app/action/edit_product.php` | High
15 | File | `/api/controllers/merchant/app/ComboController.php` | High
16 | File | `/api/dashboard/activity` | High
17 | File | `/api/system/sessions` | High
18 | File | `/api/users_handler.php` | High
19 | File | `/appliance/users?action=edit` | High
20 | File | `/apply.cgi` | Medium
21 | File | `/arp_sys.asp` | Medium
22 | File | `/b2b-supermarket/shopping-cart` | High
23 | File | `/blog` | Low
24 | File | `/bloodrequest.php` | High
25 | File | `/boafrm/formParentControl` | High
26 | File | `/boafrm/formsysCmd` | High
27 | File | `/boafrm/formWlSiteSurvey` | High
28 | File | `/browse` | Low
29 | File | `/bwdates-reports-details.php?vid=2` | High
30 | File | `/bypass/config` | High
31 | File | `/catalog/compare` | High
32 | File | `/cgi-bin/cstecgi.cgi` | High
33 | File | `/cgi-bin/tosei_datasend.php` | High
34 | File | `/classes/Master.php?f=delete_img` | High
35 | File | `/classes/Master.php?f=delete_service` | High
36 | File | `/classes/Master.php?f=save_category` | High
37 | File | `/common/show_image.php` | High
38 | File | `/contact-us.php` | High
39 | File | `/control/player?center&eventlist&pda&dummy_for_reload=1736177631&p_evt` | High
40 | File | `/cupseasylive/grnprint.php` | High
41 | File | `/cupseasylive/stock.php` | High
42 | File | `/cupseasylive/stockissuancedisplay.php` | High
43 | File | `/cupseasylive/taxstructurelist.php` | High
44 | File | `/ddns.asp?opt=add` | High
45 | File | `/dev/audio` | Medium
46 | File | `/DiscoveryProcess/Service/Admin.svc/getGridColumnStructure` | High
47 | File | `/endpoint/delete-account.php` | High
48 | File | `/etc/hosts.deny` | High
49 | File | `/etc_ro/smb.conf` | High
50 | ... | ... | ...

There are 438 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://www.trellix.com/about/newsroom/stories/research/skuld-the-infostealer-that-speaks-golang/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
