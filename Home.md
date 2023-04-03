Welcome to the notes wiki!  
sudo ip netns exec cni-b13ba3a9-d58a-ba58-3bc0-b2c54accb441 tcpdump -n -i eth0 -vv  
ipv4-native-routing-cidr: 192.168.23.0/24  

# Trex  
Run server: _t-rex-64 -i --astf  
Run client: ./trex-console --force  
In t-rex console: start -f astf/http_manual_tunable2.py -m 100  
In conole: tui - to run stat  

capture record start  --tx 0 1 --rx 0 1  
start -f astf/http_simple.py -d 1 -m 10  
capture record stop --id 4 -o ./v4.pcap  

# SSH Proxy  
ssh -f -C2qTnN -D 1080 user@host_ip

# Envoy validate config file. 
envoy --mode validate -c <config_file_name>  

# Envoy enable XFF (X-Forwarded-For) in envoy config
use_remote_address: true  
skip_xff_append: false
