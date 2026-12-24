# DZ IT Lab --- FortiGate 51E and Cisco Catalyst 2960+ Network Configuration

**Lab documentation**\
**Purpose:** Document the design, configuration, tests, troubleshooting,
and lessons learned while connecting a Cisco Catalyst 2960+ Layer 2
switch to a FortiGate 51E firewall and using an existing company network
for Internet access.

------------------------------------------------------------------------

## 1. Executive summary

This lab uses a FortiGate 51E to provide:

-   Inter-VLAN Layer 3 gateway interfaces.
-   DHCP services for three VLANs.
-   Firewall policy enforcement.
-   Source NAT for outbound Internet traffic.

The Cisco Catalyst 2960+ is used as a Layer 2 access switch. It assigns
endpoint ports to VLANs and carries the three VLANs to the FortiGate
over an IEEE 802.1Q trunk.

The FortiGate connects upstream to the existing company network through
WAN2. The company network uses a FortiGate captive portal. After
authenticating through that portal from a client connected to VLAN 10,
Internet access worked through the lab FortiGate.

**Important test-scope note:** VLAN 10 management connectivity and
Internet access were tested successfully. VLAN 20 and VLAN 30
interfaces, DHCP scopes, and Internet policies were configured, but
separate endpoint tests for those VLANs were not recorded in this
session. Inter-VLAN client-to-client communication was also not
verified. The current documented firewall policies permit each VLAN to
access WAN2; they do not establish an explicit allow policy between
VLANs.

------------------------------------------------------------------------

## 2. Equipment and software

### Network equipment

  -----------------------------------------------------------------------
  Device                  Model / role            Relevant details
  ----------------------- ----------------------- -----------------------
  Firewall                Fortinet FortiGate 51E  FortiOS 6.2.9, build
                                                  1234

  Switch                  Cisco Catalyst          IOS 15.2(4)E8, Layer 2
                          WS-C2960+48PST-L        

  Admin workstation       Arch Linux laptop       Connected to Cisco
                                                  console and later to
                                                  VLAN 10

  Upstream network        Existing company        Gateway `10.0.30.254`;
                          router/firewall         captive portal
  -----------------------------------------------------------------------

### Cisco switch interfaces used

-   `Gi0/3`: trunk to FortiGate WAN1 (1 Gbps, full duplex).
-   `Fa0/1–Fa0/9`: management VLAN access ports.
-   `Fa0/10–Fa0/23`: employee VLAN access ports.
-   `Fa0/24–Fa0/48`: guest VLAN access ports.
-   `Gi0/4`: left administratively disabled.
-   `Gi0/1` and `Gi0/2`: shown as administratively down / not present in
    the observed interface status.

### Console access

The Cisco switch was configured locally from Arch Linux using a
USB-to-RJ45 serial console adapter:

``` bash
sudo picocom -b 9600 /dev/ttyUSB0
```

The console connection is separate from Ethernet networking. It remained
connected while the switch Ethernet uplink and client Ethernet
connection were configured and tested.

------------------------------------------------------------------------

## 3. Network topology

### Logical topology

``` text
                        INTERNET
                           |
                 Existing company network
                    Gateway: 10.0.30.254
                    Captive portal
                           |
                    FortiGate WAN2
                    DHCP: 10.0.30.112/24
                           |
                    FortiGate 51E
                 +---------------------+
                 | VLAN 10: 192.168.10.1/24
                 | VLAN 20: 192.168.20.1/24
                 | VLAN 30: 192.168.30.1/24
                 | DHCP + routing + policies
                 +---------------------+
                           |
                   WAN1 (802.1Q trunk)
                    VLANs 10,20,30
                           |
                    Cisco Gi0/3
                 Catalyst 2960+ switch
          +----------------+----------------+
          |                |                |
     VLAN 10            VLAN 20          VLAN 30
     Fa0/1-9            Fa0/10-23        Fa0/24-48
     Management         Employees        Guests
          |
     Arch Linux laptop
     DHCP: 192.168.10.101/24
```

