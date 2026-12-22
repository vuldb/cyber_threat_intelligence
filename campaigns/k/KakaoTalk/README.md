# KakaoTalk - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the campaign known as _KakaoTalk_. The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor](https://vuldb.com/actor)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with KakaoTalk:

* [CN](https://vuldb.com/country/cn)
* [JP](https://vuldb.com/country/jp)

## Actors

These _actors_ are associated with KakaoTalk or other actors linked to the campaign.

ID | Actor | Confidence
-- | ----- | ----------
1 | [Konni](https://vuldb.com/actor/konni) | High

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of KakaoTalk.

ID | IP address | Hostname | Actor | Confidence
-- | ---------- | -------- | ----- | ----------
1 | [96.62.214.5](https://vuldb.com/ip/96.62.214.5) | - | [Konni](https://vuldb.com/actor/konni) | High
2 | [157.180.88.26](https://vuldb.com/ip/157.180.88.26) | static.26.88.180.157.clients.prevps.com | [Konni](https://vuldb.com/actor/konni) | High
3 | [178.16.54.208](https://vuldb.com/ip/178.16.54.208) | - | [Konni](https://vuldb.com/actor/konni) | High
4 | ... | ... | ... | ...

There are 1 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used within KakaoTalk. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-22 | Path Traversal | High
2 | T1068 | CWE-284 | Execution with Unnecessary Privileges | High
3 | T1202 | CWE-78 | Command Shell in Externally Accessible Directory | High

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration during KakaoTalk. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/adminapi/system/crud` | High
2 | File | `app/services/product/product/CopyTaobaoServices.php` | High

## References

The following list contains _external sources_ which discuss the campaign and the associated activities:

* https://www.genians.co.kr/en/blog/threat_intelligence/kakaotalk

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
