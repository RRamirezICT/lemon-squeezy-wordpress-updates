=== Update Lifeline ===
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Keeps updates working for WordPress plugins and themes you sold with Lemon Squeezy, without your customers changing anything.

== Read this first ==

**This plugin has not been tested with a real Lemon Squeezy store.** The import was built from the public documentation of its API and tested against a local imitation of it. Run the simulation first: it reads your whole store, changes nothing, and tells you what it found and what does not match the documentation. Do not switch until its report looks right.

**Import before March 31, 2027.** Lemon Squeezy says that license keys and files will not be accessible after that day. What you have not imported or downloaded by then may be lost.

What was tested: a WordPress site with the official updater example, unmodified except for its address and a license key, found, downloaded and installed a new version from a second site running this plugin, while api.lemonsqueezy.com was blocked. A theme did the same with a simple updater written for the test, because Lemon Squeezy publishes no example for themes.

Update Lifeline is not affiliated with, endorsed by or supported by Lemon Squeezy. The name is used only to say what this plugin is compatible with.

== What it does ==

If you sell a WordPress plugin or theme and use the official Lemon Squeezy plugin for updates, the copies on your customers' sites do not ask Lemon Squeezy for updates. They ask your site, at `/wp-json/lsq/v1/update`, and your site asks Lemon Squeezy. Lemon Squeezy says that hosted license keys and files will not be accessible after March 31, 2027.

Update Lifeline answers on that same address with its own data:

* It imports your products, variants, license keys and activations.
* You upload the ZIP of each version, and it is delivered through a signed link that expires.
* License keys can be activated and deactivated at the same addresses as before.
* You can search, create, change, disable and enable keys.
* Your new billing system can create, renew and disable keys.

== What it does not do ==

* It does not help copies that call `api.lemonsqueezy.com` directly, for example to validate a license. Those need a new version of your product. If they also get their updates through your site, this plugin can deliver that version. Do it while they still work.
* It does not take payments, renew subscriptions or send emails.
* It does not import your ZIP files, orders or customers. Upload the current ZIP of each product yourself, and download everything you need from Lemon Squeezy before it closes.
* It does not import plan changes made in subscriptions. Each key gets the product and variant of its original order, as in the official updater.

== How to switch ==

1. Back up your database.
2. Install and activate this plugin. While the official plugin is active, it keeps answering your customers and this one waits.
3. In Update Lifeline > Import, save an API key from Lemon Squeezy and press Simulate. Read the report.
4. Press Import. Keep the page open. If it stops, press Continue.
5. If some keys need review, decide about them in License keys > Needs review. They are the ones for which Lemon Squeezy did not send a readable activation limit, expiry date or status. They do not work until you decide, one by one or all together. If some keys have no product, open them and choose one. Without a product they get no updates.
6. In Products and versions, upload the current ZIP of each product. Its folder must have the same name as in the copies your customers have. If two variants use different folders, upload each one to its variant.
7. In Checks and settings, try a few license keys.
8. Import once more, to bring the latest sales, and then deactivate the official plugin.
9. Press Check now. Every line should be green. Your site must use HTTPS: with http:// license keys and ZIP files travel without encryption.
10. Delete the API key from the Import tab when you no longer need it.

If your pages use the checkout blocks of the official plugin, look at them after deactivating it.

= Importing more than once =

Each import brings what changed in Lemon Squeezy: renewals, limits, refunds. It keeps only the fields you changed here, and the report counts them. A key disabled in Lemon Squeezy is disabled here too, unless you had enabled it again on purpose. To follow Lemon Squeezy again in one field, open the key and mark it under "Changed here".

Keys that are no longer in Lemon Squeezy are listed in the report and keep working. Disable the ones that should not.

= When customers see an update =

An installed copy remembers the last answer for up to 24 hours, so a new version can take that long to appear.

== How to go back ==

Activate the official Lemon Squeezy plugin again. It takes the addresses back at once and your data here stays. This only helps while Lemon Squeezy works: after it closes, the official plugin has nothing to answer with, so there is no way back. Keys and activations created here in the meantime do not exist in Lemon Squeezy.

== Backups ==

After the switch, this site has the only working copy of your license keys. Back up:

* The database, with the tables whose name contains `update_lifeline` and the `options` table.
* The folder `wp-content/uploads/update-lifeline`.

