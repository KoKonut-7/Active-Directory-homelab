# 04 — Making the Server Vulnerable (BadBlood)

On the server VM I used the built-in web browser to navigate to https://github.com/davidprowe/BadBlood. BadBlood is a tool that is built for populating an Active Directory Domain with users, groups, computers and different permissions for the users. It intentionally gives random permissions to random users, which makes the domain very vulnerable to attacks, which will be very helpful to us, so that we don’t have to create hundreds of different users manually, and misconfiguring the permissions ourself, spoiling the vulnerable ones in the process. You can read more about it at [SecFrame BadBlood Docs](https://secframe.com/docs/badblood/whatisbadblood/).

I then downloaded the program, unzipped it, and ran it in powershell:

![04-making-server-vulnerable screenshot 01](../screenshots/04-making-server-vulnerable/04-making-server-vulnerable-01.png)

After waiting for BadBlood to finish, we can go look in the AD Users and Computers console to see that BadBlood has filled it to the brim with different groups, users and computers.

```powershell
dsa.msc
```

![04-making-server-vulnerable screenshot 02](../screenshots/04-making-server-vulnerable/04-making-server-vulnerable-02.png)


---

[← Previous: 03. Setting Up the Attacker VM](./03-setting-up-the-attacker-vm.md) | [Back to README](../README.md) | [Next: 05. Scanning the Network with Nmap →](./05-scanning-the-network-with-nmap.md)
