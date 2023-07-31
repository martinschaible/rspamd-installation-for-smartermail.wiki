## Installation nginx

Let's install nginx with this:

```
# yum install nginx
```

Allow nginx to start after a reboot of the server:

```
# systemctl enable nginx
```

Create the file `/etc/nginx/conf.d/RspamdProxy.conf` and replace the value _rspamd.netfusion.ch_ with your domain:

```
http {
    include       mime.types;
    default_type  text/plain;

    sendfile  on;
    tcp_nopush   on;
    tcp_nodelay on;

    gzip  on;

    server {
        listen 443 ssl;
        add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options SAMEORIGIN;
        add_header X-XSS-Protection "1; mode=block";

        include ssl.conf;
        ssl_certificate /etc/letsencrypt/live/rspamd.netfusion.ch/fullchain.pem;
        ssl_trusted_certificate /etc/letsencrypt/live/rspamd.netfusion.ch/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/rspamd.netfusion.ch/privkey.pem;

        server_name rspamd.netfusion.ch;
        location / {
            root /usr/share/rspamd/www/;
            try_files $uri @proxy;
        }
        location @proxy {
                proxy_pass  http://127.0.0.1:11334;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
        }
        ssl on;
        ssl_protocols TLSv1.2 TLSv1.3;

        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
        ssl_prefer_server_ciphers on;
        ssl_session_cache shared:TLS:10m;
        ssl_session_timeout 1d;
        ssl_stapling on;
        ssl_stapling_verify on;
        server_tokens off;
    }
}
```

Start nginx now:

```
# systemctl start nginx
```

## Certificate

We need to have a certificate or we use **Let's Encrypt**. I'm to lazy to replace a certificate on yearly base, so i go for Let's Encrypt. We install for that the package _certbot_ with a support packeh for nginx:

```
# yum install certbot python3-certbot-nginx
```

The client for Let's Encrypt is installed and we are ready to get a SSL certificate:

```
# certbot --nginx -d rspamd.netfusion.ch
```

## Firewall

Firewalls like iptables and nftables allow outgoing traffic for all ports.

* The client for Let's Encrypt needs to have inbound traffic for _http_. 
* Rspamd needs to have inbound traffic for _https_.

This is the rule for nftables:

```
tcp dport {http, https} ct state new accept comment "Permit inbound TCP traffic for Rspamd"
```

Restart your firewall now.