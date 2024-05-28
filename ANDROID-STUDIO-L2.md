# ADB

### INTRODUCTION

- Android Debug Bridge

  - To Communicate with Devices

  - Also helps in Installation or Debugging of Applications

  - Binary

  - Interacts with Emulators / real devices

> - About
>
>   - Facilitates Device Actions
>
>   - Provides access to a Unix shell that you can use to run a variety of commands on a device
>
>   - It is a client-server program that includes three components :
>
>     - A client, which sends commands. The client runs on your development machine. You can invoke a client from a command-line terminal by issuing an adb command.
>
>     - A daemon (adbd), which runs commands on a device. The daemon runs as a background process on each device. The daemon on the Android device connects with the server on the host PC over USB or TCP, which connects to the client that is used by the end-user over TCP.
>
>     - A server, which manages communication between the client and the daemon. The server runs as a background process on your development machine. The default port number on which the adb server runs is 5037.


## COMMANDS

### LIST OF AVAILABLE COMMANDS

- Command : 

  - `adb`

> Provides a Summary of its usage and lists all the available commands

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/25040966-69a3-4d74-8e86-ca88b94db960)

### LIST CONNECTED DEVICES

- Command : 

   - `adb devices`

> Lists the Available Devices / Attached Devices

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/d2c7f38a-62da-41cf-b571-0cd5ca3b0910)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/88758b2a-5d82-4eb5-83ca-0e6e4e4fa3fe)

> Here `Emulator-5556` is **Connected**

### SHELL WORKING UNDER EMULATOR

- Command : 

   - `adb shell`

> Terminal Starts working under the Emulator (Interactive Shell in the Emulator)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/73971d04-0002-4de0-a61d-3be56e722ec5)

- Command : 

   - `adb -s emulator-5556 shell`

> If there are **Multipe Emulators** Running, We can Specify the Emulator to work with.

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/fcf234a8-8a0d-43af-a7ef-650fd2c2a562)

### ID (WITHIN THE EMULATOR)

- Command : 

   - `id`

> Prints the **UID**, **GID**, **Groups** for Android, Similar to that of Linux

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/f87b7448-8630-4c1e-9393-c6ce20396b14)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/f5010a9a-32f1-4840-8968-f780f86af1ac)

### CHECKING AVAILABLE FOLDERS

- Command : 

   - `ls`

> Prints the Available Folders within the Android Device

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/dbf8d9ba-4b64-4e8a-8657-f1df90e6ec55)

### EXIT FROM SHELL

- Command : 

   - `exit`

> Comes out of the Shell (Android Emulator)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/27a45595-de57-4184-8c00-40d2c771bd07)

### ADDING AND COPYING

- Commands : 

```

adb shell   --------------------------------> # Open Android Emulator Shell (Working with only 1 Emulator now)

  ls   -------------------------------------> # Check the Available Folders
  cd sdcard/   -----------------------------> # Go to the SDCARD Folder
  ls   -------------------------------------> # Check what all are available in the SDCARD Folder

  cd   -------------------------------------> # Come out of the Folder 
  pm   -------------------------------------> # Package Manager (To get Information related to APKs that are installed in the device/emulator/system apps)
  pm list packages   -----------------------> # Lists the Available package names of every apps installed
  pm list packages|grep youtube   ----------> # Package names Corresponding to these particular apps (Ex : Youtube)
  pm list packages -3   --------------------> # Liststhe Packages of those apps that are Installed by the User (Ex : exampleappvn)

  ps -A|grep example   ---------------------> # Prints the ID of Exampleappvn which is running

  pm path com.example.exampleappvn   -------> # Prints Exactly where this particular app is present

  exit   -----------------------------------> # To come out of the Shell

```
![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/53325be6-e640-4e1b-8f54-153980210fda)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/c219f13a-44c1-43cb-bf9f-171e1d0971c6)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/cc6bfe91-acdd-4183-9909-4ea9f5af64bc)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/205d83df-b675-4585-ab3d-257a71be2b8c)

> Copy the File Location which is displayed : `/data/app/~~Hnh2v1ymkEVeg6UB-Py53A==/com.example.exampleappvn-oQSMgTXCFSE3n63dg2p50Q==/base.apk`

### TO `COPY` THE DATA FROM `ANDROID EMULATOR` TO THE `CURRENT WORKING DEVICE`

- Command : 

   - `adb pull /data/app/~~Hnh2v1ymkEVeg6UB-Py53A==/com.example.exampleappvn-oQSMgTXCFSE3n63dg2p50Q==/base.apk .` 

> `pull` command is used to copy the folders or files from the Android Emulator to the Present Working Directory `(.)` 

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/cb717609-6a91-436a-ad7e-f6faf101437b)

> CHECK THE FOLDER WHETHER THE FILE IS COPIED OR NOT

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/45825c86-3fce-462b-97a3-8ed51a4c22b1)

> THE FILE IS COPIED FROM THE ANDROID EMULATOR TO THE DEVICE

### TO `ADD` SOME FILES FROM THE `WORKING DEVICE` TO THE `ANDROID EMULATOR`

- Command to Create a File: 

   - `echo "This is some sample file" > somefile.txt` 

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/68f26ca0-1788-41f8-878b-8c0a03139e0b)

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/beba3166-272b-4ac2-9aa2-aec976eb4522)

> CHECK WHETHER THE CREATED FOLDER IS PRESENT WITHIN THE DIRECTORY

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/598582fc-f2e9-46c8-abdb-0537aba893f0)

> CREATED

- Command : 
 
   - `adb push somefile.txt /sdcard/`

> `push` command is used to add or insert some files or folders into the Android Emulator 
>
> `/sdcard/` is the Destination where the File has to be added to. 

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/ef9f24e8-127f-4131-b8bf-5fc647b2cb5a)

> CHECKING THE FOLDER WITHIN THE ANDROID EMULATOR

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/5b9c1a84-f0de-464e-821c-c4e54b39cc9e)

> GOT CREATED / ADDED

![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/aa748475-2ad8-4afa-b63a-536ff5aa1f1a)

> CONTENT WITHIN THE FILE

> BEFORE - the somefile.txt file was not present in the SDCARD location
>
> ![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/1a34de56-0431-428a-956f-62b9fbdd7357)


***