### Physical connections

  -----------------------------------------------------------------------
  From                    To                      Purpose
  ----------------------- ----------------------- -----------------------
  FortiGate `WAN1`        Cisco `Gi0/3`           802.1Q trunk carrying
                                                  VLANs 10, 20, 30

  Arch laptop Ethernet    Cisco `Fa0/1`           VLAN 10 management
  `enp1s0`                                        client

  Arch laptop USB serial  Cisco console           Switch CLI
  adapter                                         administration

  Company network         FortiGate `WAN2`        Upstream Internet
                                                  connection
  -----------------------------------------------------------------------

**Cabling note:** The console cable is not the Ethernet uplink. The
console cable is used for CLI administration only. The
FortiGate-to-switch connection is a separate Ethernet cable.

------------------------------------------------------------------------

## 4. IP addressing and VLAN plan

  --------------------------------------------------------------------------------------------------------------------
            VLAN Name         Subnet              FortiGate        DHCP pool                         Cisco access
                                                  gateway                                            ports
  -------------- ------------ ------------------- ---------------- --------------------------------- -----------------
              10 MANAGEMENT   `192.168.10.0/24`   `192.168.10.1`   `192.168.10.100–192.168.10.200`   `Fa0/1–Fa0/9`

              20 EMPLOYEES    `192.168.20.0/24`   `192.168.20.1`   `192.168.20.100–192.168.20.200`   `Fa0/10–Fa0/23`

              30 GUESTS       `192.168.30.0/24`   `192.168.30.1`   `192.168.30.100–192.168.30.200`   `Fa0/24–Fa0/48`
  --------------------------------------------------------------------------------------------------------------------

Other relevant addresses:

  -----------------------------------------------------------------------
  Device/interface        Address                 Purpose
  ----------------------- ----------------------- -----------------------
  FortiGate WAN2          `10.0.30.112/24` (DHCP) Upstream company
                                                  network

  Upstream gateway        `10.0.30.254`           Company router/firewall

  Cisco `Vlan10` SVI      `192.168.10.2/24`       Switch management

  Arch laptop `enp1s0`    `192.168.10.101/24`     VLAN 10 client
                          after DHCP cleanup      

  FortiGate WAN1          `192.168.2.99/24`       Existing
                                                  temporary/legacy
                                                  management address
                                                  retained during
                                                  migration
  -----------------------------------------------------------------------

The FortiGate WAN1 physical interface is the parent of the three VLAN
subinterfaces. The old untagged WAN1 address `192.168.2.99/24` was
intentionally retained during the migration so the existing management
path would not be removed before VLAN 10 access was proven.

------------------------------------------------------------------------

## 5. FortiGate configuration

### 5.1 Interface design

The FortiGate has two relevant physical WAN interfaces:

-   **WAN1:** used as the trunk parent toward the Cisco switch.
-   **WAN2:** receives an address by DHCP from the existing company
    network.

The following VLAN interfaces were configured on WAN1:

  FortiGate interface     VLAN ID Parent   Address             Role
  --------------------- --------- -------- ------------------- ------
  `VLAN10-MGMT`                10 `wan1`   `192.168.10.1/24`   LAN
  `VLAN20-EMP`                 20 `wan1`   `192.168.20.1/24`   LAN
  `VLAN30-GUESTS`              30 `wan1`   `192.168.30.1/24`   LAN

FortiOS 6.2.9 rejected the attempted interface name `VLAN20-EMPLOYEES`
because it exceeded the interface-name length limit. The shorter name
`VLAN20-EMP` was used instead.

The VLAN 10 interface permits ping, HTTPS, and SSH management access.
The other VLAN interfaces were configured as client gateway interfaces.

### 5.2 WAN2 upstream configuration

WAN2 was configured for DHCP and received:

``` text
IP address: 10.0.30.112/24
Gateway:    10.0.30.254
```

The FortiGate routing table showed the default route through WAN2:

``` text
0.0.0.0/0 via 10.0.30.254, wan2
```

The FortiGate could ping the upstream gateway. A TCP connection test to
a public HTTPS destination also succeeded, even though public ICMP ping
tests did not. This showed that ICMP failure alone should not be treated
as proof that Internet connectivity is unavailable.

### 5.3 DHCP configuration

