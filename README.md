# WordPress plugin updates after Lemon Squeezy

Do you sell a WordPress plugin with Lemon Squeezy license keys? Copies already installed on your customers' sites may stop receiving updates when Lemon Squeezy closes. This repository helps you find out and choose what to do.

Lemon Squeezy says that license keys, files and links hosted on its platform [will become inaccessible after March 31, 2027](https://docs.lemonsqueezy.com/migration/digital-fulfillment).

## Start here

Search the code of the plugin you sell:

- **`lsq/v1`**: installed copies ask your own site for updates. You can keep them working without changing them, if something else answers at that address.
- **`api.lemonsqueezy.com`**: installed copies ask Lemon Squeezy directly. Publish an update with a new address before it closes.

You may find both.

## What is here, free

- **[Migration guide](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/guide/):** what breaks, what does not, the options with their prices, and the exact answer your installed copies expect if you want to write your own solution. Also [in this repository](GUIDE.md).
- **[Checker](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/):** type your site and see if it offers `lsq/v1`. Your browser asks the site directly, and we do not receive the address.

## The paid option

We also sell [Update Lifeline](https://rramirezict.github.io/lemon-squeezy-wordpress-updates/), a WordPress plugin that answers at `lsq/v1` from your own database. $79, one-time payment.

Before you buy:

- **It has not been tested with a real Lemon Squeezy store.** The import was tested against a local imitation of its API. A simulation lets you check your own store without changing your license data.
- It only helps copies that call `lsq/v1` on your site.
- You upload your ZIP files by hand.
- It does not take payments or send emails.

The [plugin readme](plugin-readme.txt) lists all its limits.

**Why is the code not here?** The plugin is GPL. Buyers receive the full source and may use it, change it and share it, even publicly. We charge for the ready-to-install package, the tests we ran on it and help by email, so we do not publish the code ourselves. If you prefer a free solution, the guide lists several.

## Corrections

Open an issue if something is wrong or out of date. Do not include license keys, API keys or customer data. For help with a purchase, write to roberto_carlos16@outlook.es.

---

Independent project. Not affiliated with, endorsed by or supported by Lemon Squeezy, Stripe, Automattic or any product mentioned here.
