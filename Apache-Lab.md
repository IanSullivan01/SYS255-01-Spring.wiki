# Apache Lab
**Learning about how to setup Apache server**

**This lab took a little longer than expected. But I did learn a lot and everything was done well.**

* First I changed the network to my own and then I went into nmtui to change the network configs to my own, as well as changing the hostname of the computer to web01-ian
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/46f00216-f068-42f0-b7ec-77037307877d)

* I then added an admin account named ian

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/01ba4fc7-2e1b-48c4-bec3-b4818eea349a)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/4e2de0a9-bc95-4a16-b40b-0aa8a2e8cac7)


* After much trial and error, I was able to give internet to web01-ian

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/f45ad2cb-8317-4554-afa9-99dada58e3bc)

* Then I changed permit root login to "no"

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/62260962-0a7a-420a-a0ce-90192171e8ff)


* I then restarted ssh and began ssh'ing over to web01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d50adb4a-d7c2-4b10-b484-eb6333e5d5d1)


* After putty-ing to web01 from ad01, I added httpd, HTTP, and https

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/8660bb92-1c30-4363-b1b4-50edf2c3c42e)


* I was able to view the apache server from wks by typing in the hostname of web01-ian and I changed the website around

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/2a5fccc8-1866-4c66-bab1-30370b4c0515)


* I then installed PHP

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/fa9a5fd8-b106-414a-bfd3-b810ee0e654f)


* I wrote a script in PHP to prove it was working.

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/9a184405-6edd-4599-977d-d0efb6f43e5a)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/5d518ee7-e242-4abc-91ab-182e96c493e6)


* I then installed realmd

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d08108f5-221f-4d7d-8298-3c3368585e64)


* I then joined the realm

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7ef913ef-5bcb-41d6-a856-0724d2bb660c)


* Next I ssh'd over to web01's AD Domain Named user and showed it was a success

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/58da2aff-7f7a-485d-859a-4909ff6d15ed)


* This shows that the operation was successful to join the AD users and computers

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/89fbf3ff-6127-48eb-90d8-997a677834b6)
