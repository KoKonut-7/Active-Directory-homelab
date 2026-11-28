# 07 — Enumerating the Network with BloodHound

Bloodhound is a network enumeration visualization tool for Active Directory. It allows the user to visually graph and search the network for, for example, misconfigured permissions. It also has useful querying options like “Shortest path to Domain Admin” that can pathfind in the network using the different permissions. I first installed bloodhound onto my Kali computer:

```bash
sudo apt install bloodhound
```

![07-bloodhound-enumeration screenshot 01](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-01.png)

Bloodhound uses a tool called neo4j for handling data, so I connected to neo4j services like so:

```bash
sudo neo4j console
```

![07-bloodhound-enumeration screenshot 02](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-02.png)

![07-bloodhound-enumeration screenshot 03](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-03.png)

I used the default password and username: neo4j:neo4j to connect. I then create a new password when prompted.

Now that we have connected a neo4j user, we can run bloodhound-start and enter the username neo4j and the new password we just created (Don't mind me mistyping the username on the first try).

```bash
bloodhound-start
```

![07-bloodhound-enumeration screenshot 04](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-04.png)

I then used the web browser to navigate to the given localhost address:

![07-bloodhound-enumeration screenshot 05](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-05.png)

And successfully signed into bloodhound with the given credentials.

I realized that the Client I compromised earlier wasn’t actually a domain account, so I quickly created a user with the same username and password to correct my mistake and keep the project moving.

```powershell
New-ADUser -Name 'Client' -SamAccountName 'Client01' -AccountPassword (ConvertTo-SecureString 'Client123' -AsPlainText -Force) -Enabled $true
```

![07-bloodhound-enumeration screenshot 06](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-06.png)

```bash
echo "10.0.2.10 dc01.vulnerablelab.local vulnerablelab.local" | sudo tee -a /etc/hosts
ping -c 1 vulnerablelab.local
```

I then mapped 10.0.2.10 to dc01.vulnerablelab.local and vulnerablelab.local, so that Kali could resolve the Domain Controller by hostname:

![07-bloodhound-enumeration screenshot 07](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-07.png)

I also realized that AD CS wasn’t installed on the server, so I quickly installed it from server manager > manage > add roles and features, and in the server roles section selected Active Directory Certificate Services. After the installation I clicked the flag icon next to the manage button, and configured the Active Directory Certificate Services. I accepted the default Domain Admin credentials, checked Certification Authority, chose the Enterprise CA > Root CA and created a new private key. I then left all the remaining defaults as they were and clicked Configure.

AD CS was needed, so that LDAPS (TCP 636) could be enabled and bloodhound could authenticate. AD CS is commonly enable in real environments as well. AD CS is a server role that allows the domain host to issue and manage public key infrastructure. These keys are used for authentication, encryption and more.

Once those settings were configured, I could run bloodhound-python to gather the data from the network with the username and password we compromised earlier:

```bash
bloodhound-python -u 'Client01' -p 'Client123' -ns 10.0.2.10 -d vulnerablelab.local -c all
```

![07-bloodhound-enumeration screenshot 08](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-08.png)

Note that there appears an error stating "Clock skew too great" it didn't interrupt the process this time, but I later fixed it with ntpdate, syncing the device's clock to DC01.

![07-bloodhound-enumeration screenshot 09](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-09.png)

The program finished, and output these .json documents into the folder we ran bloodhound in. I moved the documents to ~/Documents.

![07-bloodhound-enumeration screenshot 10](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-10.png)

Now we can visualize all of the data in bloodhound by pressing the quick upload button and opening the files in bloodhound:

![07-bloodhound-enumeration screenshot 11](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-11.png)

Now we can find our Client01 from the explore tab by searching for it:

![07-bloodhound-enumeration screenshot 12](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-12.png)

We can also inspect all of the properties like the connected objects from the panel on the right. Note that since we ran BadBlood creating thousands of unorganized users and computers, looking at all of the different objects at once can be quite overwhelming.

We can use the Cypher section to filter and query the data. I used the pre-built query called “Shortest paths to Domain Admins from Kerberoastable users”, since I wanted to demonstrate kerberoasting, which we’ll discuss in the next chapter.

![07-bloodhound-enumeration screenshot 13](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-13.png)

The query gives us this nicely organized map of users, groups, computers and containers, showcasing paths from kerberoastable accounts to the Domain Admin group, which contains all of the Domain Admins of the network.

![07-bloodhound-enumeration screenshot 14](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-14.png)

We can highlight different paths by selecting the user we want:

![07-bloodhound-enumeration screenshot 15](../screenshots/07-bloodhound-enumeration/07-bloodhound-enumeration-15.png)

This is the path that I decided to pick, since it seemed like the easiest one to follow.


---

[← Previous: 06. LLMNR Poisoning & Hash Cracking](./06-llmnr-poisoning-and-hash-cracking.md) | [Back to README](../README.md) | [Next: 08. Kerberoasting →](./08-kerberoasting.md)
