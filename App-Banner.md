# App Banner Integration

App Banner is a data-only API. The OmniSegment SDK selects eligible content and returns it to the host application. The host application owns parsing, rendering, user interaction, and removal of the native UI.

## Requirements

- OmniSegment Android SDK `1.1.0` or later.
- Android `minSdk 24` or later.
- An OmniSegment API key and TID.
- A `pageKey` and `bannerKey` configured with OmniSegment.
- An agreed JSON content schema between OmniSegment and the host application.

The `1.1.0` dependency graph includes `androidx.webkit:webkit:1.16.0`. Kotlin 1.8 consumers may encounter incompatible Kotlin metadata from transitive dependencies; validate the consumer project's dependency resolution before release.

Follow the [installation guide](Installation), then initialize the SDK once from `Application.onCreate()`:

```kotlin
import android.app.Application
import com.bebittech.omnisegment.OmniSegment

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        OmniSegment.initialize(this, "API_KEY", "TID")
    }
}
```

## Request content

`pageKey` identifies the current app screen. `bannerKey` identifies one banner slot on that screen. Both values must be non-empty and must match the values configured in OmniSegment.

The callback is asynchronous and runs on the Android main thread. Keep the returned `OSGBannerRequest` while the request is pending, and cancel it when the screen no longer needs the result.

### Kotlin

```kotlin
import com.bebittech.omnisegment.OSGBannerContentStatus
import com.bebittech.omnisegment.OSGBannerRequest
import com.bebittech.omnisegment.OmniSegment

private var bannerRequest: OSGBannerRequest? = null

fun loadBanner() {
    bannerRequest = OmniSegment.requestBannerContent("home", "top") { result ->
        bannerRequest = null

        when (result.status) {
            OSGBannerContentStatus.CONTENT -> {
                val delivery = result.delivery ?: return@requestBannerContent
                val contentJSON = delivery.contentJSON

                // Parse contentJSON using the schema agreed with OmniSegment,
                // then render the banner in the host application.
                renderBanner(contentJSON)

                // Call from the host application's actual UI lifecycle:
                // delivery.reportDisplayed() after the banner becomes visible.
                // delivery.reportClicked() from the banner click handler.
                // delivery.reportClosed() from the banner close handler.
            }

            OSGBannerContentStatus.NO_CONTENT -> removeBannerIfPresent()

            OSGBannerContentStatus.FAILED -> {
                handleBannerError(result.error?.code)
            }
        }
    }
}

fun stopLoadingBanner() {
    bannerRequest?.cancel()
    bannerRequest = null
}
```

Call `stopLoadingBanner()` from the screen's teardown lifecycle, such as `onStop()` or `onDestroyView()`, if a request is still pending. Do not cancel immediately after creating the request.

### Java

```java
import com.bebittech.omnisegment.OSGBannerContentDelivery;
import com.bebittech.omnisegment.OSGBannerContentStatus;
import com.bebittech.omnisegment.OSGBannerRequest;
import com.bebittech.omnisegment.OmniSegment;

private OSGBannerRequest bannerRequest;

private void loadBanner() {
    bannerRequest = OmniSegment.requestBannerContent("home", "top", result -> {
        bannerRequest = null;

        if (result.getStatus() == OSGBannerContentStatus.CONTENT) {
            OSGBannerContentDelivery delivery = result.getDelivery();
            if (delivery == null) {
                return;
            }

            String contentJSON = delivery.getContentJSON();
            renderBanner(contentJSON);

            // Call from the host application's actual UI lifecycle:
            // delivery.reportDisplayed() after the banner becomes visible.
            // delivery.reportClicked() from the banner click handler.
            // delivery.reportClosed() from the banner close handler.
        } else if (result.getStatus() == OSGBannerContentStatus.NO_CONTENT) {
            removeBannerIfPresent();
        } else {
            handleBannerError(result.getError() == null ? null : result.getError().getCode());
        }
    });
}

private void stopLoadingBanner() {
    if (bannerRequest != null) {
        bannerRequest.cancel();
        bannerRequest = null;
    }
}
```

`renderBanner`, `removeBannerIfPresent`, and `handleBannerError` are placeholders for host-application code; they are not SDK methods.

## Result contract

| Status | `delivery` | `error` | Meaning |
| --- | --- | --- | --- |
| `CONTENT` | Present | `null` | Eligible content was selected. Parse and render `delivery.contentJSON`. |
| `NO_CONTENT` | `null` | `null` | No eligible content is available. This is not an error. |
| `FAILED` | `null` | Present | The request failed. Inspect `error.code`. |

`contentJSON` is the selected template's opaque `options.content` JSON. The SDK validates that it is JSON but does not define or transform its fields. Do not depend on targeting, tracking, campaign, or template metadata being present.

## Reporting UI lifecycle events

| Method | Call timing |
| --- | --- |
| `reportDisplayed()` | After the rendered banner is actually visible to the user. |
| `reportClicked()` | From the host application's banner click handler. |
| `reportClosed()` | From the host application's banner close or dismiss handler. |

These methods are idempotent for each delivery. `reportClicked()` and `reportClosed()` also report displayed first if it has not already been reported. Receiving content alone does not report an impression.

## Errors

| Error code | Meaning |
| --- | --- |
| `INVALID_ARGUMENT` | `pageKey` or `bannerKey` is missing or blank. |
| `NOT_INITIALIZED` | `OmniSegment.initialize(...)` has not completed. |
| `NETWORK` | The content request failed because of a network error. |
| `TIMED_OUT` | The request did not complete within 30 seconds. |
| `INVALID_CONTENT` | The selected content or tracking payload is malformed. |
| `INTERNAL` | The SDK or JavaScript bridge encountered an unexpected failure. |

## Lifecycle rules

- Each call creates an independent request. Concurrent requests are supported.
- `cancel()` suppresses the callback only while the request is pending. It is safe to call more than once.
- Keep the delivery associated with the UI rendered from that delivery.
- Do not report displayed before rendering succeeds and the banner is visible.
- Treat `NO_CONTENT` as a normal empty state rather than a retryable error.
