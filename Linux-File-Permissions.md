* Linux File Permissions Lab
** Learning about Linux file permissions and how they interact with one another**

* First I added the user

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/81ed4817-9b30-4573-a2a1-97422d250a26)

* I then added a password for bob and created fred and alice
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/a31dd455-278a-4061-8223-84c97c2d1d8b)

* I realized I also had to create charlie
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/c72ff790-0e8c-4706-9d6e-452e61fec644)

* I then created accounting and added bob + alice
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7adf2c8b-b4bd-4b93-90ff-3309d3e9e632)

* I created accounting

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d2dba2da-1ef2-43eb-a48e-4924219766c7)

* I swapped over to alice, created a file, and viewed it with cat
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/c9d9c89c-22b9-4c04-a943-567cf9a89630)

* Charlie can read the file but we don't want him to
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/ee8ad7e8-272d-4c7b-a977-a1243c6c7131)

* But he does not have permission to write 
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/d49027fc-8630-4a20-910a-05fe2cb7a944)

* Here I changed the group of accounting directory to accounting
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/e80c4148-68e3-4206-94a2-546c3933a57c)

* Alice although is in the group of accounting, cannot write to accounting because it is not writable
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/8dbbf2cd-3ae5-4312-8702-52b4f0193c65)

* Now we made it so accounting group members are able to write to accounting
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/1442729a-51d4-43c2-bda6-ac404bbb6d5a)

* Now it worked
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/60507e6a-d8ba-4036-bd51-210dddf6c05c)

* Charlie can see whats in accounting. He shouldn't. Lets change that
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/26d4c46f-119d-4187-a63b-43e3ddaef921)

* Even though its owned by accounting, everyone else (the last 3 letters) can read and execute
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/f7a362a1-810e-4bbb-b065-f9ec12acc8df)

* Now it is edited where no one can read or execute to the accounting directory
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/80b1ae88-2289-4f20-9260-c8780787f73f)

* So now charlie doesn't have access
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/47f95c77-e52e-49f5-a2a3-409d8f25e420)

* Here you can see what groups you are in
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/eb7a360e-8ade-4bf5-b8ac-d8fa442f5c7a)

* Bob can write a file

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/b208f59c-5c64-484f-8422-2941a92b5a1c)

* Bob doesn't have writing priv
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/eb8c11b7-6ce3-4357-b55b-5666d185cfdf)

* To give bob access to change alice's file, change the alice group to accounting
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/a077a4a7-43a5-4c6b-9f6a-2317cd047780)

* Group has been changed to accounting for alicefile.txt
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/7cc34408-d96e-466a-b9a0-dc84b115ff37)

* Alice was able to clear the "everyone can read" flag from her file and her's only because shes owner. "o = other, - = remove, + = add, * = all files in directory"
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/650f835e-f008-4513-93ae-cafa0bedeed5)

* Bob can write to the file
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/2bc0381f-94d9-468e-88c6-33c7d28317b5)

* This clears the read/write from the group
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/6dd6afdb-710d-478a-8f3b-d5977588ce4a)

* 777 = read write execute

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/c3cc5a19-eaf1-4d1e-b7c6-7699e37a30cc)

* We removed read write from group because read = 4 write = 2. 2+4 = 6. dash is 0. that's what 600 is
![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/eab80ccc-a868-4e1c-980e-82508e6b2580)

* This is how this is displayed

![image](https://github.com/IanSullivan01/SYS255-01-Spring/assets/97916039/783a119f-2250-457d-a655-e5e19c57fa5b)

