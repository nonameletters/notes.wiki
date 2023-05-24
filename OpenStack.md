# Change IP for external address  
openstack --os-cloud fw-az2 router set --external-gateway public1 --fixed-ip subnet=de876abe-e935-4d39-aac4-81f05bd668d7,ip-address=192.168.23.10 <router_name>  
  
openstack console log show \<instance name or uuid\>