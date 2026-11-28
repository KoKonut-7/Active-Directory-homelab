# 02 — Setting Up the Client VM (Windows 11)

To set up the client VM, which I chose to be running the Windows 11 operating system, since it is easily compatible, and the most used OS in the enterprise world.

I first got the free 90-day license for Windows 11 from the Microsoft evaluation center and downloaded the ISO onto my computer.

![02-client-vm screenshot 01](../screenshots/02-client-vm/02-client-vm-01.png)

![02-client-vm screenshot 02](../screenshots/02-client-vm/02-client-vm-02.png)

I then set up the VM in VirtualBox like so

![02-client-vm screenshot 03](../screenshots/02-client-vm/02-client-vm-03.png)

I then set the settings for the VM like so, to ensure Windows 11 installs:

![02-client-vm screenshot 04](../screenshots/02-client-vm/02-client-vm-04.png)

Note that I have set the TPM version to 2.0 and Secure Boot to be on. These are hard requirements for the windows installer, and it won’t install without them. TPM or Trusted Platform Module on a physical computer is a chip that stores and generates cryptographic keys. Secure Boot is a security check that happens during start up, and checks for things like malware that might tamper with the bootloader. These settings make VirtualBox emulate those features.

I then attached our computer to the NAT network we created earlier:

![02-client-vm screenshot 05](../screenshots/02-client-vm/02-client-vm-05.png)

I then started the VM, set the necessary settings and started the installation.

![02-client-vm screenshot 06](../screenshots/02-client-vm/02-client-vm-06.png)

Once the installation had finished, I chose the sign-in options button in this screen to domain join instead, which lets me bypass signin in with a Microsoft account and create a local user account instead.

![02-client-vm screenshot 07](../screenshots/02-client-vm/02-client-vm-07.png)

![02-client-vm screenshot 08](../screenshots/02-client-vm/02-client-vm-08.png)

The system then automatically updated itself to the newest version, and after that I could successfully log into the client computer. I changed the name of the computer to be Client01.

![02-client-vm screenshot 09](../screenshots/02-client-vm/02-client-vm-09.png)

I then navigated to the settings -> Network and internet -> Ethernet

![02-client-vm screenshot 10](../screenshots/02-client-vm/02-client-vm-10.png)

I then edited the DNS server assignment like so:

![02-client-vm screenshot 11](../screenshots/02-client-vm/02-client-vm-11.png)

I have to manually edit the DNS to this, since public DNS servers don’t know about our server, and if we tried to connect to vulnerablelab.local, the normal DNS would have no idea what that means. Setting the DNS to the server's IP address lets us route all of our lookups through the server, and lets us find the services hosted on the server.

I then went to Accounts -> Access work or school, pressed the “connect” button in “Add a work or school account”

![02-client-vm screenshot 12](../screenshots/02-client-vm/02-client-vm-12.png)

I then pressed the “Join this device to a local Active Directory domain” button

![02-client-vm screenshot 13](../screenshots/02-client-vm/02-client-vm-13.png)

I then entered the domain name and signed in with the Domain Controller Admin account. I skipped the add an account pop-up and restarted the PC.

![02-client-vm screenshot 14](../screenshots/02-client-vm/02-client-vm-14.png)

![02-client-vm screenshot 15](../screenshots/02-client-vm/02-client-vm-15.png)

Once the PC had restarted, I confirmed the machine succesfully joined the domain by checking that there had appeared a “Other user” option in the log in page:

![02-client-vm screenshot 16](../screenshots/02-client-vm/02-client-vm-16.png)

Lastly I shut down the VM, and created a snapshot of the current state of it in VirtualBox.

![02-client-vm screenshot 17](../screenshots/02-client-vm/02-client-vm-17.png)


---

[← Previous: 01. Setting Up the Windows Server](./01-setting-up-the-windows-server.md) | [Back to README](../README.md) | [Next: 03. Setting Up the Attacker VM →](./03-setting-up-the-attacker-vm.md)
