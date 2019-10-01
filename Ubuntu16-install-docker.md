## install steps
1. `sudo apt-get update`
1. `sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`  
1. Add Docker’s official GPG key:  
   `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
1. Add the stable repository  
   `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`  
1. `sudo apt-get update`
1. Install the latest version of Docker Engine  
   `sudo apt-get install docker-ce docker-ce-cli containerd.io`  

## Reference
* https://docs.docker.com/install/linux/docker-ce/ubuntu/https://docs.docker.com/install/linux/docker-ce/ubuntu/  
* https://www.kancloud.cn/csnikey/fepro-guide/773545  