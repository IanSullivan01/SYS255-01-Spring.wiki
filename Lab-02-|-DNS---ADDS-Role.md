# DNS + ADDS Role
**Learning about DNS**

* First I began with changing the AD01 network adapters to my own LAN adapter.
![](https://cdn.discordapp.com/attachments/251099589677940737/1202428596124127302/image.png?ex=65cd6be5&is=65baf6e5&hm=28e07230335c805394d23fe485f2118a28a1b17bbac184bbbbd3d7ea30cad737&)

* Then I logged into ad01 and made a new admin password
![](https://cdn.discordapp.com/attachments/251099589677940737/1202433206431911947/image.png?ex=65cd7030&is=65bafb30&hm=c6a843da9b6c6f087cb1cc4e2361c0eb0c45d5f24fd538a87b1dbfb45e4fc6f6&)

* I changed the ipv4 configuration to the correct one

![](https://cdn.discordapp.com/attachments/251099589677940737/1202433660003811358/image.png?ex=65cd709c&is=65bafb9c&hm=5ec1752e6e8f89a5386a5b1f8fce28c5e2bdc80a7ab329272f510fe764d6338a&)

* Then I changed the name of ad01 to be ad01-ian
![](https://cdn.discordapp.com/attachments/251099589677940737/1202434908006518835/image.png?ex=65cd71c6&is=65bafcc6&hm=4c2cfa1786ee7aa942758244acf0df14256d14a038707f4b64ad0e1c815c795e&)

* After restarting ad01, I checked if it had connectivity to the internet, and it did.
![](https://cdn.discordapp.com/attachments/251099589677940737/1202435845869535232/image.png?ex=65cd72a5&is=65bafda5&hm=92f87f78086c2e6a1709a6f5ba54d97fa343bc1ced1f4972683a221cf0160551&)

* I then began adding roles and features in the server manager
![](https://cdn.discordapp.com/attachments/251099589677940737/1202436877874110574/image.png?ex=65cd739b&is=65bafe9b&hm=ace41bed5f3511f6ebbdda78efbdc2a9f1ce83f01a457569b8aca53fc93a6916&)

* After installing and restarting my PC, I also added a new forest and named the root domain ian.local and installed that.
![](https://cdn.discordapp.com/attachments/251099589677940737/1202440285410435103/image.png?ex=65cd76c8&is=65bb01c8&hm=34232b2ec540667b9acb67579e7f0d71b54a96b235999df092ccd2b02d0a56de&)

* After another long restart, I added fw01-ian to my forward lookup zone
![](https://cdn.discordapp.com/attachments/251099589677940737/1202443952532496424/image.png?ex=65cd7a32&is=65bb0532&hm=e83aff604a46eeb1d911ebedc32e0b3e23ff8755e0abbf82206502ed1d3290df&)

* But first I needed to creat a reverse lookup zone
![](https://cdn.discordapp.com/attachments/251099589677940737/1202444384612782080/image.png?ex=65cd7a99&is=65bb0599&hm=b1313f43c7981e63df8b9ac542d6f760b39452981de0bb49951ac2abfa679f9e&)

* They were both successfully added
![](https://cdn.discordapp.com/attachments/251099589677940737/1202444872779571200/image.png?ex=65cd7b0e&is=65bb060e&hm=94d3495818323c3d858efe296e9174dfe91b7d061762ce96cb875e0a5efa8575&)

* Then I created a new AD DS user

![](https://cdn.discordapp.com/attachments/251099589677940737/1202445498200498226/image.png?ex=65cd7ba3&is=65bb06a3&hm=a32eaf87a03e2c1a09ae308e87685254c905061ccfd40c7dfedb0301166dcee6&)

* I created added the admin account to the domain admin groups and added another user without domain admin access.
![](https://cdn.discordapp.com/attachments/251099589677940737/1202446147353051227/image.png?ex=65cd7c3d&is=65bb073d&hm=f8c30016e924eff476bc25daab501a8aa960a73c76995ca9121ccb9da3460adc&)

* I then changed wks01's network configuration's DNS server to match ad01's that I made
![](https://cdn.discordapp.com/attachments/251099589677940737/1202447000545665044/image.png?ex=65cd7d09&is=65bb0809&hm=996ffafa0f9c9866aefc542fe58838937f1d02af55af9924ac1a1355563ba1be&)

* I attempted to prove that everything was connected, only for it not to be. Then I realized that it changed the DNS of wks01 back to 10.0.5.2 after restarting, so I fixed that and it worked.
![](https://cdn.discordapp.com/attachments/251099589677940737/1202449726822420520/image.png?ex=65cd7f93&is=65bb0a93&hm=8d1e9eac7065a13dacf4df81aa6b4972bba9a05014b14dffc10b40eed27b045a&)

* I then changed what member wks01 is from
![](https://cdn.discordapp.com/attachments/251099589677940737/1202450438369054760/image.png?ex=65cd803c&is=65bb0b3c&hm=2b01d461c8cac34ab70aaafddd3e45a255f50acc6fd014176b3a8d31b0fdcca3&)

![](https://cdn.discordapp.com/attachments/251099589677940737/1202450822076833813/image.png?ex=65cd8098&is=65bb0b98&hm=b980b09c869220bdc3536444419169bac713bb11bcdbbc8274092da4f89fca06&)

Overall this was a nice lab. There were very minor stuck points. But for the most part, it all made sense and I was able to follow easily