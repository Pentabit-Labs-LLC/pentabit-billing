# Pentabit Billing SDK

In-app purchases and subscriptions for **Google Play** and the **Amazon Appstore**, behind one API.

- Latest version: **1.2.1**
- Maven repository: `https://pentabit-labs-llc.github.io/pentabit-billing/maven-repo`
- Artifact: `com.pentabit.billing:pentabit-billing:1.2.1`
- Android minSdk 21. Built with Kotlin 2.2 and compileSdk 36. Uses Play Billing Library 8.0.0 and Amazon Appstore SDK 3.0.9.

This repository holds released binaries only.

## Contents

1. [What you get](#1-what-you-get)
2. [Add it to your app](#2-add-it-to-your-app)
3. [Set up (once)](#3-set-up-once)
4. [A screen with a paywall](#4-a-screen-with-a-paywall)
5. [Show products and buy](#5-show-products-and-buy-the-simple-way)
6. [Restore purchases](#6-restore-purchases)
7. [Choose a plan or offer yourself](#7-choose-a-specific-plan-or-offer-yourself)
8. [Change plan](#8-change-plan-upgrade--downgrade)
9. [Errors](#9-errors)
10. [Screens, rotation and cleanup](#10-screens-rotation-and-cleanup)
11. [Manual mode](#11-manual-mode-you-control-everything)
12. [Verify purchases on your server](#12-verify-purchases-on-your-server-recommended)
13. [Testing](#13-testing)
14. [Troubleshooting](#14-troubleshooting)
15. [Quick reference](#15-quick-reference)
16. [Notes for an AI coding agent](#16-notes-for-an-ai-coding-agent-using-this-guide)
17. [Versions](#17-versions)

## 1. What you get

- Two calls for most apps: `queryProducts()` to get what to show, `launchPurchaseFlow()` to buy it.
- Subscriptions with several base plans and offers, free trials, intro prices and discounts.
- One-time products and consumables.
- Restore, plan change (upgrade and downgrade), pending payments.
- Automatic acknowledging, consuming, syncing of missed purchases, and cleanup when a screen is destroyed.
- A manual mode where your app controls all of that.
- Structured error codes.

## 2. Add it to your app

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://pentabit-labs-llc.github.io/pentabit-billing/maven-repo") {
            content { includeGroup("com.pentabit.billing") }
        }
    }
}
```

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.pentabit.billing:pentabit-billing:1.2.1")
}
```

That is all. Play Billing Library 8.0.0 and kotlinx-coroutines-android come in with it.

Rules:
- Do **not** add the Amazon Appstore SDK jar. It is already inside the AAR. Adding it again causes "Duplicate class com.amazon..." errors.
- Do not force an older Play Billing Library (before 8.0.0).
- The AAR adds Amazon's `ResponseReceiver` and the Play `<queries>` entry to your manifest by itself.
- If you use R8/ProGuard, the AAR carries its own keep rules. You add nothing.
- If your app has no Amazon build, nothing Amazon-specific runs. The Amazon classes are only used when you pass `Platforms.AMAZON`.

Check the version at runtime:

```kotlin
BillingSdk.VERSION        // "1.2.1"
```

Imports used below:

```kotlin
import com.pentabit.androidbilllinglibrary.BillingSdk
import com.pentabit.androidbilllinglibrary.callbacks.PurchaseListener
import com.pentabit.androidbilllinglibrary.managers.BillingServiceManager
import com.pentabit.androidbilllinglibrary.models.*
import com.pentabit.androidbilllinglibrary.utils.Platforms
```

## 3. Set up (once)

Create **one** manager for the whole app, in your `Application` class. Do not create one per screen.

```kotlin
class MyApp : Application() {
    lateinit var billing: BillingServiceManager

    override fun onCreate() {
        super.onCreate()
        billing = BillingServiceManager(
            this,
            Platforms.GOOGLE_PLAY            // or Platforms.AMAZON, e.g. chosen per build flavor
        )
        billing.setConsumableProductIds(setOf("coins_100", "coins_500")) // Google Play, only if you sell consumables
        billing.startConnection()
    }
}
```

Register `MyApp` in the manifest (`android:name=".MyApp"`).

### Which store?

Pick the platform per build flavor or at runtime:

```kotlin
val platform = if (BuildConfig.STORE == "amazon") Platforms.AMAZON else Platforms.GOOGLE_PLAY
```

The rest of your code is the same for both stores.

## 4. A screen with a paywall

```kotlin
class PaywallActivity : AppCompatActivity() {

    private val billing get() = (application as MyApp).billing

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Tied to this screen. The SDK removes it when the screen is destroyed.
        billing.setPurchaseListener(this, object : PurchaseListener {

            override fun onPurchaseSuccess(purchase: CommonPurchase) {
                // The purchase is paid. Unlock what purchase.productIds says.
            }

            override fun onBillingError(error: BillingError) {
                if (error.isCancellation) return     // user closed the sheet: show nothing
                showMessage(error.message)           // already worded for the user
            }

            override fun onPurchaseError(error: String) {} // required by the interface; onBillingError is called first

            override fun onPurchasePending(purchase: CommonPurchase) {
                // Payment not complete (cash, approval...). Do NOT unlock yet.
                // onPurchaseSuccess follows when it completes.
            }

            override fun onPlanChangeScheduled(productId: String) {
                // A plan change was accepted and starts at the next renewal.
            }
        })

        loadProducts()
    }

    override fun onResume() {
        super.onResume()
        billing.onActivityResume(this)   // call on EVERY resume, on both stores
    }
}
```

Important:
- `onActivityResume` is required. It finishes purchases that completed while the app was closed (and Amazon requires it).
- Callbacks always arrive on the main thread.
- If a result arrives while no listener is set (screen rotated, closed during payment), the SDK keeps it and gives it to the next listener you set. Set your listener early (in `onCreate`).
- Grant consumables **only** in `onPurchaseSuccess`.

## 5. Show products and buy (the simple way)

```kotlin
private fun loadProducts() = lifecycleScope.launch {
    val result = billing.queryProductsResult(this@PaywallActivity, listOf("premium_monthly"), isSubscription = true)
    result.onSuccess { products ->
        val p = products.firstOrNull() ?: return@onSuccess showMessage("Not available")
        render(p)
    }.onFailure { e ->
        val error = (e as? BillingException)?.error
        showRetry(error?.message ?: "Could not load prices")
    }
}
```

Use `queryProductsResult` so a store failure is not mistaken for "no products". `queryProducts` returns the same list but gives an empty list on failure.

Each `CommonProductDetails` tells you what the user will be charged:

| Field | Meaning |
|---|---|
| `productId`, `title`, `description` | From the store |
| `isOfferApplied` | A free trial or discount applies to this user |
| `hasFreeTrial` | The applied offer starts with a free trial |
| `freeTrialPeriod` | e.g. `"P3D"` (ISO 8601: 3 days, `P1W` week, `P1M` month, `P1Y` year) |
| `discountPercent` | e.g. `40`, or `null` |
| `regularPrice` | The normal price, e.g. `"$5.00"`, for "was $5" |
| `appliedOffer` | The offer that will be bought, with its `pricingPhases` |
| `basePlans` | All base plans (when there are several) |
| `subscriptionPeriod` | Billing period of the regular price |

Pricing phases (`appliedOffer.pricingPhases`), in order. For example a 3-day trial then $5 per month:
1. `formattedPrice = "Free"` (price 0), `billingPeriod = "P3D"`
2. `formattedPrice = "$5.00"`, `billingPeriod = "P1M"`, recurrence infinite

Example paywall text:

```kotlin
private fun render(p: CommonProductDetails) {
    val offer = p.appliedOffer
    title.text = p.title
    when {
        p.hasFreeTrial -> {
            val trial = offer!!.freeTrialPhase!!
            priceText.text = "Free for ${periodText(trial.billingPeriod)}, then ${p.regularPrice}"
            buyButton.text = "Start free trial"
        }
        p.discountPercent != null -> {
            priceText.text = "${offer!!.formattedPrice}  (was ${p.regularPrice}, ${p.discountPercent}% off)"
            buyButton.text = "Subscribe"
        }
        else -> {
            priceText.text = p.regularPrice ?: p.price.firstOrNull().orEmpty()
            buyButton.text = "Subscribe"
        }
    }
    buyButton.setOnClickListener {
        billing.launchPurchaseFlow(this, p.productId, isSubscription = true)
    }
}

// Turns "P3D" / "P1W" / "P1M" / "P1Y" into text. The SDK gives you the raw ISO 8601 string.
private fun periodText(iso: String): String {
    val m = Regex("P(\\d+)([DWMY])").matchEntire(iso) ?: return iso
    val n = m.groupValues[1].toInt()
    val unit = when (m.groupValues[2]) { "D" -> "day"; "W" -> "week"; "M" -> "month"; else -> "year" }
    return if (n == 1) "1 $unit" else "$n ${unit}s"
}
```

### What `launchPurchaseFlow` buys

It buys exactly the offer `queryProducts()` showed as applied, so the price on your paywall is the price on the payment sheet.

The rule (Google Play):
1. The best offer available to this user in the **only** base plan: a free trial first, else the cheapest discount, else the regular price.
2. One-time products: the lowest-priced purchase option.
3. If a subscription has **several base plans** (or a product has several purchase options), the SDK does not guess. Pass the plan id:

```kotlin
billing.launchPurchaseFlow(this, "premium", isSubscription = true, planId = "yearly")
```

Without it you get `onBillingError` with code `AMBIGUOUS_PLAN`. With several base plans, `product.basePlans` lists them all, so build your plan picker from it (see section 7).

Eligibility is decided by the store per user. A user who already used a free trial is not offered it again, and the next best offer is used. `queryProducts` shows the same thing.

**Amazon:** the store applies its own trial and promotions. `planId` is ignored. `queryProducts` shows the trial and promotion from the SKU, and Amazon decides at purchase if this user still gets it.

### One-time products and consumables

```kotlin
val products = billing.queryProducts(this, listOf("remove_ads", "coins_100"), isSubscription = false)
billing.launchPurchaseFlow(this, "coins_100", isSubscription = false)
```

- Non-consumable (`remove_ads`): bought once. The SDK acknowledges it.
- Consumable (`coins_100`): **you must list its id** in `setConsumableProductIds` (see setup). The SDK consumes it after `onPurchaseSuccess`, so it can be bought again. If you forget, it is acknowledged instead and the user cannot buy it a second time.
- Amazon takes the product type from the store, so the list is ignored there.

## 6. Restore purchases

```kotlin
lifecycleScope.launch {
    billing.restorePurchaseResult()
        .onSuccess { purchases ->
            val premium = purchases.any { "premium_monthly" in it.productIds }
            // save premium state
        }
        .onFailure { showMessage("Could not reach the store. Try again.") }
}
```

- Add a "Restore purchases" button, and call it at app start to decide premium state.
- A **failure** means the store could not be asked. Do not remove a user's access on failure, only on a successful result that does not contain the purchase.
- `restorePurchase()` and `getActivePurchases()` are the same but return an empty list on failure.
- Google Play: restoring also acknowledges anything that was not acknowledged yet.
- Amazon: the SDK refreshes on every resume. Call restore to learn what the user owns.

`CommonPurchase` fields: `productIds`, `purchaseToken`, `state` (`PURCHASED`, `PENDING`), `isAcknowledged`, `purchaseTime`, `signature`, `accountId`, `autoRenewing` (Google Play subscriptions: `false` once the user cancelled, access runs until the period ends), and for Amazon `marketplace`, `termSku`, `deferredSku`.

## 7. Choose a specific plan or offer yourself

When you want your own plan picker (monthly / yearly cards), or to buy a particular promotional offer:

```kotlin
val product = billing.queryProducts(this, listOf("premium"), true).first()
for (plan in product.basePlans) {
    plan.basePlanId          // "monthly", "yearly"
    plan.appliedOffer        // best offer for this user in this plan
    plan.regularOffer        // the plain price of the plan
}

// Buy a base plan at its regular price
billing.launchSubscriptionPurchase(this, "premium", basePlanId = "yearly")

// Buy a specific offer of a base plan
billing.launchSubscriptionPurchase(this, "premium", basePlanId = "yearly", offerId = "winback_50")

// All offers for one subscription
val offers = billing.queryProductOffers(this, "premium")
```

If that exact plan or offer is not available to the user, you get `OFFER_NOT_AVAILABLE`. The SDK never swaps in a different one.

Plan card text from a base plan:

```kotlin
val offer = plan.appliedOffer
offer.regularPhase?.formattedPrice      // price after any trial or intro price
offer.regularPhase?.billingPeriod       // "P1M"
offer.freeTrialPhase?.billingPeriod     // "P7D", or null
offer.introPhase?.formattedPrice        // intro price, or null
offer.offerId                           // pass this to launchSubscriptionPurchase to buy exactly this offer
```

One-time product with several purchase options or discount offers:

```kotlin
billing.launchOneTimePurchase(this, "lifetime", purchaseOptionId = "standard", offerId = null)
```

On Amazon, these functions buy the SKU and ignore the plan and offer arguments.

## 8. Change plan (upgrade / downgrade)

```kotlin
// oldToken: purchaseToken of the subscription the user has now (from restorePurchaseResult())
billing.changeSubscriptionPlan(
    activity = this,
    productId = "premium",
    basePlanId = "yearly",
    oldPurchaseToken = oldToken,
    mode = PlanChangeMode.CHARGE_PRORATED_PRICE
)
```

Modes: `CHARGE_PRORATED_PRICE`, `WITH_TIME_PRORATION`, `CHARGE_FULL_PRICE`, `WITHOUT_PRORATION`, `DEFERRED`.

- Immediate change: `onPurchaseSuccess` reports the new purchase.
- Change at next renewal: `onPlanChangeScheduled(productId)`.
- Amazon only supports a change at the next renewal. `mode` is ignored and `productId` is the new term SKU.

## 9. Errors

`onBillingError(error)` is called for every failure.

| `error.code` | Meaning | What to do |
|---|---|---|
| `USER_CANCELED` | User closed the sheet | Show nothing |
| `ITEM_ALREADY_OWNED` | Already bought | The SDK syncs; `onPurchaseSuccess` normally follows |
| `ITEM_UNAVAILABLE`, `PRODUCT_NOT_FOUND` | Not for sale, wrong id, not published to this track or country | Check the store console |
| `BILLING_UNAVAILABLE` | Store missing, outdated, or billing not allowed here | Tell the user |
| `NETWORK`, `TIMEOUT`, `NOT_CONNECTED` | Temporary | Offer "Try again" (`error.isRetryable` is true) |
| `OFFER_NOT_AVAILABLE` | That plan or offer is not available to this user | Fall back to `launchPurchaseFlow` |
| `AMBIGUOUS_PLAN` | Several plans and none named | Pass `planId` |
| `BUSY` | A purchase is already open (double tap) | Ignore |
| `NOT_SUPPORTED` | Not supported on this device or store | |
| `DEVELOPER_ERROR` | Setup problem: package name, signing or product config not matching the console | Fix the app or console |
| `UNKNOWN` | Anything else | |

`error.message` is safe to show to users. `error.debugMessage` and `error.responseCode` are for your logs.

Amazon reports a cancelled purchase as a failure, so on Amazon a cancel arrives as `UNKNOWN` with the message "The purchase failed or was cancelled". Do not show it as a scary error.

## 10. Screens, rotation and cleanup

With the defaults the SDK does this for you:
- A listener set with `setPurchaseListener(activity, listener)` is removed when that activity is destroyed.
- A purchase launch whose screen is destroyed **before** the payment sheet opened is dropped.
- A payment sheet that is already open is left alone. Its result is kept and delivered to the next listener.
- The store connection closes when the last screen is finished and no purchase is running. It reconnects by itself on the next query, launch or resume.

If you set the listener without an activity (`setPurchaseListener(listener)`), as an app-wide singleton does, you do not need to remove it. Otherwise remove it yourself in `onDestroy()` with `billing.removePurchaseListener()`.

`billing.release()` ends everything (listener, kept results, launches, connection). Normally you never call it. After it, create a new manager.

## 11. Manual mode (you control everything)

```kotlin
val billing = BillingServiceManager(this, Platforms.GOOGLE_PLAY, BillingConfig.manual())
```

Or change single switches:

```kotlin
BillingConfig(
    autoAcknowledge = true,                    // acknowledge (Amazon: notify fulfillment) by the SDK
    autoConsume = true,                        // consume ids from setConsumableProductIds
    autoSync = true,                           // sync missed purchases on connect and resume (Google Play)
    offerSelection = OfferSelection.BEST_AVAILABLE,   // or REGULAR_PRICE: never apply a trial or discount
    autoManageLifecycle = true,                // watch activities, close the connection when all are gone
    verboseLogging = true
)
```

| Switch | On (default) | Off (you do it) |
|---|---|---|
| `autoAcknowledge` | SDK acknowledges after telling you | `billing.acknowledgePurchase(purchase.purchaseToken)` |
| `autoConsume` | SDK consumes registered consumables | `billing.consumePurchase(purchase.purchaseToken)` |
| `autoSync` | Missed purchases are found on connect and resume | Call `restorePurchaseResult()` yourself |
| `autoManageLifecycle` | Listener and connection cleanup | `billing.onActivityDestroy(this)` in `onDestroy()`, and `endConnection()` when done |

In manual mode a purchase still arrives in `onPurchaseSuccess`. Typical flow: verify on your server, grant the item, then call `acknowledgePurchase` (or `consumePurchase` for consumables).

**Google refunds a purchase that is not acknowledged within 3 days.** Always acknowledge.

`offerSelection = REGULAR_PRICE` affects both `queryProducts` (what it reports as applied) and `launchPurchaseFlow`, so the price you show stays the price charged. You can still buy a specific offer with `launchSubscriptionPurchase`.

On Amazon, the refresh on resume is required by the store, so `autoSync` does not apply.

## 12. Verify purchases on your server (recommended)

The SDK cannot verify purchases safely because that needs server secrets. It gives you everything your server needs.

**Google Play:** `purchaseToken`, `productIds`, `signature`, `originalJson`. Your server calls the Google Play Developer API (`purchases.subscriptionsv2.get` or `purchases.products.get`) with the token. To link a purchase to your user, set before purchasing:

```kotlin
billing.setAccountIdentifiers(accountId = hashedUserId, profileId = null)
```

The value comes back as `purchase.accountId`. Use an opaque id. Never an email or readable name.

**Amazon:** `purchaseToken` (the receipt id), `accountId` (the Amazon user id), `marketplace`. Your server calls Amazon's Receipt Verification Service.

Also use the store's real-time notifications (Google: real-time developer notifications; Amazon: RVS and notifications) to learn about refunds, renewals, grace period and account hold. These events are not visible in the app.

## 13. Testing

**Google Play**
- Upload a build to an internal testing track, add license testers, install from the Play link.
- Products must be Active, and published to the track you test on.
- Test: buy, cancel the sheet, double tap, rotate during payment, restore after reinstall, a product with a free trial, a user who already used the trial.
- A license-tester subscription renews quickly (minutes), so you can watch renewals.
- New or changed base plans can take hours to appear in queries. If a plan is missing, see Troubleshooting.

**Amazon**
- Use Amazon App Tester with the SKU JSON file. Install App Tester first, sign in, then run your app.

**Check the SDK version:** logcat tag `Billing` (Google) or `AmazonIAP` (Amazon) shows `Starting pentabit-billing 1.2.1 (10201)` at startup.

**See what Play returned:** logcat tag `Billing` prints `Play returned '<productId>' (subs): base plans [...], offers [...]` after every product query. This is the list straight from the store, before the SDK touches it.

## 14. Troubleshooting

| Problem | Cause |
|---|---|
| `Duplicate class com.amazon...` | The Amazon SDK jar is added twice. Remove yours, it is inside the AAR |
| `Could not find com.pentabit.billing:pentabit-billing` | The Maven repository line is missing from `settings.gradle.kts`, or the URL has a typo |
| Products come back empty | Wrong id, product not Active, not published to the track, or app not installed from that track. Look at logcat tag `Billing` for a "could not fetch" line with a status code |
| Only some base plans show up | Play did not send the others. Check the `Play returned ...` log line. New base plans can take hours to appear. Clear the Play Store cache, install from a testing track, and check the plan has prices for your country |
| `NOT_CONNECTED` / "Billing service is not available" | Play Store missing, outdated or signed out. Common on emulators without Play |
| `DEVELOPER_ERROR` | Package name or signing certificate does not match the console, or the product config is wrong |
| `AMBIGUOUS_PLAN` | Subscription has several base plans. Pass `planId` |
| Purchase is refunded after 3 days | It was not acknowledged. Use the default mode, or call `acknowledgePurchase` in manual mode |
| Consumable cannot be bought twice | Its id is not in `setConsumableProductIds` |
| Nothing happens on the second tap | A purchase is open (`BUSY`). By design |
| Amazon purchase does nothing | App not in the foreground, or App Tester not running or signed in. The SDK waits for the app to be resumed |
| No callbacks after rotation | You set the listener after the result arrived. Set it in `onCreate`; kept results are delivered when you do |
| `BillingClient` warns "already in the process of connecting" at startup | Google's own client during startup. Harmless if queries work afterwards |

## 15. Quick reference

```kotlin
// Setup
val billing = BillingServiceManager(app, Platforms.GOOGLE_PLAY /* or AMAZON */, BillingConfig())
billing.setConsumableProductIds(setOf(...))
billing.startConnection()

// Per screen
billing.setPurchaseListener(activity, listener)
billing.onActivityResume(activity)               // in onResume

// Show and buy
billing.queryProductsResult(activity, ids, isSubscription)
billing.launchPurchaseFlow(activity, id, isSubscription, planId = null)

// Specific plan/offer
billing.queryProductOffers(activity, id)
billing.launchSubscriptionPurchase(activity, id, basePlanId, offerId = null)
billing.launchOneTimePurchase(activity, id, purchaseOptionId = null, offerId = null)
billing.changeSubscriptionPlan(activity, id, basePlanId, oldPurchaseToken, offerId = null, mode)

// Ownership
billing.restorePurchaseResult()

// Manual mode
billing.acknowledgePurchase(token)
billing.consumePurchase(token)

// Other
billing.setAccountIdentifiers(accountId, profileId)
billing.onActivityDestroy(activity)
billing.release()
billing.sdkVersion
```

## 16. Notes for an AI coding agent using this guide

- Use exactly the class and function names above. Do not invent others.
- Add the Maven repository and the single dependency from section 2. Do not add the Amazon SDK jar.
- Always create a single `BillingServiceManager` in the `Application` class and reuse it.
- Always call `billing.onActivityResume(this)` in every screen's `onResume`.
- Set the listener with `setPurchaseListener(this, ...)` in `onCreate`.
- Treat `onPurchaseSuccess` as the only place to unlock content. Never unlock on button tap.
- Never unlock on `onPurchasePending`.
- Ignore `error.isCancellation`; show `error.message` for other errors.
- Show price text from `CommonProductDetails` (`regularPrice`, `appliedOffer`, `freeTrialPeriod`, `discountPercent`). Do not hardcode prices.
- Build a plan picker from `product.basePlans` when a subscription has several base plans.
- Register consumable ids with `setConsumableProductIds` before `startConnection()`.
- Do not remove a user's premium state when `restorePurchaseResult()` fails.

## 17. Versions

| Version | Notes |
|---|---|
| 1.2.1 | Logs what Play returned for each product query and when billing connects. No behaviour change from 1.2.0 |
| 1.2.0 | Version constant, `BillingConfig` (managed and manual modes), activity lifecycle handling, structured errors, `queryProductsResult`, Amazon pending purchases and per-status errors, single-purchase guard |
| 1.0.0 | Multiple base plans and offers |
