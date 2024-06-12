
***

Sample Application Created :

**V NANDITHA** / [ **CB.SC.P2CYS23018** ]

*** 

# APP FOR REQUESTING PERMISSIONS

- This Application Requests Permissions During the Run-time and Directly accesses the Applications like Camera, Location, Contacts, Storage.

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/50c7b57f-f313-44f0-9ae5-1e42924ae9ac)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a98471fb-693a-4b39-afa3-551eb461bc3e)

> APPS CREATED

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9b3c5e7b-a416-4e99-9c80-138e2120a7a5)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e7a39bc1-afa1-4702-ad20-5fe1e0c7a751)

> DEFAULT PERMISSIONS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e768b6d6-035e-4964-939f-891c92c5214e)

> WHEN `DENY` IS GIVEN FOR CAMERA

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/f42abb5a-0d10-4426-8f12-8154d42cb0ef)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/da05df2f-db16-4dff-a5f2-3da4264cc4fc)

> WHEN ALLOW IS GIVEN FOR CAMERA

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6b8a1e2f-cbf8-4cca-b8f7-d8806608291f)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9f094ba0-e039-4cd5-bbce-27a62a059bb4)

> WHEN ALLOW IS GIVEN, THE CONTACT PAGE OPENS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/470a96fa-550b-42af-8785-b4e55da34453)

> LOCATION ACCESS IS GRANTED WHEN THE PERMISSION IS ALLOWED

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6d2102d5-dbe1-4d4a-835e-9a1e8f8e198a)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d82be2b8-1ef0-4a25-bde5-8ca251cb6d10)
 
> WHEN STORAGE PERMISSION IS GRANTED, ACCESSES THE STORAGE


### ACTIVITY_MAIN.XML

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/btn_request_camera"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Request Camera Permission" />

    <Button
        android:id="@+id/btn_request_contacts"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Request Contacts Permission"
        android:layout_marginTop="16dp"/>

    <Button
        android:id="@+id/btn_request_location"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Request Location Permission"
        android:layout_marginTop="16dp"/>

    <Button
        android:id="@+id/btn_request_storage"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="Request Storage Permission" />

</LinearLayout>
```

### MAINACTIVITY.JAVA

```
package com.example.sandboxpermissionsdemo;

