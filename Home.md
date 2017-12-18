Welcome to the deployer wiki!

## To Deploy Vault with Consul as backend: 
***

### update the host info in the hosts file

$ vi
[server]
add your host ip here

### To install Vault with Consul as backend
$ansible-playbook -i hosts deploy.yml

### To cleanup previously installed Vault/Consul  
$ansible-playbook -i hosts deploy.yml -e force_install=true
