Some spam checks can be performed by **Rspamd** and **SmarterMail**. We now need to decide who will handle which tasks.<br>
The checks affected are:
* Greylisting
* DKIM
* DMARC
* Reverse DNS
* SPF
* Null Sender
* RBLs and URIBLs

I actually wanted SmarterMail to continue checking *DKIM*, *DMARC*, and *SPF*. The reasons for this were:
- When Rspamd fails, at least some spam checks remain.
- It's easier to handle in SmarterMail.

We suffer with two annoying problems with Rspamd:
- Sometimes, emails don't reach Rspamd (1 in 1,000).
- Occasionally, Rspamd doesn't fully scan emails. After four or five checks, Rspamd stops scanning.

In these cases, SmarterMail's checks are the last hope.

### Bad news
A test showed that *DKIM*, *DMARC* and *SPF* are required by other checks. An "rspamadm configdump -m" then displays these errors:

```
cannot register delayed dependency ARC_CHECK -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency ARC_CHECK -> SPF_CHECK: destination SPF_CHECK is missing
cannot register delayed dependency ARC_SIGNED -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency BIMI_CHECK -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency KNOWN_MID_CALLBACK -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency PHISHING -> DMARC_CHECK: destination DMARC_CHECK is missing
cannot register delayed dependency RSPAMD_URIBL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DWL_DNSWL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DBL -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency DMARC_CHECK -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency SEM_URIBL_UNKNOWN -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency URIBL_MULTI -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency SURBL_MULTI -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency SEM_URIBL_FRESH15_UNKNOWN -> DKIM_CHECK: destination DKIM_CHECK is missing
cannot register delayed dependency WHITELIST_DMARC -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
cannot register delayed dependency WHITELIST_DMARC -> DMARC_CALLBACK: destination DMARC_CALLBACK is missing
cannot register delayed dependency WHITELIST_DMARC -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF_DKIM -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
cannot register delayed dependency WHITELIST_SPF_DKIM -> R_SPF_ALLOW: destination R_SPF_ALLOW is missing
cannot register delayed dependency WHITELIST_DKIM -> R_DKIM_ALLOW: destination R_DKIM_ALLOW is missing
```
### What do we do now?
Let's continue to let Rspamd perform the checks.

To do this, we disable the checks in SmarterMail and check the scoring of the checks in Rspamd.

## Disabling checks in Rspamd

SmarterMail is probably in charge for dealing with *Greylisting*, *DMARC* and *DKIM*.
These services can be disabled in Rspamd by creating these new files:

* `/etc/rspamd/local.d/dkim.conf`
* `/etc/rspamd/local.d/dkim_signing.conf`
* `/etc/rspamd/local.d/dmarc.conf`
* `/etc/rspamd/local.d/greylist.conf`
* `/etc/rspamd/local.d/spf.conf`

Add this line to each file:

```
enabled = false;
```

:point_right: After making these changes, the Rsmapd service must be restarted.

Now let's check whether the modules are actually disabled. To do this, we dump the configuration to the screen:

```
rspamadm configdump -m
```

:point_right: You will see a list of enabled and disabled modules.

The information under **Modules disabled (explicitly)** shows us the explicitly disabled modules.<br>
It should look like this:

```
dkim_signing, greylist, external_relay, spamtrap, rspamd_update, dcc, p0f, elastic, aws_s3, http_headers, gpt, known_senders, contextal
```


## Disabling checks in SmarterMail

## Enabling checks in SmarterMail

Now we check in SmarterMail whether the spam checks are enabled and the weight is assigned correctly.<br>
In WebMail we find the settings under _Settings_, then _Antispam_ and then _Spam Checks_:

| Name        | Settings | Weight |
|-------------|----------|--------|
| DKIM        | Pass Weight<br>Fail Weight<br>None Weight<br>Max message size to verify | 0<br>20<br>10<br>0<br>100 |
| Null Sender |          | 10     |
| Reverse DNS | Reverse DNS File Weight<br>Forward Confirm Fail Weight<br>Forward Confirm Mismatch Weight | 10<br>10<br>5 |
| SPF         | Pass Weight<br>Fail Weight<br>Soft Fail Weight<br>Neutral Weight<br>Permanent Error Weight<br>None Weight | 0<br>10<br>10<br>5<br>10<br>10 |

