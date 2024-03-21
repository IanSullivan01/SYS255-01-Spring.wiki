# DCHP recovery lab
**Learning how to recover DCHP connection to fs01**

* I am going to first attempt to re-create what I did on dhcp02 onto fs01 and host a DHCP server on there.

* First I tried to add the DHCP server feature to fs01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/be2d9977-3959-4c40-a2b5-83f43c5cd834)


* Then I added DHCP server tools to ad01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/455bb6ae-305a-42de-96db-453efb8cf1d8)


* Within this DHCP server tools, I added a reservation for wks01's IP address and mac address.

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/a33cad8b-9481-425f-9eba-62beeef08a98)


* After doing that, all I needed to do was release, renew, and flush DNS for it to connect to the new one

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7472cfb5-5791-4f80-96a6-acaec7e07f2e)


* There ya go

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/685c28da-bbee-4a6e-8fe2-309f50deb69d)


