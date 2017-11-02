Register new domain in DNS and add an alias to * in FQDN like so: *.docker.your.domain

    *.docker.your.domain IN  CNAME   docker.your.domain.

Install new server with centos 7 or other cool stuff.

Add settings for iptables like below:

    -A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
    -A INPUT -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
    -A INPUT -p tcp -m state --state NEW -m tcp --dport 8080 -j ACCEPT
    -A INPUT -p tcp -m state --state NEW -m tcp --dport 9000 -j ACCEPT

Install docker:

    yum install yum-utils -y
    yum-config-manager  --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    yum install docker-ce -y
    systemctl enable docker
    gpasswd -a yourusername docker
    systemctl start docker
    mkdir -p /data/templates
    mkdir -p /data/portainer

Create the three containers needed:

    docker run --name template -v "/data/templates:/usr/share/nginx/html" --label owner=kalle nginx:stable-alpine
    docker run --name portainer -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v /data/portainer:/data --link template -l owner=kalle portainer/portainer --hide-label owner=kalle --templates http://template/templates.json
    docker run --name daproxy --label owner=kalle -p 8080:8080 -p 80:80 -v /data/traefik.toml:/etc/traefik/traefik.toml -v /var/run/docker.sock:/var/run/docker.sock traefik

Some of these may fail to start others will be runing in the foreground. Just stop them using CTRL+C
As last step add these files:

    /etc/systemd/system/docker-daproxy.service
    /etc/systemd/system/docker-template.service
    /etc/systemd/system/docker-portainer.service

And run:

    systemctl enable docker-daproxy.service
    systemctl enable docker-portainer.service
    systemctl enable docker-template.service
    systemctl start docker-daproxy.service
    systemctl start docker-portainer.service
    systemctl start docker-template.service
    systemctl status docker-* for output of status of the three containers
