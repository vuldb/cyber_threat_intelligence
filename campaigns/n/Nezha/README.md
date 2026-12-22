# Nezha - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _Nezha_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Nezha:

* [CN](https://vuldb.com/country/cn)
* [IE](https://vuldb.com/country/ie)

## Actors

These _actors_ are associated with Nezha or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [China-nexus](https://vuldb.com/actor/china-nexus) | High
2 | [Nezha](https://vuldb.com/actor/nezha) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Nezha.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [45.207.220.12](https://vuldb.com/ip/45.207.220.12) | - | [China-nexus](https://vuldb.com/actor/china-nexus) | High
2 | [47.79.42.91](https://vuldb.com/ip/47.79.42.91) | - | [Nezha](https://vuldb.com/actor/nezha) | High
3 | [54.46.50.255](https://vuldb.com/ip/54.46.50.255) | ec2-54-46-50-255.ap-east-1.compute.amazonaws.com | [China-nexus](https://vuldb.com/actor/china-nexus) | Medium
4 | ... | ... | ... | ...

There are 1 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within Nezha. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1059.007 | CWE-79 | Basic Cross Site Scripting | High
2 | T1202 | CWE-77, CWE-78 | Command Shell in Externally Accessible Directory | High
3 | T1505 | CWE-89 | SQL Injection | High

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during Nezha. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/admin/delete_s8.php` | High
2 | File | `/cgi-bin/cstecgi.cgi` | High
3 | File | `atendidos_cad.php` | High
4 | ... | ... | ...

There are 7 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.huntress.com/blog/nezha-china-nexus-threat-actor-tool
* https://www.ontinue.com/resource/nezha-the-monitoring-tool-thats-also-a-perfect-rat/

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
