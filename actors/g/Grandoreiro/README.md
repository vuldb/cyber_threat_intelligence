# Grandoreiro - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Grandoreiro](https://vuldb.com/actor/grandoreiro). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/grandoreiro](https://vuldb.com/actor/grandoreiro)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Grandoreiro:

* [RU](https://vuldb.com/country/ru)
* [US](https://vuldb.com/country/us)
* [NL](https://vuldb.com/country/nl)
* ...

There are 10 more country items available. Please use our online service to access the data.

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Grandoreiro.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [3.80.80.137](https://vuldb.com/ip/3.80.80.137) | ec2-3-80-80-137.compute-1.amazonaws.com | - | Medium
2 | [3.83.187.184](https://vuldb.com/ip/3.83.187.184) | ec2-3-83-187-184.compute-1.amazonaws.com | - | Medium
3 | [3.144.135.247](https://vuldb.com/ip/3.144.135.247) | ec2-3-144-135-247.us-east-2.compute.amazonaws.com | - | Medium
4 | [3.208.19.130](https://vuldb.com/ip/3.208.19.130) | ec2-3-208-19-130.compute-1.amazonaws.com | - | Medium
5 | [4.229.235.160](https://vuldb.com/ip/4.229.235.160) | - | - | High
6 | [15.188.63.127](https://vuldb.com/ip/15.188.63.127) | ec2-15-188-63-127.eu-west-3.compute.amazonaws.com | - | Medium
7 | [15.228.57.146](https://vuldb.com/ip/15.228.57.146) | ec2-15-228-57-146.sa-east-1.compute.amazonaws.com | - | Medium
8 | [15.228.233.242](https://vuldb.com/ip/15.228.233.242) | ec2-15-228-233-242.sa-east-1.compute.amazonaws.com | - | Medium
9 | [15.229.47.198](https://vuldb.com/ip/15.229.47.198) | ec2-15-229-47-198.sa-east-1.compute.amazonaws.com | - | Medium
10 | ... | ... | ... | ...

There are 38 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Grandoreiro_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22, CWE-24 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | T1059 | CWE-94 | Argument Injection | High
5 | ... | ... | ... | ...

There are 15 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Grandoreiro. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/add_account.php` | High
2 | File | `/admin/admin-profile.php` | High
3 | File | `/admin/emp-profile-avatar.php` | High
4 | File | `/api/runs/search/run/` | High
5 | File | `/apps/system/api/user.go` | High
6 | File | `/archibus/login.axvw` | High
7 | File | `/assets/components/gallery/connector.php` | High
8 | File | `/backend/admin/his_admin_add_lab_equipment.php` | High
9 | File | `/backend/admin/his_admin_register_patient.php` | High
10 | File | `/bin/ntfs-3g` | Medium
11 | File | `/cgi-bin/wapopen` | High
12 | File | `/classes/SystemSettings.php?f=update_settings` | High
13 | File | `/download` | Medium
14 | File | `/equipment/get_Information` | High
15 | File | `/foms/routers/place-order.php` | High
16 | File | `/forum/away.php` | High
17 | File | `/home/index.html#hashHome` | High
18 | File | `/index.php/client/message/message_read/xxxxxxxx[random-msg-hash]` | High
19 | File | `/kortex_lite/control/edit_profile.php` | High
20 | File | `/mgmt/tm/util/bash` | High
21 | File | `/request.php` | Medium
22 | File | `/SASWebReportStudio/logonAndRender.do` | High
23 | ... | ... | ...

There are 187 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://bazaar.abuse.ch/sample/def67f77584966fa4db00eca160ae28bd23b8bfef4f13bea76ab2921b545f85f/
* https://cybersecuritynews.com/hackers-use-grandoreiro-malware-to-target-portuguese-banks/
* https://exchange.xforce.ibmcloud.com/report/details/guid:6ce86d1d2e9c4d47b70c16b12a3e27fc
* https://exchange.xforce.ibmcloud.com/report/details/guid:ef382c1e6bc3aafba356e85572004772
* https://threatfox.abuse.ch
* https://tracker.viriback.com/index.php?q=51.77.193.20
* https://twitter.com/beethzydyaz/status/1382737444169265160
* https://twitter.com/Dkavalanche/status/1670618649651040256
* https://twitter.com/Merlax_/status/1594862075897339904
* https://www.joesandbox.com/analysis/1903346/0/html#domains
* https://www.welivesecurity.com/en/eset-research/eset-takes-part-global-operation-disrupt-grandoreiro-banking-trojan/
* https://www.zscaler.com/blogs/security-research/grandoreiro-banking-trojan-new-ttps-targeting-various-industry-verticals
* https://x.com/500mk500/status/1863622487159816567

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
