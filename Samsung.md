This `BillingProvider` implementation add support for [Samsung Galaxy Apps](http://www.samsung.com/in/apps/mobile/galaxyapps/).

###Limitations
Samsung has rather ehm.. *unusual* billing API, thus this implementations has some limitations.

1. [There's no `consume` concept](http://developer.samsung.com/forum/thread/a/201/244297) in Samsung billing.
    * To work around this OPFIab will not return Samsung consumable items in `InventoryResponse`. The only way to handle consumable purchase is via `onPurchase()` callback. This may change in future with `PersistentStorage` concept.

1. Samsung `PurchasedItem` doesn't have item type information.
     * The only way to find it out is to query `SkuDetails` before purchase, which may take considerable time.

2. Samsung may return wrong item type in `SkuDetails`.
     * According to documentation there are four item type codes: `CONSUMABLE("00"), NON_CONSUMABLE("01"), SUBSCRIPTION("02"), ALL("10")`. However, Samsung may return another item type - "03". OPFIab will ignore such items.

4. Sometimes Samsung `AccountActivity` can finish with error for no apparent reason.
     * OPFIab will return `UNAUTHORISED` response code in this case.

###Links
* [Documentation](http://developer.samsung.com/resources/in-app-purchase)
* [Forum](http://developer.samsung.com/forum/en?boardName=SDK&searchSubId=0000000002)
* [Sources](https://github.com/onepf/OPFIab/tree/master/opfiab-providers/samsung)

###Dependency
```groovy
dependencies {
  compile 'org.onepf:opfiab-samsung:x.x.x@aar'
}
```

### Adding as `jar`
Add following entries to your `AndroidManifest.xml`
```
<uses-permission android:name="com.sec.android.iap.permission.BILLING"/>
<uses-permission android:name="android.permission.GET_ACCOUNTS"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

### Usage
```java
final SamsungBillingProvider samsung = new SamsungBillingProvider.Builder(context)
                // optional
                .setPurchaseVerifier(new SamsungPurchaseVerifier(context))
                // required
                .setSkuResolver(new SamsungMapSkuResolver(GROUP_ID))
                .build();
```

### Purchase Verification
Samsung recommends using their REST api to query and verify purchases. This workflow is implemented in `SamsungPurchaseVerifier` class. However you may want to perform this check on your own server for additional security.

### Testing
Apparently Samsung doesn't provide any kind of live testing option. However `SamsungBillingProvider` has billing mode option available: `SamsungBillingProvider.Builder(context).setBillingMode(BillingMode)`.

The tricky part is to get valid SKUs to test your purchases without publishing your app. The best option is probably using SKUs from sample available in Samsung SDK. Don't forget to change your 'applicationId' to that of a sample.

### Proguard
```
-keepattributes InnerClasses
-keep class com.sec.android.iap.** {*;}
```
### FAQ