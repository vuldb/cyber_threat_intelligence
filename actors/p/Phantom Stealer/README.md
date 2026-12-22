# Phantom Stealer - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Phantom Stealer](https://vuldb.com/actor/phantom_stealer). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/phantom_stealer](https://vuldb.com/actor/phantom_stealer)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Phantom Stealer:

* [US](https://vuldb.com/country/us)
* [CN](https://vuldb.com/country/cn)
* [ES](https://vuldb.com/country/es)
* ...

There are 16 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Phantom Stealer.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [104.36.180.119](https://vuldb.com/ip/104.36.180.119) | 104-36-180-119.yyz.as62651.net | - | High
2 | [108.171.108.248](https://vuldb.com/ip/108.171.108.248) | 108-171-108-248.sin.as140952.net | - | High
3 | [185.147.214.250](https://vuldb.com/ip/185.147.214.250) | 185-147-214-250.mad.as62651.net | - | High
4 | ... | ... | ... | ...

There are 6 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Phantom Stealer_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23, CWE-35, CWE-36 | Path Traversal | High
2 | T1040 | CWE-294, CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74, CWE-643 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 24 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Phantom Stealer. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?page=tickets` | High
2 | File | `/admin/?page=reminders/view_reminder` | High
3 | File | `/admin/attendance_action.php` | High
4 | File | `/admin/check_availability.php` | High
5 | File | `/admin/edit_student_query.php` | High
6 | File | `/Admin/facilitator.php` | High
7 | File | `/Admin/gametype.php` | High
8 | File | `/admin/index.php` | High
9 | File | `/admin/maintenance/view_designation.php` | High
10 | File | `/admin/Member/index.html` | High
11 | File | `/admin/menu.php` | High
12 | File | `/admin/settings/` | High
13 | File | `/admin/users.php` | High
14 | File | `/admin/view_order.php` | High
15 | File | `/ajax.php?action=save_user` | High
16 | File | `/api/areacliente/pessoa/validarCpf` | High
17 | File | `/Api/FileUploadApi.ashx` | High
18 | File | `/api/v2/serve/awel/flow/import` | High
19 | File | `/api/v2/Zip` | Medium
20 | File | `/api/wizard/getCapability` | High
21 | File | `/app/api/controller/caiji.php` | High
22 | File | `/application/pay/controller/Index.php` | High
23 | File | `/bin/boa` | Medium
24 | File | `/boafrm/formIpQoS` | High
25 | File | `/boafrm/formWsc` | High
26 | File | `/cart2.php` | Medium
27 | File | `/cdm/superadmin_update_profile.php` | High
28 | File | `/cgi-bin/cstecgi.cgi` | High
29 | File | `/cgi-bin/cstecgi.cgi?action=login&flag=ie8` | High
30 | File | `/controller/Index.php` | High
31 | File | `/Default/Bd` | Medium
32 | File | `/deleteanimal.php` | High
33 | File | `/Doctor/user_appointment.php` | High
34 | File | `/DXR.axd` | Medium
35 | File | `/edit-assign-locker.php?ltid=1` | High
36 | File | `/employee_viewmore.php` | High
37 | File | `/etc/shadow.sample` | High
38 | File | `/examples/resources/examples.php` | High
39 | File | `/ext/phar/phar_object.c` | High
40 | File | `/forms/chromium/convert/url` | High
41 | File | `/forum/away.php` | High
42 | File | `/Front-end/faculty.php` | High
43 | File | `/goform/addressNat` | High
44 | File | `/goform/formArpBindConfig` | High
45 | File | `/goform/formSetEasy_Wizard` | High
46 | File | `/goform/formUserStatusRemark` | High
47 | File | `/goform/getLogFile` | High
48 | File | `/goform/openSchedWifi` | High
49 | File | `/goform/qossetting` | High
50 | File | `/goform/QuickIndex` | High
51 | File | `/goform/setDmzInfo` | High
52 | File | `/goform/webtypelibrary` | High
53 | File | `/goform/wizardset` | High
54 | File | `/improve/home.php` | High
55 | File | `/include/file.php` | High
56 | File | `/index.php` | Medium
57 | File | `/mail/index.html` | High
58 | File | `/manage/delete_query.php` | High
59 | File | `/model/update_classroom.php` | High
60 | File | `/module/word_model/view/index.php` | High
61 | File | `/multi-vendor-shopping-script/product-list.php` | High
62 | File | `/mygym/admin/index.php` | High
63 | File | `/nac/naccheck.php` | High
64 | ... | ... | ...

There are 565 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://threatfox.abuse.ch
* https://www.group-ib.com/blog/phantom-stealer-credential-theft/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
