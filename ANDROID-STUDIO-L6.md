# OWASP VULNERABILITIES

### TOP 10 MOBILE RISKS

- VULNERABILITIES

  - Improper Platform Usage

  - Insecure Data Storage
 
  - Insecure Communication

  - Insecure Authentication

  - Insufficient Cryptography 

  - Insecure Authorization

  - Client Code Quality

  - Code Tampering

  - Reverse Engineering

  - Extraneous Functionality

## INSTALLATION

### DIVA ANDROID APK

- Process

  - **Visit** : [diva-android](https://github.com/payatu/diva-android)

  - Get the `diva-beta.apk` file 

  - Save it in `sep15` Folder

### EMULATOR

Open `Android Studio` ----> Install the `APK` ----> `RUN`

By Linux, Command : `adb install diva-beta.apk`



## (1) INSECURE LOGGING

Even the Sensitive Information's are Logged

### ANDROID STUDIO

- OPEN APPLICATION EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2289706f-c2bd-43f9-9d29-eb82c94ab878)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/278063e4-b6c4-4ffc-87f7-b03bf6abe537)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-1

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6215867e-2fd6-4184-8c45-2c7fd95e9f93)

- WRITE SOME RANDOM NUMBER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1894b3cd-fdb6-484b-9e13-1f2032620892)

> CLICK CHECK OUT

- TOAST APPEARS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a1cca0c1-6db2-4742-9c33-ee397ddaf9c8)

> An Error Occurred, please try again later.

### COMMANDS

- Commands to be Followed on Terminal

  - `cd sep15`

    > --- All the related files are stored in this folder - **diva-beta.apk**

  - `adb logcat`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2a9d2c8d-ee61-441f-973f-cfd2ab9d04a2)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/07220ca9-0bf5-4750-a4c3-41ae30e0c84b)
    >
    > --- Logs are generated of all the Applications including system, users and everything
    >
    > --- Can be Warning Logs, Error Logs, etc. Anything Performed by the Application will be Logged 

  - `adb logcat -s diva-log`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/237fdcfa-a339-4784-8237-1aa6a63fa0c8)
    >
    > --- To Find a Particular Value Logs - **diva-log**
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1e015ea7-a200-4a86-ba36-f2cb99605080)
    >
    > Trying Another Value

### JADX-GUI

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8619eb41-4cba-48e6-83e8-a28231e47e3c)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8a857e0f-10d0-4bbd-9b55-f59a65fb5a6b)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5489b4bc-1c3a-4294-a35c-44157c6e6ec8)



## (2) HARDCODING ISSUES (Part-1)

Developer must have Hardcoded the Vendor Key somewhere in the Code.

### ANDROID STUDIO

- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-2

- TYPE SOME MESSAGE

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/46cd902e-8bec-4c74-bf16-4a8a220ec09d)

> CLICK `OK`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/74c3d8f9-f0ca-4604-a4f8-34a43406bc40)

> TOAST APPEARS (Access Denied)

### JADX-GUI

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c80df293-dca0-4086-bed5-1ec3f3d14509)

> COPY : `vendorsecretkey`

#### NOW ENTER THE VALUE IN EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/732e6b83-43f0-4155-b797-0c5e3cee261d)

> ACCESS GRANTED



## (3) INSECURE DATA STORAGE (Part-1)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-3

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/587028ca-8599-45bc-80c2-f196b58a61a8)

- WRITE SOME DATA 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/aec3cd23-8273-433f-bceb-eb735fae9b88)

> SAVE IT

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7a9fc8ff-d3be-45e8-9613-3b0f3514795c)

> 3rd PARTY CREDENTIALS SAVED SUCCESSFULLY

### COMMANDS

- Commands to be Followed on Terminal

  - `cd sep15`

    > --- All the related files are stored in this folder - **diva-beta.apk**

  - `adb shell`

  - `cd data/data/`

  - `cd jakhar.aseem.diva`

  - `la -l`

  - `cd shared_prefs/` 

    > Checking **shared_prefs** folder first

  - `ls`

  - `cat jakhar.aseem.diva_preferences.xml`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/188cf077-c3ff-4039-bbb7-e45f5d9c1652)
    >
    > --- The Credentials are Saved in this Folder.
    >
    > --- The Credentials Username and Password is Stored without any Encryption



## (4) INSECURE DATA STORAGE (Part-2)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-4

- WRITE SOME CREDENTIALS 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f4e02700-833b-4e2b-b980-37153d19b13c)

> SAVE THEM

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5e3ef512-f8ac-42a2-bed4-d09a8e7768a1)

### COMMANDS

- Commands to be Followed on Terminal

  - `cd ..`

    > Come out of the **shared_prefs** folder

  - `cd databases/`

    > Enter into `databases` folder

  - `ls`

    > List out the available folders

  - `cat ids2`

    > Look what's into the **ids2** file

  - `sqlite3 ids2`

    > As its a database, open it in **sqlite3**

  - sqlite > `.tables`

    > Mentions the available tables

  - sqlite > `select * from myuser;`

    > Printing the data available in the **myuser** table

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c427d4e3-64ea-478b-ae65-801a20e213d1)
    >
    > Data is printed and not in encrypted format

### JADX-GUI

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8148be8e-14bf-41b8-957a-c8265154a7d3)

> WE CAN OBSERVE THAT THE DATA IS GETTING STORED IN `IDS2`




## (5) INSECURE DATA STORAGE (Part-3)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-5

- WRITE SOME CREDENTIALS 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4686987a-e2b6-49ba-85d0-1047ec57ac20)

> SAVE THEM

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c21b7859-fa43-4ed4-8be9-c6483330f953)

> SAVED

--- The Data is **NOT PRESENT** in both **Databases** and **Shared Preferences** Folder

### JADX-GUI

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/815f2433-f334-4884-b79a-15f4bea95623)

> FROM THE CODE WE CAN OBSERVE THAT THE CREDENTIALS ARE BEING SAVED INTO A `FILE` INSTEAD BEING SAVED IN DATABASES OR SHARED PREFERENCES

### COMMANDS

- Commands to be Followed on Terminal

  - `cd ..`

    > Come out of the **databases** folder

  - `ls`

    > List files Available

  - `cat uinfo1255124471tmp`

    > Check **uinfo1255124471tmp** as from **JADX-GUI** its being stored in `uinfo`
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f02206a2-4613-4867-b93e-896091b3f3e6)
    > 
    > Stored in this File




## (6) INSECURE DATA STORAGE (Part-4)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-6

- WRITE SOME CREDENTIALS 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a2cc93b9-0e45-46c9-8a19-d54c07dcb65c)

> SAVE THEM

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b2eb9f85-b6c5-4142-8c36-98323f9a8cc1)

> SAVED

> --- Actually Error Occurs as the Code just calls the Location (files > /androidSDK/sdcard/)
>
> --- External Storage Directory -------> But Actually refers to the Internal Directory
>
> --- NO PERMISSIONS are given to write to any internal storage (For this Version)


***





















































