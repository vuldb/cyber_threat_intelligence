# MagicRAT - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _MagicRAT_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with MagicRAT:

* [US](https://vuldb.com/country/us)
* [PL](https://vuldb.com/country/pl)
* [DE](https://vuldb.com/country/de)
* ...

There are 3 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with MagicRAT or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Lazarus](https://vuldb.com/actor/lazarus) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of MagicRAT.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [52.202.193.124](https://vuldb.com/ip/52.202.193.124) | ec2-52-202-193-124.compute-1.amazonaws.com | [Lazarus](https://vuldb.com/actor/lazarus) | Medium
2 | [64.188.27.73](https://vuldb.com/ip/64.188.27.73) | 64.188.27.73.static.quadranet.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
3 | [66.154.102.91](https://vuldb.com/ip/66.154.102.91) | 66.154.102.91.static.quadranet.com | [Lazarus](https://vuldb.com/actor/lazarus) | High
4 | ... | ... | ... | ...

There are 2 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within MagicRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
3 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
4 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
5 | ... | ... | ... | ...

There are 17 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during MagicRAT. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `.htaccess` | Medium
2 | File | `/add-book.php` | High
3 | File | `/addcompany.php` | High
4 | File | `/admin-inbox.php` | High
5 | File | `/admin/add-doctor.php` | High
6 | File | `/admin/add-normal-ticket.php` | High
7 | File | `/admin/adminprofile.php` | High
8 | File | `/admin/candidates_add.php` | High
9 | File | `/admin/core/update_student.php` | High
10 | File | `/admin/delete-row.php` | High
11 | File | `/admin/email_setup.php` | High
12 | File | `/admin/forget-password.php` | High
13 | File | `/admin/home/index.html` | High
14 | File | `/admin/loginc.php` | High
15 | File | `/admin/manage-category.php` | High
16 | File | `/admin/member_save.php` | High
17 | File | `/admin/operations/booking.php` | High
18 | File | `/admin/students/view_student.php` | High
19 | File | `/admin/tags/save` | High
20 | File | `/admin/topic/list` | High
21 | File | `/ajax.php?action=save_schedule` | High
22 | File | `/Applications/Calculator.app/Contents/MacOS/Calculator` | High
23 | File | `/appointment.php` | High
24 | File | `/auth/userkey/logout.php` | High
25 | File | `/bill/add_bill.php` | High
26 | File | `/branch.php` | Medium
27 | File | `/business/common/sms/sendsms.jsp` | High
28 | File | `/cgi-bin/` | Medium
29 | File | `/cgi-bin/luci` | High
30 | File | `/clientdetails/admin/index.php` | High
31 | File | `/common/info.cgi` | High
32 | File | `/config.cgi?webmin` | High
33 | File | `/contact.php` | Medium
34 | File | `/data/inc/images.php` | High
35 | File | `/dev/block/mmcblk0rpmb` | High
36 | File | `/edit` | Low
37 | File | `/edit-phlebotomist.php` | High
38 | File | `/equipment/get_Information` | High
39 | File | `/etc/passwd` | Medium
40 | File | `/etc/stunnel.key` | High
41 | File | `/etc/sysconfig/btrfsmaintenance` | High
42 | File | `/forgot_passfarmer.php` | High
43 | File | `/framework/modules/notfound/controllers/notfoundController.php` | High
44 | File | `/gadgets/definitions/uptime.CapacityWhatIfGadget/getmetrics.php` | High
45 | File | `/hospital/hms/admin/manage-doctors.php` | High
46 | File | `/index.php` | Medium
47 | File | `/index.php/team_members/save_profile_image/` | High
48 | File | `/index.php?articleadmin/getallcon` | High
49 | ... | ... | ...

There are 424 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://blog.talosintelligence.com/2022/09/lazarus-magicrat.html

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
