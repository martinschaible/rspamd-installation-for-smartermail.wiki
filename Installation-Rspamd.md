## Installation Rspamd

The installation itself is quite simple. We will install the latest stable version of Rspamd from its official repository.
First we need to download the product. Depending the OS you use, this page should be read: [Rspamd Downloads](https://www.rspamd.com/downloads.html).

For AlmaLinux 8 we continue with this:

```
# curl https://rspamd.com/rpm-stable/centos-8/rspamd.repo > /etc/yum.repos.d/rspamd.repo
# rpm --import https://rspamd.com/rpm-stable/gpg.key
```

Then we update the system and the installation can be started:

```
yum update
yum install rspamd
```

