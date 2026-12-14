# 🌐 Network_Lab_Exercises

## Description📋

This repository contains a series of lab cases designed to develop my skills in network configuration and troubleshooting. The exercises focus on concepts such as static IP configuration, using diagnostic tools like `ping`, and simulating network errors using ICMP.

## Lab Scenarios 💻🔧

### 1. Basic Network Configuration 🛠️

**Objective:** Configure a basic network and use `ping` to verify connectivity.

**Activity:** Set up two virtual machines (VMs) on the same network segment with static IP addresses. Use `ping` to verify that both VMs can communicate with each other.

**Tools:** VMs; `ipconfig` and `ping` commands (Windows), `ifconfig` and `ping` commands (Linux).

# The following configurations were applied to the Server machine.

<img src="https://github.com/user-attachments/assets/dec325ab-47b4-4afb-8888-3e632cacc104" width="400">

- Adapter 1: Network interface in Bridge mode; it connects directly to the local network, obtaining its own IP address and functioning as an independent device on the network.
  
<img src="https://github.com/user-attachments/assets/bdbd503d-75ec-4e3a-81c4-f70439e70d0f" width="400">

- Adapter 2: Internal network, to allow connection to another VM.

<img src="https://github.com/user-attachments/assets/9bb08950-38ec-4425-9a9b-8606511bca9d" width="400">

- The client machine was used only on an internal network.


![image](https://github.com/user-attachments/assets/1ba8afc2-23fc-4190-8170-002515e8c72d)

#We can see the final result of this mini-project: two virtual machines are connected—one acting as a server and the other as a client—where only the server has internet access.
The client machine only has access to the internal network.


---


### 2. Diagnosing Connectivity Issues 🕵️‍♂️

**Objective:** To identify and resolve connectivity issues within a network.

**Activity:** In a network consisting of three VMs (A, B, and C), configure an incorrect route on one of the VMs. Use `ping` and `tracert` (or `traceroute`) to identify and correct the route.

**Tools:** VMs, `ping` command, `tracert` (Windows), and `traceroute` (Linux).

- After setting up three VMs on the same network and verifying their connectivity, I modified one of them—the Linux machine—thereby altering its route.

<img src="https://github.com/user-attachments/assets/47c1ee95-1cbe-449c-b14a-8452c26f1cad" width="400">

- Linux command for changing a route:
`sudo route add -net 192.168.1.0/24 gw 192.168.1.100`

- Using `tracert` from my Windows-based machine to check the route to my Linux machine, which reveals an error in the route, as expected.
<img src="https://github.com/user-attachments/assets/40b8975e-406d-4aa9-93fe-22e4caa43c11" width="400">

- Here, we delete the incorrect route and configure the correct one:
`sudo route del -net 192.168.1.0/24 gw 192.168.1.100`

- Afterward, the correct route was set; I then used `tracert` to verify the path from my server to my Linux client, and used `ping` to confirm the final setup.
`sudo route add -net 192.168.1.0/24 gw 192.168.1.20`

![image](https://github.com/user-attachments/assets/e21608ed-9d15-445a-84b7-6eca5d4c016e)



---

### 3. Using `ping` with Multiple Flags 🎯

**Purpose:** Use different command line options with `ping` for advanced diagnostics.

**Activity:** Use `ping -t` on Windows to send continuous echo requests and `ping -c 5` on Linux to limit to 5 packets. Analyze the results.

**Tools:** Windows and Linux systems, `ping` command.

![image](https://github.com/user-attachments/assets/324fe164-a2e9-449d-b7c0-9b37de99d5a4)

```ping -t no Windows```
```ping -t 192.168.1.1```
This command allows you to send ICMP echo request packets continuously until you stop it manually. This is useful for monitoring connectivity to a destination over time; you can stop the command by pressing Ctrl + C.


 ```ping -c 5  no Linux```
 ```ping -c 5 192.168.1.1```

This command limits the number of ICMP echo request packets sent to just 5.
This is useful when you want a quick check without flooding the network with packets.

---

### 4. Simulating Network Errors with ICMP 🔍

**Objective:** Simulate and analyze different types of network errors using ICMP.

**Activity:** Use a packet injection tool (such as Scapy on Linux) to generate "destination unreachable" and "TTL expired" ICMP messages. Capture and analyze the packets using Wireshark.

**Tools:** Scapy, Wireshark.

---

### 5. Firewall Configuration and ICMP Testing 🔒

**Objective:** Configure firewall rules to allow or block ICMP traffic.

**Activity:** On a Windows or Linux system, configure firewall rules to block ICMP and test the behavior using the `ping` command. Then, allow ICMP and test again.

**Tools:** Operating system firewall tools, `ping` command.

---

## License 📜

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for more details.