Three DHCP servers were configured:

  ------------------------------------------------------------------------------------------
         DHCP server ID Interface         Default gateway  Address range
  --------------------- ----------------- ---------------- ---------------------------------
                      3 `VLAN10-MGMT`     `192.168.10.1`   `192.168.10.100–192.168.10.200`

                      4 `VLAN20-EMP`      `192.168.20.1`   `192.168.20.100–192.168.20.200`

                      5 `VLAN30-GUESTS`   `192.168.30.1`   `192.168.30.100–192.168.30.200`
  ------------------------------------------------------------------------------------------

DNS service was set to the FortiGate's default DHCP DNS behavior.

Existing DHCP server IDs 1 and 2, associated with the old `lan` and
`fortilink` interfaces, were left untouched.

### 5.4 Firewall policies

Three outbound policies were configured:

  ------------------------------------------------------------------------------------------
       Policy ID Policy name           Incoming          Outgoing    Action      NAT
                                       interface         interface               
  -------------- --------------------- ----------------- ----------- ----------- -----------
               2 `MGMT_TO_INTERNET`    `VLAN10-MGMT`     `wan2`      ACCEPT      Enabled

               3 `EMP_TO_INTERNET`     `VLAN20-EMP`      `wan2`      ACCEPT      Enabled

               4 `GUEST_TO_INTERNET`   `VLAN30-GUESTS`   `wan2`      ACCEPT      Enabled
  ------------------------------------------------------------------------------------------

The policies used:

-   Source: all
-   Destination: all
-   Schedule: always
-   Service: ALL
-   NAT: enabled

The existing policy ID 1 (`lan` to `wan1`) was not removed or modified.

**Security and policy scope:** These are broad Internet-access policies
suitable for the initial lab test. They are not a final least-privilege
production policy design. No explicit VLAN-to-VLAN allow policy was
documented. FortiGate policy enforcement is stateful, and traffic
between VLAN interfaces should be explicitly permitted only when
required. If VLAN isolation is intended, keep inter-VLAN traffic denied
unless a specific business requirement justifies an allow rule.

### 5.5 Management access

The FortiGate web interface was successfully accessed from the
management VLAN at:

``` text
https://192.168.10.1
```

The old WAN1 address `192.168.2.99/24` was retained during the
transition. It should only be removed after confirming that the new
management path is reliable and there is an alternative recovery path.

------------------------------------------------------------------------

## 6. Cisco Catalyst 2960+ configuration

### 6.1 VLAN creation and port assignment

The switch was configured with three VLANs:

``` cisco
enable
configure terminal

vlan 10
 name MANAGEMENT
exit

vlan 20
 name EMPLOYEES
exit

vlan 30
 name GUESTS
exit

no vlan 40
```

Port assignments:

``` cisco
interface range fa0/1-9
 description MANAGEMENT-DEVICES
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface range fa0/10-23
 description EMPLOYEE-DEVICES
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit

interface range fa0/24-48
 description GUEST-DEVICES
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
```

PortFast was enabled on endpoint access ports to allow endpoint
connectivity to come up quickly. BPDU Guard was enabled as a protection
mechanism: if a BPDU is received on one of these edge ports, the switch
can place the port into an error-disabled state. These settings are
appropriate for ports intended for end devices, not for switch-to-switch
or firewall trunk links.

### 6.2 Trunk to the FortiGate

Gi0/3 was selected because it is a 10/100/1000Base-T RJ45 port. The
older Fa0/24 port is only Fast Ethernet and was assigned to the guest
access VLAN instead.

``` cisco
interface gi0/3
 description TRUNK-TO-FORTIGATE-WAN1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
exit
```

The switch uses 802.1Q trunking. The trunk native VLAN remained VLAN 1.
VLANs 10, 20, and 30 are carried as tagged VLAN traffic.

No `switchport trunk encapsulation dot1q` command was needed on this
switch model/IOS; the switch reports 802.1Q as its operational
encapsulation.

### 6.3 Switch management SVI

``` cisco
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1
```

The switch is Layer 2 in this design. Its default gateway is the
FortiGate VLAN 10 interface, `192.168.10.1`.

### 6.4 Save and verify

``` cisco
end
write memory
```

Verification commands:

