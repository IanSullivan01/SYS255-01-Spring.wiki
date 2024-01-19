# Environment Setup
**First week in SYS-255**

* First I connected to Vsphere vcenter and found the VMs I will be working with this semester. At first, I did not have access to these VMs, but after emailing cyber admin, I was able to have access.
![](https://cdn.discordapp.com/attachments/251099589677940737/1197783344583290972/image.png?ex=65bc85ab&is=65aa10ab&hm=7d8a4861ac27164f11cbe5229ec6320f851d2de4a2fe779621ea6b444171628a&)

* Next, I added a network adapter to fw01 which contained my LAN
![](https://cdn.discordapp.com/attachments/251099589677940737/1197784444703084694/image.png?ex=65bc86b1&is=65aa11b1&hm=f60eb953789b7fac3c660194b2a8ac581b83c43f215f03dbfd5dcdd8ec0daf19&)

* Then I checked if the MAC addresses matched em0 and em1. They did.
![](https://cdn.discordapp.com/attachments/251099589677940737/1197796300083695627/image.png?ex=65bc91bb&is=65aa1cbb&hm=c35c0aab9a7ebb11c075ac931e04b957e62db1727acb0ef9f70a1d1e506665f5&)
![](https://cdn.discordapp.com/attachments/251099589677940737/1197796349765238844/image.png?ex=65bc91c7&is=65aa1cc7&hm=aca5081d083703943cf249a3d05734fa6221cf57c6caba4679854409aef4dc47&)

* After completing the network configuration, I moved onto wks01
![](https://cdn.discordapp.com/attachments/251099589677940737/1197799414551547944/image.png?ex=65bc94a2&is=65aa1fa2&hm=c9ce13422c53b952ba149dc61bd8c8c17ea7dd7aa64c1a3bffc2bf8b4bcc86c5&)

* First I put it on my LAN network
![](https://cdn.discordapp.com/attachments/251099589677940737/1197799867121143849/image.png?ex=65bc950e&is=65aa200e&hm=52031873c6dc8ee05423613df5b99dab34660cd00528d803e8e6adadec3bdf5d&_)

* Then I changed the PC name to wks01-ian
![](https://cdn.discordapp.com/attachments/251099589677940737/1197805501447143464/image.png?ex=65bc9a4d&is=65aa254d&hm=21ad05ef2600a6f2a13ecf28d1a5ad2488158949a6f66cf0f7e656048f5dac25&)

* Next I created a new user

![](https://cdn.discordapp.com/attachments/251099589677940737/1197806605840949309/image.png?ex=65bc9b55&is=65aa2655&hm=dfe99263269b20842cd8c32fc8fd70c275c9a9d232f250e90188d9ea4a0d8bdb&)

* Then I added that user to the administrator group
![](https://cdn.discordapp.com/attachments/251099589677940737/1197807349222625290/image.png?ex=65bc9c06&is=65aa2706&hm=8599a038405440915d50618b65ee8b47221d7e1474622be8c8bd5ee62d0aecf6&)

* I logged in and out into the account to show that it worked.
![](https://cdn.discordapp.com/attachments/251099589677940737/1197810460309860452/image.png?ex=65bc9eeb&is=65aa29eb&hm=d07fd3d366624a48d12be2ddf5565c8c5c5b2468b569f5827e3ab03ea6ad01fb&)

* I then changed the Ipv4 configuration settings to match the proper config
![](https://cdn.discordapp.com/attachments/251099589677940737/1197811361971974204/image.png?ex=65bc9fc2&is=65aa2ac2&hm=6f5757056cea08b38f75c4acfa47e545236eb142630990311f8396e2f5d29432&)

* I had a little trouble accessing pfsense. But figured out that I just needed to "validate upon exit" for the network configuration.
![](https://cdn.discordapp.com/attachments/251099589677940737/1197812939554558013/image.png?ex=65bca13b&is=65aa2c3b&hm=a0bf111261210fce1509f851375535ba756cf737108feaa22d68b87771eccb3b&)

* Then I went through the setup wizard and successfully set everything up.
![](https://cdn.discordapp.com/attachments/251099589677940737/1197814288249790485/image.png?ex=65bca27c&is=65aa2d7c&hm=f63ace082da51322bfd13c4f18f15d6f7047bf619603ed087cff144274439827&)

* After completing all the setup, I completed the deliverables in my lab document successfully. This lab was mostly an easy lab, but I did have a little issue with internet connection to pfsense earlier in the lab which was fixed in minutes. I am excited to see what I will be doing in this environment. 