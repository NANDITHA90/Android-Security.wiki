# DYNAMIC ANALYSIS

- About

  - **Run-time** analysis process (APK should be Running)

  - `Program` ----> `Process` ----> `Analyze` ----> Must be done during the Run-time

## CRYLOGGER

- About

  - **Detects** Cryptographic **Misuses** in Android
  - During Run-time, the tool focuses on **Cryptographic Libraries**
  - Specific for **Cryptographic Functions**

### MONKEY 

- About 
 
  - To **RUN** the APK
  - Crylogger uses this tool for **Running**
  - Runs on **Emulator / Device** and generates Pseudo-random streams of the user's **events** (Click / Touch / Gesture / System-level)

- Eg: 

  - `adb shell monkey -p com.android.example -v 500`

    > `shell` - To be used within the Android Emulator
    >
    > `monkey` - From the Android Emulator, we are reaching the Monkey binary
    > 
    > `com.android.example` - Passing the Application package which ever we want to run
    >
    > `-v` - Verbosity Level (`0`-Default with less details, `1`-More details with better results than 0, `2`-Set-up level information...)

- To Make this Work

  - Crylogger runs the Android App on Official Android Emulator.
  - Have to `COMPILE` our own Android System Emulator.
  - The Emulators own Cryptographic Functions, Methods etc.
  - After Compiling Android Emulator OS, it goes for `TESTING`
  - Compiling the Custom Android Emulator, Grabbing some LOGs that are generated when the Cryptographic functions are called in any of the Crypto API.
  - `Application` ----> Calls a `Function` ----> `LOGs` are Generated
  - Using these generated LOGs, they are analyzed to find the Cryptographic Misuses.

- LINEAGEOS 
  
  - Android Emulator which was cloned from another Emulator and Modified some changes 
  - Performed some changes to the Android OS and Renamed it
  - Cloned the Android OS Source Code and made some changes to the UI or the Functionality Levels (Security Changes)
  - `Original OS` ----> `LineageOS (Modified)` / `Grabbing the Source Code` (Frameworks & Libcore) --------> Modifying them 

    > `libcore` - Most of the Cryptographic functions are stored in this (Java files)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/449ed672-382d-4c34-bd3e-b3c8c31a06bd)

**CRYLOGGER** 

- Writing up an extra bit of code to make the Logging Possible.
- Adding up few lines of code into the original code by not changing the original one.
- We can write for a Particular Part for which we need the LOGs

  - Eg:
  
    - To LOG the input which the user is providing like username, password etc., for this we have to specify the function name.
    - These logs are generated only when the program or the process is Running, it displays all the Cryptographic LOGs like Keys, Message Digest, Secret Message, Secret Key etc.

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ac54dc3a-7f5c-47f4-9b2b-00fac7a295f0)

  > This code belongs to AOSP - Cryptographic Function
  >
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7bb5f3cb-6462-4ecf-a3f4-4fb429e475eb) 
  >
  > `password` - This particular Input is being LOGGED

  > This code is the Additional code written by the user to LOG the Cryptographic function to LOG the Password
  >
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/51e63ac9-7b56-4342-913e-d720f5066678) 
  >
  > `PBEKeySpec` - This Particular Function Name is Called

  > These are few Cryptographic Functions
  > 
  > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d3d5ec0d-fafe-41e7-96ee-b5af5d9cf0ac)

Where it can be found :

`Android Studio` (File Location) -----> `Sdk` -----> `System-Images` -----> `1`. `android-28` -----> Google_apis (Emulators from Google) -----> `x86 & x86_64` -----> `2`. `android-30` -----> `android-11` / google_apis / google_apis_playstore / `LineageOS`

  > - `android-11` 
  >
  >   - Compiled Emulator
  >   - Has the Logging Functionality 
  >   - x86
  >   - Data & Sdk will be available (From which we can create our own Emulator)

  > - `google_apis / google_apis_playstore`
  >
  >   - Downloaded from Android Studio itself (Not Compiled by the User)
  >   - Doesn't have the Logging Functionality

  > - `LineageOS`
  > 
  >   - Compiled Emulator
  >   - Has the Logging Functionality 
  >   - x86
  >   - Cloned version of another Emulator and Renamed it.

### COMMANDS

- Commands to be Followed in the Terminal

  - Terminal - 1

    - `cd oct21`
      
      > `emulator -list-avds`
      >
      > `emulator -avd emulator_name`
 
    - `adb devices`
    - `adb reboot`

  - Terminal - 2
  
    > `emulator -avd emulator_name -writable-system -nocache -no-snapshot`

    - `adb shell`
    - `su`
    - `cd /data/data/`
 
      > LOGs will be in this SandBoxing area which lists out all the available packages

    - `ls`
    - `find . -iname "*.cryptolog"`
 
      > `.` - Specifies the Starting Directory for Search
      >
      > `-iname` - For Particular name
      >
      > `"*.cryptolog"` - Mentions the application names with **.cryptolog** (-/-/cache/application.cryptolog)
      >
      > `cat com.twitter.android.lite/cache/application.cryptolog` - To generate the message digest, keystore, Random, Secure Random and all other related LOGs of all the Applications present in the Emulator.

> So these LOGs detects the Misuses within the Android Device.


***

























































 