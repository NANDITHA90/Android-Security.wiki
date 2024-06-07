# BURPSUITE

## CAPTURING TRAFFIC

### DOWNLOAD BURPSUITE

- Set up the Configuration for Proxy Listener in BurpSuite

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1dc973bd-2f0b-424e-be62-a23acaa1e2a9)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c9ad2165-2adb-45b7-a450-07a2b864862a)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ed66165f-0496-4945-b561-fe4aea555146)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/354f846b-ce75-4aa2-b6ef-853636185fec)

- Now in Android Emulator

  - `Settings` ----> `Network & Internet` ----> `Wifi` ----> `Settings` ----> `Edit` ----> `Proxy` ----> `Manual` ----> Give `HostName & Proxy` ----> `Save`

    > **Host Name** should be the one where you need the Traffic to be Captured (`10.11.137.28`).
    >
    > Port Number can be specified during running, and a Terminal with that Port will open and Starts Capturing

### COMMANDS

- Commands to be Followed on the Terminal

  - `adb shell`
  - `su`
  - `ps -A | grep frida`
  - `cd /data/local/tmp/`
  - `ls`
  - `./frida-server-16.3.3-android-x86 &`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/48efc724-6b2b-41a0-901f-9c9d33a1ca29)

  - `adb shell pm list packages`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c693002a-58b6-4031-be31-92a7a51145cf)

  - `frida -Uf com.android.email -l frida/RevEngg/Scripts/android/unpin.js`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/420e0884-56dd-4f5c-b8bc-4d78025e8368)

  - `frida -Uf com.android.quicksearchbox -l frida/RevEngg/Scripts/android/unpin.js`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/909d4cd3-ef2a-4f29-ad2c-b1919b326468)
    >
    > When this is being RUN, the `Requests are captured` in the `HTTP History Tab` in the BurpSuite.
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1434b6ba-5ce4-4aa3-98cb-0376b14fa4ee)
    >
    > Requests are **BYPASSED** and the Traffic is Captured.


***


