# Netcat - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Netcat](https://vuldb.com/actor/netcat). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/netcat](https://vuldb.com/actor/netcat)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Netcat:

* [US](https://vuldb.com/country/us)
* [DE](https://vuldb.com/country/de)
* [PL](https://vuldb.com/country/pl)
* ...

There are 4 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Netcat.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [45.80.158.30](https://vuldb.com/ip/45.80.158.30) | - | - | High
2 | [89.140.171.60](https://vuldb.com/ip/89.140.171.60) | 89.140.171.60.static.axartel.com | - | High
3 | [107.175.111.199](https://vuldb.com/ip/107.175.111.199) | 107-175-111-199-host.colocrossing.com | - | High

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Netcat_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-25 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94 | Argument Injection | High
5 | ... | ... | ... | ...

There are 17 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Netcat. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?p=products` | Medium
2 | File | `/account.php` | Medium
3 | File | `/add_personal_details.php` | High
4 | File | `/add_stock.php` | High
5 | File | `/admin-api/system/tenant/get-by-website` | High
6 | File | `/admin.php` | Medium
7 | File | `/admin.php?m=Acquisi&a=testcj&lid=1` | High
8 | File | `/admin/?/snippet/delete/3` | High
9 | File | `/admin/add-category.php` | High
10 | File | `/admin/add-subcategory.php` | High
11 | File | `/admin/add_expenses.php` | High
12 | File | `/admin/admin_login.php` | High
13 | File | `/admin/article.php?action=upload_cover` | High
14 | File | `/admin/borrow_add.php` | High
15 | File | `/admin/core/drop_user.php` | High
16 | File | `/admin/delete-session.php` | High
17 | File | `/admin/doctor_action.php` | High
18 | File | `/admin/edit_admin_query.php` | High
19 | File | `/admin/index.php` | High
20 | File | `/admin/invoiceprint.php` | High
21 | File | `/admin/lastthirtyays-reg-users.php` | High
22 | File | `/admin/login.php` | High
23 | File | `/admin/manage-pages.php` | High
24 | File | `/admin/network/diag_iperf` | High
25 | File | `/admin/profile.php` | High
26 | File | `/admin/send_message.php` | High
27 | File | `/Adminadd.php` | High
28 | File | `/adminapi/export/product_list` | High
29 | File | `/Administrator/PHP/AdminReply.php` | High
30 | File | `/Adminsearch.php` | High
31 | File | `/admin_state.php` | High
32 | File | `/ajax.php?action=update_account` | High
33 | File | `/alphaware/summary.php` | High
34 | File | `/api/snapshots/` | High
35 | File | `/api/vanna/v2/` | High
36 | File | `/boafrm/formFirewallAdv` | High
37 | File | `/categorywise-products.php` | High
38 | File | `/cdemos/echs/api/v2/patient-records` | High
39 | ... | ... | ...

There are 340 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://asec.ahnlab.com/en/49249/
* https://urlhaus.abuse.ch/url/3720986/
* https://urlhaus.abuse.ch/url/3749796/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
