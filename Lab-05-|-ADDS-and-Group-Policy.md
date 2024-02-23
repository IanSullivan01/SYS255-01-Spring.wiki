# ADDS and Group Policy Lab
** Learning about creating an organizational unit (OU) in our domain**
** Note that this was all done on the midterm exam's VM because my access was shut too early on the old ones.**

* First I opened up ad02 and went to Active Directory Users

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/4ce6141d-af5a-4132-82ab-ff4212128ba9)

* I then created a new OU called SYS255

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/21daf5b8-f9c4-4288-9355-879da349974c)

* Within the new OU I created child OU's

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/f6ee63c5-841f-4a5c-8a4b-c2a40b671098)

* I then created 3 new users in the accounts OU

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d6b08c5d-759a-4196-949e-a436d81d4309)

* Added WKS to the SYS255 Computers OU

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/258a5422-c34b-4993-a55b-8aef66ce3e6e)

* In groups, I added a global scope custom desktop group

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7aac3b67-c04a-4968-887d-bed103a6404d)

* Added Alice and Bob but not charlie

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/815f982a-12f4-4e72-86ae-a5a1abdca821)

* After using Group policy management to create a new group policy and now I'm editing it

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/4c4ee953-c800-4f3f-9ee5-5112a16b7ef0)

* Under security filtering, I added my custom-desktop group, removed authenticated users, and added domain computers group.

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/6dc0f084-e636-49b2-91a0-ce4baa132486)

* For domain computers I removed apply group policy

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/e5c549b8-1dfe-4988-9148-e5d10af9e30d)

* I then found remove recycle bin from desktop and enabled it, deleting the recycling bin

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/ff52786f-9a6f-45fc-9f15-b74241a7be24)

* I created a new GPO called "Disablelastlogin"

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/b954b2b1-d9e6-4c40-a7e2-3dca40bd28c4)

* I then set dont display last signed in property to enabled

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/793b75de-d06c-4d6d-9856-90d771242050)

** For what I will do as a plan for the midterm, although I have already done it, here was my plan**

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/c107f957-c2f8-4731-90b1-df88389d046c)

