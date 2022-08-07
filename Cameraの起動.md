カメラを使用するためには、permissionを設定する必要がある。
```xml
<!-- AndroidManifest.xml -->
...
    <uses-feature android:name="android.hardware.camera"
        android:required="true" />
    <application
         ...
```