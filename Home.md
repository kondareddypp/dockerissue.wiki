Welcome to the docker issues wiki!



docker container is created and not connected with help of vm ip addres(public ip)
here the following steps we had to follow


prequisites.:
1)create virtual machine with ubuntu os and log in
2)pull the any image from docker hub (hub.docker.com) like nginx
3)change inbound rules on vm network security groups ex:80,8080,8888 etc. here which one you want to access other wise you cant access


procedure :
1.pull the image 
```
docker pull nginx
```
