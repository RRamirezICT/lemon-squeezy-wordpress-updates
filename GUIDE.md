# WordPress plugin updates after Lemon Squeezy: a migration guide

For developers who sell WordPress plugins or themes with Lemon Squeezy license keys.

We sell one of the options below, [Update Lifeline](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/). You can use this guide without it, and some of the other options are free. We are not affiliated with Lemon Squeezy or any product listed here.

Last checked: December 21, 2026.

## The dates

- Lemon Squeezy [stops processing payments on March 31, 2027](https://www.lemonsqueezy.com/blog/saying-goodbye-to-lemon-squeezy).
- After that date, license keys, files and links hosted on its platform [will become inaccessible](https://docs.lemonsqueezy.com/migration/digital-fulfillment).
- It [recommends](https://docs.lemonsqueezy.com/migration) starting your migration by mid-January 2027.

[The digital fulfillment page](https://docs.lemonsqueezy.com/migration/digital-fulfillment), in the prompt it offers for coding agents, includes the License API in what will become inaccessible after that date. We found no mention of WordPress updates on those pages. Plan as if they stop on that date too.

## Which case are you?

Search the code of the plugin you sell for these two texts:

| You find | What it means |
| --- | --- |
| `lsq/v1` | **Case A.** Installed copies ask your own site. Your site asks Lemon Squeezy |
| `api.lemonsqueezy.com` or `/v1/licenses/` | **Case B.** Installed copies ask Lemon Squeezy directly |
| Both | For example, the updater uses your site but the license screen calls Lemon Squeezy. Read both cases |
| Neither | Look for the address your updater calls. It may be built from several parts |

Look at the versions your customers have installed, not only at your latest code.

You can also check your site from outside. Open `https://your-site.com/wp-json/` and search the page for `lsq`. If `lsq/v1` is there, your site offers that address. It does not prove that your product uses it. [The free checker](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/) does the same thing.

### Why the difference matters

In case A, the path of an update is:

```text
installed copy -> your-site.com/wp-json/lsq/v1/update -> official plugin -> Lemon Squeezy
```

You control the second step. If something else answers at that address, installed copies do not need to change.

In case B, the first step already belongs to Lemon Squeezy. Only a new version of your product can change it, and your customers must install it.

## What breaks and what does not

This comes from reading the [official plugin](https://github.com/Make-Lemonade/lemonsqueezy-wp) and its [updater example](https://github.com/Make-Lemonade/lemonsqueezy-wp-updater-example). Your code may be different.

**Expect these to stop:**

- Updates through `lsq/v1/update`. The official plugin asks Lemon Squeezy about the key and the file every time.
- Activating and deactivating keys through your site, for the same reason.
- Every direct call to `api.lemonsqueezy.com`.
- Download links that point to Lemon Squeezy.

**These should continue:**

- Copies already installed, unless your code turns features off when a license check fails. Check this now.
- Updates of a free version hosted on WordPress.org.

**The failure is quiet.** When the official example gets no valid answer, it reports that there is no update. Your customer sees no error, and you may not hear about it.

## Do this first, whatever you choose

1. **Save your files.** Download the current ZIP of every product.
2. **Save your keys and activations.** Lemon Squeezy lists them through its API: [license keys](https://docs.lemonsqueezy.com/api/license-keys/list-all-license-keys) and [activations](https://docs.lemonsqueezy.com/api/license-key-instances/list-all-license-key-instances). They contain customer data, so store them encrypted and never commit them to Git.
3. **Decide what your product does when the license service does not answer.** Avoid locking out customers who paid.
4. **In case B, publish an update early** with an address on a domain you control. You can then change provider without another update.
5. **Test with an old copy.** Install a version your customers really have, use a key of your own, and check that it finds and installs the next version.

The official example remembers a good answer for 24 hours and a failed one for 10 minutes. Take that into account when you test.

## Options compared

From each project's own pages, read on December 21, 2026. We have not tested the other products. Prices change, so check the links.

| Option | Price | Your existing keys | Installed copies in case A |
| --- | --- | --- | --- |
| [LemonKeys](https://lemonkeys.io/) | Free self-hosted (AGPL-3.0), or [from €9 per month](https://lemonkeys.io/pricing) | Imports keys and activations | Needs an update of your product. We found no mention of WordPress updates |
| [Keypost](https://github.com/GanymedeNil/Keypost) | Free, MIT. You pay for your server | Imports keys, activations and files | Needs an update, or the untested idea below |
| [WP Licenser](https://purethemes.net/wordpress-licenser/) | $179 once | Its page does not mention importing from Lemon Squeezy. Ask first | Needs an update with its own client code |
| [Easy Digital Downloads](https://easydigitaldownloads.com/docs/migrating-from-lemon-squeezy/) | [$299.50 the first year, then $599](https://easydigitaldownloads.com/pricing/), in the plan with Software Licensing | Keeps keys with a code snippet. Activations start at zero | Needs an update, which must also activate each site |
| [Freemius](https://freemius.com/help/documentation/migration/migrating-from-lemon-squeezy-to-freemius/) | [3.8% + $0.50 per sale](https://freemius.com/pricing/), plus 2.3% for WordPress, plus gateway fees | Keeps keys. In a [self-service migration](https://freemius.com/help/documentation/migration/self-service-migration/), activations start at zero | Needs an update with its SDK or API |
| Write it yourself | Your time | You import them | Can keep working, if you answer at the same address |
| [Update Lifeline](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/) (ours) | $79 once | Imports keys and activations | Built to keep working. Not tested with a real store |

### When each one fits

**LemonKeys** if you are in case B, or if you also sell desktop or web apps. It copies the Lemon Squeezy License API, so you change the address and keep the rest. It also creates keys for sales on Stripe, Paddle, Polar and Dodo Payments.

**Keypost** if you are moving to Stripe and can run a server. It covers keys, files, emails and a customer area at no cost.

**WP Licenser** if you are starting again and want licensing, updates, trials and payment webhooks inside WordPress. Its authors describe it as a boilerplate that you connect to your product.

**Easy Digital Downloads** if you want the whole store on your WordPress site. Its guide says that Lemon Squeezy subscriptions cannot be moved into it, so each subscriber has to renew once.

**Freemius** if you want one company to handle payments, taxes, licenses and updates, and you accept a fee on each sale. Its team manages the migration for free, and it offers new customers 0% platform fees for three months on up to $10,000 in sales.

**Write it yourself** if you are in case A, have few products and are comfortable with the WordPress REST API. See the next section. For keys, files and a customer portal outside WordPress, Lemon Squeezy publishes [a prompt for coding agents](https://docs.lemonsqueezy.com/migration/digital-fulfillment).

**Update Lifeline** if you are in case A and want to solve it on the site you already have, without another server. It does not take payments or send emails.

### An idea to test: the official plugin with another server

The official plugin, in version 1.4.3, takes its API address from [a constant called `LSQ_API_URL`](https://plugins.svn.wordpress.org/lemon-squeezy/tags/1.4.3/lemonsqueezy.php). You can define it in `wp-config.php`. Keypost says it reproduces the Lemon Squeezy API, including the license key and file routes that the updater uses.

So you may be able to keep the official plugin, point it to your own Keypost server and leave installed copies unchanged. **We found this by reading the code and have not tested it.** Try it on a copy of your site first.

## Write it yourself: the answer installed copies expect

Installed copies that use the official example send:

```text
GET https://your-site.com/wp-json/lsq/v1/update?license_key=THE-KEY
```

They expect status 200 and JSON like this:

```json
{
  "success": true,
  "error": "",
  "error_code": "",
  "update": {
    "version": "1.2.0",
    "tested": null,
    "requires": null,
    "author": "Your store",
    "author_profile": "https://your-site.com",
    "download_link": "https://your-site.com/a-link-that-expires",
    "trunk": "https://your-site.com/a-link-that-expires",
    "requires_php": null,
    "last_updated": null,
    "sections": {
      "description": "What your plugin does",
      "changelog": "What is new"
    }
  }
}
```

Things to get right:

- **Refuse bad keys** with a status other than 200, such as 401. Check that the key exists, has not expired and is not disabled.
- **Make the download link work without a login,** because WordPress downloads the ZIP directly.
- **Let the link live for more than 24 hours.** An installed copy can keep the answer for that long before using it.
- **Protect the ZIP.** Nobody should be able to download it by guessing its address.
- **Keep the folder name** inside the ZIP the same as in installed copies.
- **Turn off the official plugin when you switch,** because both would use the same address.
- **Do not let a cache store these answers.**

If your product also activates keys through your site, you need `activate` (`license_key`, `instance_name`) and `deactivate` (`license_key`, `instance_id`) under the same path. The [official controller](https://plugins.svn.wordpress.org/lemon-squeezy/tags/1.4.3/src/class-lsq-rest-controller.php) shows their answers.

## What to know about ours

- **It has not been tested with a real Lemon Squeezy store.** The import was tested against a local imitation of its API. A simulation lets you check your own store without changing your license data.
- It only helps in case A. In case B you need to publish an update before Lemon Squeezy closes.
- You upload your ZIP files by hand.
- It does not take payments, renew subscriptions or send emails.
- It is GPL, so whoever has a copy may share it. We charge for the ready-to-install package and the help.

## Corrections

If something here is wrong or out of date, open an issue. Do not include license keys, API keys or customer data.
