1. Obtain aws account
2. Setup github in console
3. Setup enviornment in console, install pip and other things
4. Build service file
5. Set up nginx
6. instal gunicorn
7. test python in browser
8. test gunicorn in browser
9. build gunicorn and nginx configuration files
10. enable service permanently
11. register a IP address to a domain
12. port forward from internal host to internet

Each week on Thursday, we will push 8pm to make sure it is deployed at 9pm, make sure everything is ready for Friday.

## We will redeploy our website each week on Friday to ensure the most recent version of the site is uploaded.
backup deployer: stanley
1. make changes to website
2. commit and push
3. choose deployment plan path from console

Verified by: Leo Sun, Brian Zhang, Zach Ye, Stanley Yan

Backup: Brian Zhang, Zach Ye, Stanley Yan, 

**Update procedure:
log in ssh, choose 067 directory, git pull, install requirements.txt, sudo systemctl restart homesite.service

## nginx config:

```
server {
    server_name team067.tk;

    location /static {
	alias /home/leosun/067/static;
    }

    location / {
        include /etc/nginx/proxy_params;
        proxy_pass http://localhost:8000;
	proxy_redirect off;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/team067.tk/fullchain.pem; # managed by
 Certbot
    ssl_certificate_key /etc/letsencrypt/live/team067.tk/privkey.pem; # managed 
by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = team067.tk) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name team067.tk;
    return 404; # managed by Certbot


}
```

## service config:
```
[Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=leosun
Group=www-data
WorkingDirectory=/home/leosun/067
Environment="PATH=/home/leosun/067/homesite/bin"
ExecStart=/home/leosun/067/homesite/bin/gunicorn --workers 3 --bind localhost:80
00 -m 007 main:app

[Install]
WantedBy=multi-user.target
```