``` cisco
show vlan brief
show interfaces trunk
show ip interface brief
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show interfaces gi0/3 switchport
show running-config interface gi0/3
```

### 6.5 Verified switch results

`show vlan brief` confirmed:

-   VLAN 10 MANAGEMENT: Fa0/1--Fa0/9.
-   VLAN 20 EMPLOYEES: Fa0/10--Fa0/23.
-   VLAN 30 GUESTS: Fa0/24--Fa0/48.

`show interfaces gi0/3 status` reported:

``` text
Gi0/3  TRUNK-TO-FORTIGATE  connected  trunk  a-full  a-1000  10/100/1000BaseTX
```

`show interfaces trunk` reported:

``` text
Port   Mode  Encapsulation  Status    Native vlan
Gi0/3  on    802.1q         trunking  1

Port   Vlans allowed on trunk
Gi0/3  10,20,30
```

The spanning-tree output for VLANs 10, 20, and 30 showed Gi0/3 as:

``` text
Role: Desg
Sts:  FWD
Type: P2p
```

This confirmed that the trunk was forwarding for all three VLANs.

------------------------------------------------------------------------

## 7. Arch Linux client configuration and testing

### 7.1 Network interface

The laptop's wired interface was:

``` text
enp1s0
```

The laptop was connected to Cisco Fa0/1, an access port in VLAN 10.

The initial link activation and DHCP attempt were:

``` bash
sudo ip link set enp1s0 up
sudo dhcpcd -4 enp1s0
```

The laptop received addresses in the VLAN 10 subnet and could ping the
FortiGate and switch.

### 7.2 Duplicate DHCP address problem

Initially, the interface had two IPv4 addresses:

``` text
192.168.10.101/24
192.168.10.100/24
```

The route table also contained two default routes through
`192.168.10.1`.

Diagnosis commands:

``` bash
pgrep -a dhcpcd
systemctl is-active NetworkManager
systemctl is-active dhcpcd
nmcli device status
nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway connection show "Wired connection 1"
ip -4 addr show dev enp1s0
ip route
```

The diagnosis showed:

-   NetworkManager was active.
-   `dhcpcd` was running as a separately started process for `enp1s0`.
-   The NetworkManager profile already used automatic IPv4 configuration
    (`ipv4.method: auto`).
-   Both DHCP clients had contributed to the duplicate-address
    condition.

The separately started `dhcpcd` process was stopped:

``` bash
sudo kill 33462
```

The PID was the process ID observed in that session; it will differ on
another boot or system.

Then the NetworkManager connection was restarted:

``` bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

Afterward, the interface had only one IPv4 address:

``` text
192.168.10.101/24
```

The route table retained the Wi-Fi default route with a better metric,
so tests intended to use the lab network were explicitly bound to
`enp1s0`.

**Lesson:** Avoid running a separate `dhcpcd` client manually on an
interface already managed by NetworkManager. Use one network-management
method per interface.

### 7.3 VLAN 10 connectivity tests

Commands:

``` bash
ip -br addr show enp1s0
ip route

ping -c 4 192.168.10.1
ping -c 4 192.168.10.2
```

Results:

-   Laptop received `192.168.10.101/24`.
-   FortiGate gateway `192.168.10.1` replied to all four pings.
-   Cisco switch management IP `192.168.10.2` replied to three of four
    pings in the first test. This intermittent packet loss was not
    investigated further in the recorded session.
-   FortiGate management GUI was accessible at `https://192.168.10.1`.

The successful gateway ping and web management session confirmed VLAN 10
client-to-FortiGate connectivity.

------------------------------------------------------------------------

## 8. Internet connectivity and captive portal troubleshooting

### 8.1 Why the first tests were misleading

The laptop had both Wi-Fi and Ethernet connected. Its normal default
route preferred Wi-Fi:

``` text
default via 10.0.30.254 dev wlp0s20f3
```

To ensure the lab path was tested, commands were bound to the Ethernet
interface using options such as:

``` bash
ping -I enp1s0 ...
curl --interface enp1s0 ...
```

This was important: without binding traffic to `enp1s0`, a successful
Internet test could have used Wi-Fi instead of the FortiGate lab path.

### 8.2 Tests performed

