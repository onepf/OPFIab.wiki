#Introduction to OPFIab
OPFiab is Android library which provides easy way to integrate in-app billing, developed with following goals in mind:

* Multiple billing providers (Appstores) support.
* Extensible moduled architecture.
* Flexible API.

### Setup
Dependencies:
* [EventBus](https://github.com/greenrobot/EventBus)
  - Gradle: `compile 'de.greenrobot:eventbus:2.4.0'`
  - [Download](https://github.com/greenrobot/EventBus/releases)
* [OPFUtils](https://github.com/onepf/OPFUtils)
  - Gradle: `compile 'org.onepf:opfutils:0.1.21'`
  - [Download](https://github.com/onepf/OPFUtils/releases)
* OPFIab
  - Gradle: `compile 'org.onepf:opfiab:0.2.0@aar`
  - [Download](https://github.com/onepf/OPFIab/releases)

If for some reason you don't want to use `AAR` it's possible to hook up `OPFIab` as `jar`.

Add following to you `AndroidManifest.xml`
```xml
    <application>
        <activity
            android:name="org.onepf.opfiab.android.OPFIabActivity"
            android:configChanges="fontScale|keyboard|keyboardHidden|layoutDirection|locale|mcc|mnc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|touchscreen|uiMode"
            android:launchMode="singleTask"
            android:theme="@android:style/Theme.Translucent.NoTitleBar"/>
    </application>
```
To add support for specific billing provider check out corresponding wiki page.
### Supported Billing Providers
* [[Amazon]]
* [[Google]]
* Samsung is on the way

### Usage
Be sure to check out our usage guide:
* [[Configuration]]
* [[Pick Provider]]
* [[In-App Billing Helper]]

Enable logging:
```java
OPFLog.setEnabled(BuildConfig.DEBUG, true);
```

### ProGuard
```
-keepclassmembers class ** {
    public void onEvent*(**);
}
-dontwarn edu.umd.cs.findbugs.annotations.*
```
