---
description: "Learn how to integrate TikTok Pixel with your RevenueHunt quiz to track user interactions and improve TikTok ads performance."
icon: material/music-note-outline
---

# How to Integrate TikTok Pixel with Quiz

The TikTok Pixel records what customers do in your quiz, so you can measure your TikTok ads against it.

??? question "What is the TikTok Pixel?"

    A piece of code you place on your website. It records what customers do in the quiz, and TikTok reports that back against the ads that brought them there.

## Link the quiz to your TikTok Pixel

=== "Shopify"

    !!! warning "This integration is in beta"

        It is not switched on for every store yet. [Contact customer support](/how-to-guides/contact-customer-support/) to ask for it.

    RevenueHunt makes the connection for you. The first two steps get your store ready, and the third asks support to finish it.

    1. **Set up the TikTok Pixel in your Shopify store.** Follow the [TikTok setup guide for Shopify](https://ads.tiktok.com/help/article/shopify-set-up-guide), which puts the Pixel on your website.

    2. **Publish the quiz on a page of its own.** Pixel tracking works best that way. See [how to embed an inline quiz on your store](/how-to-guides/publish-quiz-inline/#embed-an-inline-quiz-on-a-dedicated-landing-page).

    3. **[Contact customer support](/how-to-guides/contact-customer-support/) and ask for your TikTok Pixel to be connected to the quiz.**

    4. **Once support confirms the connection, take the quiz and check the events reach TikTok Ads Manager.**

    !!! info "Events need the customer's consent"

        The quiz sends events to your TikTok Pixel only after the customer accepts marketing cookies. The customer must also allow the sale of their data, and a browser that sends a Global Privacy Control signal blocks the events.

        Anything the customer did in the quiz before they consented is not sent later. Expect fewer events than quiz responses in markets where customers often decline cookies. Orders are still attributed to the quiz in the app's own analytics.

=== "Shopify (Legacy)"

    !!! note "Not part of this version"

        The TikTok Pixel integration runs on the Built for Shopify version only.

        To send TikTok events yourself, call the TikTok Pixel from a [callback function](/how-to-guides/use-callback-function/) on the page that holds the quiz. [How to integrate Meta Pixel with quiz](/how-to-guides/integrate-meta-pixel/) shows the same pattern with the Meta Pixel.

=== "WooCommerce"

    !!! note "Not part of this version"

        The TikTok Pixel integration runs on the Built for Shopify version only.

        To send TikTok events yourself, call the TikTok Pixel from a [callback function](/how-to-guides/use-callback-function/) on the page that holds the quiz. [How to integrate Meta Pixel with quiz](/how-to-guides/integrate-meta-pixel/) shows the same pattern with the Meta Pixel.

=== "Magento"

    !!! note "Not part of this version"

        The TikTok Pixel integration runs on the Built for Shopify version only.

        To send TikTok events yourself, call the TikTok Pixel from a [callback function](/how-to-guides/use-callback-function/) on the page that holds the quiz. [How to integrate Meta Pixel with quiz](/how-to-guides/integrate-meta-pixel/) shows the same pattern with the Meta Pixel.

=== "BigCommerce"

    !!! note "Not part of this version"

        The TikTok Pixel integration runs on the Built for Shopify version only.

        To send TikTok events yourself, call the TikTok Pixel from a [callback function](/how-to-guides/use-callback-function/) on the page that holds the quiz. [How to integrate Meta Pixel with quiz](/how-to-guides/integrate-meta-pixel/) shows the same pattern with the Meta Pixel.

=== "Standalone"

    !!! note "Not part of this version"

        The TikTok Pixel integration runs on the Built for Shopify version only.

        To send TikTok events yourself, call the TikTok Pixel from a [callback function](/how-to-guides/use-callback-function/) on the page that holds the quiz. [How to integrate Meta Pixel with quiz](/how-to-guides/integrate-meta-pixel/) shows the same pattern with the Meta Pixel.

---

This article explains how to get the TikTok Pixel connected to your quiz. It also covers the versions that have no integration of their own.