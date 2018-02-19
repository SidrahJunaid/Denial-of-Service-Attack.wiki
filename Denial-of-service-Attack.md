### UDP Flooding DoS Attack

Denial of Service (DoS) is an attack that stops the authorized/genuine users from accessing specific resources like services and information.

UDP Flooding is one of the techniques of DoS attack in which the attacker attacks the performance of the victim machine by continuously sending a huge amount of IP packets having UDP datagrams and when it reaches to more than the threshold level, so victims machine has no longer handle valid connections.

In UDP flooding a huge amount of UDP packets sent to either specific port or random port. The victim machine started processing the incoming packets to cater the request of the sender. If the victim machine does not find the requested application on that specific port so the victim machine replies with ICMP message of Destination Unreachable.
The attacker most of the time spoofs the source IP of the attacking packets to hide the identity.

## 2.Design Details of Attack:
## 2.1Attack Setup:

For implementing the UDP flooding DoS attack we require attacker machine on which the python script of UDP flooding attack will run. Along with that, there will be a victim machine which gets effected by the attack and later we prevent it by implementing snort rules.

Instruction:

1.Open Linux terminal and write python DoS.py.

2.Specify the packet size and victim IP address and port number.

4.Specify the number of seconds to flood on a victim machine.

5.Click on Enter

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/1.PNG)

## 2.2Defense Setup:

For defending the machine, snort rules are implemented on victim machine which generates alert on victim machine. The snort rules work like it check the number of packets mention in threshold level in snort.conf file so it will generate the alert.

Instruction:

1.After installing snort setup application, we will need to change a couple of parameters in the c:\snort\etc\snort.conf file.

2.  Open a command prompt as Administrator, switch to the "C:\Snort\Bin" directory and run "snort.exe -W" to see a list of interfaces available to Snort. 

3.  To start snort in IDS mode, run the following command:

snort -c c:\snort\etc\snort.conf -l c:\snort\log -i 3

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/2.PNG)

## 2.3 System Configuration:

# Attacker Machine:

Operating System: Ubuntu 14.04LTS

Base Memory:1024 MB

# Victim Machine:

Operating System: Windows 10

Memory:4GB

## 3.Flow Diagram

## 3.1Attacking Side              

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/7.PNG)


## 3.2Victim Side

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/8.PNG)

## 3.2Protocol used in Attack

User Datagram Protocol UDP is a transport layer protocol used with IP network layer protocol. UDP is an unreliable protocol that does not provide any security to communication and does not guarantee the packet delivery. As the UDP is connection-less protocol so it does not require 3-way handshaking to establish a connection. A UDP packet is contained in a single IP packet which is limited to the payload defined for IPv4 and IPv6.


## 3.3Message used in Attack

The attack is initiated by sending a great amount of UDP packets to a victim host. Thus, the large number of victim system’s resources will be consumed with dealing the attacking packets, which eventually causes the system to be unreachable by other clients. When you send a UDP packet to a random port such but there is nothing there, the destination computer would generate an ICMP based packet (Destination unreachable). 

## Output:

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/3.PNG)
![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/4.PNG)

## Snort Rules to Prevent the Attack

Snort Rule:

Alert for UDP traffic coming from attacker’s machine

alert udp any  any -> any any (msg: ”Incoming flood of UDP packets!!”;detection_filter:type limit; trackby_src,count 500 ,second 60;sid:10000;)

![](https://github.com/SidrahJunaid/Denial-of-Service-Attack/blob/master/screenshots/6.PNG)







