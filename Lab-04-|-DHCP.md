# Linux DHCP Lab
**Learning about how to properly setup DHCP service on Linux machine through PuTTy**

* Overall, this was a little bit of a tough lab. I got stuck on some things that were unfortunate like not having a web browser on ad01 and not doing the correct commands. But I got it done.

* First I made sure that the IE Enhanced Security Configuration was turned off
![](https://media.discordapp.net/attachments/251099589677940737/1207171691092906086/image.png?ex=65dead3f&is=65cc383f&hm=9e3a51e86b30d987e67036486b2befa4e5d4ae42b163cbd29c81a09c995a28bd&=&format=webp&quality=lossless)

* Then I attempted to use Putty. But realized I didn't have any web browsers with the VM. I tried to port web browsers over to the VM, but also couldn't. So I decided to do this all in powershell ssh.

* After a long time of thinking I was getting my password wrong. I fixed my prompt and ssh'd to dhcp01-ian
![](https://media.discordapp.net/attachments/251099589677940737/1207182138668224573/image.png?ex=65deb6fa&is=65cc41fa&hm=3f9eaa6e6791bfd5917bcde9de94db40987f99f02c35c3956262dd2ed945b2a4&=&format=webp&quality=lossless&width=772&height=626)

* I then installed DHCP
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/b781cdf9-7218-459d-8b4b-08273210c16a)

* I then changed the configuration files of dhcp and saved it

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7c0bfe46-8ff0-43fe-b951-ac70bd715287)

* I then started dpchd and checked that it was running
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/6b3dd5e1-c11c-424d-83fa-cfd72ad3d813)

* Then I enabled dhcpd
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/9a2f5dfe-ce75-4507-9110-c25c180a80ee)

* I then added dhcp as a service in the firewall

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/ac4a43e2-1873-4a90-94b3-f9f5e07cbce6)

* I changed the wks01 network properties from static to dynamic. (I saved the old static properties just in case)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/c4dcf530-29e9-45b8-9cc7-231aef81d1e9)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/df1a3534-c7cc-4b56-8edc-6e063ae524f4)

* Deliverable 5:
* 1. DHCP Discover packets:
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d29991d1-0ad2-4649-bebf-a48b2946a14d)

* 2. DHCP Offer packets:
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/a54e649a-452c-4352-a931-2da8bd1bba34)

* 3. DHCP Request Packets:
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/eb7f1248-e3b2-4a85-99c0-64d9dc2a8a71)


