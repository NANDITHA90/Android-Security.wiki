# SWITCHING USERS

## PRIVILEGES OF ROOT USER AND GUEST USER

### APPLICATION ID

- `UNIQUE ID` 

   ---> For Installed Apps

   ---> For Particular User

- Every Application has its own Unique App ID, which will be used by OS to verify what all permissions that articular App has.

> - EXAMPLE - 1 : 
>
>   - App-1 ----> Has Permission to Read Contacts
>
>   - OS ----> Registers that App-1 can Access the Contacts (This Particular App ID has this Particular Permission)

- When Users are SWITCHED ------> UID & App ID Changes

> - EXAMPLE - 2 : 
>
>   - User-1 (ID : 1234) ----> Has Given Permission to Access all the Data from that particular app (App-1 ID : 10)
>
>   - User-2 (ID : 5678) ----> Restricts particular App from accessing that Data from that particular app (App-1 ID : 11)
>
> - So, In this case, the OS notes that : 
>
>   - `App-1 ID : 10` ------------> rw (Read Write)
>
>   - `App-1 ID : 11` ------------> r (Read)
>
> ID's Differ for each user even if the Users use same android device just by Switching Accounts

### SWITCHING USERS IN EMULATOR

`OPEN EMULATOR` ----> `SETTINGS` ----> `ADVANCED` ----> `MULTIPLE USERS` ----> `SWITCH USERS`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b3210767-3f5b-4332-93fb-c3333706b211)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8ca151bb-0419-41fb-bc49-9d2521a8542c)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8c5d1468-8553-4300-9020-024bb18b7f02)

### ADMIN OWNER ID

- Command : 

  - `adb shell pm list packages -U`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b19526e9-88a6-42e6-ab19-44cec28bff79)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/246c797c-63b1-4534-b8f1-b0a5cdf2e17d)

> PRINTS ALL THE AVAILABLE PACKAGES (IN-BUILT AND USER CREATED)

- Command : 

  - `adb shell pm list packages -U -3`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d33d6d5e-21c6-48f4-af0e-605421f942ea)

> PRINTS ALL THE AVAILABLE PACKAGES THAT ONLY USER CREATED

--- NOW GO TO MULTIPLE USERS AND SWITCH USER TO GUEST USER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/eaa97116-b7dd-4011-9f01-c29c0ec6e070)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6f5f741c-d4a8-4010-82f2-2d183c8f47dc)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b7259528-4e14-4df3-a4a6-856e3a9b50d0)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3d763914-770f-4c2a-ba30-430cd3078ef0)

> WE CAN OBSERVE THAT THE GUEST HAS HIS OWN APPS, AND DEFAULT IN-BUILT APPS

- Command : 

  - `adb shell pm list users`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5f2cae6b-a87c-4709-a5fc-3725b59b4b07)

> LISTS THE USERS AVAILABLE WITH THEIR ID'S PRINTED

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0df54024-a298-4a6d-ada0-9abd45b89232)

> No Root Privilege

- **GUEST USER IDS**

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2c72c5d1-7ee5-49ed-bebb-b8e733deb5c5)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d4e94fea-ee94-44e1-943b-a9f6b6049be4)

> THESE ID'S DIFFER FROM THAT OF THE OWNER ADMIN

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b7ee6c16-2d83-48c6-a421-7ee1aa9413da)

> GUEST USER DID NOT CREATE ANY APP OF HIS OWN, SO IT'S NOT DISPLAYED AS ITS EMPTY

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/64867f28-ab47-44c5-ac00-2218f8e88503)

> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/77dfd777-87f3-4bef-ab24-add476673cca)


> GO BACK TO ADMIN USER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a08b4e31-2baa-4a69-8ce3-4fd988c137f1)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9368860f-4b23-45e9-8e66-f18f8866b076)

--- INSTALLING THE APP INTO GUEST USER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6912fe69-365b-4ea9-91f8-bf3335c89daa)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e0bcfb85-2230-4e47-b2f9-4beb384a49bf)

> AFTER INSTALLING THE APP, WE CAN SEE THAT THE APP ID IS DIFFERENT FROM THE APP ID OF THE ADMIN

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/93c6150e-8cb8-443e-bb5f-6c2f1b8addbf)

> CHECKING FOR 3 DIFFERENT USERS

### NOTIFICATIONS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7c215d45-871e-44a5-919c-eb35f372f38d)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d05aef64-b004-4484-a049-a8dc66f025ae)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/482479ca-ab88-40a6-8bdd-0f631a1e9151)

> WHEN THE NOTIFICATION BUTTON IS CLICKED, THERE APPEARS A NOTIFICATION WITH SOUND EFFECT

### BROWSING

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8859c358-7fa5-47fc-a8c5-409b1723a4f6)

> WITHIN THE APPLICATION

### SHARED PREFERENCES

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8887432f-4a86-4edd-9534-1b1d5fec6f70)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/643d5377-8e39-4beb-99f0-87138767f295)

> SAVE IT AND THEN YOU CAN READ FROM THE PREFERENCES

### SMS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1cb4b57b-1aae-4a46-b4be-e106f8f266c8)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/58c9d16f-4a3a-40ee-9372-af5496dd4959)

> WHILE CLICKING ON SEND SMS, ITS POPS UP WITH BOX ASKING FOR PERMISSION

### IMPLICIT & EXPLICIT

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4a26771a-dedc-4850-8a69-822ebbb8ff6a)

--- EXPLORE

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/15469b35-0ca2-48ed-a63c-e3db25f18215)

> IMPLICIT

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3e6c3f7c-7193-44f8-9d70-73f936bbdeee)

> EXPLICIT

***































