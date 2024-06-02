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


## (13) INPUT VALIDATION ISSUES (Part-3)

Crash the Application and find the root cause of it.
 
- START EMULATOR

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/edb8986d-3550-4307-a081-2f770f5418b1)

> CLICK ON BUTTON-13

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/aaa39618-117c-4750-ae69-b93e9e5d1834)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3c356238-6c01-47ba-8978-4481189a12ae)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/83731b3f-fbd4-45f3-9de1-ec6c791f1d5e)

> `push` Method ----> Initiates the Launch Sequence (Native Function())
>
> `editText.getText().toString()` ----> Launches

> **(1)** Defines Sizes
>
> **(2)** Declaring Array
>
> **(3)** `strcpy(code, pcode)` ----> Contents will be copies to Code1
>
> **(4)** Storing Declaration (Stack) (OverWrite) ----> Causing `Buffer Overflow`

### BUFFER OVERFLOW

- COMMAND : `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB`

  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c26febd5-b5e5-446e-a516-21da3da5feca)
  >
  > Type this Value and click on the **PUSH** button
  >
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c26febd5-b5e5-446e-a516-21da3da5feca)
  >
  > CRASHED

- COMMAND : `adb logcat`

  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/8838eaa4-23db-405b-a01a-b8a5e06ce1fc)
  >
  > Logcat Shows that `Buffer Overflow` has occurred and the contents getting `OverWritten`


***


# ANDROID KEYSTORE

- KEYSTORE

  - Allows to Store Cryptographic Keys in a Container.

  - Makes it more difficult to extract from device.

  - After Storing, the Keys can be used for Cryptographic Operations

  - **KeyMaterials** are NON Exportable

  - Keys cannot be accessed even if we have root access (Key Extraction cannot be done)

  - Keys are stored in Trusted Execution Environment

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4f7baaa2-d1d4-44fc-b155-f4b900d9d0c3)

> `REE` ----> RICH EXECUTION ENVIRONMET
>
> `TEE` ----> TRUSTED EXECUTION ENVIRONMET
>
> Keys are stored in Trusted Environment, Application can access them only during the Run-Time.
>
> Even if we have Root Access, they cannot be accessed.

> Keystore System ----> Protects Key Materials from Unauthorized Accesses
>
> Prevents Extraction of Key Material --- mitigation
>
> Specify Authorized uses of the keys and then enforce these restrictions outside of the apps process
>
> Key Materials never enter the Application Process
>
> Behind Operation ----> Plain Text, Cipher Text, Messages ----> Shared and Verified
>
> If Compromised, Then Attacker can use the Key but cannot extract them.


***
 






































