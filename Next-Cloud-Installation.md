We will be installing or setting up Next cloud set up and we will go step by steps.

1. Install the docker from www.docker.com.
2. After installing the docker, search nextcloud docker and copy the apache.

`sudo -u www-data php /var/www/nextcloud/occ config:system:set trusted_domains 12 --value=DOMAIN`
