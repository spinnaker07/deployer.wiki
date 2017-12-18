Welcome to the deployer wiki!

## To Deploy Vault with Consul as backend: 
***

## git clone
git clone https://github.com/spinnaker07/deployer.git

### update the host info in the hosts file
$ cd deployer
$ vi host
[server]
add your host ip here

### To install Vault with Consul as backend
$ansible-playbook -i hosts deploy.yml

### To cleanup previously installed Vault/Consul  
$ansible-playbook -i hosts deploy.yml -e force_install=true

### To deploy using jenkins

http://192.168.5.138:8080/job/Vault_Deploy/build?delay=0sec

Provide the host ip after clicking on the above url.