Gateway test:

``` bash
ping -c 4 192.168.10.1
```

Result: successful.

Public IP ping:

``` bash
ping -I enp1s0 -c 4 1.1.1.1
```

Result: no ICMP replies. This did not by itself prove that all Internet
traffic was blocked, because ICMP can be filtered.

Initial HTTPS test:

``` bash
curl --interface enp1s0 -I --max-time 15 https://example.com
```

Result: certificate validation failed because the certificate chain
contained a self-signed certificate.

Diagnostic TLS test:

``` bash
curl -vkI --interface enp1s0 --max-time 15 https://example.com
```

The certificate presented was issued by a Fortinet CA and identified a
FortiGate device:

``` text
subject: O=Fortinet; OU=FortiGate; CN=FGT71GTK25006440
issuer:  O=Fortinet; OU=Certificate Authority; CN=fortinet-subca2001
```

This was evidence consistent with an upstream FortiGate performing HTTPS
inspection or interception. It was not the certificate identity of the
lab FortiGate 51E.

The `-k` option was used only to inspect the TLS exchange. It disables
certificate verification and must not be used as a normal security
workaround.

### 8.3 Captive portal discovered

HTTP test:

``` bash
curl -4 -v --interface enp1s0 --max-time 15 http://neverssl.com/
```

The request connected and returned HTTP 200 with a small HTML response
containing a JavaScript redirect:

``` html
<script language="JavaScript">
window.location="https://10.0.30.254:1003/fgtauth?..."; 
</script>
```

This identified the upstream company FortiGate captive portal at:

``` text
https://10.0.30.254:1003/fgtauth
```

The portal required authentication before Internet access was allowed.

### 8.4 Successful authentication

The laptop was temporarily disconnected from Wi-Fi so the browser would
use the Ethernet path through VLAN 10 and the lab FortiGate:

``` bash
nmcli radio wifi off
```

The browser was directed to:

``` text
http://neverssl.com/
```

The company captive portal appeared. The user authenticated with
authorized company credentials, and Internet access then worked through
the lab network.

Wi-Fi was re-enabled afterward:

``` bash
nmcli radio wifi on
```

Credentials are intentionally not included in this document.

### 8.5 NAT and captive-portal behavior

The lab FortiGate performs source NAT on the VLAN-to-WAN2 policies.
Therefore, the upstream company firewall sees traffic sourced from the
FortiGate WAN2 address (`10.0.30.112`) rather than the original client
addresses in `192.168.10.0/24`, `192.168.20.0/24`, or `192.168.30.0/24`.

The successful portal login established that the downstream client could
reach and authenticate through the company portal in this lab setup. The
exact upstream captive-portal session behavior and whether all
downstream VLANs share the same authorization state should be verified
with separate client tests if required.

------------------------------------------------------------------------

## 9. Troubleshooting log

  -------------------------------------------------------------------------------------
  Symptom / observation        Investigation                    Resolution / conclusion
  ---------------------------- -------------------------------- -----------------------
  VLAN 10 had no access ports  `show vlan brief` showed         Reassigned Fa0/1--Fa0/9
  after initial switch         Fa0/1--Fa0/23 in VLAN 20         to VLAN 10 and
  configuration                                                 Fa0/10--Fa0/23 to VLAN
                                                                20

  `show interfaces trunk`      Checked STP for VLANs 10, 20,    Gi0/3 was `Desg FWD`
  initially showed no VLANs in and 30                           for all three VLANs;
  STP forwarding state                                          forwarding was
                                                                confirmed

  Gi0/3 was initially down     Checked                          Connected FortiGate
                               `show interfaces gi0/3 status`   WAN1 to Cisco Gi0/3;
                                                                link came up at 1
                                                                Gbps/full duplex

  Laptop received two IPv4     Checked `pgrep -a dhcpcd`,       Stopped the separately
  addresses                    NetworkManager status, profile   running `dhcpcd`
                               and interface addresses          process and reactivated
                                                                the NetworkManager
                                                                connection

  Public ping to `1.1.1.1`     Tested TCP/TLS and HTTP          ICMP failure alone was
  failed                       separately                       not treated as proof of
                                                                no Internet

  HTTPS certificate            Used verbose TLS diagnostics to  Found a Fortinet-issued
  verification failed          inspect certificate subject and  certificate consistent
                               issuer                           with upstream HTTPS
                                                                inspection; did not
                                                                disable verification
                                                                for normal use

  HTTP returned a JavaScript   Inspected the HTTP response body Identified the company
  redirect to                                                   captive portal
  `10.0.30.254:1003/fgtauth`                                    

  Internet access was          Temporarily disabled Wi-Fi and   Authenticated with
  unavailable before portal    opened `neverssl.com` through    company credentials;
  login                        Ethernet                         Internet access then
                                                                worked
  -------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Verification checklist

