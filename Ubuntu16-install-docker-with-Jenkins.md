## install steps (docker)
Reference : [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)  

1. Remove old versions 
   ```
   sudo apt-get remove docker docker-engine docker.io containerd runc
   ```
1. ```
   sudo apt-get update
   ```
1. ```
   sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common 
   ```  
1. Add Docker’s official GPG key:  
   ```
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   ```  
1. Add the stable repository  
   ```
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   ```    
1. ```
   sudo apt-get update
   ```  
1. Install the latest version of Docker Engine  
   ```
   sudo apt-get install docker-ce docker-ce-cli containerd.io
   ``` 
  
1. Add user to `docker` group (**need to relogin**)  
   ```
   sudo adduser ${USER_ID} docker
   ```  
1. DNS update
   ```
   $ nmcli dev show | grep 'IP4.DNS'
   IP4.DNS[1]:                             10.0.0.2
   $ sudo vi /etc/docker/daemon.json
   {
       "dns": ["10.0.0.2"]
   }
   ```

## Run Jenkins
1. Get Jenkins image
   ```
   docker pull jenkins/jenkins:lts
   ```   
1. ```
   sudo mkdir -p /var/jenkins_home && sudo chmod -R 777 /var/jenkins_home
   ```    
1. ```
   docker run --name myjenkins --dns=10.146.3.50 --dns=10.146.3.51 --dns=10.20.64.11 --dns-search=int.vertivco.com -p 8087:8080 -p 50000:50000 -v /var/jenkins_home:/var/jenkins_home -e JAVA_OPTS=-Duser.timezone=Asia/Taipei  jenkins/jenkins:lts
   ```  
   **With user ID**: for example, my UID/GID is 1001/1001  
   ```
   docker run --name myjenkins \
   --dns=10.146.3.50 --dns=10.146.3.51 --dns=10.20.64.11 --dns-search=int.vertivco.com \
   -p 8087:8080 -p 50000:50000 \
   -v /var/jenkins_home:/var/jenkins_home \
   -e JAVA_OPTS=-Duser.timezone=Asia/Taipei \
   --user 1001:1001 \
   jenkins/jenkins:lts
   ```

## Create SSH Keys (for remote build)
1. Run the bash to your container. for example, my container is `myjenkins`  
   ```
   docker exec -ti myjenkins /bin/bash
   ```
1. key generate
   ```
   ssh-keygen
   ```
1. Copy public key to target host
   for example, my host is `10.162.243.217` user is `dollar`
   ```
   ssh-copy-id dollar@10.162.243.217
   ```
   It will ask you enter user's password
1. detached the container
   `^P^Q`

## docker command
* send the command to docker  
   CMD: `docker exec <container> <command>`   
   **_container_** is your `container id` or `name`

* Docker commit (container to image)
  ```
    docker commit \
       -a "user name" \
       -m "message" \
       <container id or name> \
       <repository name>:<tag>
  ```
* Save an image to a tar-ball
  ```
  docker save myjenkins > myjenkins.tar
  ```
* Load an image from a tar-ball
  ```
  docker load < myjenkins.tar
  ```


## Docker Container Auto Start
* When call docker run add **--restart=always**
  ```
  docker run -i -t -d -p 8443:443 --restart=always turnkeylinux/phplist-13.0
  ```
* If alredy running 
  ```
  docker container update --restart=always <container id or name>
  ```

## Reference
* [Get Docker Engine - Community for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)  
* https://www.kancloud.cn/csnikey/fepro-guide/773545  
* [Docker Container 指令：Docker run & Docker exec](https://www.jinnsblog.com/2018/10/docker-container-command.html)   
* [Official Jenkins image to use from Docker Hub](https://jenkins.io/blog/2018/12/10/the-official-Docker-image/)  
* [[Docker] 比較 save, export 對於映象檔操作差異](https://blog.hinablue.me/docker-bi-jiao-save-export-dui-yu-ying-xiang-dang-cao-zuo-chai-yi/)  
* [How do you attach and detach from Docker's process?](https://stackoverflow.com/questions/19688314/how-do-you-attach-and-detach-from-dockers-process)  
* [SSH 公開金鑰認證：不用打密碼登入](https://blog.gtwang.org/linux/linux-ssh-public-key-authentication/)  