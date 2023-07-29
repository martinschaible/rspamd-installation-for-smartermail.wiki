### Redis

```  
# yum install redis
```

Der Redis-Dienst soll beim Systemstart automatisch starten

```
# systemctl enable redis
```

Die Betriebsart muss noch geändert werden. Dazu wird die Datei `/etc/redis.conf` bearbeitet. Der Wert `no` wird auf `systemd` geändert.

```
supervised systemd
```

Den Redis-Dienst starten und prüfen

```
# systemctl start redis
# systemctl status redis
```

Prüfen wir, ob Redis am Leben ist:

```
# redis-cli ping
```

### Links
* [Redis](https://redis.io)
* [How to Install Redis on AlmaLinux 8](https://dev.to/inneutroncloud/how-to-install-redis-on-almalinux-8-52k)