### Confirmed during the recorded lab session

-   [x] Cisco VLANs 10, 20, and 30 created.
-   [x] Access ports assigned to the intended VLANs.
-   [x] Cisco Gi0/3 trunk connected to FortiGate WAN1.
-   [x] Trunk uses 802.1Q and allows VLANs 10, 20, and 30.
-   [x] Spanning tree reports Gi0/3 forwarding for VLANs 10, 20, and 30.
-   [x] FortiGate VLAN 10 gateway reachable from the laptop.
-   [x] Cisco management SVI reachable from the laptop (with one
    intermittent ping loss in the first test).
-   [x] FortiGate GUI accessible at `https://192.168.10.1`.
-   [x] Laptop received a DHCP address in VLAN 10.
-   [x] Duplicate DHCP address issue resolved.
-   [x] Company captive portal discovered and displayed.
-   [x] Company portal authentication completed.
-   [x] Internet access worked after authentication through the lab
    path.

### Configured but still worth testing independently

-   [ ] Connect a client to VLAN 20 and verify it receives
    `192.168.20.100–192.168.20.200`.
-   [ ] Connect a client to VLAN 30 and verify it receives
    `192.168.30.100–192.168.30.200`.
-   [ ] Verify Internet access separately from VLAN 20.
-   [ ] Verify Internet access separately from VLAN 30.
-   [ ] Verify the intended inter-VLAN communication policy. The
    recorded policy set contains outbound Internet policies, not
    explicit inter-VLAN allow rules.
-   [ ] Confirm whether captive-portal authorization covers clients
    behind the FortiGate NAT across all VLANs.
-   [ ] Recheck Cisco switch management reachability and investigate the
    earlier single dropped ping if it recurs.

------------------------------------------------------------------------

## 11. Security and operational recommendations

1.  **Keep management separate.** Use VLAN 10 for switch and firewall
    administration; do not expose management interfaces to guest
    devices.
2.  **Use least privilege.** The current `ALL` service and all-to-all
    destination policies were used for initial connectivity testing.
    Narrow services and destinations for a production deployment.
3.  **Decide inter-VLAN policy deliberately.** If employees, guests, and
    management should be isolated, do not add broad inter-VLAN allow
    policies. Add only specific rules that are required.
4.  **Keep BPDU Guard on endpoint access ports.** Do not apply
    PortFast/BPDU Guard to the FortiGate trunk or switch-to-switch
    trunks.
5.  **Protect management access.** Limit HTTPS/SSH management access to
    trusted management sources and use strong credentials.
6.  **Do not bypass certificate warnings casually.** The observed
    Fortinet certificate may be part of authorized company HTTPS
    inspection. Ask the company administrator for the approved CA
    certificate and policy details if certificate trust needs to be
    configured on clients.
7.  **Do not store credentials in lab notes.** The captive-portal
    username and password are deliberately omitted.
8.  **Preserve a recovery path.** The old WAN1 address `192.168.2.99/24`
    was retained during migration. Do not remove it until the new
    management path is stable and an alternative recovery method is
    available.
9.  **Back up configurations.** Save and export the FortiGate and Cisco
    configurations before making future changes.
10. **Plan maintenance carefully.** The FortiGate had previously
    displayed a filesystem-check recommendation after an unsafe reboot.
    A disk scan was not performed during this network setup. Schedule
    maintenance separately and ensure configuration backups and an
    outage window are available.

------------------------------------------------------------------------

## 12. Useful command reference

### Cisco IOS

