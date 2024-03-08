# Lab Server Core & Remote Administrator Tools
**Setting up a Windows 2019 Server Core machine to act as a file server.  Using the command line to perform usual local tasks**

* First, I looked at the new vms that are on my account, I added fs01 to my network and I started the VM
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/0c608d5e-e7b8-4171-a668-5b812d350312)

* After opening the VM, I started by setting a password and then beginning to change around the network configurations using "sconfig"
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/e3122a06-8b84-4978-b9a4-01007a60f0ce)

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d4e23496-b2e9-40a1-98e4-a2422c9f6021)

* I then joined my domain. I had a little issue with not stating the right admin account at first.
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/15207d76-ee8c-4ba3-a7c5-e3a2ce05ad25)

* I signed into my adm account

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/16b27fb6-7990-4ead-b089-1b410c505131)

* While submitting for a deliverable, I figured out that the command "runas" makes any program run as a different user. So I was able to make sconfig run as the admin account while logged into ian.

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/edd26711-7786-48ae-bcce-c0b8cd7fc5d5)

* On AD01, I had to install file server resource manager tools.
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/575d2d93-8722-40cb-b7e6-63ff271f3061)

* Next I added FS01 to the server list on AD01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d3d1fb0d-cb83-493f-a72e-eadb0564c02b)

* I then added alive to the newly created Sales-Users group

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/712be0f2-d7ff-4ebf-b541-631383ddb34b)


* For FS01, I added the File Server Resource Manager role

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/79a2c9f0-2aef-4adc-b85b-5533550e08e0)


* I ran this netshell command on FS01 to enable RFSRMM 

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7a069d85-b304-4c00-b001-1b7e29e5cb63)


* Now I am adding a SMB quick share to FS01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d652d66b-6046-43a6-98e1-f29b19faa6f1)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/53e1163d-399e-465a-80e1-456ef0bcfd4e)

* Then I removed everyone's access and added Sales-Users access.

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/ea0cb840-f12c-4e2d-ab4b-2cea0d0f582f)


# Creating a group policy mapped to the S:/ drive

* In the group policy management console, I added a new GPO under the groups OU

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/dc99bfe7-845e-4b47-b253-853245e7f619)


* Now I am creating a new mapped drive

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/0b5ff1a2-cfba-4f8a-9c05-e4ca5a79c098)
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/1e03b77b-89fc-4366-a2d0-48992a01d730)


* I then targetted the Sales-Users group

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/24626b7e-a89c-4d84-8f12-a8d8b454be6a)


* Here it is linked to the groups

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/6934d613-bcdd-4825-88fa-ce02d94e89aa)


* Even after I believe I did everything right, there may be issues with the firewall because it is not working.

