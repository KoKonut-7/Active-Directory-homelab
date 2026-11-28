# 08 — Kerberoasting

## Kerberoasting to gain access to other accounts on the same network.

Kerberoasting is an attack that targets the Kerberos authentication method. It allows an attacker to request a Kerberos ticket for any user who has an SPN (Service Principal Name). The Kerberos ticket is encrypted with a hash that is generated using the users password. This allows the attacker to crack the password from just the hashed Kerberos ticket.

Since kerberoasting was not possible with the current settings of the server since Windows Server 2025 disables RC4 by default for Kerberos, I went ahead and changed them so that I could demonstrate an attack with kerberoasting. This would naturally not be possible in a real attack, but the settings that allow kerberoasting are often turned on in real environments. I enabled these options on server manager in Group Policy Management Editor:

![08-kerberoasting screenshot 02](../screenshots/08-kerberoasting/08-kerberoasting-02.png)

Eventhough I changed those default settings, I still couldn't get the Kerberos tickets, so I went ahead and directly changed the users Kerberos settings using these commands:

```powershell
Set-ADUser -Identity krbtgt -Replace @{"msDS-SupportedEncryptionTypes"=28}
Get-ADDomainController | ForEach-Object { Set-ADComputer -Identity $_.Name -Replace @{"msDS-SupportedEncryptionTypes"=28} }
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Kdc" -Name "DefaultDomainSupportedEncTypes" -Value 0x1c -Type DWord
Restart-Service kdc
```

![08-kerberoasting screenshot 03](../screenshots/08-kerberoasting/08-kerberoasting-03.png)

```cmd
gpupdate /force
```

![08-kerberoasting screenshot 04](../screenshots/08-kerberoasting/08-kerberoasting-04.png)

Then on my Kali machine, I used the impacket-GetUserSPNs tool to get the encrypted Kerberos TGS (Ticket Granting Service) ticket hashes:

```bash
impacket-GetUserSPNs vulnerablelab.local/Client01:Client123 -dc-ip 10.0.2.10 -request
```

![08-kerberoasting screenshot 05](../screenshots/08-kerberoasting/08-kerberoasting-05.png)

I located the user who we found with bloodhound:

![08-kerberoasting screenshot 06](../screenshots/08-kerberoasting/08-kerberoasting-06.png)

I then brought the hash onto my personal computer and cracked it with hashcat, I saved it in a file called Kirby_hash.txt, the name of the file was just a leftover from an earlier attempt so don't mind it:

```cmd
hashcat -m 13100 Kirby_hash.txt rockyou.txt -O
```

![08-kerberoasting screenshot 07](../screenshots/08-kerberoasting/08-kerberoasting-07.png)

![08-kerberoasting screenshot 08](../screenshots/08-kerberoasting/08-kerberoasting-08.png)

As we can see, the users password was ‘Password123’, which was very easily guessable.


---

[← Previous: 07. Enumerating with BloodHound](./07-enumerating-the-network-with-bloodhound.md) | [Back to README](../README.md) | [Next: 09. Lateral Movement & Golden Ticket (WIP) →](./09-lateral-movement-and-golden-ticket.md)