import android.Manifest;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.location.Location;
import android.net.Uri;
import android.os.Bundle;
import android.provider.ContactsContract;
import android.provider.MediaStore;
import android.provider.Settings;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {

    private static final int CAMERA_PERMISSION_CODE = 100;
    private static final int CONTACTS_PERMISSION_CODE = 101;
    private static final int LOCATION_PERMISSION_CODE = 102;
    private static final int STORAGE_PERMISSION_CODE = 103;
    private static final int CAMERA_REQUEST_CODE = 200;
    private static final int CONTACTS_REQUEST_CODE = 201;
    private static final int LOCATION_REQUEST_CODE = 202;
    private static final int STORAGE_REQUEST_CODE = 203;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button btnRequestCamera = findViewById(R.id.btn_request_camera);
        Button btnRequestContacts = findViewById(R.id.btn_request_contacts);
        Button btnRequestLocation = findViewById(R.id.btn_request_location);
        Button btnRequestStorage = findViewById(R.id.btn_request_storage);

        btnRequestCamera.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                requestPermission(Manifest.permission.CAMERA, CAMERA_PERMISSION_CODE);
            }
        });

        btnRequestContacts.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                requestPermission(Manifest.permission.READ_CONTACTS, CONTACTS_PERMISSION_CODE);
            }
        });

        btnRequestLocation.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                requestPermission(Manifest.permission.ACCESS_FINE_LOCATION, LOCATION_PERMISSION_CODE);
            }
        });

        btnRequestStorage.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                requestPermission(Manifest.permission.READ_EXTERNAL_STORAGE, STORAGE_PERMISSION_CODE);
            }
        });
    }

    private void requestPermission(String permission, int requestCode) {
        if (ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_DENIED) {
            ActivityCompat.requestPermissions(this, new String[]{permission}, requestCode);
        } else {
            handlePermissionGranted(requestCode);
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            handlePermissionGranted(requestCode);
        } else {
            Toast.makeText(this, "Permission Denied", Toast.LENGTH_SHORT).show();
        }
    }

    private void handlePermissionGranted(int requestCode) {
        switch (requestCode) {
            case CAMERA_PERMISSION_CODE:
                openCamera();
                break;
            case CONTACTS_PERMISSION_CODE:
                openContacts();
                break;
            case LOCATION_PERMISSION_CODE:
                accessLocation();
                break;
            case STORAGE_PERMISSION_CODE:
                accessStorage();
                break;
            default:
                Toast.makeText(this, "Permission Granted", Toast.LENGTH_SHORT).show();
                break;
        }
    }

    private void openCamera() {
        Intent cameraIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        if (cameraIntent.resolveActivity(getPackageManager()) != null) {
            startActivityForResult(cameraIntent, CAMERA_REQUEST_CODE);
        } else {
            Toast.makeText(this, "No camera app found", Toast.LENGTH_SHORT).show();
        }
    }

    private void openContacts() {
        Intent contactsIntent = new Intent(Intent.ACTION_PICK, ContactsContract.Contacts.CONTENT_URI);
        startActivityForResult(contactsIntent, CONTACTS_REQUEST_CODE);
    }

    private void accessLocation() {
        // In a real app, you would use Location Services to get the user's location
        // For demonstration, we just show a toast message
        Toast.makeText(this, "Location access granted", Toast.LENGTH_SHORT).show();
    }

    private void accessStorage() {
        Intent storageIntent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
        startActivityForResult(storageIntent, STORAGE_REQUEST_CODE);
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (resultCode == RESULT_OK) {
            Uri uri = data.getData();
            switch (requestCode) {
                case CAMERA_REQUEST_CODE:
                    // Handle the captured image
                    Toast.makeText(this, "Image captured successfully", Toast.LENGTH_SHORT).show();
                    break;
                case CONTACTS_REQUEST_CODE:
                    // Handle the selected contact
                    Toast.makeText(this, "Contact selected successfully", Toast.LENGTH_SHORT).show();
                    break;
                case STORAGE_REQUEST_CODE:
                    // Handle the selected image from storage
                    Toast.makeText(this, "Image selected successfully", Toast.LENGTH_SHORT).show();
                    break;
                default:
                    break;
            }
        }
    }
}
```

### ANDROIDMANIFEST.XML

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.SandboxPermissionsDemo"
        tools:targetApi="31">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.SandboxPermissionsDemo">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

# APP FOR REQUESTING MULTIPLE PERMISSIONS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a85428a3-cc30-4eae-aff8-f55b8d4b088c)
> DEFAULT

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/3922b8a6-8b6f-49bf-801b-5d4459b5c240)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/5e802468-fdd3-4edc-aca6-de0428df84c7)
> ASKS FOR WHAT ALL PURPOSES YOU NEED PERMISSIONS

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/923d565b-e8f1-43f1-a7e8-fdf514be454b)
> SELECT THE REQUIRED PERMISSIONS TO BE GRANTED

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/a3e0534e-3ac5-435b-a111-f9db155ffc55)
> WHEN THE REQUEST BUTTON IS CLICKED, IT ASKS THE USER FOR ACCESSING IT

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/6b09af89-0ad6-4c60-b5bd-a61b3eb901a2)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/d417a1ee-777d-4772-b0e5-b34b4ef3b473)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/9764334f-e1b7-47b1-bcb1-2dffb625ebc0)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/4467e842-81af-4dca-8fd1-8a5ab752fb14)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/e2ba90cd-d2d5-4dce-8c62-aa780fc9efd9)

![image](https://github.com/NANDITHA90/IP-LAB1/assets/85455463/10e270e5-109c-40d0-b38f-29f455d94a3f)

> LISTS THE PERMISSIONS GRANTED
>
> ALSO MENTIONES THE ONES THAT ARE DENIED

***
