The files in that folder are your ZIPs. Their names end in `.php` on purpose: that way a visitor who opens one gets nothing, also on servers such as nginx that ignore `.htaccess`. A security scanner may warn about them. If it deletes or quarantines them, downloads fail until you upload the versions again.

To keep them outside the public folder, add this to `wp-config.php` before uploading any version:

`define( 'UPDATE_LIFELINE_DIR', '/home/you/private/update-lifeline' );`

Deleting the plugin keeps all license data, unless you mark the option to delete it in Checks and settings. The saved API key is always deleted.

== Differences with the official plugin ==

* `validate` answers that your site is ready. As in the official plugin, it does not check a license key. It no longer returns your Lemon Squeezy user.
* Customer names, emails and customer numbers are not imported, so those fields are empty in the answer of `activate`.
* Download links last 48 hours instead of one, because installed copies can wait up to 24 before using them. They stop working when the key is disabled or expires.
* `products` and `stores`, used by the checkout blocks of the official plugin, are not offered.

== Billing system ==

Create a secret in Checks and settings and send it in the `X-Update-Lifeline-Secret` header, always over HTTPS. Both addresses accept a JSON object with POST.

`/wp-json/update-lifeline/v1/keys` creates a key.

* `product_id`: required. `variant_id`: optional.
* `activation_limit`: 1 if you do not send it. 0 means unlimited. `null` is refused, so a mistake in your system does not give unlimited keys.
* `expires_at`: a date such as `2027-12-31T23:59:59Z`. Without it the key never expires.
* `reference`: your order number, for example. Sending the same one again returns the same key, so a repeated notification does not create two.
* `license_key`: only if you want to choose its text.

`/wp-json/update-lifeline/v1/keys/update` changes a key, found by `license_key` or `reference`. Send one or more of `expires_at`, `activation_limit` and `disabled`.

== For developers ==

The filter `update_lifeline_update_response` changes the answer of `/wp-json/lsq/v1/update`. Use it if your product expects more data than the official plugin sent, for example a `license` object:

`add_filter( 'update_lifeline_update_response', function ( $body, $status, $license ) {
	$body['license'] = array(
		'valid'   => 200 === $status,
		'expires' => $license ? $license['license_key']['expires_at'] : null,
	);
	return $body;
}, 10, 3 );`

* `$body`: the answer, sent as JSON.
* `$status`: 200, or the error status. It cannot be changed.
* `$license`: the blocks `license_key` and `meta`, with the same fields as in the answer of `activate`, or `null` if the key does not exist. It includes the full key and also comes for disabled and expired keys.

== Security ==

* This plugin does not limit how many license keys someone can try. The keys made by Lemon Squeezy and by this plugin are too long to guess. If you import or write short keys, limit the requests to `/wp-json/lsq/v1/` in your server or firewall.
* Anyone with a valid license key can download the ZIP, as before.

== Privacy ==

This plugin stores license keys, order numbers, and the name of the site or device of each activation. It sends nothing to its authors. It only connects to Lemon Squeezy when you import, and to your own site when you press Check now.

Installed copies send their license key in the address of each request, as they did before. Your web server may write those addresses in its access log.

== Not tested ==

* A real Lemon Squeezy store.
* Multisite networks, page caches and security plugins that limit the REST API. Press Check now to find problems on your site.
* Copies with an updater different from the official example, apart from the simple one for themes mentioned above.

== Help ==

Write to roberto_carlos16@outlook.es. Include the report of the Import tab and the result of Check now. They have no license keys, names or emails. Do not send license keys or your API key.

== Changelog ==

= 1.0.1 =
* A missing or unreadable activation limit, expiry date or status no longer gives an unlimited key. Those keys wait for your review.
* Changing one field of a key no longer stops the import from updating the others, and refunds always arrive.
* A ZIP with another folder is refused whenever some customer could get both.
* The report lists the keys that are no longer in Lemon Squeezy and the changes it kept.
* More date formats are understood.
* A plugin that filters the REST API no longer keeps Update Lifeline from answering, and Check now names the real cause of a problem.
* The Import tab says where to ask for help.
* Search accepts every alphabet. An empty ZIP is refused cleanly.
* The billing addresses refuse a null activation limit.
* New filter `update_lifeline_update_response`.
* Update from 1.0.0: if Check now asks for it, import again.

= 1.0.0 =
* First version.
