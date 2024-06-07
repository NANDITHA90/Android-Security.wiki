# MITM TOOL - FRIDA

## NETWORK TRAFFIC INTERCEPTION (IN ANDROID)

- FRIDA

  - MITM Proxy Tool 

    > Open-Source Tool provides both Command line Interface and Web Interface.
    >
    > Captures traffic during the communication process between the Client (App) and the Server.

  - Used to Disable the Pinning Check happening in the Application.

  - Does SSL on Pinning stuffs.

  - Certificate Checking / Verification.

  - Manipulates a Function in the Memory.

  - We can Instrument a Function inside a Memory.

  - Change Arguments and also the Return Values from a Function

  - This can also be changed during the Run-Time (It always works during Run-Time).

> `Network Connection / Requests Created` ----> `Over HTTPS` ----> `OS Level Function` ----> `Check for verification` of the Certificates
>
> Like it Grabs the Certificate and verifies it with the Certificates that are already present / stored in the OS.
>
> --- If Certificates -----> `Doesn't Match` -----> `Displays Warning Message`

To BYPASS the OS Level Check, We need to generate a Certificate with a Proxy Tool (MITM) and that we have to install it in the Android OS (The App itself Checks).

### COMMANDS

- Commands to be Followed in a Terminal

  - `pip3 install mitmproxy`

    > If Python is already installed in the device
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/da09d379-1a3f-41d8-ba5a-2a5a3f0b810a)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/72bc5ea9-1131-4ca4-a52e-3e138d91fabf)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5e3efe62-9b66-453c-a87d-20f26ef9f185)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/47a30d65-c922-4160-b506-60873efc57b0)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f42ec111-a123-4e40-9bef-b127911b6d35)

  - `env LAND=utf-8 mitmproxy -h`

    > **-h** ----> Displays the options / flags available 
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e81c635e-e02d-4eb8-8cd9-864a6502a95c)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/1bb3dd91-2489-4088-8d88-3840d50a0407) 
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e881eaca-f82c-4cc3-ad2a-52f5ce1dcd67)

  - `ifconfig`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/acfbdb69-c239-44a3-a4c9-4367cbcc4467)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/86edc0d8-b808-4f86-9afd-a9306900534b)

  - `mitmweb`

    > Starts and Generates the Listening Port and the Web Server Listening Link, Click and Open
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/be8bb24d-caf4-4fe2-bb46-11471d8904a3)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ba50523b-05fe-4aa7-bc8d-fb7df7e66a63)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/eaa72e2b-815f-4322-9bb3-1ecfc30f7512)

- Start Emulator Now

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/cd04991c-b1f9-49ef-a74f-7d53804c6cd2)

> Pixel_6_Pro_API_28 

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/89be2963-f5d7-4599-ae23-74658560d141)

- Open Command Prompt :

  - `$env:LANG = "utf-8"`
  - `mitmproxy -p 8085`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/15acae37-1039-4c69-8653-62e322902e09)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4372689a-2381-4794-830d-a782459a92dd) -- Flow Capture Page Opens

- Download Frida (SERVER) --- on Device Terminal

  - `pip3 install frida-tools`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5a1e9a8e-3564-4472-8f36-e06f82673721)

  - `frida --version`

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b4cd8db5-6459-47f1-a1f1-e2006feef0b4)

- Download Frida (CLIENT) --- on Android

  - Go to the Website : [Frida-Releases](https://github.com/frida/frida/releases)

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/37990c98-c43b-406c-befa-f6eec8d03a5a) --- Download this based on your Server Version
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/558875e4-cc47-4751-bd8b-da7b6c4ba76f)
  
  - Open Terminal 

    - `adb push frida-server-16.3.3-android-x86 /data/local/tmp/`
    
      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f8c0f074-3bba-4684-9ab0-d7b0305d18ae)
      > We have to Add this Frida into the Android Device, so adding the `frida-server-16.3.3-android-x86` into the `/data/local/tmp/` location within Android.

    - `adb shell`
    - `su`
    - `cd /data/local/tmp/`
    - `ls`

      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0528fadf-bf0e-41b4-9c0d-81747d821995) 
      >
      > We can observe that now the Android device contains the `frida-server-16.3.3-android-x86` into the `/data/local/tmp/` location.

    - `./frida-server-16.3.3-android-x86 &`
  
      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b363f4ab-2e27-4268-8382-392741634e52)
      >
      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4175f18e-621a-440a-a85c-611a9e328813)
      >
      > Running the Frida-server in the Background (`&`)
      >
      > We can also observe the running tasks or the Processes in the Background with their IDs.

  > Now the Frida SERVER and CLIENT both are Running Successfully

- Adding JAVASCRIPT to Unpin the Function Checks

  - Visit : [unpin code](https://codeshare.frida.re/@pcipolloni/universal-android-ssl-pinning-bypass-with-frida/)

    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b97f290e-e007-419f-90f4-47716921a3bc)
    > 
    > Copy the code and Paste it in the folder : ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/977566d6-f5c8-4fd8-82a3-9022c73b1ecd)
    >
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/814ccd8f-8af0-40b2-9f32-e4e35c5d6074)
    > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bdea9fe1-3d73-4163-8150-eaa8150d3087)

    - `cd /RevEngg/Scripts/android/`
    - `code unpin.js`
    - `frida-ps -U`
    - `adb shell pm list packges`

      > ![image](https://github.com/NANDITHA90/Android-Security/assets/85455463/f563ed27-4346-4ddc-b46c-dd4dc3a5b4d9)

      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bf50ce43-00bf-4c28-a87f-eb537c7e1495)

    - `frida -Uf com.android.quicksearchbox -l unpin.js --no-pause`

      > ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/27c9bf63-0d06-4f61-866e-f3e0ef241dbe)

- We can observe that the Packets are Captured

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/40c63f48-31ad-4738-a5af-fbc2df2cded8)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/416fa348-0de5-4ca1-8b5c-76261d3144f0)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/61057f32-eba2-4f18-b2e8-24bd8d12fa02)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/bb291120-4feb-48dc-b277-59c4155519d5)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/de1af58a-be70-4fd4-a7d7-fa94079ebb10)

> Detailed Packet Details


***









































































