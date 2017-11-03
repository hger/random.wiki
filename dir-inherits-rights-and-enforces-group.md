    chgrp -R 1768606651 <directory>
    chmod g+s <directory>  //set gid
    setfacl -d -m g::rwx /<directory>  //set group to rwx default
    setfacl -d -m o::rx /<directory>   //set other