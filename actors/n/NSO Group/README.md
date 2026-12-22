# NSO Group - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [NSO Group](https://vuldb.com/actor/nso_group). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/nso_group](https://vuldb.com/actor/nso_group)

## Campaigns

The following _campaigns_ are known and can be associated with NSO Group:

* Amnesty International Attacks
* Mansoor Attack
* Pegasus

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with NSO Group:

* [DE](https://vuldb.com/country/de)
* [US](https://vuldb.com/country/us)
* [GB](https://vuldb.com/country/gb)
* ...

There are 3 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of NSO Group.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [3.13.132.96](https://vuldb.com/ip/3.13.132.96) | ec2-3-13-132-96.us-east-2.compute.amazonaws.com | Pegasus | Medium
2 | [3.16.75.157](https://vuldb.com/ip/3.16.75.157) | ec2-3-16-75-157.us-east-2.compute.amazonaws.com | Pegasus | Medium
3 | [13.58.85.100](https://vuldb.com/ip/13.58.85.100) | ec2-13-58-85-100.us-east-2.compute.amazonaws.com | Pegasus | Medium
4 | [13.59.79.240](https://vuldb.com/ip/13.59.79.240) | ec2-13-59-79-240.us-east-2.compute.amazonaws.com | Pegasus | Medium
5 | [18.191.63.125](https://vuldb.com/ip/18.191.63.125) | ec2-18-191-63-125.us-east-2.compute.amazonaws.com | Pegasus | Medium
6 | [18.217.13.50](https://vuldb.com/ip/18.217.13.50) | ec2-18-217-13-50.us-east-2.compute.amazonaws.com | Pegasus | Medium
7 | [18.225.12.72](https://vuldb.com/ip/18.225.12.72) | ec2-18-225-12-72.us-east-2.compute.amazonaws.com | Pegasus | Medium
8 | [23.239.16.143](https://vuldb.com/ip/23.239.16.143) | li685-143.members.linode.com | Pegasus | High
9 | [45.32.105.249](https://vuldb.com/ip/45.32.105.249) | 45.32.105.249.vultrusercontent.com | Pegasus | Medium
10 | [45.60.241.11](https://vuldb.com/ip/45.60.241.11) | - | - | High
11 | ... | ... | ... | ...

There are 42 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _NSO Group_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22, CWE-23, CWE-24, CWE-35 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-88, CWE-94, CWE-1321 | Argument Injection | High
5 | T1059.007 | CWE-79, CWE-80, CWE-84 | Basic Cross Site Scripting | High
6 | T1068 | CWE-250, CWE-266, CWE-269, CWE-272, CWE-273, CWE-284 | Execution with Unnecessary Privileges | High
7 | ... | ... | ... | ...

There are 22 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by NSO Group. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/Actions.php` | Medium
2 | File | `/activity/newActivityedit.php?DontCheckLogin=1&id=null&ret=mod1` | High
3 | File | `/admin#themes` | High
4 | File | `/admin-page.php` | High
5 | File | `/admin/#maintenance_sysTask/edit` | High
6 | File | `/admin/?/snippet/edit/3` | High
7 | File | `/admin/?page=establishment` | High
8 | File | `/admin/add-directory.php` | High
9 | File | `/admin/add_query_account.php` | High
10 | File | `/admin/admin_running.php` | High
11 | File | `/admin/ajax.php?action=delete_application` | High
12 | File | `/admin/ajax.php?action=login` | High
13 | File | `/admin/category.php` | High
14 | File | `/admin/cmsWebFile/doUpload` | High
15 | File | `/admin/Create_category.php` | High
16 | File | `/admin/delete-session.php` | High
17 | File | `/admin/domain_management.php?id=0&list=whitelist&remove=pligg.com` | High
18 | File | `/admin/edit-card-detail.php` | High
19 | File | `/admin/edit-class.php` | High
20 | File | `/admin/edit-equipmentform.php` | High
21 | File | `/admin/edit_room.php` | High
22 | File | `/admin/edit_student.php` | High
23 | File | `/admin/edit_user.php` | High
24 | File | `/admin/index.php` | High
25 | File | `/admin/login.php` | High
26 | File | `/admin/manage-art-medium.php` | High
27 | File | `/admin/manage-users.php` | High
28 | File | `/admin/post/list` | High
29 | File | `/admin/publishnews.php` | High
30 | File | `/admin/subscriber-csv.php` | High
31 | File | `/admin/SysModule/edit.html` | High
32 | File | `/admin/tag.php` | High
33 | File | `/admin/template/update` | High
34 | File | `/admin/unreadenq.php` | High
35 | File | `/admin/upload/upimage.html` | High
36 | File | `/admin/user-payment.php` | High
37 | File | `/admin/user.php` | High
38 | File | `/admin/user/list` | High
39 | File | `/admin/userlist.php` | High
40 | File | `/admin/view-enquiry.php` | High
41 | File | `/adminapi/export/product_list` | High
42 | File | `/Administrator/PHP/AdminAddUser.php` | High
43 | File | `/Administrator/PHP/AdminEditCategory.php` | High
44 | File | `/adminLogin.php` | High
45 | File | `/admin_single_student.php` | High
46 | File | `/ajax.php?action=delete_position` | High
47 | File | `/api` | Low
48 | File | `/api/boards/:boardId/custom-fields/:customFieldId` | High
49 | File | `/api/monitors/import` | High
50 | File | `/api/v1/users/` | High
51 | File | `/app/api/controller/Store.php` | High
52 | File | `/app/complaint.php` | High
53 | File | `/apprain/developer/addons/update/hysontable` | High
54 | File | `/apprain/developer/addons/update/rich_text_editor` | High
55 | File | `/apps/meteor/app/irc/server/servers/RFC2813/parseMessage.js` | High
56 | File | `/auth/soup-auth-digest.c` | High
57 | File | `/backup/import` | High
58 | File | `/basico/webservice/imprimir-danfe/id/` | High
59 | File | `/bid/1/admin/entry-edit/` | High
60 | File | `/boafrm/formDdns` | High
61 | File | `/boafrm/formFilter` | High
62 | File | `/boafrm/formParentControl` | High
63 | ... | ... | ...

There are 555 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/
* https://citizenlab.ca/2018/07/nso-spyware-targeting-amnesty-international/
* https://citizenlab.ca/2021/08/bahrain-hacks-activists-with-nso-group-zero-click-iphone-exploits/
* https://citizenlab.ca/2022/07/geckospy-pegasus-spyware-used-against-thailands-pro-democracy-movement/
* https://www.amnesty.org/en/latest/research/2021/07/forensic-methodology-report-how-to-catch-nso-groups-pegasus/
* https://www.nsogroup.com

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
