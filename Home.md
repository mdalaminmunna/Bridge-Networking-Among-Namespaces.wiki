# Welcome to the Bridge Networking Among Namespaces Wiki!

## Setting up Linux Bridge Network among Namesapces

This guide outlines the steps to create three namespaces: blue-ns, grey-ns and lime-ns. Then, a Linux bridge network will be established using Veth interfaces. The goal is to enable communication among the namespaces and allow them to ping each other.

## Prerequisites

Linux operating system

Root or sudo access

Packages

```
sudo apt update
sudo apt upgrade -y
sudo apt install iproute2 -y
sudo apt install net-tools
sudo apt install curl telnet tcpdump iputils-ping -y
```

## Step 1: Create a Linux Bridge:

```
sudo ip link add dev v-net type bridge
```

Let's run `sudo ip links show` to check, and the **_expected output_** might look like

```
12: v-net: <BROADCAST, MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether d2:22:49:28:a4:c8 brd ff:ff:ff:ff:ff:ff
```

But here, `v-net` is now in down state. So let's turn into up.

```
sudo ip link set dev v-net up
```

and now **_expected output_** might look like

```
12: v-net: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default qlen 1000
    link/ether d2:22:49:28:a4:c8 brd ff:ff:ff:ff:ff:ff
```

The `UP` flag indicates that the interface is enabled and operational. In contrast, the `DOWN` state indicates that the interface is inactive or not functioning, as there is no physical connectivity.

## Step 2: Assign an IP address to the bridge interface `v-net`:

```
sudo ip addr add 10.0.0.1/24 dev v-net
```

Run `sudo ip addr show dev v-net`

## Step 3: Create three network namespaces:

```
sudo ip netns add blue-ns
sudo ip netns add grey-ns
sudo ip netns add lime-ns
```

Run `sudo ip netns list` to check the list of namespaces.

## Step 4: Create virtual Ethernet pairs:

```
sudo ip link add veth-blue-ns type veth peer name veth-blue-br
sudo ip link add veth-grey-ns type veth peer name veth-grey-br
sudo ip link add veth-lime-ns type veth peer name veth-lime-br
```

## Step 5: Move each end of veth cable to a different namespace:

```
sudo ip link set dev veth-blue-ns netns blue-ns
sudo ip link set dev veth-grey-ns netns grey-ns
sudo ip link set dev veth-lime-ns netns lime-ns
```

Run `sudo ip netns exec <namespace-name> ip link show` to verify.

## Step 6: Add the other end of the virtual interfaces to the bridge:

```
sudo ip link set dev veth-blue-br master v-net
sudo ip link set dev veth-grey-br master v-net
sudo ip link set dev veth-lime-br master v-net
```

Again, run the `sudo ip link show` command to verify.

## Step 7: Set the bridge interfaces up:

```
sudo ip link set dev veth-blue-br up
sudo ip link set dev veth-grey-br up
sudo ip link set dev veth-lime-br up
```

## Step 8: Set the namespace interfaces up:

```
sudo ip netns exec blue-ns ip link set dev veth-blue-ns up
sudo ip netns exec grey-ns ip link set dev veth-grey-ns up
sudo ip netns exec lime-ns ip link set dev veth-lime-ns up
```

Now, run the `sudo ip link show` command again, and it should show all interfaces are currently in UP state.

## Step 9: Assign IP addresses to the virtual interfaces within each namespace and set the default routes:

In the `blue-ns` namespace:

```
sudo ip netns exec blue-ns ip addr add 10.0.0.11/24 dev veth-blue-ns
sudo ip netns exec blue-ns ip route add default via 10.0.0.1
```

In the `grey-ns` namespace:

```
sudo ip netns exec grey-ns ip addr add 10.0.0.21/24 dev veth-grey-ns
sudo ip netns exec grey-ns ip route add default via 10.0.0.1
```

In the `lime-ns` namespace:

```
sudo ip netns exec lime-ns ip addr add 10.0.0.31/24 dev veth-lime-ns
sudo ip netns exec lime-ns ip route add default via 10.0.0.1
```

## Step 10: Firewall Rules:

```
sudo iptables --append FORWARD --in-interface v-net --jump ACCEPT
sudo iptables --append FORWARD --out-interface v-net --jump ACCEPT
```

These rules enabled traffic to travel across the v-net virtual bridge. These allow all traffic to pass through the v-net interface without any restrictions. However, remember that such rules without filtering can expose your system to potential security risks. But for now, we are good to ping!

## Test Connectivity

```
sudo ip netns exec lime-ns ping -c 10.0.0.11
```

**_Expected Output_**

```
PING 10.0.0.11 (10.0.0.11) 56(84) bytes of data.
64 bytes from 10.0.0.11: icmp_seq=1 ttl=64 time=0.064 ms
64 bytes from 10.0.0.11: icmp_seq=2 ttl=64 time=0.169 ms

--- 10.0.0.11 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1006ms
rtt min/avg/max/mdev = 0.064/0.116/0.169/0.052 ms
```

Another one:

```
sudo ip netns exec grey-ns ping -c 10.0.0.11
```

**_Expected Output_**

```
PING 10.0.0.11 (10.0.0.11) 56(84) bytes of data.
64 bytes from 10.0.0.11: icmp_seq=1 ttl=64 time=0.051 ms
64 bytes from 10.0.0.11: icmp_seq=2 ttl=64 time=0.112 ms

--- 10.0.0.11 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1024ms
rtt min/avg/max/mdev = 0.051/0.081/0.112/0.030 ms
```

Another one:

```
sudo ip netns exec blue-ns ping -c 10.0.0.21
```

**_Expected Output_**

```
PING 10.0.0.21 (10.0.0.21) 56(84) bytes of data.
64 bytes from 10.0.0.21: icmp_seq=1 ttl=64 time=0.056 ms
64 bytes from 10.0.0.21: icmp_seq=2 ttl=64 time=0.109 ms

--- 10.0.0.21 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1018ms
rtt min/avg/max/mdev = 0.056/0.082/0.109/0.026 ms
```

Another one:

```
sudo ip netns exec blue-ns ping -c 10.0.0.31
```

**_Expected Output_**

```
PING 10.0.0.31 (10.0.0.31) 56(84) bytes of data.
64 bytes from 10.0.0.31: icmp_seq=1 ttl=64 time=0.073 ms
64 bytes from 10.0.0.31: icmp_seq=2 ttl=64 time=0.127 ms

--- 10.0.0.31 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1031ms
rtt min/avg/max/mdev = 0.073/0.100/0.127/0.027 ms
```

## Clean Up (Optional)

```
sudo ip netns del <namespace>
sudo ip link delete <bridge network name> type bridge
```

If you want to remove the namespaces and bridge network devices, run these commands to clean up the setup.