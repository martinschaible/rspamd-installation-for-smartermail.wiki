## OS Update and EPEL Release

After i created a brand new server, i update all packages and the EPEL Release needs to be installed:

```
# yum update
# yum install epel-release
```

## Redis

Rspamd uses **Redis** as a storage for non-volatile data. Let's install Redis now:

```  
# yum install redis
```

Redis must start automatically after a system start:

```
# systemctl enable redis
```

The general setting `supervised` needs to be changed from `no` to `systemd`. The can be changed in the file `/etc/redis.conf`.

```
supervised systemd
```

Let's now start Redis and check the status:

```
# systemctl start redis
# systemctl status redis
```

Finally ping should answer us with a nice PONG:

```
# redis-cli ping
```

## DNS Resolver Unbound

Rspamd uses DNS requests very heavy. A local recursive resolver is needed. Let's install Unbound now:

```  
# yum install unbound
```

:bell: The configuration needs to be done. At the moment i don't use unbound.<br>
:arrow_right: This article will be finished soon.


### Links
:link: [EPEL Release](https://docs.fedoraproject.org/en-US/epel/)<br>
:link: [Redis](https://redis.io)<br>
:link: [How to Install Redis on AlmaLinux 8](https://dev.to/inneutroncloud/how-to-install-redis-on-almalinux-8-52k)<br>
:link: [Unbound](https://nlnetlabs.nl/projects/unbound/about/)