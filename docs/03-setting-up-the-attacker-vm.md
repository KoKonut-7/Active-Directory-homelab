# 03 — Setting Up the Attacker VM (Kali Linux)

I chose to use the Kali Linux distribution for this project, since it offers a large library of pre-installed penetration testing tools. I downloaded the virtual machine version from [Kali Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines). Using this version lets me skip the installation process, since there was already a version for VirtualBox, which Im currently using.

I extracted the zip file, and by double clicking the extracted .vbox file, imported the new machine into VirtualBox. Then inside of VirtualBox manager, I set the network to be the same NATnetwork as the two earlier VMs. Note that for this project we presume that we would have already gotten access to the victim’s network. This kind of penetration testing is often referred to as "Assumed Breach" or Internal Penetration Test.

![03-attacker-vm screenshot 01](../screenshots/03-attacker-vm/03-attacker-vm-01.png)

Once the VM was set up, I booted up the server VM and the Kali VM. I logged into the Kali VM with the default username and password: kali:kali

Once logged in, I headed to the settings, changed my keyboard layout to Finnish, and in the terminal typed in “ping -c 1 10.0.2.10”, and got this result:

```bash
ping -c 1 10.0.2.10
```

![03-attacker-vm screenshot 02](../screenshots/03-attacker-vm/03-attacker-vm-02.png)

0% packet loss confirmed that I was connected to the same network as the server.

I then shut down Kali, and in VirtualBox Manager took a snapshot of the clean state that the machine was currently in.


---

[← Previous: 02. Setting Up the Client VM](./02-setting-up-the-client-vm.md) | [Back to README](../README.md) | [Next: 04. Making the Server Vulnerable →](./04-making-the-server-vulnerable.md)
