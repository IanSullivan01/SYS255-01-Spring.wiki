* Securing SSH Assignment
** Figuring out how to disable SSH root user access to dhcp01**

* First I ssh'd over to dhcp01

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/2fcfa58d-52e3-4dcb-9ca9-c1d6810d4991)

* Then I opened a nano prompt to edit /etc/ssh/sshd_config file 
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/262dc83d-1950-4f36-bd00-802e62fa0abf)

* I then changed PermitRootLogin to "no" instead of yes

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/bc6aef0e-64d9-43ab-85a9-7f536862711d)

* I then restarted sshd service to make sure the changes went through

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/947e569f-e018-472d-9386-1c8521d13550)

* It then denied my root ssh request
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/e56acae9-e1d0-4a05-a762-ef09ca71e467)

