
connect to fortinet :
ip -br addr                                      # Show network interfaces and IPs
sudo ip link set enp1s0 up                       # Enable Ethernet interface
sudo ip addr add 192.168.1.10/24 dev enp1s0     # Assign static IP
ip -br addr show enp1s0                          # Verify assigned IP
ping 192.168.1.99                                # Test FortiGate connectivity

open browser :
https://192.168.1.99
