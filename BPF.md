The typical workflow is that BPF programs are written in C, compiled by LLVM into object / ELF files, which are parsed by user space BPF ELF loaders (such as iproute2 or others), and pushed into the kernel through the BPF system call.  

# Load bpf program  
bpftool prog load prog.o /sys/fs/bpf/bpf_prog 

Compile and load xdp programm  
clang -O2 -Wall -target bpf -c xdp-example.c -o xdp-example.o  
ip link set dev em1 xdp obj xdp-example.o  
 
# Compile bpf program  
clang -O2 -target bpf -c udp_srv.c -o udp_srv.o. 