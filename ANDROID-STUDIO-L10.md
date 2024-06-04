# APK SIGNING

- APK Signing

  - Developer of a Particular Application should sign it before releasing it in the Playstore.

  - Later when updates are provided, OS can ensure that it's performed by the Application Owner / Developer itself.

  - Output of an APK --- `Debug` File --- `Release` File

  - `Debug` File is signed by the Debug Certificate

  - `Release` File is used to release it in Playstore.

  - Open `Android Studio` ----> Open `.apk` File ----> `Build` the `.apk` ----> Click `Locate` on the `Pop-up` Message

  - So, First it'll verify whether it's a `.apk` file or not.

## COMMANDS

- Commands to be Followed in the Located Directory Terminal

   - `cd sep28/`
   - `ls`
   - `apksigner verify -verbose app-debug.apk`

> --- Checking whether the App is Signed by the Developer or not
>
> --- `app-debug.apk` should be available in the folder
>
> --- Make sure you have `uber-apk-signer-1.2.1.jar` Downloaded
>
> --- Tool Using : `apksigner`
>
> --- If **TRUE** ----> App is Signed
>
> --- If **FALSE** ----> Not Signed


- `Developer` ----> `Modifies / Recompiles` the Code ----> Signing Information is `LOST`

- To help this, Reverse Engineering is Used and also APKSIGNER.

### (1) GENERATING / CREATING KEY

- COMMANDS

  - `cat apksigning.txt`
  - `ls`
  - `rm my-release-key.keystore`
  - `keytool -genkey -v -keystore my-release-key.keystore -alias my_key -keyalg RSA -keysize 2048 -validity 10000`

> --- For Generating Key, it'll ask for Password, Name and other details.
>
> --- `-v` - verbose
>
> --- `my_key` - Alias Name / Key Name

### (2) OPTIMIZING

- The Key can be Optimized based on the User Requirement

### (3) SIGNING THE KEY

- COMMANDS

  - `ls`
  - `rm -r test/`
  - `jarsigner -verbose -sisalg SHA1withRSA1 -digestalg SHA1 -keystore my-release-key.keystore my-aligned.apk my_key`

> --- Signing with : **SHA1withRSA1**.
>
> --- Digest Algorithm used : **SHA1**
>
> --- `my-release-key.keystore` - Which was generated previously

- Now, It'll ask for Password, Give and Enter -------------> `Signed` (JAR SIGNED)

### (4) VERIFY

- Now the `APK` File is `SIGNED` with the `KEY` that was **Generated** Earlier

- COMMANDS

  - `java -jar uber-apk-signer-1.2.1.jar -a app-debug.apk`

    > Status of Signing  

  - `apktool -r -f d spp-debug.apk -o test`

    > Frameworks, Flags should be provided to get error free compilation

  - `cd test/`
  - `ls -l`

    > Now, we can see that it's been Decompiled 

  - `cd ..`
  - `apktool b test/ -o test.apk`

    > `b` - To Build and save it in `test.apk`

  - `ls`

    > `test.apk` is created

  - `apksigner verify -verbose test.apk`
  - `apksigner verify -verbose app-debug.apk`

    > Using `V2` ----> **FALSE**

Now try Decompiling and Modifying some basic changes in the Application (Eg: Changing Font, Color etc.) and then Build it and Save (New File Saved As : `test.apk`).

Then, Check the Signature and Verify it.

- COMMANDS 

  - `jarsigner -verbose -sisalg SHA1withRSA -digestalg SHA1 -keystore my-release-key.keystore test.apk my_key`
  - `adb install test.apk`
  - `jarsigner verify -verbose test.apk`
  - `apksigner verify -verbose test.apk`
  - `adb install -t test.apk`

- `Android Studio` ----> `Build` ----> `Generate Signed Bundle/APK` ----> `NEXT` ----> If existing `Keystore`, then `Add` New ----> Give `Details` ----> NEXT : `DONE`





















































































