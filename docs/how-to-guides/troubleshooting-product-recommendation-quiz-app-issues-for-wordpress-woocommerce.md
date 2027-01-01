---
icon: material/wordpress
description: "Comprehensive troubleshooting guide for RevenueHunt quiz app issues on WordPress/WooCommerce."
---

# Troubleshooting Product Recommendation Quiz App Issues for WordPress / WooCommerce

WordPress and WooCommerce stores are heavily customized, so another plugin or a server setting can stop the app from reaching your store. This page lists the errors that come up most often, and what fixes each one.

Start with the number in the error message. A `401` and a `403` have different causes, and the fix for one does not solve the other. The new admin describes the cause in words, so follow the instructions in the message.

## The app gets a 401 error

!!! example "Error messages"

    We tried connecting to your WooCommerce API to sync the "products", but got a status 401

    Sorry, you cannot list resources.

    The following status was returned: 401

The app uses a WooCommerce API key to access your store. A `401` usually means that this key was deleted or no longer works. Adding an IP address to an allowlist does not fix it. Authorize the app again, so that it gets a new key.

1. **Log in to WordPress as an administrator.** Use your live site, not a staging copy. Other roles, such as `Shop manager`, cannot reconnect the app.

2. **Copy this address into a text editor.**

    ```
    https://yourstore.com/wc-auth/v1/authorize/?app_name=Product%20Recommendation%20Quiz&scope=read_write&user_id=yourstore.com&return_url=https%3A%2F%2Fyourstore.com%2Fwp-admin%2Fadmin.php%3Fpage%3Dprqfw&callback_url=https%3A%2F%2Fapi.revenuehunt.com%2Fapi%2Fv1%2Fwoocommerce%2Fcreate%3Fprq_v2%3D1
    ```

3. **Replace `yourstore.com` with your domain in all three places.** Your domain is the part between `https://` and `/wp-admin` when you are in your WordPress admin. Keep the `www.` if your browser shows it.

4. **Open the edited address in the same browser.** WooCommerce asks you to share credentials with `api.revenuehunt.com`.

5. **Click `Approve` once.** The app can take up to a minute to open. If you see an error, wait a minute and open the address again.

6. **Run a manual sync.** See [How to Import Your Catalog](/how-to-guides/sync-catalog/). In the new admin, click `Sync now` in `Settings > Catalog`.

!!! info "Your quizzes stay the same"

    The new key connects to your existing account. Your quizzes and their settings do not change.

