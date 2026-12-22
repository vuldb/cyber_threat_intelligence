# Phoenix - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Phoenix_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Phoenix:

* [CN](https://vuldb.com/country/cn)
* [SG](https://vuldb.com/country/sg)
* [JP](https://vuldb.com/country/jp)
* ...

There are 3 more country items available. Please use our online service to access the data.

## Actors

These _actors_ are associated with Phoenix or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
2 | [MuddyWater](https://vuldb.com/actor/muddywater) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Phoenix.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [8.212.128.102](https://vuldb.com/ip/8.212.128.102) | - | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
2 | [8.220.130.133](https://vuldb.com/ip/8.220.130.133) | - | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
3 | [8.220.190.2](https://vuldb.com/ip/8.220.190.2) | - | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
4 | [23.95.166.127](https://vuldb.com/ip/23.95.166.127) | 23-95-166-127-host.colocrossing.com | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
5 | [38.162.114.0](https://vuldb.com/ip/38.162.114.0) | - | [Phoenix System](https://vuldb.com/actor/phoenix_system) | High
6 | ... | ... | ... | ...

There are 20 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Phoenix. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-24, CWE-35, CWE-425 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-264, CWE-266, CWE-269, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 24 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Phoenix. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/?r=email/api/mark&op=delFromSend` | High
2 | File | `/aboutedit.php` | High
3 | File | `/AcceptZip.ashx` | High
4 | File | `/Actions.php` | Medium
5 | File | `/ad/queryAll` | Medium
6 | File | `/addQuestion.php` | High
7 | File | `/adm/index.php` | High
8 | File | `/Adm/OperatorStop` | High
9 | File | `/admin-manage-user.php` | High
10 | File | `/admin-profile.php` | High
11 | File | `/admin/?page=musics/manage_music` | High
12 | File | `/admin/?page=system_info` | High
13 | File | `/admin/about.php` | High
14 | File | `/admin/add_cars.php` | High
15 | File | `/admin/admin-profile.php` | High
16 | File | `/admin/adminHome.php` | High
17 | File | `/admin/admin_class_novo.php` | High
18 | File | `/admin/admin_user.php` | High
19 | File | `/admin/appointment.php` | High
20 | File | `/admin/assets/plugins/DataTables/media/unit_testing/templates/empty_table.php` | High
21 | File | `/admin/assigned-requests.php` | High
22 | File | `/admin/blood/update/B-.php` | High
23 | File | `/admin/book-details.php` | High
24 | File | `/admin/categories/manage_category.php` | High
25 | File | `/admin/categories/save` | High
26 | File | `/admin/category_row.php` | High
27 | File | `/Admin/changepassword.php` | High
28 | File | `/admin/chatroom.php` | High
29 | File | `/admin/checklogin.php` | High
30 | File | `/admin/clients` | High
31 | File | `/admin/communitymanagement.php` | High
32 | File | `/admin/company/index.php` | High
33 | File | `/admin/conferences/get-all-status/` | High
34 | File | `/admin/confirm_reserve.php` | High
35 | File | `/admin/contactus.php` | High
36 | File | `/admin/deleteuser.php` | High
37 | File | `/admin/delete_room.php` | High
38 | File | `/admin/delete_s6.php` | High
39 | File | `/admin/department.php` | High
40 | File | `/admin/edituser.php` | High
41 | File | `/admin/edit_room.php` | High
42 | File | `/Admin/facilitator.php` | High
43 | File | `/admin/get_price.php` | High
44 | File | `/admin/group/list/` | High
45 | File | `/admin/index.php` | High
46 | File | `/admin/index.php/datafile/download` | High
47 | File | `/admin/list_resource_icon.php?action=delete` | High
48 | File | `/Admin/login.php` | High
49 | File | `/admin/manage-ambulance.php` | High
50 | File | `/admin/manage_complaint.php` | High
51 | File | `/admin/member_save.php` | High
52 | File | `/admin/products/index.php` | High
53 | File | `/admin/read.php?mudi=getSignal` | High
54 | File | `/Admin/registration.php` | High
55 | File | `/admin/reminders/manage_reminder.php` | High
56 | File | `/admin/search.php` | High
57 | File | `/admin/settings/` | High
58 | File | `/admin/students/view_student.php` | High
59 | File | `/admin/subject.php` | High
60 | File | `/admin/template` | High
61 | File | `/admin/update_s3.php` | High
62 | File | `/admin/user-payment.php` | High
63 | File | `/admin/user/index.php?view=edit` | High
64 | File | `/admin/users.php` | High
65 | File | `/admin/view-appointment.php` | High
66 | File | `/admin/view-enquiry.php` | High
67 | File | `/admin/view-incomingvehicle-detail.php` | High
68 | File | `/adminPage/main/upload` | High
69 | File | `/adms/admin/?page=vehicles/sell_vehicle` | High
70 | File | `/ajax.php?action=delete_employee_attendance_single` | High
71 | File | `/ajax.php?action=read_msg` | High
72 | File | `/ajax.php?action=save_station` | High
73 | File | `/api/file/downloadfile` | High
74 | File | `/api/files/recipepictures/` | High
75 | File | `/api/jobs` | Medium
76 | File | `/api/logs/error/1` | High
77 | File | `/api/sys/login` | High
78 | File | `/api/tasks` | Medium
79 | File | `/api/user` | Medium
80 | File | `/api/v1/login` | High
81 | File | `/api/workspace/` | High
82 | File | `/application/down.php` | High
83 | File | `/auth/list_projects` | High
84 | File | `/authentication.cgi` | High
85 | File | `/back/index.php/user/User/?1` | High
86 | File | `/balance/service/list` | High
87 | File | `/bishe/register` | High
88 | File | `/boafrm/formVpnConfigSetup` | High
89 | File | `/boafrm/formWsc` | High
90 | File | `/c6/Jhsoft.Web.projectmanage/ProjectManage/XmlHttp.aspx/?Type=add` | High
91 | File | `/categories.php` | High
92 | File | `/category.php` | High
93 | File | `/categoryvalue.php` | High
94 | File | `/cgi-bin/api.values.post` | High
95 | ... | ... | ...

There are 841 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://unit42.paloaltonetworks.com/boggy-serpens-threat-assessment/
* https://www.group-ib.com/blog/phoenix-phaas-kit-smishing/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
