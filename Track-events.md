
Each Event contains bundleId, bundleVersion, appName, deviceId, with the following default values:

| Key           | Default Value                         |
| ------------- | ------------------------------------- |
| bundleId      | Bundle Identifier                     |
| bundleVersion | CFBundleShortVersionString            |
| appName       | CFBundleDisplayName (or CFBundleName) |
| deviceId      | IDFA (or "${IDFV}-IDFV")              |

You can set these values by yourself:

```swift
OmniSegment.setBundleId("bundleId")
OmniSegment.setBundleVersion("bundleVersion")
OmniSegment.setAppName("appName")
OmniSegment.setDeviceId("deviceId")
```

> Note: Setting these values will override the default values.

### Track event

Will send a event to OmniSegment server.

```swift
OmniSegment.trackEvent(.search(label: "..."))
```

### Make a event

You can use build-in events including custom event:

```swift
let buildInEvent = OSGEvent.search(label: "...")
let customEvent = OSGEvent.custom(action: "...", value: "...")
```

#### Build-in events

| Event Name            | Static function                                                                |
| --------------------- | ------------------------------------------------------------------------------ |
| App Open              | appOpen()                                                                      |
| App Unsubscribe       | appUnsubscribe()                                                               |
| Product Impression    | productImpression(\_ products: `[OSGProduct]`)                                 |
| Product Click         | productClicked(\_ products: `[OSGProduct]`)                                    |
| Add to Cart           | addToCart(\_ products: `[OSGProduct]`)                                         |
| Remove from Cart      | removeFromCart(\_ products: `[OSGProduct]`)                                    |
| Checkout              | checkout(\_ products: `[OSGProduct]`)                                          |
| Purchase              | purchase(\_ transactionId: `String`, revenue: `Int`, products: `[OSGProduct]`) |
| Refund                | refund(\_ transactionId: `String`, revenue: `Int`, products: `[OSGProduct]`)   |
| Complete Registration | completeRegistration(label: `[String: Any]`) `email, regType is accepted`      |
| Search                | search(label: `[String: Any]`) `search_string is accepted`                     |
| Custom Event          | custom(action: `String`, value: `String`)                                      |

#### Event Properties

| Property Name         | Type          | Description                                        |
| --------------------- | ------------- | -------------------------------------------------- |
| userId                | String        | User ID. Default is the uid you set before.        |
| deviceId              | String        | Device ID. If not set, will use default value      |
| bundleId              | String        | Bundle ID. If not set, will use default value      |
| bundleVersion         | String        | Bundle Version. If not set, will use default value |
| appName               | String        | App Name. If not set, will use default value       |
| source                | String        | Enum `web` or `app`, default is `app`              |
| location              | String?       | The page key where the event is triggered.         |
| locationTitle         | String?       | The page title where the event is triggered.       |
| products              | [OSGProduct]? | The products related to the event.                 |
| currencyCode          | String?       | The transaction currency code.                     |
| transactionId         | String?       | The transaction ID.                                |
| transactionRevenue    | Int?          | The transaction revenue.                           |
| transactionTax        | String?       | The transaction tax.                               |
| transactionShipping   | String?       | The transaction shipping.                          |
| transactionCouponCode | String?       | The transaction coupon.                            |
| label                 | String?       | Dictionary of event label.                         |
| value                 | String?       | Event value                                        |

Besides, you can add custom attributes to the event:

```swift
let exampleEvent = OSGEvent.search(label: "...")
exampleEvent.appendAttribute("key", value: "value")
exampleEvent.appendAttributes(["key1": "value1", "key2": "value2"])
```

> Note: Custom attributes will override the default attributes with the same key.

##### OSGProduct Properties

| Property Name | Type    | Description                                                   |
| ------------- | ------- | ------------------------------------------------------------- |
| id            | String  | Product ID.                                                   |
| name          | String  | Product Name.                                                 |
| price         | Int?    | Product Price.                                                |
| category      | String? | Product Category.                                             |
| brand         | String? | Product Brand. Use "," to separate multiple product brands.   |
| quantity      | String? | Product Quantity.                                             |
| variant       | String? | Product specifications, color, size, packaging quantity, etc. |
| sku           | String? | Product variant sku number.                                   |

Besides, you can add custom attributes to the event:

```swift
let exampleProduct = OSGProduct(id: "1", name: "product name")
exampleProduct.appendAttribute("key", value: "value")
exampleProduct.appendAttributes(["key1": "value1", "key2": "value2"])
```

> Note: Custom attributes will override the default attributes with the same key.

###### Example

```swift
let product = OSGProduct(id: "1", name: "product name")
product.price = 100
product.category = "category"
product.brand = "brand"
product.quantity = "1"
product.variant = "{\"color\": \"blue\"}"
product.sku = "sku"
```