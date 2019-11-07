## AdAway's default hosts sources

The following host sources are default in AdAway and thus supported by the author (see [What are the criteria to make a hosts source default in AdAway?](#what-are-the-criteria-to-make-a-hosts-source-default-in-adaway))

| Website | direct URLs | Secure Connection | Description  | License |
| ------- | ------- | ------- | ------------ | ------- |
| [adaway.org](https://adaway.org) | `https://adaway.org/hosts.txt` | Y | Special hosts file for AdAway containing mobile ad provider. | CC Attribution 3.0 |
| [hosts-file.net](https://hosts-file.net)| `https://hosts-file.net/ad_servers.txt` | Y | hpHosts | Allowed AdAway project to use it as default. See [hosts-file.net/?s=Download](https://hosts-file.net/?s=Download) for a variety of other blocking categories. |
| [pgl.yoyo.org/adservers](https://pgl.yoyo.org/adservers)| `https://pgl.yoyo.org/adservers/serverlist.php?hostformat=hosts&showintro=0&mimetype=plaintext` | Y | Yoyos Hosts file in several formats. | [MCRAE GENERAL PUBLIC LICENSE (version 4.r53)](https://pgl.yoyo.org/license/) |

_(*)_ Due to security reasons AdAway does only allow secure hosts-file URLs. i.e. http**s** is mandatory. You won't be able to save http URLs.

## Other hosts sources

**WARNING: Using the following sources could kill cats, i.e., these sources are not officially supported.**


| Website | direct URLs | Secure Connection | Description  | License | Suitable for direct AdAway integration |
| ------- | ------- | ------- | ------------ | ------- | ------- |
| [github.com/StevenBlack/hosts](https://github.com/StevenBlack/hosts) | See Homepage to choose the one you like, ranging from basic ad-/malware to everything-bad. | Y | _"Extending and consolidating hosts files from several well-curated sources like adaway.org, mvps.org, malwaredomainlist.com, someonewhocares.org, and potentially others. You can optionally invoke extensions to block additional sites by category."_ | MIT License | Y |
| [winhelp2002.mvps.org](http://winhelp2002.mvps.org) | `http://winhelp2002.mvps.org/hosts.txt` | N | Hosts file project of a former Microsoft Most Valuable Professional (MVP). | CC Attribution-NonCommercial-ShareAlike 3.0 | N - Not available via SSL. |
| [sysctl.org/cameleon](http://sysctl.org/cameleon) | `http://sysctl.org/cameleon/hosts` | N | Hosts file of the CAMELEON Ad-blocking system. Some false positives (audiogalaxy). | Unknown | N - Not available via SSL. |
| [rlwpx.free.fr/WPFF/hosts.htm](http://rlwpx.free.fr/WPFF/hosts.htm) | - | N | Different available hosts files. | Unknown | N - Only zip or 7z |
| [someonewhocares.org/hosts](https://someonewhocares.org/hosts) | `https://someonewhocares.org/hosts/hosts` | Y | Includes not only ad servers | Include URL | Y |
| [www.malwaredomainlist.com](https://www.malwaredomainlist.com) | `https://www.malwaredomainlist.com/hostslist/hosts.txt` | Y | Malware list | Unknown | Y |
| [hostsfile.org/hosts.html](https://www.hostsfile.org/hosts.html) | `https://www.hostsfile.org/Downloads/hosts.txt` | Y | | Unknown | Y |
| [github.com/lewisje/jansal/blob/wiki/HostsFile.md](https://github.com/lewisje/jansal/blob/wiki/HostsFile.md) | `https://raw.githubusercontent.com/lewisje/jansal/master/adblock/hosts` | Y |  | Unknown | Y |
| [logroid.blogspot.com/search/label/hosts](https://logroid.blogspot.com/search/label/hosts) | `https://logroid.github.io/blogger/file/hosts.txt` | Y | Japanese blocklist. Dedicated to work with AdAway in particular. | Unknown | Y |
| [github.com/eladkarako/hosts](https://github.com/eladkarako/hosts/) | `https://raw.githubusercontent.com/eladkarako/hosts/master/build/hosts.txt` | Y | Blocklists in several formats, including Adblock and uBlock. | "The Unlicense" | Y |
| [github.com/yous/YousList](https://github.com/yous/YousList)| `https://raw.githubusercontent.com/yous/YousList/master/hosts.txt` | Y | _"Block filter for advertisements, mainly on Korean sites"_ | CC Attribution 4.0 International License | Y |

## What are the criteria to make a hosts source default in AdAway?

* They should only block advertisement or analytic providers (for example http://sysctl.org/cameleon/hosts also blocks "shock sites", thus it is not included in AdAway)
* Hosts sources are potential security issues. The corresponding website of the hosts source should look "legit"
* The hosts sources have to be available directly as plain text. AdAway can not use zipped sources
* Malware blocking hosts sources are not included, because they would add too many entries
* Default hosts sources should not include redirection entries

If your hosts source complies with these requirements, open a [new Issue](https://github.com/dschuermann/ad-away/issues/new) and ask for inclusion!

## Censorship Circumvention

**WARNING: Only use these sources if you can't reach Google, Facebook, etc. from your country, because of DNS blocking!**

**If you want to use redirection rules from these Hosts Sources you have to explicitly allow redirection rules in the preferences of AdAway!**

| URL     | SSL     | Description  | License |
| ------- | ------- | ------------ | ------- |
| https://smarthosts.googlecode.com/svn/trunk/mobile_devices/hosts | Y |  | Unknown |
| https://veryhost.googlecode.com/files/android.txt | Y |  | Unknown |
| https://hostsx.googlecode.com/svn/trunk/hosts | Y |  | Unknown |

## Hosts file generator
| URL     | SSL     | Description  | License |
| ------- | ------- | ------------ | ------- |
| https://hostsaway.appspot.com/ | Y | Generate your own hosts source | CC0 |
| http://unblocksit.es/ | Y | Choose specific sites to unblock |  |