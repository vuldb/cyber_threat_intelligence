# Gh0stnet - Cyber Threat Intelligence

These _indicators_ were reported, collected, and generated during the [VulDB CTI analysis](https://vuldb.com/kb/cti) of the actor known as [Gh0stnet](https://vuldb.com/actor/gh0stnet). The _activity monitoring_ correlates data from social media, forums, chat rooms, and darknet markets. It helps to determine associated actors, specific activities, expected intentions, emerging research, and ongoing attacks. Our unique _predictive model_ uses _big data_ to forecast activities and their characteristics.

_Live data_ and more _analysis capabilities_ are available at [https://vuldb.com/actor/gh0stnet](https://vuldb.com/actor/gh0stnet)

## Countries

These _countries_ are directly (e.g. origin of attacks) or indirectly (e.g. access by proxy) associated with Gh0stnet:

* [HK](https://vuldb.com/country/hk)
* [CN](https://vuldb.com/country/cn)
* [US](https://vuldb.com/country/us)

## IOC - Indicator of Compromise

These _indicators of compromise_ (IOC) indicate associated network resources which are known to be part of research and attack activities of Gh0stnet.

ID | IP address | Hostname | Campaign | Confidence
-- | ---------- | -------- | -------- | ----------
1 | [27.50.54.213](https://vuldb.com/ip/27.50.54.213) | - | - | High
2 | [27.124.32.50](https://vuldb.com/ip/27.124.32.50) | - | - | High
3 | [27.124.46.101](https://vuldb.com/ip/27.124.46.101) | - | - | High
4 | [38.47.240.33](https://vuldb.com/ip/38.47.240.33) | - | - | High
5 | ... | ... | ... | ...

There are 18 more IOC items available. Please use our online service to access the data.

## TTP - Tactics, Techniques, Procedures

_Tactics, techniques, and procedures_ (TTP) summarize the suspected MITRE ATT&CK techniques used by _Gh0stnet_. This data is unique as it uses our predictive model for actor profiling.

ID | Technique | Weakness | Description | Confidence
-- | --------- | -------- | ----------- | ----------
1 | T1006 | CWE-21, CWE-22 | Path Traversal | High
2 | T1040 | CWE-319 | Authentication Bypass by Capture-replay | High
3 | T1055 | CWE-74 | Improper Neutralization of Data within XPath Expressions | High
4 | ... | ... | ... | ...

There are 14 more TTP items available. Please use our online service to access the data.

## IOA - Indicator of Attack

These _indicators of attack_ (IOA) list the potential fragments used for technical activities like reconnaissance, exploitation, privilege escalation, and exfiltration by Gh0stnet. This data is unique as it uses our predictive model for actor profiling.

ID | Type | Indicator | Confidence
-- | ---- | --------- | ----------
1 | File | `/.ssh/authorized_keys` | High
2 | File | `/admin.php?p=/Area/index#tab=t2` | High
3 | File | `/api/upload.php` | High
4 | File | `/baseOpLog.do` | High
5 | File | `/bitrix/admin/ldap_server_edit.php` | High
6 | File | `/cgi-bin/api-get_line_status` | High
7 | File | `/cgi-bin/wapopen` | High
8 | File | `/controller/OnlinePreviewController.java` | High
9 | File | `/etc/cron.daily/upstart` | High
10 | File | `/export` | Low
11 | ... | ... | ...

There are 85 more IOA items available (file, library, argument, input value, pattern, network port). Please use our online service to access the data.

## References

The following list contains _external sources_ which discuss the actor and the associated activities:

* https://www.threat.rip/file/0e395624851500f9f17f428d2fca254bdcaa2d284a1540e9fdca49bbdc1b68d6/config
* https://www.threat.rip/file/077147beb06274c3274030703494210a1e8294b7bf7c8e75cab0c09a91e1a321/config
* https://www.threat.rip/file/1d2d578c6246a4f14235538454ea6a55956d6f60e29f879d884230233d0617b2/config
* https://www.threat.rip/file/1ded1c18b7588f45ad4cb6c86557cbaf2ac8bf19f3ad877e048b6d44e2674561/config
* https://www.threat.rip/file/4c0d6109aa65c763d4d118ab0625b7f5abf322adc387e52f8146e4ac7ddd1776/config
* https://www.threat.rip/file/6d82e9d5469d0f651ba3f34c451c717733735b0dac42dccc5c363a1ff3888b0d/config
* https://www.threat.rip/file/28ed09aaa99e55a90e3a6e2bf7250526bf8570d1285d0084565e117c4cbc4f98/config
* https://www.threat.rip/file/41c2f21f5561658b261b13a334933499642c54ac929bc09c2f81f3fcf79469d3/config
* https://www.threat.rip/file/71ffbce360ce1ee66f173c3e52f16b705e1b9124f5a4198459fc8455da4ee406/config
* https://www.threat.rip/file/82e7d7787b5743360058e8a52b947b8fc6412a5162de5a05c2b69f2287cb583d/config
* https://www.threat.rip/file/90ce44f5efcb4a0302da53eba5667eec0679f8cc627306d52ec691aae1ae35b6/config
* https://www.threat.rip/file/825e87fa777335064f8aa2c6b0f62ec7346cd356fc983c3c83874c4c7241708d/config
* https://www.threat.rip/file/1047c8cc8ee1f798644c4b5ff0e36abdcd34fa6888e4bfce94a3fa419072b8c7/config
* https://www.threat.rip/file/2755ec6ed8e0e9cc5e8222238bce94e0fb252b87e1b760426633f02c64b81f1c/config
* https://www.threat.rip/file/4399c0889ab9ce999f4724d78f372dab4f2d31e1c4b229c409f1c6da942be435/config
* https://www.threat.rip/file/94620117e0c4878da2fa57362058aadd437f1639d3c6d1337b27b8c3070357cf/config
* https://www.threat.rip/file/542558855f82bdc6d5ab01ccac8036847102ce8f673e505cb5b8601a3c1ce46b/config
* https://www.threat.rip/file/c38b4ddb00c91a692a0bc33d8bef8e1b630bccc40cb6b9d84431b30cee7bb58c/config
* https://www.threat.rip/file/e01dc55e1b9a479128eaa36812f6310f2bbb36900a66ebe5c60317143566bcbe/config
* https://www.threat.rip/file/e09a44db407537ba495c22b663ce750d43ef87ad5f0a87df7facd17d81675cbc/config
* https://www.threat.rip/file/f3c01a34b5dde411a74180f440984b934cf9d20007d7ef5b378e3c5350a94566/config

## Literature

The following _articles_ explain our unique predictive cyber threat intelligence:

* [VulDB Cyber Threat Intelligence Documentation](https://vuldb.com/kb/cti)
* [Cyber Threat Intelligence - Early Anticipation of Attacks](https://www.scip.ch/en/?labs.20201022)

## License

(c) [1997-2026](https://vuldb.com/kb/changelog) by [vuldb.com](https://vuldb.com/kb/about). All data on this page is shared under the license [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Questions? Check the [FAQ](https://vuldb.com/kb/faq), read the [documentation](https://vuldb.com/kb) or [contact us](https://vuldb.com/contact)!
