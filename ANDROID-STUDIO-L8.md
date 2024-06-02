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


## (9) ACCESS CONTROL ISSUES (Part-1)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-9

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/547cafe0-230e-478f-9bab-daad79157574)

> CLICK : `VIEW API CREDENTIALS`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/782af73a-3394-49a4-bab6-2c1bcbbb0e9c)

> CREDENTIALS ARE DISPLAYED

#### ACCESSING FROM OUTSIDE

- WE HAVE TO ACCESS THE API CREDENTIALS FROM OUTSIDE THE EMULATOR (TERMINAL)

### COMMANDS

- Commands to be Followed on Terminal
 
  - `cd sep15/test/`

    > DECOMPILE the `diva-beta.apk` file and store it in the `test` folder within the `sep15` folder
    >
    > - DECOMPILING PROCESS
    >
    >   - `apktool d diva-beta.apk -o test`
    > 
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/78d4c09b-0b6f-490d-a16e-bf5617fab541)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d4e0d3b9-f185-4628-bdd4-d55bcea47b45)


  - `adb shell`

  - `am start -a jakhar.aseem.diva.action.VIEW_CREDS`

    > `am` ----> Activity Manager
    >
    > `-a` ----> Action Component
    >
    > `jakhar.aseem.diva.action.VIEW_CREDS` ----> Action Component that has to be started
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8c28015a-9023-4cf3-a899-759d22e5416d)
    > 
    > --- When its Entered, the Intent is STARTED and the Page in Android Studio Automatically OPENS and Displays the API CREDENTIALS
    >
    > --- This happens without interacting with the Emulator
    >
    > --- By default, the access is given to every user, application, anyone accessing the terminal




## (10) ACCESS CONTROL ISSUES (Part-2)
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-10

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1dc043d0-dfdf-4863-bbdb-0dc2ebbe1c5b)

> The Page appears with 2 Radio Buttons

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2e9d3639-2959-494c-8688-0f3fe483d95a)

> --- Opens the Activity based on the Users Input provided (which Radio Button is clicked by the user)
>
> --- If Clicked : `Register` ----> Asks PIN
>
> --- If Clicked : `Already Registered` ----> Displays the API Credentials

### COMMANDS

#### ACCESSING WITHOUT `PIN CODE` (REGISTER RADIO BUTTON)

- Commands to be Followed on Terminal

  - `am start -a jakhar.aseem.diva.action.VIEW_CREDS2`

    > Opens the same page as when the View Button is clicked when user selected the Register Radio Button
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/de3527fd-259b-4d72-a927-7599b75b90a3)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/cbe5b0b1-3c7d-48ad-9b19-dbda0ad84e86)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/696a5bbd-9d82-4215-bef2-d24a6e35aef7)
    > 
    > To get the Value to Check the Credentials without the PIN
    >
    > Open the Strings.xml file
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/81732706-1d9b-4eb1-b354-3d194ac29985)
    >
    > Copy : `check_pin`

  - `am start -a jakhar.aseem.diva.action.VIEW_CREDS2 --ez check_pin false`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8d443bb4-7273-494a-94e2-5633382d7bf5)
    >
    > `false` ----> Registration Button to not be checked, the value of Registration button is created as False
    > 
    > The Intent gets started.
    >
    > The API CREDENTIALS page OPENS without Entering the PIN Code (Without Interacting with the Emulator, it directly OPENS)




## (11) ACCESS CONTROL ISSUES (Part-3)

### ANDROID STUDIO

- Access the notes from outside applications without knowing the PIN
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5c0e867a-e7bc-42d5-9c31-21f812d708dd)

> CLICK ON BUTTON-11

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5a14c29c-574a-4b7c-ac34-12add35a413e)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e1bccf20-ec92-4c69-8e78-58b82a895b71)

> CREATING A PIN --- Toast Appears Successfully Created

> After Creating a PIN, another button Appears

- Click on : `Go to Private Notes`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/31d1f9a2-0f30-4f73-9f84-8df13049a4dc)

- Enter the PIN

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d8a67e99-039f-4e32-a7bc-aa9fe8516115)

> Enter PIN and Click View, another page opens containing the Notes

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/76b5c603-9fc2-456d-a202-5065d14d6efb)

> - Source Code 
>
>  - `acccessNotes` Method ----> Grabs PIN ----> Checks (Matching or Not Matching)
>
>  - PIN is Stored in the Database, it checks the received PIN with the Database and sets action accordingly
>
>  - Providing `ListView` ----> Populated from `Adapter` ----> Adapter is Set to `CursorAdapter` ----> Method : `getContentResolver().query()`
>
> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f21656c8-0b65-40ef-b010-5d52940bdc1c)
>
>  - `AndroidManifest` file ----> Contains `<provider>` Component ----> Exported:`TRUE` ----> Default is TRUE/FALSE, but can be modified
>
>  - `TRUE` ----> we can access the notes (Notes Provider)

### COMMANDS

- Commands (`ROOT USER`) to be Followed on Terminal

  - `adb shell`

  - `cd /data/data/jakhar.aseem.diva/databases/`

  - `ls`

  - `sqlite3 divanotes.db`

  - sqlite > `.tables`

  - sqlite > `select * from notes;`

    > Displays all the Notes in List Format (For ROOT User)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3aa53f9c-7608-4368-8a8f-7b6fc1e9f657)
    >
    > Displays the Data present in the Database

- Commands for a `NON-ROOT USER`

  - `adb shell`

  - `content query --uri content://jakhar.aseem.diva.provider.notesprovider/notes`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/11a7990a-3a41-4d92-bf0d-d9d43a76a582)
    > 
    > Displays the Rows of the Databases that contain the Notes
    >
    > Anyone from outside can access the notes by not having any root privileges.





## (12) HARDCODING ISSUES (Part-2)

### ANDROID STUDIO

- Find the Vendor Key
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/784ed135-64a6-49a6-9d38-2b73e689a9d4)

> CLICK ON BUTTON-12

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ea9239e3-5db2-45ed-9901-6ad475b00062)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/946a4520-7b28-4ae1-9900-8b26e2ff108e)

> Declaring Object : `djni`
>
> Location : `/sep15/test/lib/x86/` ----> Contains a Shared Object (`libdivajni.so`) ----> Open it in Terminal

### COMMANDS

- Commands to be Followed on Terminal

  - `strings libdivajni.so`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6564c08c-6a08-4874-8806-4bed074b0dec)
    >
    > Contains the String of compiled objects

  - `objdump -D libdivajni.so`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c7f6f381-ffb7-401e-ba6d-c3b76c986f1b)
    >
    > Displays Assembly level instructions (Can contain Sections)

  - `objdump -s -j .rodata libdivajni.so`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0dae2f31-ec87-4cc7-98b4-f65b5ee537f0)
    >
    > `-s` ----> Particular Content
    >
    > `-j` ----> Particular Section
    >
    > `.rodata` ----> Section in the compiled object

  - `strings libdivajni.so`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6564c08c-6a08-4874-8806-4bed074b0dec)
    >
    > Now **COMPARE** the data listed in above to commands and find the Matching one.
    > 
    > Match Found : `olsdfgadi;lh`

- Now, go to Application Emulator and Enter this Matching Vendor Key : `olsdfgadi;lh`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/440e5a07-595e-47e6-9766-dd71c4a1a5ae)

> ACCESS GRANTED


***



















































