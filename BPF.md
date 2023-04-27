# Load bpf program  
bpftool prog load prog.o /sys/fs/bpf/bpf_prog 

Compile and load xdp programm  
clang -O2 -Wall -target bpf -c xdp-example.c -o xdp-example.o  
ip link set dev em1 xdp obj xdp-example.o  
 
# Compile bpf program  
clang -O2 -target bpf -c udp_srv.c -o udp_srv.o. 