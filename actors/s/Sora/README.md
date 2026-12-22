# Sora - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Sora](https://vuldb.com/actor/sora). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/sora](https://vuldb.com/actor/sora)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Sora:

* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* [DE](https://vuldb.com/country/de)
* ...

There are 7 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Sora.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [2.27.203.59](https://vuldb.com/ip/2.27.203.59) | - | - | High
2 | [45.148.10.86](https://vuldb.com/ip/45.148.10.86) | - | - | High
3 | [193.70.125.169](https://vuldb.com/ip/193.70.125.169) | ip169.ip-193-70-125.eu | - | High
4 | ... | ... | ... | ...

There are 1 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Sora_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-35 | Path Traversal | High
2 | T1040 | CWE-294 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | ... | ... | ... | ...

There are 21 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Sora. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `%PROGRAMDATA%\checkmk\agent\local` | High
2 | File | `.htaccess` | Medium
3 | File | `/add-company.php` | High
4 | File | `/admin/?/layout/add` | High
5 | File | `/admin/action/new-father.php` | High
6 | File | `/admin/add-subadmin.php` | High
7 | File | `/admin/admin/save` | High
8 | File | `/admin/admin_cl.php?mudi=revPwd` | High
9 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/deferred_table.php` | High
10 | File | `/admin/categories/update` | High
11 | File | `/admin/class-result.php` | High
12 | File | `/admin/dialog/select_images_post.php` | High
13 | File | `/admin/edit-nurse.php` | High
14 | File | `/admin/featured.php` | High
15 | File | `/admin/index.php` | High
16 | File | `/admin/manage_register.php` | High
17 | File | `/admin/overtime_add.php` | High
18 | File | `/admin/pass-bwdates-reports-details.php` | High
19 | File | `/admin/property-details.php` | High
20 | File | `/Admin/Proses_Edit_Akun.php` | High
21 | File | `/admin/search-medicalcard.php` | High
22 | File | `/admin/tag/save` | High
23 | File | `/admin/view-card-detail.php` | High
24 | File | `/admin/view-foreigner-ticket.php` | High
25 | File | `/ajax.php` | Medium
26 | File | `/api/admin/common/download/templates` | High
27 | File | `/api/admin/system/store/order/list` | High
28 | File | `/api/DataDictionary/GetItemList` | High
29 | File | `/api/email_accounts` | High
30 | File | `/app/config/of` | High
31 | File | `/APR/login.php` | High
32 | File | `/artist-display.php` | High
33 | File | `/ASDKAPI/api/v8.6/item/addfile` | High
34 | File | `/att_single_view.php` | High
35 | File | `/boafrm/formNtp` | High
36 | File | `/boafrm/formVpnConfigSetup` | High
37 | File | `/boafrm/formWsc` | High
38 | File | `/business/qnaire/upload.jsp` | High
39 | File | `/cgi-bin/cstecgi.cgi` | High
40 | File | `/cgi-bin/hd_config.cgi` | High
41 | File | `/cgi-bin/jumpto.php?class=user&page=config_save&isphp=1` | High
42 | File | `/cgi-bin/mainfunction.cgi` | High
43 | File | `/cgi-bin/session_login.cgi` | High
44 | File | `/cgi-bin/wizard_mgr.cgi` | High
45 | File | `/CGI?RestApi=SetHostname` | High
46 | File | `/check-appointment.php` | High
47 | File | `/classes/Master.php` | High
48 | File | `/classes/Master.php?f=delete_category` | High
49 | File | `/com/tiandy/easy7/core/bo/CLSBODownLoad.java` | High
50 | File | `/control/forgot_pass.php` | High
51 | File | `/create-ticket.php` | High
52 | File | `/dataSet/resolveSql` | High
53 | File | `/defUser/pageUser` | High
54 | File | `/details.php` | Medium
55 | File | `/endpoint/delete.php` | High
56 | File | `/etc/shadow` | Medium
57 | File | `/etc/shadow.sample` | High
58 | File | `/etc/srapi/config/system.conf` | High
59 | ... | ... | ...

There are 512 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://blog.trendmicro.co.jp/wp-content/uploads/2020/02/IoCs_SORA_UNSTABLE.pdf
* https://s.tencent.com/research/report/1177.html
* https://urlhaus.abuse.ch/url/3914973/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
