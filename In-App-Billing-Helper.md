Before proceeding make sure you understand [[Configuration]] and [[Pick Provider]].

### Interacting with library
To communicate with billing provider you need to acquire `IabHelper` object.

There's a variety of options to consider:
* [SimpleIabHelper](#simpleiabhelper)
* [AdvancedIabHelper](#advancediabhelper)
* [ActivityIabHelper](#simpleiabhelper)
* [FragmentIabHelper](#fragmentiabhelper)

All IabHelpers support following operations:
* purchase - try to purchase supplied SKU.
* consume - try to consume purchased items.
* inventory - try to load user inventory.
* skuDetails - try to load details information about supplied SKUs.

### Purchasing
Some billing providers may require `Activity` instance to properly handle billing request. 

It's possible to perform billing operation without activity, in that case library will launch new invisible activity and use it for purchase. However it's strongly recommended to supply existing activity, in that case `onActivityResult()` callback **must be delegated to IabHelper instance**.

### SimpleIabHelper
`OPFIab.getSimpleHelper()`

Most straight forward of `IabHelper`s.
* Supports only one billing operation at a time.
* Result can be handled only in `BillingListener` specified in `Configuration`.

### AdvancedIabHelper
`OPFIab.getAdvancedHelper()`

More complex `IabHelper` version. Provides support for:
* Lazy setup - automatically call `OPFIab.setup()` before executing any billing operation.
* Billing request queue - automatically add request to queue if library is busy.
* Listeners API - allows adding listeners for any billing events. Might be very handy to update UI. Before receiving any callbacks `register()` must be called. Similarly `unregister()` **must** be called when callbacks are no longer required, otherwise helper object will leak and may cause memory problems to your app.
  
### ActivityIabHelper
`OPFIab.getActivityHelper(Activity)`

Version of `AdvancedIabHelper` designed to be used from `Activity`.

`onActivityResult()` callback **must be delegated to ActivityIabHelper**.
* Automatically manage register/unregister for corresponding listeners.
* Automatically use supplied `Activity` instance for purchases.

### FragmentIabHelper
`OPFIab.getFragmentHelper(Fragment)`
Version of `AdvancedIabHelper` designed to be used from `Fragment`.

Supplied `Fragment` instance must support nested fragments (Android API 17+).
* Automatically manage register/unregister for corresponding listeners.

## Handling BillingResponse
OPFIab tries to unify data return by all billing providers to internal format that contains all essential information required to properly handle billing operation result. However sometimes you might need some additional data returned by specific billing provider. 

In this case it might be useful to check which billing provider is responsible for this request: `BillingResponse.getProviderName()`. Moreover, each successful billing response should contain `originalJson` - JSON representation of raw data initially returned by billing provider. Usually you should be able to easily convert it to specific data type, for example:
```java
if (purchaseResponse.isSuccessful()) {
            final Purchase purchase = purchaseResponse.getPurchase();
            if (GoogleBillingProvider.NAME.equals(purchaseResponse.getProviderName())) {
                final GooglePurchase googlePurchase = JsonModel.fromOriginalJson(GooglePurchase.class, purchase);
                ...
            }
            ...
        }
```

 
Make sure to check **JavaDoc** for more details.