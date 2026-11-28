# 05 — Scanning the Network with Nmap

Now that the Server is set up and vulnerable to attacks, we can start probing with Kali. First we run nmap -sn 10.0.2.0/24, which scans all ports between 10.0.2.0-10.0.2.255. We get the following results:

```bash
nmap -sn 10.0.2.0/24
```

![05-nmap-scanning screenshot 01](../screenshots/05-nmap-scanning/05-nmap-scanning-01.png)

We can then run nmap -O <found-IPs> for all of the IP addresses we found in the last step, and when scanning the IP address 10.0.2.10, we’ll notice that it is running the Windows server 2022. Note that there are multiple different ways for testing which IP address belongs to the server, we are using this one because of it’s simplicity, and the small scale of the network.

```bash
nmap -O 10.0.2.10
```

![05-nmap-scanning screenshot 02](../screenshots/05-nmap-scanning/05-nmap-scanning-02.png)

For this example we can also test using nmap -sV <found-IPs> which scans the running services on the ports of the IP address.

```bash
nmap -sV 10.0.2.10
```

![05-nmap-scanning screenshot 03](../screenshots/05-nmap-scanning/05-nmap-scanning-03.png)

We can see that the IP address 10.0.2.10 is running Active Directory LDAP on ports 389 and 3268. This confirms that the IP address belongs to our server.


---

[← Previous: 04. Making the Server Vulnerable](./04-making-the-server-vulnerable.md) | [Back to README](../README.md) | [Next: 06. LLMNR Poisoning & Hash Cracking →](./06-llmnr-poisoning-and-hash-cracking.md)