!!! info "Where to find the key"

    WooCommerce lists its keys in `WooCommerce > Settings > Advanced > REST API`. The description of the app's key starts with `Product Recommendation Quiz`. If a key is there and you still get a `401`, follow the same steps to give the app a new one.

    If the error comes back with the new key, work through [The app cannot reach your store](#the-app-cannot-reach-your-store).

## The app gets a 403 error

!!! example "Error messages"

    We tried connecting to your WooCommerce API to sync the "products", but got a status 403

    The following status was returned: 403

    A firewall or security service in front of your store (such as Cloudflare or a security plugin) is blocking RevenueHunt.

Something in front of your store refuses the app's requests. It can be Cloudflare, a security plugin or your hosting provider. The app connects from the IP address `3.14.55.225`.

1. **If you use Cloudflare, search for `3.14.55.225` in `Security > Analytics > Events`.** The list shows whether Cloudflare blocked the app.

2. **If Cloudflare blocked the app, add an IP access rule for `3.14.55.225` with the action `Allow`.** You find these rules in `Security > Security rules > Create rule`. See [Create an IP access rule](https://developers.cloudflare.com/waf/tools/ip-access-rules/create/).

3. **If you use a WordPress security plugin, add `3.14.55.225` to its allowlist.** The log of the plugin shows whether it blocked the app.

4. **If the error stays, send this message to your hosting provider.**

    ```
    Requests from 3.14.55.225 to our store get a 403 error.
    Please check what blocks them, for example ModSecurity.
    Please allow GET, POST, PUT and DELETE requests
    from this address to:
    /wp-json/wc/v3/
    /wp-json/prq/v3/
    ```

5. **Run a manual sync.** See [How to Import Your Catalog](/how-to-guides/sync-catalog/). In the new admin, click `Sync now` in `Settings > Catalog`.

6. **In the new admin, open the `Storefront` page.** If a published quiz is missing from your store, the app tries to send it again. If you see a warning, follow its instructions.

!!! info "You do not see IP access rules in Cloudflare"

    Cloudflare shows this option only if your site already has an IP access rule. Without it, look at the `Service` field of the blocked request in `Security > Analytics > Events`.

    - **`Bot Fight Mode`:** turn it off in `Security > Settings`. A custom rule cannot skip it. Turning it off removes this protection from your whole site.
    - **Any other service:** add a custom rule for `3.14.55.225` with the action `Skip`. See [Configure a rule with the Skip action](https://developers.cloudflare.com/waf/custom-rules/skip/).

!!! info "Products sync, but the quiz does not reach your store"

    The new admin sends each published quiz to your store as HTML code. A security filter can accept the product sync and still block the quiz. Tell your hosting provider when you published the quiz, so that they can find the request in their log.

## The app cannot reach your store

!!! example "Error messages"

    An error occurred in the request and at the time were unable to send the consumer data.

    We tried checking the connection with your WooCommerce API, but was unsuccessful.

    We tried fetching the product varaitions via the WooCommerce API, but was unsuccessful.

Work through these in order.

1. **Outdated WooCommerce.** The store needs a version later than WooCommerce 3.5.
2. **Outdated plugin.** Download the latest version of the app.
3. **No valid HTTPS or SSL certificate.** The app connects only to a store with a valid certificate. A self-signed, expired or mismatched certificate blocks the connection. Install and activate a valid certificate for your store's domain.
4. **Site not publicly reachable.** Remove password protection, and any coming soon plugin that blocks public access.
5. **Caching plugin.** Disable your caching plugins one at a time to find the one at fault.
6. **Server configuration.** If nothing above helps, your server may be stripping the `Authorization` header.
7. **Security settings.** Check your store and hosting security settings for a rule that conflicts with the app. Allow the IP address `3.14.55.225`.
8. **Another plugin.** Deactivate the other plugins temporarily, then try granting access again.
9. **Cloudflare cache.** Exclude the WooCommerce API endpoint `/wp-json/wc/v3/` from the cache, or switch on the Cloudflare developer mode to bypass it temporarily. See the [Cloudflare cache documentation](https://developers.cloudflare.com/cache/).

![how to troubleshoot wordpress woocommerce image1](/images/how_to_troubleshoot_wordpress_woocommerce_image1.webp)

If none of those work, these are the advanced fixes.

1. **Review the header settings in your caching plugin.**
2. **Generate a new LetsEncrypt certificate.**
3. **Point a subdomain straight at your server, bypassing the Cloudflare CDN proxy.**
4. **Switch to a basic WooCommerce theme, such as Storefront, for the first connection.**
5. **Add `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` to your `.htaccess` file.**

!!! note "CAFE24 hosting"

    On CAFE24, disable the `SPAM Shield` function.

## The app cannot authenticate

!!! example "Error messages"

    It seems that something is interfering with your WordPress Rest API. This needs to be fixed in order to grant access to this plugin.

    Missing parameter app_name

    404 Not Found – the requested URL was not found on this server

1. **WPML or Polylang conflict.** Deactivate WPML or Polylang, authenticate the plugin, then reactivate it.

    !!! warning "Polylang cannot be used alongside the app"

        As of November 2024, Polylang and the Product Recommendation Quiz app cannot run together.

2. **Incorrect callback URL.** Replace `%2F` with `/` in the URL, or remove an extra `/wp/` from it.

3. **WooCommerce on a subpage.** Drop the page from the URL. Use `https://yourstore.com/wc-auth/v1/authorize/...` rather than `https://yourstore.com/shop/wc-auth/v1/authorize/...`, even when the first one is the real path to your store.

4. **Site not live.** The app needs a live, publicly reachable site. It cannot work behind an under construction plugin, and it cannot work in a local environment.

5. **WordPress REST API broken.** Visit `https://yourstore.com/wp-json/` to test it. A "Not Found" error points at your WordPress installation, not at WooCommerce. A developer will have to investigate.

## The API returns HTML instead of JSON

!!! example "Error messages"

    The following REST API endpoint is returning a valid JSON but the returned content-type is text/html instead of the expecred application/json.

1. **Wrong content type.** The site returns JSON, but encoded as `text/html` rather than `application/json`. That comes from your store or server settings, and another plugin can cause it too. Ask your developer to correct it.

![how to troubleshoot wordpress woocommerce image2](/images/how_to_troubleshoot_wordpress_woocommerce_image2.jpg)

## The plugin triggers a fatal error when activated

!!! example "Error messages"

    Plugin could not be activated because it triggered a fatal error. Fatal error: Cannot redeclare prq_set_token() (previously declared in…)

1. **Both plugins are active.** Deactivate the WordPress plugin, `Product Recommendation Quiz for ecommerce`, before you activate the WooCommerce extension, `Product Recommendation Quiz for WooCommerce`.

    !!! info "Nothing is lost when you deactivate"

        Your quizzes and responses live on the RevenueHunt servers, not in the plugin.

![how to troubleshoot wordpress woocommerce image3](/images/how_to_troubleshoot_wordpress_woocommerce_image3.png)

## The plugin does not have a valid header

!!! example "Error messages"

    The plugin does not have a valid header

1. **Cached plugin list.** Your plugin list may be held in whatever WP Object Cache your site uses. See [this fix for the invalid header error](https://scotty-t.com/2011/03/28/fix-for-the-plugin-does-not-have-a-valid-header/).
2. **Wrong folder structure.** The plugin's main file has to sit directly in `wp-content/plugins/`.
3. **PHP file headers.** A PHP file inside the plugin whose header resembles the main plugin file's mandatory header confuses WordPress. See [how to fix the invalid header error](https://chattymango.com/how-fix-wordpress-error-plugin-not-valid-header/).
4. **A `/trunk` directory.** Remove `/trunk`, or activate the plugin from the plugin list. See [this WordPress support thread](https://wordpress.org/support/topic/the-plugin-does-not-have-a-valid-header-solution/).
5. **Outdated plugin.** Download the latest version of the app.
6. **Both plugins installed.** Deactivate and remove the WooCommerce extension before you install the WordPress plugin, or the other way round.

!!! tip "If none of these solve it"

    The cause is probably specific to your site. Ask your developer or your hosting provider to read the server logs for clues. The support team can do little in these cases.

---

This article lists the errors that stop the RevenueHunt app working on WordPress or WooCommerce, and what fixes each one.
