# APK TOOL

--- Reverse Engineering Tool

## INSTALLATION

### INSTALL

--- Install Windows wrapper script from URL : `https://raw.githubusercontent.com/iBotPeaches/Apktool/master/scripts/windows/apktool.bat` ---->`apktool.bat`

--- Install `apktool` from the URL : `https://bitbucket.org/iBotPeaches/apktool/downloads/` ------> Rename as `apktool.jar`

### ADD TO ENVIRONMENT VARIABLE

--- Save both Files in a single folder

--- Add the File Path in the Environment Variable

## COMMANDS

### DECOMPILING

- Command : 

  - `apktool d base.apk -o test`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a4d1c572-556b-43ff-a832-dde56a8fe352)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/0752a44d-797e-47ae-9db8-88c9b997ca4b)

> `test` Folder is created

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/94d45060-f509-45e4-9e7e-9bbc047fa697)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/b2ec373e-b274-43d8-b159-97e8a4a918d0)

> `Get-ChildItem | Format-Table Name, Length, LastWriteTime` similar to `ls -l`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/40422f4a-926a-4763-9120-f99cdb5e2ded)

> IN THE `.ZIP` FILE AND `TERMINAL`

--- OPEN A CODE EDITOR

- `code .`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e796a9e8-fff0-40a8-9764-b5c9572aa63c)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/74390e9c-cb81-454a-983c-9eed40d82968)

> We can observe that the Smali code is different from the Java Code

**DECOMPILING**

--- To reach the source code from the executable (apk file ------> which is present in `aug31/` folder)

--- The actual Executable is `.dex` which is present within the `.zip` folder (folders other than **.dex** are just some dependencies within the zip)

--- For Android, `.dex` is the Executable

--- `Smali` ---> File Format that comes when the decompiling of the zip folder is happening

--- `Smali` ---> Corresponds to Java, but differs a lot

**(1)** **BUILDING APK**

--- Open : `Android Studio Application` ----> `Build` ----> `Build Bundle(s)/APK(s)` ----> `Build APK(s)`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/148043d9-8144-45fd-9525-8da4da131cfb)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/ad64da03-dba7-429b-8485-5c95fdc7176a)


**(2)** **COPY APP-DEBUG.APK**

--- Copy the File (`app-DEBUG.apk`) from : `D:\aug31\SampleAppV2\SampleAppV2\SampleApp\app\build\outputs\apk\debug` and Paste it to : `D:\aug31`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/56645172-817a-4b02-b643-3d7e3f2c4562)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e223927e-974d-45d8-9550-47cf0f3d6ad9)


**(3)** **DECOMPILE APP-DEBUG.APK**

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c2be9b46-d230-4175-be49-38972b928064)

- Command : 

  - `apktool d app-debug.apk -o sample`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/349c13a2-9e4d-45b9-b529-3f541b4e912c)

> We can also see that Sample folder is created

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e2b17cbf-8fcc-4e1c-973a-fa1d7b6258ea)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f912900f-adf1-48b3-a96b-b50277134bc6)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/c8213df3-268e-4aee-9deb-9d596dded6ff)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/85b51631-2dfa-4890-b2b7-d4717e88a24d)

**RECOMPILING**

--- Taking the Decompiled (Smali) Files and Converting to `.dex` again

***


# JADX TOOL

--- `.dex` to `Java` Decompiler

--- Reverse Engineering Tool

--- Got Java File from `.apk` file 

> - Examples of Reverse Engineering Tools : 
>
>   - JADX TOOL
>  
>   - APK TOOL
>
>   - SEMGREP TOOL

## INSTALLATION

### INSTALL

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/88a539a8-3cf8-424f-904b-4d333a735b99)

> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9d214efa-3f76-4fc3-9263-793a0ffbcaa3)
>
> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6b3c86e1-2b28-4b3c-a268-29f9934b70cb)
>
> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/90815a29-10c8-4d2c-89b5-fcc6948a52ca)
>
> ![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/2531bf22-42cb-4315-b39f-0b4c5cd73387)

### LAUNCH

- Command : 

  - `./jadx-gui`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/560fa555-d4ad-402e-a3de-eb27e9a28584)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/7da40334-b3ac-44f2-a7da-401cb75ea336)

### START

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/df9d19a9-8445-4809-bb10-bb9b826adcad)

> SEARCH FOR `APP-DEBUG.APK`

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/dde68054-6bf6-4c50-aff3-89b1c5fa61a3)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/34bec1cd-484d-4d12-8820-b3363ba701fb)


***






















































