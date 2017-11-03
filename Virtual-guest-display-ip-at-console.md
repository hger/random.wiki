Put a file here:
chmod +x /etc/NetworkManager/dispatcher.d/90-issue

    #!/bin/bash
    IF=$1
    STATUS=$2
    if [ "$IF" = lo ]; then
        exit 0
    else
         /usr/bin/cp /etc/issue.net /etc/issue
         echo "" >> /etc/issue
         /usr/sbin/ip -o addr show scope global | /usr/bin/awk '{ print $4 }' >> /etc/issue
         echo "" >> /etc/issue
    fi
