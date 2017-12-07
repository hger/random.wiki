initial setup (manual step)

certbot certonly --standalone --pre-hook "/bin/systemctl stop nginx.service" --post-hook "/bin/systemctl start nginx.service" -d dev-jira.esss.lu.se

certbot certificates

certbot delete --cert-name jira.esss.lu.se

Add the domain:

    certbot certonly --standalone --pre-hook "/bin/systemctl stop nginx.service" --post-hook "/bin/systemctl start nginx.service" -d dev-jira.hger.org

Add the service descriptor:

    cat>/etc/systemd/system/certbot.service

    [Unit]
    Description=Let's Encrypt renewal
    
    [Service]
    Type=oneshot
    ExecStart=/bin/certbot renew --pre-hook "/bin/systemctl stop nginx.service" --post-hook "/bin/systemctl start nginx.service" --quiet --agree-tos

And the timer:

    cat>/etc/systemd/system/certbot.timer

    [Unit]
    Description=Daily renewal of Let's Encrypt's certificates
    
    [Timer]
    OnCalendar=*-*-* 00:00:00
    RandomizedDelaySec=360
    Persistent=true
    
    [Install]
    WantedBy=timers.target
