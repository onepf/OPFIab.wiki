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
                 // optional
                .setPurchaseVerifier(new SimpleGooglePurchaseVerifier(GOOGLE_PLAY_KEY))
                 // required
                .setSkuResolver(new MyGoogleMapSkuResolver())
                .build();
```

### Purchase Verification
According to [Security and Design](https://developer.android.com/google/play/billing/billing_best_practices.html) you should perform signature verification on all purchased items. 

Easiest way to do it is extending `GooglePurchaseVerifier` class.

It's [strongly recommended](https://developer.android.com/google/play/billing/billing_best_practices.html#key) to encrypt you public key in some way.

### Testing
[Documentation](https://developer.android.com/google/play/billing/billing_testing.html)

Easiest way to test Google Play billing with your app is using [pre-defined SKUs](https://developer.android.com/google/play/billing/billing_testing.html#billing-testing-static).

It's also strongly recommended to test your app thoroughly using one of the [test distribution channels](https://developer.android.com/google/play/billing/billing_testing.html#billing-testing-test). 

### Proguard
```
-keep class com.android.vending.billing.**
```

### FAQ
 * I canceled my subscription from developer console but I get `ITEM_ALREADY_OWNED` status from library when I try to re-purchase it.

Unfortunately there's nothing to be done. Once subscription is canceled it's no longer returned in users inventory but purchasing it again remains unavailable.

