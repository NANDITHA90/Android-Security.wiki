# CRYLOGGER PROCESS

- ABOUT
 
  - Emulators that are `Compiled` manually (Not Downloaded in Android Studio) have a different or new Advantage of `Logging` Feature

  - This Logging feature is mainly used for Cryptographic Functions that are installed in the Emulator
  
  - This Logging will happen when the Process is running and will log them in the Background and they are generated in the SandBox region inside the cache folder (Log file)

  - When the program is running and if any of the Cryptographic functions are being used by the Application, the LOGs will be generated

  - Logging happens in the Emulator because it's been modified in such a way that the logging occurs

  > Now, LOGs are generated

**Now the Generated LOGS will be used to detect the Misuses in the Android Device**

- PROCESS

  - The **LOGS** are passed to the `PARSER` 
  - The Parser passes the LOGs to the `RULES`
  - Number of Rules depend on each project, few can have less rules and others can have many
  - Present Considering 26 Rules available for the Current Project
  - So these LOGs are passed through the 26 Rules 
  - Each Rule Produces a Report 
  - Report mentions whether the Thing is **Respected** (if they match) / **Violated** (if they don't match)
  
    > `LOGS` - Previously Generated LOGs Document
    >
    > `PARSER` - Analyzes the Logs Generated and creates a Structure
    >
    > `RULES` - Verify the LOGs in every Rule and Generates a Report
    >
    > `REPORT` - Gives Final Result : **Respected** (if they match) / **Violated** (if they don't match)

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/fd91d544-8048-4da5-af70-f95ca9b939e6)
    >
    > `LOGS` ----> `PARSER` ----> `RULES` ----> `REPORT`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6a4a419a-d9fd-4bde-82ea-682fd638e0a2)

> This is the location where the changes made are saved (This is the Location)

- The whole Android Emulator will be cloned.

- Changes / Modifications will be done by adding Scripts / Codes based on the Source Code, but the code won't be changed.

- AOSP XRef ---- Has Source Code of Android here online without downloading the Source, directly available of all versions of android

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/fc8840c1-13a2-47a3-9c6e-2fabd3a81c25)

Trying Project --- Android 9 --- Click on it --- Get Repository --- Contains Framework & Libcore Folders

  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/63e8a881-417e-4052-8df2-43077e3654d9)
  
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a1814101-bcb9-4188-bd14-d681919f8508)

  > --- Contains the Crypto Specific Functions (LIBCORE)
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/95225e7d-2f7a-4f87-90bc-751030277a51) 

### COMMANDS

- Commands to be Followed in the Terminal

    - `emulator -avd emulator_name -writable-system -nocache -no-snapshot`
    - `adb shell`
    - `su`
    - `cd /data/data/`
 
      > LOGs will be in this SandBoxing area which lists out all the available packages
      > Every details and Logs will be stored within these packages and will be logged during Run-Time of the Applications

    - `ls`
    - `find . -iname "*.cryptolog"`
 
      > `.` - Specifies the Starting Directory for Search
      >
      > `-iname` - For Particular name
      >
      > `"*.cryptolog"` - Mentions the application names with **.cryptolog** (-/-/cache/application.cryptolog)
      >
      > `cat com.twitter.android.lite/cache/application.cryptolog` - To generate the message digest, keystore, Random, Secure Random and all other related LOGs of all the Applications present in the Emulator.


- Now we got our logs File and we will fetch these from the Cryptolog and give them to the parser who will be giving this to rules available

### PARSER

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/60829ad3-2978-436c-82f7-670a792a9076)

- COMMANDS

  - `cd amfor-avd/crylogger/scripts/`
  - `gedit check.py`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/640fec08-ab46-4e0f-b846-f5d0703eedf6)

- Every Rule has its own Definition and checking

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bbdc3b48-d67f-41ca-baf2-b50b985e5385)

> Rule one checks for `insecure_hash_functions`
>
> The Code checks and Compares if there's any mismatch or any other than the mentioned are available or Not
>
> If anything else found other than the Mentioned, Reports as `VIOLATED`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e114032b-7950-4fe2-a95b-c9c84de390c9)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/cc6ba1cf-245a-4af5-80f9-1564da0f4d13)

> In the MAIN(), all the rules are called.


***
 











































































