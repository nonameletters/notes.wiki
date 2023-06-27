# Change IP for external address  
openstack --os-cloud fw-az2 router set --external-gateway public1 --fixed-ip subnet=de876abe-e935-4d39-aac4-81f05bd668d7,ip-address=192.168.23.10 <router_name>  
  
openstack console log show \<instance name or uuid\>  
### Create VM  
os server create --flavor m1.tiny --image ce528065-dbf8-4c66-88c8-f04b03c073f8 --network demo-net3 node4  


### Connect to newly created server  
From network node. Use ip netns exec \<network namespace name\> ssh user@ip_address  
### To find server IP  
os server show \<server_name\>    
### Connect to mariadb in docker container  
mysql -u root -p (After prompt enter password)  
### Get URL to connect to VM  
os console url show \<server_name\>  
