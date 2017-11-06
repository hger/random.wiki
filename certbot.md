Add the domain:

    certbot certonly --standalone --pre-hook "/bin/systemctl stop nginx.service" --post-hook "/bin/systemctl start nginx.service" -d dev-jira.hger.org

