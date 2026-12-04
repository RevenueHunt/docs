---
icon: material/diamond-stone
description: "RevenueHunt is now Built for Shopify with modern drag-and-drop quiz builder and powerful recommendations."
---

# RevenueHunt is now Built for Shopify

The RevenueHunt app now has a Built for Shopify version.

<div class="videoWrapper">
<iframe src="https://www.youtube.com/embed/MeWGbfCLnEw?si=ZXy4Q8tWkmwv5WRI" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

This version is a complete rebuild, made to give Shopify merchants a seamless, modern experience.

![shopifyv2_vid2](/images/shopifyv2_vid2.gif)

This guide covers the move from the legacy app to the Built for Shopify version. It lists the key differences between the two versions, shows you how to switch, and tells you where to report a problem.

!!! info "What is Built for Shopify?"

    Built for Shopify is Shopify's highest standard for app development. BFS apps are:

    - Natively optimized for Shopify

    - Faster, more secure, and scalable

    - Seamlessly integrated with Shopify admin

    When you switch to the Built for Shopify version of the RevenueHunt app, you upgrade to an app that performs better, works more intuitively, and is future-ready.

## Key feature improvements

### Core functionality

| Feature                         | Legacy App              | Built for Shopify |
|---------------------------------|--------------------------|---------------------------|
| Build Quizzes                   | ✅                       | ✅                        |
| Recommend Products & Variants  | ✅                       | ✅                        |
| Recommend Collections           | ❌                       | ✅ 👈                      |
| Fixed Recommendations           | ❌                       | ✅ 👈                      |
| Large Product Catalog Support   | ❌ (about 5K products, selective sync above that) | ✅ 👈 |
| Shopify Markets Support         | ❌                       | ✅ 👈                      |
| Add Product to Cart             | ✅                       | ✅                        |
| Send Result Emails              | ✅                       | ✅                        |

**Shopify Markets Support 🌍** - The BFS version now integrates with Shopify Markets, allowing multilingual and multi-currency quizzes. You can create separate quizzes for different languages and assign each quiz to a market, so customers see the quiz for their market.

![shopify markets support](/images/manual_shopifyV2_appsettings_markets_showall.png){width="500"}

**Flexible Recommendation System** - You now have full control with Fixed and Dynamic Recommendations. Dynamic: Tailored based on responses. Fixed: Manually chosen, the same for every customer. By Slot: Combine both approaches for even greater control.

**Recommend Entire Collections** - Now you can suggest whole collections instead of just individual products. Perfect for bundles, seasonal lines, or product types. Keeps content fresh with automatic collection updates.

### Improved design and publishing options

| Feature                    | Legacy App         | Built for Shopify    |
|----------------------------|--------------------|------------------------------|
| Quiz Embed                 | ❌ (iframe)        | ✅ (native block or popup) 👈 |
| Modern Templates           | ❌                 | ✅ 👈                          |
| In-App Customization       | ❌ (limited)       | ✅ (extensive) 👈              |
| Drag-and-Drop Builder      | ❌                 | ✅ 👈                          |
| Custom CSS/JS              | ✅                 | ✅                            |
| Mobile-Friendly            | ✅                 | ✅                            |

**Fully Native Store Integration** - No more iframes: your quiz is now fully embedded as a Shopify block or popup. Compatible with third-party apps, analytics, and checkout flows. Faster and more SEO/analytics friendly.

**Powerful Design System 🎨** - With the new Shopify-like Block Editor, you can add/reorder blocks for questions, results, product slots, HTML, etc. Customize typography, colors, buttons, layout, no code needed. This lets you create stunning quizzes that truly match your brand.

**New Drag-and-Drop Conditional Logic 👆🏼** - Design complex branching paths with ease using the visual interface for jump/skip logic. Intuitive system similar to Shopify's theme editor. Perfect for personalized journeys and advanced quiz flows.

![new drag and drop conditional logic](/images/manual_shopifyV2_quizbuilder_quizbuilder_conditionallogic.png)

### Integrations

| Integration                   | Legacy App | Built for Shopify |
|-------------------------------|------------|---------------------------|
| Shopify Discounts             | ✅         | ✅               |
| Product Metafields Sync       | ✅         | ✅                        |
| Subscriptions (Recharge)      | ✅         | ✅ (any subscription app)     |
| Google Analytics 4 (GA4)      | ✅         | ✅                        |
| Meta (Facebook) Pixel         | ✅         | ✅                        |
| Klaviyo Integration           | ✅         | ✅                        |
| Mailchimp Integration         | ✅         | ✅                        |
| ActiveCampaign Integration    | ✅         | ❌ (use Zapier or Webhooks) |
| HubSpot Integration           | ✅         | ✅                        |
| Omnisend Integration          | ✅         | ✅                        |
| Webhooks Support              | ✅         | ✅          |

The Built for Shopify version does not connect to ActiveCampaign directly yet. See [How to Send Leads to ActiveCampaign](/how-to-guides/send-leads-to-activecampaign/) for the Zapier, Webhooks and CSV routes.

## Switch between Legacy and Built for Shopify versions

!!! info "Why Switch to the Built for Shopify Version?"

    - ⚙️ Modern & Fast Interface: Built to feel like a natural extension of Shopify

    - 🧩 More Customization: Visual builder, native blocks, smart logic

    - 🌐 Shopify Markets Support: Perfect for global brands

    - 🛒 Flexible Recommendations: Products, variants, or entire collections

!!! info

    You do not need to rebuild anything from scratch: **you can import an existing Legacy quiz into the Built for Shopify app with the `Migrate from Legacy App` option**, which copies over your questions, choices, results pages, logic, and design. See [how to migrate a legacy quiz](/how-to-guides/migrate-shopify-legacy-quiz/) for the steps and the few settings that need a manual follow-up. You can also switch between the Legacy and Built for Shopify versions at any time.

1. **Open the [Shopify App Store listing](https://apps.shopify.com/product-recommendation-quiz-revenuehunt) and click `Add app`.**

2. **Grant the permissions that connect the app to your store.**

3. **In your Shopify admin, go to `Apps` and open `RevenueHunt Product Quiz Maker`.**

4. **Select `Switch to Built for Shopify` in the Shopify side menu.**

    ![how to switch from Legacy to BFS](/images/switch-to-bfs.png)

5. **Confirm the app access and permissions.**

!!! info "Already using the legacy app?"

    The app is already installed, so start at step 3.

!!! tip "Going back to the legacy version"

    Select `Switch to legacy app` in the Shopify side menu. Your progress is saved in both versions, and RevenueHunt continues to maintain the legacy app.

    See [Switch to legacy](/reference/dashboard/#switch-to-legacy).

!!! tip "Support"

    If you have problems or notice missing features, [report them to the RevenueHunt support team](/how-to-guides/contact-customer-support/).

---
This article explains what the Built for Shopify version of the RevenueHunt app is, and how to switch between the legacy and Built for Shopify versions.
