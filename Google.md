This `BillingProvider` implementation add support for [Google Play](https://play.google.com/apps).

Only API 3 is supported.
* [Documentation](https://developer.android.com/google/play/billing/index.html)
* [Sources](https://github.com/onepf/OPFIab/tree/master/opfiab-providers/google)

###Dependency
```groovy
dependencies {
  compile 'org.onepf:opfiab-google:0.2.0@aar'
}
```

### Adding as `jar`
* Add [AIDL file](https://github.com/onepf/OPFIab/blob/master/opfiab-providers/google/src/main/aidl/com/android/vending/billing/IInAppBillingService.aidl) to your project.
* Add following entries to your `AndroidManifest.xml`
```xml
<uses-permission android:name="android.permission.GET_ACCOUNTS"/>
<uses-permission android:name="com.android.vending.BILLING"/>
```

### Usage
```java
final GoogleBillingProvider google = new GoogleBillingProvider.Builder(context)
                .setPurchaseVerifier(new SimpleGooglePurchaseVerifier(GOOGLE_PLAY_KEY))
                .setSkuResolver(new MyGoogleMapSkuResolver())
                .build();
```

### Purchase Verification
todo

### Testing
todo

### Proguard
todo

### Known Issues
todo

### FAQ
todo