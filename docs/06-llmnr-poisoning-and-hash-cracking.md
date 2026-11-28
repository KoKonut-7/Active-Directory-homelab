# 06 — LLMNR Poisoning and Hash Cracking

## Using LLMNR poisoning to gain password hashes

Link-Local Multicast Name Resolution (LLMNR) is a protocol that allows hosts on same local networks to perform name resolution for each other. In practice this means that if the default DNS server cannot find the address of the hostname a computer is looking for, the computer can send a multicast query to the local network and basically “ask” all of the computers on the same network whether they happen to know the host they are looking for.

LLMNR poisoning is a man-in-the-middle attack, where the attacker intercepts these incoming queries, and sends a spoofed response, telling them that they are actually the server the computer is trying to connect to, and once the computer tries connecting to the attacker’s fake server, the attacker can capture the hash for that user’s password during the authentication process.

I used the Responder software that is pre-installed in the Kali distro. It is built as a tool for LLMNR poisoning and other such purposes. I ran responder to start listening for any incoming queries.

```bash
sudo responder -I eth0 -dwv
```

![06-llmnr-poisoning screenshot 01](../screenshots/06-llmnr-poisoning/06-llmnr-poisoning-01.png)

Normally one of these queries might occur if someone is for example trying to connect to a local fileserver, and accidentally mistypes the host name. We can simulate this by typing in //fileservr on the client VM’s filesystem:

![06-llmnr-poisoning screenshot 02](../screenshots/06-llmnr-poisoning/06-llmnr-poisoning-02.png)

Since //fileservr doesn’t exist, the client computer sends out a multicast query to the local network, asking if any of the computers connected to it happen to know //fileservr. Our Kali computer then receives this query, and Responder sends the client computer a response, telling that our computer is actually the server that they are looking for. The client then tries to authenticate itself by sending it’s user’s password hash to try to gain access to our server, which we then capture without the client ever knowing that something had gone wrong. This is what this looks like on the Kali computer:

![06-llmnr-poisoning screenshot 03](../screenshots/06-llmnr-poisoning/06-llmnr-poisoning-03.png)

As we can see, Responder has successfully captured the NetNTLMv2 challenge-response hash, which contains the password and also the username of the user of CLIENT01. This is what it looks like on the client computer:

![06-llmnr-poisoning screenshot 04](../screenshots/06-llmnr-poisoning/06-llmnr-poisoning-04.png)

Nothing that would look out of the ordinary to a common user.

I later realized that a user typing in //fileservr actually uses mDNS and HTTP insted of LLMNR, so Responder actually poisoned mDNS/HTTP, but it's still part of the same multicast poisoning family.

## Cracking the hash

We can then use a hash cracking program like hashcat to resolve the hash of the password. I downloaded hashcat onto my own computer from hashcat.net and copied the password hash into the file “ClientHash.txt”. I then chose the -m option to select the NetNTLMv2 hashing protocol type, which was numbered as 5600 in built in hashcat options. I also downloaded the rockyou.txt file onto my computer, which is a list of 14.3 million different commonly used passwords. In addition to that I used the best66.rule, which includes different combinations of for example numbers after the password for more varied guesses. I also used echo “<the_password_of_the_client_computer>” >> rockyou.txt to ensure the success of the program for the sake of the project. If this was a real attack, I could try different password lists, but since I already know the password, and this is only for demonstration purposes, I decided that it was not in my interest to find out if someone had listed the password I happened to be using for this one specific purpose.

```cmd
hashcat -m 5600 ClientHash.txt rockyou.txt -r rules\best66.rule -O
```

![06-llmnr-poisoning screenshot 05](../screenshots/06-llmnr-poisoning/06-llmnr-poisoning-05.png)

As we can see, hashcat successfully cracked the hash, and the original password “Client123” can be seen in the picture written out right after the hash.


---

[← Previous: 05. Scanning the Network with Nmap](./05-scanning-the-network-with-nmap.md) | [Back to README](../README.md) | [Next: 07. Enumerating with BloodHound →](./07-enumerating-the-network-with-bloodhound.md)
