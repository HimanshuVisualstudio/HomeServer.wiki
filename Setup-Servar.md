Create a Server name Servar

1. Create Container
2. Select the 
    template:  ubuntu
    Disk : 8GB
    CPU : 2
    Memory: 2048
   Network : DHCP
 Crete the Container

3. Now copy Vault mount to Servar. Dat and flash
(/etc/pve/lxc/[ServerId].conf)

4. After server ready start and run this command.
   apt update && apt upgrade &&
   apt install curl



5. Add user 
   adduser [username]
 Type and confirm password
Keep enter if you don't add to other information

6. Now add user to the sudo group 
   adduser [username] sudo   

7. Now switch user from root to [username].
   su [username]

8. Install docker 
   curl -fssi https://get.docker.com -o get-docker.sh
   sudo sh get-docker .sh
9. Manage group 
sudo usermod -aG docker SUSER
newgrp docker

10. Install Portainer
docker volume create portainer_data
docker run -d -p 8000:8000
-P 9443:9443 --name portainer - restart-always -v /var/run/doc

