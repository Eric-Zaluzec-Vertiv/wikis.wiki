*This wiki includes rough(informal) notes for SONiC nat testing. A formal collection of test notes can be found [here](https://github.com/Eric-Zaluzec-Vertiv/wikis/wiki/EdgeCore-AS4630-SONiC-NAT-test). 

Testing if SONiC OS' NAT on edgecore as4630 allowed a DNAT client/server socket to stay active once the rule was removed. This testing turned out to be true however along with the DNAT rule, I had to add a MASQUERADE(snat) rule or else the client would just wait. Adding route on server to tor didn't help (`route add default gw 10.207.15.81 dev enp2s0`). Once rules were removed, the socket stayed opened; even when iptables was completely empty.

```
Data socket (client side) is <socket.socket fd=3, family=AddressFamily.AF_INET, type=SocketKind.SOCK_STREAM, proto=0, laddr=('10.207.15.86', 35094), raddr=('10.207.15.81', 5555)>
``` 
### Detailed notes:
SONiC has `config nat add/rm` and `show nat config` command line tools for adding static, dynamic, pools, and binds for NAT, however all these commands appear to just configure private/local addresses to public. It did not look like these commands had any options for pre/post routing one address to another.  

Useful links
- https://github.com/Azure/SONiC/blob/master/doc/nat/nat_design_spec.md
- https://github.com/Azure/sonic-utilities/blob/master/doc/Command-Reference.md#nat-show-commands

SONiC host system has iptables kernel modules installed and running but no iptables system tool. To resolve, I ran a docker alpine linux container and installed iptables tool (`sudo docker run --privileged --network host -ti f2cd1fb27d4b225c30f9d8f26ff01283fb956a7f5bcb982ac058b2758bdd1913 /bin/sh`)

10.207.15.81 was the Edgecore as4630 acting as TOR:
```
iptables -t nat -A PREROUTING -p tcp -s 10.207.15.86 -d 10.207.15.81 --dport 5555 -j DNAT --to-destination 10.207.15.36
iptables -t nat -A POSTROUTING -p tcp --dport 5555 -j MASQUERADE
```
Note that MASQUERADE was required else the client would sit idle. IP forward was set to 1 by default. 
Tore down rules by running: `iptables -t nat -D PREROUTING 2; iptables -t nat -D POSTROUTING 2`


10.207.15.86 was my client:
```
import time
import socket

client_socket = socket.socket(socket.AF_INET)
client_socket.connect(('10.207.15.81',5555))
print('Data socket (client side) is',client_socket)

while True:
    #try: 
    client_socket.send(b'Cobra1')
    #except:
        #client_socket.close()
        #client_socket = socket.socket(socket.AF_INET)
       # client_socket.connect(('10.207.15.36',445))
    print('Data socket (client side) is',client_socket)
    time.sleep(1)
```

10.207.15.36 was my server:
```
import socket
server_socket = socket.socket(socket.AF_INET)
print('Listening on',server_socket)
server_socket.bind(('',5555))
server_socket.listen(5)
comm_socket,remote_addr = server_socket.accept()
print('Data socket (listener side) is',comm_socket)
while True:
    d = comm_socket.recv(1024)
    print(d)
```

Note that iptables on SONiC already had existing NAT rules for docker:
```
/ # iptables -t nat -L
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
DOCKER-INGRESS  all  --  anywhere             anywhere             ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
DOCKER-INGRESS  all  --  anywhere             anywhere             ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
MASQUERADE  all  --  anywhere             anywhere             ADDRTYPE match src-type LOCAL

Chain DOCKER (0 references)
target     prot opt source               destination

Chain DOCKER-INGRESS (2 references)
target     prot opt source               destination
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9904 to:172.17.0.2:9904
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9901 to:172.17.0.2:9901
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9905 to:172.17.0.2:9905
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9900 to:172.17.0.2:9900
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9903 to:172.17.0.2:9903
DNAT       tcp  --  anywhere             anywhere             tcp dpt:9902 to:172.17.0.2:9902
RETURN     all  --  anywhere             anywhere
```

Note: kernel modules installed on SONiC:
```
admin@sonic:~/sonictest$ lsmod
Module                  Size  Used by
ip_vs_rr               16384  12
xt_ipvs                16384  3
ip_vs                 147456  15 xt_ipvs,ip_vs_rr
libcrc32c              16384  1 ip_vs
xt_REDIRECT            16384  9
nf_nat_redirect        16384  1 xt_REDIRECT
xt_nat                 16384  57
vxlan                  40960  0
ip6_udp_tunnel         16384  1 vxlan
udp_tunnel             16384  1 vxlan
xt_mark                16384  18
veth                   16384  0
tcp_diag               16384  0
inet_diag              20480  1 tcp_diag
binfmt_misc            20480  1
dummy                  16384  0
xt_TCPMSS              16384  2
xt_tcpudp              16384  101
at24                   20480  0
nvmem_core             24576  1 at24
lm75                   16384  0
lm77                   16384  0
iptable_mangle         16384  4
optoe                  20480  0
x86_64_accton_as4630_54pe_psu    16384  0
x86_64_accton_as4630_54pe_leds    20480  0
x86_64_accton_as4630_54pe_cpld    16384  2 x86_64_accton_as4630_54pe_psu,x86_64_accton_as4630_54pe_leds
ym2651y                16384  0
i2c_mux_pca954x        16384  0
i2c_mux                16384  1 i2c_mux_pca954x
i2c_dev                16384  0
nf_conntrack_netlink    40960  0
nfnetlink              16384  3 nf_conntrack_netlink
xfrm_user              36864  1
xfrm_algo              16384  1 xfrm_user
sha512_ssse3           49152  0
sha512_generic         16384  1 sha512_ssse3
i2c_ismt               24576  0
qat_c3xxx              16384  0
intel_qat             131072  1 qat_c3xxx
intel_rapl             20480  0
x86_pkg_temp_thermal    16384  0
intel_powerclamp       16384  0
coretemp               16384  0
evdev                  24576  1
dh_generic             16384  1 intel_qat
kvm_intel             200704  0
bonding               147456  0
linux_knet_cb          20480  0
i2c_i801               28672  0
linux_bcm_knet         90112  1 linux_knet_cb
kvm                   598016  1 kvm_intel
psample                20480  1 linux_knet_cb
irqbypass              16384  1 kvm
rsa_generic            20480  1 intel_qat
crct10dif_pclmul       16384  0
linux_user_bde         20480  0
linux_kernel_bde       65536  2 linux_bcm_knet,linux_user_bde
asn1_decoder           16384  1 rsa_generic
mpi                    24576  2 dh_generic,rsa_generic
crc32_pclmul           16384  0
authenc                16384  1 intel_qat
efi_pstore             16384  0
iTCO_wdt               16384  0
ghash_clmulni_intel    16384  0
pcspkr                 16384  0
iTCO_vendor_support    16384  1 iTCO_wdt
shpchp                 36864  0
sg                     32768  0
efivars                20480  1 efi_pstore
button                 16384  0
acpi_cpufreq           20480  0
ip6table_filter        16384  1
ip6_tables             28672  1 ip6table_filter
xt_conntrack           16384  24
iptable_filter         16384  10
ipt_MASQUERADE         16384  1
nf_nat_masquerade_ipv4    16384  1 ipt_MASQUERADE
ebtable_broute         16384  0
xt_addrtype            16384  3
bridge                135168  1 ebtable_broute
stp                    16384  1 bridge
iptable_nat            16384  13
llc                    16384  2 bridge,stp
nf_conntrack_ipv4      16384  25
nf_defrag_ipv4         16384  1 nf_conntrack_ipv4
nf_nat_ipv4            16384  1 iptable_nat
ebtable_nat            16384  0
nf_nat                 28672  4 xt_nat,nf_nat_redirect,nf_nat_masquerade_ipv4,nf_nat_ipv4
nf_conntrack          114688  7 ip_vs,nf_conntrack_ipv4,nf_conntrack_netlink,nf_nat_masquerade_ipv4,xt_conntrack,nf_nat_ipv4,nf_nat
ebtable_filter         16384  1
ebtables               36864  3 ebtable_filter,ebtable_nat,ebtable_broute
efivarfs               16384  1
ip_tables              24576  3 iptable_mangle,iptable_filter,iptable_nat
x_tables               36864  15 xt_ipvs,xt_nat,iptable_mangle,ip_tables,ebtables,iptable_filter,xt_mark,xt_tcpudp,ipt_MASQUERADE,ip6table_filter,xt_addrtype,xt_conntrack,ip6_tables,xt_REDIRECT,xt_TCPMSS
autofs4                40960  2
loop                   28672  4
ext4                  589824  2
crc16                  16384  1 ext4
jbd2                  106496  1 ext4
crc32c_generic         16384  0
fscrypto               28672  1 ext4
ecb                    16384  0
mbcache                16384  3 ext4
nls_utf8               16384  0
nls_cp437              20480  0
nls_ascii              16384  0
vfat                   20480  0
fat                    69632  1 vfat
overlay                49152  27
squashfs               53248  1
sd_mod                 49152  2
crc32c_intel           24576  3
aesni_intel           167936  0
aes_x86_64             20480  1 aesni_intel
glue_helper            16384  1 aesni_intel
lrw                    16384  1 aesni_intel
gf128mul               16384  1 lrw
ablk_helper            16384  1 aesni_intel
cryptd                 24576  3 ablk_helper,ghash_clmulni_intel,aesni_intel
ahci                   40960  1
libahci                32768  1 ahci
ixgbe                 311296  0
libata                249856  2 ahci,libahci
i2c_smbus              16384  1 i2c_i801
sdhci_pci              28672  0
sdhci                  45056  1 sdhci_pci
mmc_core              147456  2 sdhci,sdhci_pci
xhci_pci               16384  0
dca                    16384  1 ixgbe
ptp                    20480  1 ixgbe
pps_core               16384  1 ptp
xhci_hcd              188416  1 xhci_pci
usbcore               253952  2 xhci_pci,xhci_hcd
scsi_mod              225280  3 sd_mod,libata,sg
usb_common             16384  1 usbcore
thermal                20480  0
```

