# 01 — Setting Up the Windows Server (Domain Controller)

## Prerequisites

I downloaded the Windows server 2025 and Windows 11 enterprise ISOs from Microsoft Evaluation Center. ISOs are a file type which basically contain the blueprint for an operating system. I chose the Windows server 2025 and Windows 11 for this project, since they are the most commonly used and up-to-date platforms for companies currently.

I also downloaded the hypervisor Oracle virtualBox, which allows me to locally host virtual machines, which behave as though they are a separate computer, but are still running on the same hardware as all of the host computer’s processes.

First I set up the Windows server in Oracle VirtualBox with the following settings:

![01-windows-server screenshot 01](../screenshots/01-windows-server/01-windows-server-01.png)

![01-windows-server screenshot 02](../screenshots/01-windows-server/01-windows-server-02.png)

![01-windows-server screenshot 03](../screenshots/01-windows-server/01-windows-server-03.png)

Note that the Guest OS Type displays “Windows Server 2022” eventhough the ISO I downloaded was the Windows Server 2025. This is only because of Oracle VirtualBox’s databases aren’t up-to-date, and is merely a visual discrepancy.

I then finished up configuration, and successfully created the virtual machine.

![01-windows-server screenshot 04](../screenshots/01-windows-server/01-windows-server-04.png)

After creating the Windows Server VM(virtual machine), I had to configure a NAT Network for my virtual machines to isolate them from my home LAN while allowing them to still use outbound internet.

the Oracle virtual box manager has a simple interface with which I could create a new NAT Network with one click of a button.

![01-windows-server screenshot 05](../screenshots/01-windows-server/01-windows-server-05.png)

I then connected the windows server VM to the NAT Network I had created.

![01-windows-server screenshot 06](../screenshots/01-windows-server/01-windows-server-06.png)

I then launched the VM, made all the necessary configurations for installing, making sure to choose the right keyboard layout, and the desktop experience version, and finally starting the installation process.

![01-windows-server screenshot 07](../screenshots/01-windows-server/01-windows-server-07.png)

After finishing the install process, I chose a password for the Administrator account, and finally logged into the VM

![01-windows-server screenshot 08](../screenshots/01-windows-server/01-windows-server-08.png)

Before turning this server into a Domain Controller, I needed to make the server’s IP address static, since Active Directory requires IP addresses that are permanent. I did this by navigating to the local server tab, selecting the ethernet, like so:

![01-windows-server screenshot 09](../screenshots/01-windows-server/01-windows-server-09.png)

Then configuring the ethernet properties, under which are the Ipv4 properties, where we can set a static IP address.

![01-windows-server screenshot 10](../screenshots/01-windows-server/01-windows-server-10.png)

After configuring the IP address, I renamed the computer to DC01 to more easily distinguish it and restarted the server it so that the new name would apply.

After all of these steps, I could finally install Active Directory. It is done using the Roles and Features Wizard. I first had to choose the installation type, and chose the Role-based or feature-based installation, since it allows us to install the Active Directory Domain Services (AD DS). The other option is a shortcut for installing a Virtual Desktop Infrastructure, and might at first sound like the right option for this project since we’re running all of our computers as virtual machines, but it’s actually meant only for a structure where there is a central VM farm to which all the employees of a company connect to work, and is not in the scope of the current project.

![01-windows-server screenshot 11](../screenshots/01-windows-server/01-windows-server-11.png)

Next I chose the destination server, which was obviously just our current server. After that I needed to choose the server roles for our server. I selected the Active Directory Domain Services (AD DS) and left all other options as is.

![01-windows-server screenshot 12](../screenshots/01-windows-server/01-windows-server-12.png)

Note that I didn’t have to check any more boxes, since the installation wizard will take care of all the necessary options. Also note that there are multiple Active Directory options. This is because of the term “Active Directory” is an Umbrella term for many different Windows tools, but the Active Directory Domain Services (AD DS) is the one that we need for this project, since it allows us to host the server, handle authentication and configure all of the connected computers from a centralized location.

I then had to choose the features for this build, which I also left as is, since all the necessary options, like Group Policy Management and the Remote Server Administration Tools (RSAT) were already selected automatically when I added the server roles.

![01-windows-server screenshot 13](../screenshots/01-windows-server/01-windows-server-13.png)

I then proceeded with the installation.

After the installation had finished, I promoted the server to a domain controller with the AD DS configuration Wizard.

![01-windows-server screenshot 14](../screenshots/01-windows-server/01-windows-server-14.png)

![01-windows-server screenshot 15](../screenshots/01-windows-server/01-windows-server-15.png)

I then added a new forest and gave the domain the name: “vulnerablelab.local”

![01-windows-server screenshot 16](../screenshots/01-windows-server/01-windows-server-16.png)

A forest is a security boundary that contains for example all of the domains and in resources of a company, and defines the automatic trust relationship between those domains. A domain is like a container of a group of different devices, users, servers and computers of a company, that all share the same central database and security rules, and it allows for all of these resources to be configured from a centralized location.

I then set the options like so, and set a password for the Directory Services Restore Mode (DSRM) recovery password.

![01-windows-server screenshot 17](../screenshots/01-windows-server/01-windows-server-17.png)

I then clicked through a few screens where I left everything as is, and then started the installation. We have now promoted the server to be a Domain Controller.

Once the installation has finished, we can check that we are the domain controller by navigating to AD users and computers from the server manager tools section:

![01-windows-server screenshot 18](../screenshots/01-windows-server/01-windows-server-18.png)

As we can see, we now have access to Active Directory, and our server has been successfully promoted to Domain Controller.

We’ll now take a snapshot of the VM, so that we can safely return to this point if anything goes wrong.


---

[Back to README](../README.md) | [Next: 02. Setting Up the Client VM →](./02-setting-up-the-client-vm.md)
