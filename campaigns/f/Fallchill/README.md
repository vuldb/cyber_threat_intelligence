# Fallchill - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Fallchill_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Fallchill:

* [VN](https://vuldb.com/country/vn)

## Actors

These _actors_ are associated with Fallchill or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Lazarus](https://vuldb.com/actor/lazarus) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Fallchill.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [5.79.99.169](https://vuldb.com/ip/5.79.99.169) | nsg037-19.divide.nl | [Lazarus](https://vuldb.com/actor/lazarus) | High
2 | [27.123.221.66](https://vuldb.com/ip/27.123.221.66) | 66-221.fiber.net.id | [Lazarus](https://vuldb.com/actor/lazarus) | High
3 | [36.71.90.4](https://vuldb.com/ip/36.71.90.4) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
4 | [41.92.208.194](https://vuldb.com/ip/41.92.208.194) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
5 | [41.92.208.196](https://vuldb.com/ip/41.92.208.196) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
6 | [41.92.208.197](https://vuldb.com/ip/41.92.208.197) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
7 | [50.62.168.157](https://vuldb.com/ip/50.62.168.157) | p3nwvpweb145.shr.prod.phx3.secureserver.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
8 | [59.90.93.138](https://vuldb.com/ip/59.90.93.138) | static.bb.knl.59.90.93.138.bsnl.in | [Lazarus](https://vuldb.com/actor/lazarus) | High
9 | [62.243.45.227](https://vuldb.com/ip/62.243.45.227) | - | [Lazarus](https://vuldb.com/actor/lazarus) | High
10 | [64.29.144.201](https://vuldb.com/ip/64.29.144.201) | ntfw1c25.carrierzone.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
11 | [66.175.41.191](https://vuldb.com/ip/66.175.41.191) | winVIPnatfl.hostopia.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
12 | [66.232.121.65](https://vuldb.com/ip/66.232.121.65) | 66-232-121-65.static.hvvc.us | [Lazarus](https://vuldb.com/actor/lazarus) | High
13 | [66.242.128.11](https://vuldb.com/ip/66.242.128.11) | hdflns11.fl.hostdepot.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
14 | [66.242.128.12](https://vuldb.com/ip/66.242.128.12) | hdflns12.fl.hostdepot.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
15 | [66.242.128.13](https://vuldb.com/ip/66.242.128.13) | hdflns13.fl.hostdepot.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
16 | [66.242.128.134](https://vuldb.com/ip/66.242.128.134) | hdflsf03.fl.hostdepot.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
17 | [66.242.128.140](https://vuldb.com/ip/66.242.128.140) | hdflsf01.fl.hostdepot.net | [Lazarus](https://vuldb.com/actor/lazarus) | High
18 | ... | ... | ... | ...

There are 69 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Fallchill. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-35 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Fallchill. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?explorer/upload/serverDownload` | High
2 | File | `/admin` | Low
3 | File | `/admin.php` | Medium
4 | File | `/admin.php?controller=admin_commonuser` | High
5 | File | `/admin/admin-profile.php` | High
6 | File | `/admin/ajax.php?action=get_cart_items` | High
7 | File | `/admin/config/express` | High
8 | File | `/admin/manage-art-medium.php` | High
9 | File | `/admin/pages/list` | High
10 | File | `/admin/print.php` | High
11 | File | `/admin/templets_one_edit.php` | High
12 | File | `/admin_class.php` | High
13 | File | `/alarms//` | Medium
14 | File | `/api/ai/approvals` | High
15 | File | `/api/ce/submit` | High
16 | File | `/api/chat/completions` | High
17 | File | `/api/debug/pprof/*` | High
18 | File | `/api/extract` | Medium
19 | File | `/api/language` | High
20 | File | `/api/otp_enroll` | High
21 | File | `/api/social_post_attachments` | High
22 | File | `/api/system/upload-logo` | High
23 | File | `/api/users` | Medium
24 | File | `/api/v1/enrichment/lookup` | High
25 | File | `/Api/V8/module` | High
26 | File | `/app/admin/controller/file/File.php` | High
27 | File | `/App/Tpl/Member/Default/Order/index.html.Attackers` | High
28 | File | `/Articulos/Create` | High
29 | File | `/auth/saml/callback` | High
30 | File | `/azcall/adm/gestao_loja/sis.php?t=consultar` | High
31 | File | `/bin/ioos` | Medium
32 | File | `/boafrm/formDosCfg` | High
33 | File | `/business/qnaire/upload.jsp` | High
34 | File | `/bwdates-reports.php` | High
35 | File | `/C6/JHSoft.Web.HrmAttendance/attendance_out_approve.aspx` | High
36 | File | `/centrosnet/ultralogin.php` | High
37 | File | `/cgi-bin/admin/testserver.cgi` | High
38 | File | `/cgi-bin/app_mgr.cgi` | High
39 | File | `/cgi-bin/cstecgi.cgi` | High
40 | File | `/cgi-bin/logs_smtp.cgi` | High
41 | File | `/cloudstore/ecode/setup/ecology_dev.zip` | High
42 | File | `/config/getuser` | High
43 | File | `/details.php` | Medium
44 | File | `/dev/random` | Medium
45 | File | `/download/.metube/cookies.txt` | High
46 | File | `/endpoint/update-tracker.php` | High
47 | File | `/etc/frr` | Medium
48 | File | `/files/` | Low
49 | File | `/formLoginAuth.htm` | High
50 | File | `/fos/admin/ajax.php?action=confirm_order` | High
51 | File | `/fs2/bin/iscm` | High
52 | File | `/git-hooks/pre-commit` | High
53 | File | `/goform/change_password_process` | High
54 | File | `/goform/formPPTPSetup` | High
55 | ... | ... | ...

There are 475 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://us-cert.cisa.gov/ncas/alerts/TA17-318A

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
