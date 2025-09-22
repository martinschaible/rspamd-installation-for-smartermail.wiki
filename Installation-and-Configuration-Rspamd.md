## Configuration Rspamd

After starting Rspamd, i had many errors related to Redis in the log. Replacing `localhost` with `127.0.0.1` did help.
Create the new file `/etc/rspamd/local.d/redis.conf` and these two settings:

```
read_servers = "127.0.0.1:6379";
write_servers = "127.0.0.1:6379";
```
 
I'm not sure, if this is really needed: I have added the file `/etc/rspamd/local.d/worker-normal.inc` with this setting:

```
bind_socket = "127.0.0.1:11333";
```

Probably this binding is set by default.

## Directories

Rspamd lives in the following directories:

:file_folder: /etc/rspamd/local.d<br>
:file_folder: /etc/rspamd/maps.d<br>
:file_folder: /etc/rspamd/modules.d<br>
:file_folder: /etc/rspamd/override.d<br>
:file_folder: /etc/rspamd/scores.d<br>
:file_folder: /usr/share/rspamd<br>
:file_folder: /var/lib/rspamd<br>

:heavy_exclamation_mark: We *only* change files in the folders `/etc/rspamd/local.d` and `/etc/rspamd/override.d`:heavy_exclamation_mark:

Rspamd offers a simple system to apply changes by extending existing configuration files.

Btw: Rspamd saves **scores** for certain symbols, which we can change in the WebGUI under "Symbols" in the file `/var/lib/rspamd/rspamd_dynamic`.



Rspamd can display the complete configuration. The information is so large that we're redirecting it to a file:

```
rspamadm configdump > /etc/rspamd/configdump.txt"
```

## Communication Checks


Now we test the WebUI. The markup of the WebGui should be visible:
```
curl 127.0.0.1:13344
```

So far so good.

At this time, Rspamd is not able to communicate with our SmarterMail-Server. Also the WebGUI isn't available from the outside. The port *11334* is bound to localhost only. We need now a **reverse proxy**:<br>
