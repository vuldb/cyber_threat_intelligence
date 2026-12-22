# Pacha - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Pacha](https://vuldb.com/actor/pacha). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/pacha](https://vuldb.com/actor/pacha)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Pacha:

* [US](https://vuldb.com/country/us)
* [SV](https://vuldb.com/country/sv)
* [RU](https://vuldb.com/country/ru)
* ...

There are 10 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Pacha.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [5.254.96.150](https://vuldb.com/ip/5.254.96.150) | - | - | High
2 | [23.175.0.142](https://vuldb.com/ip/23.175.0.142) | - | - | High
3 | [34.193.88.221](https://vuldb.com/ip/34.193.88.221) | ec2-34-193-88-221.compute-1.amazonaws.com | - | Medium
4 | [34.196.173.143](https://vuldb.com/ip/34.196.173.143) | ec2-34-196-173-143.compute-1.amazonaws.com | - | Medium
5 | [35.168.52.211](https://vuldb.com/ip/35.168.52.211) | ec2-35-168-52-211.compute-1.amazonaws.com | - | Medium
6 | [37.44.212.223](https://vuldb.com/ip/37.44.212.223) | - | - | High
7 | [37.59.43.136](https://vuldb.com/ip/37.59.43.136) | ns399296.ip-37-59-43.eu | - | High
8 | [37.59.44.93](https://vuldb.com/ip/37.59.44.93) | http1ssh.2gci.net | - | High
9 | [37.59.45.174](https://vuldb.com/ip/37.59.45.174) | ns3000125.ip-37-59-45.eu | - | High
10 | [37.59.54.205](https://vuldb.com/ip/37.59.54.205) | ns3089218.ip-37-59-54.eu | - | High
11 | [37.59.55.60](https://vuldb.com/ip/37.59.55.60) | ns3268026.ip-37-59-55.eu | - | High
12 | [37.120.131.220](https://vuldb.com/ip/37.120.131.220) | - | - | High
13 | [37.139.22.136](https://vuldb.com/ip/37.139.22.136) | - | - | High
14 | ... | ... | ... | ...

There are 50 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Pacha_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-23 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | ... | ... | ... | ...

There are 13 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Pacha. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/add-book.php` | High
2 | File | `/addcompany.php` | High
3 | File | `/admin-inbox.php` | High
4 | File | `/admin/?page=system_info/contact_info` | High
5 | File | `/admin/?page=user/manage` | High
6 | File | `/admin/add-doctor.php` | High
7 | File | `/admin/add-new.php` | High
8 | File | `/admin/add-normal-ticket.php` | High
9 | File | `/admin/adminprofile.php` | High
10 | File | `/admin/book_add.php` | High
11 | File | `/admin/book_row.php` | High
12 | File | `/admin/borrow_add.php` | High
13 | File | `/admin/candidates_add.php` | High
14 | File | `/admin/category_row.php` | High
15 | File | `/admin/cms_content.php` | High
16 | File | `/admin/core/update_student.php` | High
17 | File | `/admin/delete-row.php` | High
18 | File | `/admin/doctors.php` | High
19 | File | `/admin/edit-doc.php` | High
20 | File | `/admin/email_setup.php` | High
21 | File | `/admin/forget-password.php` | High
22 | File | `/admin/home/index.html` | High
23 | File | `/admin/lab.php` | High
24 | File | `/admin/makehtml_freelist_action.php` | High
25 | File | `/admin/manage-category.php` | High
26 | File | `/admin/member_save.php` | High
27 | File | `/admin/mod_room/controller.php?action=add` | High
28 | File | `/admin/operations/booking.php` | High
29 | File | `/admin/patient.php` | High
30 | File | `/admin/return_add.php` | High
31 | File | `/admin/sys_sql_query.php` | High
32 | File | `/admin/tags/save` | High
33 | File | `/admin/topic/list` | High
34 | File | `/admin/vacancy/controller.php` | High
35 | File | `/admin/view-appointment.php` | High
36 | File | `/admin/vote_edit.php` | High
37 | File | `/adminPage/conf/reload` | High
38 | File | `/adminPage/conf/saveCmd` | High
39 | File | `/adminPage/main/upload` | High
40 | File | `/adminPage/www/addOver` | High
41 | File | `/adminpanel/admin/facebox_modal/updateCourse.php` | High
42 | File | `/adminpanel/admin/facebox_modal/updateExaminee.php` | High
43 | File | `/adminpanel/admin/query/loginExe.php` | High
44 | File | `/ajax.php?action=save_schedule` | High
45 | File | `/api.php` | Medium
46 | File | `/apply/index.php` | High
47 | File | `/appointment.php` | High
48 | File | `/auth/userkey/logout.php` | High
49 | File | `/authenticate.php` | High
50 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
51 | ... | ... | ...

There are 445 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://intezer.com/blog/research/technical-analysis-cryptocurrency-mining-war-on-the-cloud/
* https://intezer.com/blog/research/technical-analysis-pacha-group/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
