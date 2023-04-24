# Load bpf program  
bpftool prog load prog.o /sys/fs/bpf/bpf_prog  
# Compile bpf program  
clang -O2 -target bpf -c udp_srv.c -o udp_srv.o. 