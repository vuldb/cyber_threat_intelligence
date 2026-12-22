# FortiOS - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [FortiOS](https://vuldb.com/actor/fortios). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/fortios](https://vuldb.com/actor/fortios)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with FortiOS:

* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)
* [IO](https://vuldb.com/country/io)
* ...

There are 6 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of FortiOS.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [66.42.91.32](https://vuldb.com/ip/66.42.91.32) | 66.42.91.32.bwhserver.com | - | High
2 | [103.131.189.143](https://vuldb.com/ip/103.131.189.143) | - | - | High
3 | [107.148.27.117](https://vuldb.com/ip/107.148.27.117) | - | - | High
4 | ... | ... | ... | ...

There are 8 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _FortiOS_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-24, CWE-37 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | ... | ... | ... | ...

There are 17 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by FortiOS. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/+CSCOE+/logon.html` | High
2 | File | `/admin/ajax.php` | High
3 | File | `/admin/config.php?display=disa&view=form` | High
4 | File | `/admin/content/index` | High
5 | File | `/admin/login.php` | High
6 | File | `/admin/regester.php` | High
7 | File | `/admin/upload` | High
8 | File | `/admin/user/manage_user.php` | High
9 | File | `/admin/users.php?source=edit_user&id=1` | High
10 | File | `/administrator/components/table_manager/` | High
11 | File | `/api/trackedEntityInstances` | High
12 | File | `/api/v1/snapshots` | High
13 | File | `/api/v1/terminal/sessions/?limit=1` | High
14 | File | `/apply_noauth.cgi` | High
15 | File | `/bin/webs` | Medium
16 | File | `/cgi-bin/luci/rc` | High
17 | File | `/cgi-bin/portal` | High
18 | File | `/cgi-bin/wlogin.cgi` | High
19 | File | `/common/info.cgi` | High
20 | File | `/crmeb/crmeb/services/UploadService.php` | High
21 | File | `/Duty/AjaxHandle/Write/UploadFile.ashx` | High
22 | File | `/file_manager/login.php` | High
23 | File | `/Items/*/RemoteImages/Download` | High
24 | File | `/login` | Low
25 | File | `/login.php?m=admin&c=Field&a=channel_edit` | High
26 | File | `/login_up.php` | High
27 | File | `/osms/assets/plugins/jquery-validation-1.11.1/demo/captcha/index.php` | High
28 | File | `/philosophy/admin/login.php` | High
29 | File | `/philosophy/admin/user/controller.php?action=add` | High
30 | File | `/protocol/index.php` | High
31 | ... | ... | ...

There are 260 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://www.fortiguard.com/psirt/FG-IR-22-398

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