For all services, at least **Enable Spool Filtering** must be active.<br>
:point_right: These are the default settings that are set during installation.



## Configuration RBLs

It is noteworthy that the blocklists are failing more and more and are slowly no longer as relevant for spam checking as they once were.

I like the idea of having SmarterMail check blocklists instead of Rspamd. Managing blocklists in SmarterMail is super easy and saves you from fiddling with config files.

**RBLs installed by Rspamd**
Spamhaus
Mailspike
Senderscore
Senderscore Reputation
SEM
SEM IPv6
DNSWL
Virusfree
BlocklistDE
DNSWL_DWL
RSPAMD
MSBL_EBL
SURB Multi
SURBL_HashBl
URIBL
DBL
SEM Uribl
SEM URIBL fresh

**RBLs installed by SmarterMail**

| Name        | Host | IP Address | Weight | URL |
|-------------|------|------------|--------|-----|
| Backscatter | ips.backscatterer.org | 127.0.0.2  | 4 (5) | https://www.backscatterer.org |
| Barracuda   | b.barracudacentral.org | 127.0.0.2  | 5  | https://www.barracudacentral.org |
| Hostkarma   | hostkarma.junkemailfilter.com | 127.0.0.1<br>127.0.0.2<br>127.0.0.3<br>127.0.0.4<br>127.0.0.5 | -2<br>5<br>2 (5)<br>5<br>0 |http://wiki.ctyme.com/index.php/Spam_DNS_Lists |
| SEM - Black | bl.spameatingmonkey.net | 127.0.0.2 | 10 | https://spameatingmonkey.com |
| SpamCop | bl.spamcop.net | 127.0.0.2 | 5 |https://www.spamcop.net |
| Spamhaus | zen.spamhaus.org | 127.0.0.2<br>127.0.0.3<br>127.0.0.4<br>127.0.0.5<br>127.0.0.6<br>127.0.0.7<br>127.0.0.10<br>127.0.0.11<br>127.255.255.252<br>127.255.255.254<br>127.255.255.255 | 10<br>10<br>15<br>15<br>15<br>15<br>10<br>10<br>0<br>0<br>0 | https://www.spamhaus.org |
| Surriel | psbl.surriel.com | 127.0.0.2 | 10 | https://psbl.org |
| Truncate | truncate.gbudb.net | 127.0.0.2 | 5 | http://gbudb.com/truncate/index.jsp |
| UCEProtect Level 1 | dnsbl-1.uceprotect.net | * | 4 (5)  | https://www.uceprotect.net |
| UCEProtect Level 2 | dnsbl-2.uceprotect.net | * | 5 (10) | https://www.uceprotect.net  |

**Additional RBLs**

| Name        | Host | IP Address | Weight |  URL |
|-------------|------|------------|--------|-----|
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| |  | 127.0.0.2 | 5 |  |
| SpamRats All | all.spamrats.com | 127.0.0.2 | 5 | - | https://spamrats.com |
| SURBL Combined | multi.surbl.org | 127.0.0.2 | 5 | - | https://www.surbl.org |
| SWINOG | dnsrbl.swinog.ch | 127.0.0.3 | 5 | - | https://antispam.imp.ch |

## Configuration URIBLs

| Name        | Host | IP Address | Weight | URL |
|-------------|------|------------|--------|-----|
| SEM-URI | uribl.spameatingmonkey.net | 127.0.0.2 | 5 - 15 |  |
| URIBL Black | multi.uribl.com | 127.0.0.2<br>127.0.0.4<br>127.0.0.8 | 15<br>5<br>10 | |

### Links
:link: [Blacklist Performance Monitor](https://www.intra2net.com/de/support/antispam/index.php_sort=accuracy_order=desc.html)<br>
:link: [Recommended SPAM Settings](https://portal.smartertools.com/kb/a2734/recommended-spam-settings.aspx)