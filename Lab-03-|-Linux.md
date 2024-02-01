# Linux Lab
**Learning about Linux commands, setting up a Linux network, and users.**

* First I changed dhcp's network configuration so that it is on my lan network
![](https://media.discordapp.net/attachments/251099589677940737/1202648993692389396/image.png?ex=65ce3928&is=65bbc428&hm=f58d0bfa47a01dc70f5be8970b0b4b106a5a373ac334e3349cd515bdcee01660&=&format=webp&quality=lossless)

* Once I added it to my lan network, I logged into the linux VM 
![](https://media.discordapp.net/attachments/251099589677940737/1202651241633808454/image.png?ex=65ce3b40&is=65bbc640&hm=9a63ed4c9ab6fedb030616fa27375f6788313d3fec4beb5733f602edae5f5d61&=&format=webp&quality=lossless)

* I then begun the configuration of the linux machine with nmtui, changing the network configuration and adding a hostname
![](https://media.discordapp.net/attachments/251099589677940737/1202652492916072458/image.png?ex=65ce3c6a&is=65bbc76a&hm=2d4e4f68dde520619cb6638285451f3150b578d90bf943d17b1df5fcc27d2b90&=&format=webp&quality=lossless&width=959&height=796)
![](https://media.discordapp.net/attachments/251099589677940737/1202652836387749919/image.png?ex=65ce3cbc&is=65bbc7bc&hm=fb1cd02df4f71083b2d7999ccf3d6332021260eb6a943fb94f88835c4c0a2263&=&format=webp&quality=lossless)

* I added ian as a user to the machine and modded the user.
![](https://media.discordapp.net/attachments/251099589677940737/1202654376020283402/image.png?ex=65ce3e2b&is=65bbc92b&hm=4a1261a79a28daa9de8b76837a6640993ef6535ea017b563dd68a5b34ad47b13&=&format=webp&quality=lossless)

* Then I logged in as my new user and gave it root access.
![](https://media.discordapp.net/attachments/251099589677940737/1202654689204895824/image.png?ex=65ce3e76&is=65bbc976&hm=8d6bcb58344af5e1c30de2233b2d1442153f0c9d457b26ec537e8a51d985bcc0&=&format=webp&quality=lossless)

* Lastly, I changed ad01's DNS to add a forward and reverse lookup zone for dhcp01
![](https://media.discordapp.net/attachments/251099589677940737/1202656644291371138/image.png?ex=65ce4048&is=65bbcb48&hm=1385644bdd8557fcab77a88b9d26a7aea72454db5f27b5e936aac558a4eab5a8&=&format=webp&quality=lossless)

* This was a nice short lab that helped me setup a linux machine and connect it to my network. I was able to learn a lot about linux commands and even found 3 cool new ones:
1. Watch -n0 [command] 
This repeates a command every 0.1 seconds which can be useful.
2. Env
This lists all the available environments
3. Top
This command provides a dynamic real-time view of a system

This lab was easy to follow and simple enough.

