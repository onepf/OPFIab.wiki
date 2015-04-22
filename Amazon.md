This `BillingProvider` implementation adds support for [Amazon Appstore](http://www.amazon.com/mobile-apps/b?node=2350149011).
* [Download SDK](https://developer.amazon.com/public/resources/development-tools/sdk)
* [Documentation](https://developer.amazon.com/public/apis/earn/in-app-purchasing)
* [Sources](https://github.com/onepf/OPFIab/tree/master/opfiab-providers/amazon)

###Dependency
Amazon billing provider depends on proprietary ```in-app-purchasing.jar``` which can be found within Amazon Mobile App SDK.

You can download it yourself and manually add it to your project, or user our GitHub hosted repo instead.
* Add repository to your main `build.gradle`
```groovy
allprojects {
  repositories {
    ...
    // third-party dependencies
    maven { url 'https://raw.githubusercontent.com/onepf/OPF-mvn-repo/master/' }
  }
}
```
* Add dependencies
```groovy
dependencies {
    compile 'org.onepf:opfiab-amazon:0.2.0@aar'
    compile 'com.amazon:in-app-purchasing:2.0.61'
}
```
### Usage
```java
final AmazonBillingProvider amazon = new AmazonBillingProvider.Builder(context)
                .setPurchaseVerifier(new MyAmazonPurchaseVerifier())
                .setSkuResolver(new MyAmazonSkuResolver())
                .build();
```

### Purchase Verification
According to [official documentation](https://developer.amazon.com/public/apis/earn/in-app-purchasing/docs-v2/verifying-receipts-in-iap-2.0) Amazon recommends using server-side purchase verification.<br>
Unfortunately that means you'll have to make your own implementation of `PurchaseVerifier` interface. Check out [[Implementing Billing Provider]] for more details.

### Testing
todo

### Known Issues
todo

### FAQ
todo