``` cisco
show vlan brief
show interfaces trunk
show interfaces gi0/3 status
show interfaces gi0/3 switchport
show running-config interface gi0/3
show ip interface brief
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show running-config
write memory
```

### FortiGate CLI

Commands used to inspect the relevant configuration and status included:

``` text
get system interface
show system interface
show system dhcp server
show firewall policy
get router info routing-table all
```

Useful diagnostic checks performed included pinging the upstream gateway
and testing TCP reachability. The FortiGate WAN2 gateway was
`10.0.30.254`.

### Arch Linux

``` bash
ip -br addr
ip route
nmcli device status
nmcli connection show
nmcli -f ipv4.method,ipv4.addresses,ipv4.gateway connection show "Wired connection 1"
pgrep -a dhcpcd
systemctl is-active NetworkManager
systemctl is-active dhcpcd

sudo ip link set enp1s0 up
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"

ping -c 4 192.168.10.1
ping -c 4 192.168.10.2
ping -I enp1s0 -c 4 1.1.1.1

curl --interface enp1s0 -I --max-time 15 https://example.com
curl -4 -v --interface enp1s0 --max-time 15 http://neverssl.com/

nmcli radio wifi off
nmcli radio wifi on
```

------------------------------------------------------------------------

## 13. Concepts demonstrated

This lab demonstrates practical use of the following networking
concepts:

-   **VLANs:** Logical Layer 2 segmentation of switch ports.
-   **Access ports:** Ports that place an endpoint into one VLAN.
-   **802.1Q trunking:** Carrying multiple VLANs over one physical
    Ethernet link using VLAN tags.
-   **Native VLAN:** The VLAN used for untagged frames on an 802.1Q
    trunk; VLAN 1 remained the native VLAN in this lab.
-   **Spanning Tree / RSTP:** Preventing Layer 2 loops and placing the
    trunk into a forwarding state.
-   **PortFast:** Accelerating transition to forwarding on endpoint
    ports.
-   **BPDU Guard:** Protecting edge ports from unexpected spanning-tree
    BPDUs.
-   **SVI:** The Cisco `interface vlan 10` logical interface used for
    switch management.
-   **Layer 3 gateway interfaces:** FortiGate VLAN interfaces acting as
    the default gateways for their subnets.
-   **DHCP:** Automatically assigning client IP addresses, gateways, and
    DNS settings.
-   **Firewall policies:** Controlling traffic between interfaces.
-   **Source NAT:** Translating private VLAN client addresses to the
    FortiGate WAN2 address for outbound traffic.
-   **Default routing:** Sending traffic for destinations outside local
    subnets toward the upstream gateway.
-   **Captive portal:** Requiring users or devices to authenticate
    before upstream Internet access is granted.
-   **TLS inspection:** The observed upstream Fortinet certificate
    demonstrated why certificate validation and HTTPS inspection matter.
-   **Network troubleshooting:** Separating Layer 1/2, DHCP, routing,
    DNS, TCP, TLS, and authentication problems instead of treating every
    failed Internet test as the same issue.

------------------------------------------------------------------------

## 14. Conclusion

The lab successfully connected a Cisco Catalyst 2960+ Layer 2 switch to
a FortiGate 51E using an 802.1Q trunk. Three VLANs were created and
assigned to separate access-port groups. The FortiGate was configured
with VLAN gateway interfaces, DHCP scopes, and outbound NAT firewall
policies through WAN2.

The management laptop successfully obtained an address in VLAN 10,
reached both the FortiGate and the switch management interface, and
opened the FortiGate web interface. The upstream company captive portal
was then identified and authenticated through the Ethernet path.
Internet access worked after authentication.

The exercise also provided practical troubleshooting experience with
VLAN membership, trunk forwarding, spanning tree, competing DHCP clients
on Linux, route selection when Wi-Fi and Ethernet are both connected,
HTTPS certificate inspection, and captive-portal redirection.

**Final scope statement:** The management VLAN and its Internet path
were demonstrated successfully. The employee and guest VLANs were
configured but should be individually tested before presenting the lab
as fully validated for all three VLANs. Inter-VLAN access rules should
be designed and tested separately according to the intended security
policy.
