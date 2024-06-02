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



## (7) INPUT VALIDATION ISSUES (Part-1)

--- Find the 3rd User

### ANDROID STUDIO
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-7

- WRITE SOME DETAIL TO BE SEARCHED 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/738d044c-148e-4f2b-87b7-453665baccdd)

> THEN CLICK ON SEARCH

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c10d7c24-2f83-43cc-8f28-8f5550b70e2f)

> CHECK SOME VALUE - NOT FOUND

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/16e6061d-f481-400e-aa38-8a32d81e3c31)

> CHECK : `john` - **FOUND** ------> Toast Appears with **CREDENTIALS**

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6ce2fa16-2a1d-4000-aadb-135c13960b02)

> CHECK : `admin` - **FOUND** ------> Toast Appears with **CREDENTIALS**

#### SAMPLE SQL INJECTION ATTACK

```
username : admin'--
SELECT * FROM members WHERE username='admin'--'AND password='password';
```

> `--` ----> Anything coming after this is IGNORED (like it doesn't even exist)
> 
> `'AND password='password'` ----> IGNORED

#### ACCESSING ALL THE ROWS IN THE DATABASE WITH A SINGLE COMMAND

- COMMAND : `1' OR 1=1--`

  > --- Malicious Input
  >
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/deb0c086-de46-4063-b134-ce135bc216c0)
  > 
  > --- With this Input, we can access all the details in that database (every rows)
  >
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bdc44c2d-84f6-4647-9e20-a554e00866b1)
  >
  > --- If there is no `--`, then the Toast doesn't appear as the code doesn't get executed.

### JADX-GUI

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1ee9962b-7360-4f9f-bf0f-c78fc4c911ae)

### COMMAND

- Commands to be Followed on Terminal

  - `adb shell`

    > Check whether you have the Root Privilege 

  - `cd /data/data/jakhar.aseem.diva/databases/`

  - `ls`

    > Should Contain **sqli**

  - `sqlite3 sqli`

  - sqlite > `.tables`

  - sqlite > `select * from sqliuser where user='admin';`

    > Prints the Admin user Credentials

  - sqlite > `select * from sqliuser;`

    > Prints all users Credentials

  - sqlite > `select * from sqliuser where user='1' or 1=1;`

    > Prints all user Credentials as `1=1` is True and using `or` anyone can get executed

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f4a04358-464d-4f58-be85-d1023e6a9742)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9ef9d6b7-a8dd-418b-88f0-02e3193bdcf4)
    >
    > All the Credentials are listed from the database




## (8) INPUT VALIDATION ISSUES (Part-2)

--- Entering URL to View

### ANDROID STUDIO
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-8

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c870ad81-bc33-46d3-9f77-4ab91387a46b)

- ENTER SOME URL

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/06912e19-46fc-41a3-bf11-59ef798d2cd0)

> --- Search for `https://www.google.com`
>
> --- A WebView Page opens up at the Bottom Page Section

### COMMANDS

- Commands to be Followed on Terminal

  - `cd /data/data/jakhar.aseem.diva/`

  - `ls -l`

    > Should Contain File : `uinfo1255124471tmp`

  - `pwd`

    > Copy the PATH - `/data/data/jakhar.aseem.diva`

  - `file:///data/data/jakhar.aseem.diva/uinfo1255124471tmp`

    > Search this in the EditText and Click View
    >
    > Data appears which is present in the Local Storage Device 
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0f4f0167-c0c4-4da0-9514-5a3a49d579f3)

  - `file:///data/data/jakhar.aseem.diva/shared_prefs/jakhar.aseem.diva_preferences.xml`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/58bf663b-cdc5-481b-ac7b-8f299ff27b71)
    >
    > --- Document will be Displayed (Style was not available so it displays the code)


***

















































































