#### [ Description ] ####
- A test was setup to determine if a server/client socket communication could remain active once an existing NAT rule is removed from the iptables of the EdgeCore AS4630 switch platform; which is between the server & client devices network. 

- Server & client devices were running custom Linux OS.
- EdgeCore AS4630 was running a generic SONiC OS.
- NAT rule on EdgeCore was created on the management console interface(eth2) since the sai driver for the 48 Ethernet switch port has not been implemented yet.

- Hardware setup diagram:
```
|Client(10.207.15.86)| --> |EdgeCore Switch(10.207.15.81)| <-- |Server(10.207.15.36)|
```
#### [ Test Results ] ####
After the iptables DNAT rule was manually added on the Edgecore Switch, the client device was able to connect to the server device. Once all iptable rules were removed; the socket connection between client and server remained active. This is the desired behavior for the test.

Example client output: 
```
Data socket (client side) is <socket.socket fd=3, family=AddressFamily.AF_INET, type=SocketKind.SOCK_STREAM, proto=0, laddr=('10.207.15.86', 35094), raddr=('10.207.15.81', 5555)>
```

 

#### [ EdgeCore Switch Setup ] ####
Iptable rule applied before client connect: `iptables -t nat -A PREROUTING -p tcp -s 10.207.15.86 -d 10.207.15.81 --dport 5555 -j DNAT --to-destination 10.207.15.36`

All iptable rules dropped to verify after client connect to verify server/client connection remained active: `iptables -F; iptables -t nat -F; iptables -t mangle -F; iptables -X`

Notes: 
1. System ip forwarding was enabled by default.
2. SONiC OS provided iptable kernel modules but not the iptables command line tool. To modify iptables, an Alpine Linux Docker container was built to perform the commands.

#### [ SONiC Utilities for NAT ] ####
The SONiC OS provides command line utilities for some NAT configurations.
- [SONiC NAT command wiki](https://github.com/Azure/sonic-utilities/blob/master/doc/Command-Reference.md#nat)
- [SONiC NAT design wiki](https://github.com/Azure/SONiC/blob/master/doc/nat/nat_design_spec.md)

Notes: 
- Configuring static nat entries returned with message saying, `Max limit is reached for NAT entries, skipping adding the entry.`. This is most likely due to the 48 ethernet port switch drivers not implemented.
- Dynamic Source NAT or NAPT translations appeared to be able to be correctly configured.
- Creating NAT bindings between pool and access list with DNAT type returned error saying, `Ignored, DNAT is not yet suported for Binding`. NAT bindings with type SNAT were able to be correctly configured. There is a typo in the SONiC utilities wiki that says, `2. NAT type is an optional argument. Only DNAT type is supoprted for binding.`; where it should say SNAT. 
- I did not see a configure option to add a specific ACL (access list) to use with a binding.
 
#### [ Server / Client  Setup] ####
 
Simple python socket server:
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

Simple python socket client:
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