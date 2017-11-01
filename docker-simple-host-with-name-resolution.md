Register new domain in DNS and add an alias to * in FQDN like so: *.docker.your.domain

Install new server with centos 7 or other cool stuff.

Add settings for iptables like below:

    -A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
    -A INPUT -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
    -A INPUT -p tcp -m state --state NEW -m tcp --dport 9000 -j ACCEPT

Install docker:

    yum-config-manager  --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    yum install docker-ce -y
    systemctl enable docker
    gpasswd -a yourusername docker
    systemctl start docker

docker run --name template -v "/data/templates:/usr/share/nginx/html" --label owner=kalle nginx:stable-alpine

docker run --name portainer -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v /data/portainer:/data --link template -l owner=kalle portainer/portainer --templates http://template/templates.json

docker run --name daproxy -p 80:80 -v /var/run/docker.sock:/tmp/docker.sock:ro --label owner=kalle jwilder/nginx-proxy


/etc/systemd/system/docker-daproxy.service:

[Unit]
Description=daproxy container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker start -a daproxy
ExecStop=/usr/bin/docker stop -t 2 daproxy

[Install]
WantedBy=default.target


/etc/systemd/system/docker-template.service:

[Unit]
Description=Template container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker start -a template
ExecStop=/usr/bin/docker stop -t 2 template

[Install]
WantedBy=default.target


/etc/systemd/system/docker-portainer.service:

[Unit]
Description=Portainer container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker start -a portainer
ExecStop=/usr/bin/docker stop -t 2 portainer

[Install]
WantedBy=default.target
