
We will be installing or setting up Next cloud set up and we will go step by steps.

### Windows

1. Install the docker from [www.docker.com](www.docker.com).
2. After installing the docker, search nextcloud docker and copy the apache. Here is the link [Docker Image](https://hub.docker.com/_/nextcloud)
`$ docker run -d -p 8080:80 nextcloud`

3. After step 2 complete, open the docker app and make sure docker image is there. Now open this [Local Host](http://localhost:8080/)

4. Enter Username and password. This is the first time you will be setting the image and will setup next cloud.

### Installing using ubuntu

1. Install apt and upgrade.

    ``apt update &&
     apt upgrade -y``

2. If no install sudo, install with the below command

    ```apt install sudo```

3 Turn on the fuse on container from the option

4. Since nextcloud not available ,use the snap.Make sure snap is install and if not available use this command.

apt install snapd -y

    5 . Install the next cloud
         `snap install nextcloud`
If there is an error, run this command one more time

6. Now run this command 
`nextcloud.manual-install ve test`

7. Add to the trusted domain so nextcloud allow the access.
`ip a`
`nextcloud.occ config:system:set trusted domains 1 --value=[ip address from above]`


On some cases, if user login failed after running the ip address of the server.

1. Check the user if it exist. We need to use the SQL database

`sudo nextcloud.mysql-client`

2. Login to the database

`USE nextcloud;`

3. Run the query to list users

`SELECT * FROM oc_users;`

4. Exit the database after confirming username

`exit`

5. After confirming username exists , lets reset the password

`sudo nextcloud.occ user:resetpassword himanshu`
Use the username which you see









References 👍 https://www.youtube.com/watch?v=Ro4V4cvIi4M

https://www.youtube.com/watch?v=427LxkdDzQs


