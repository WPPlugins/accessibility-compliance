=== Accessibility Compliance by ACHECKS ===

Contributors:      achecks
Requires at least: 5.2
Tested up to:      7.2
Requires PHP:      5.6
Stable tag:        0.0.4
License:           Apache License 2.0
License URI:       https://www.apache.org/licenses/LICENSE-2.0
Tags:              accessibility, wcag, a11y, compliance, analytics

Companion plugin for the ACHECKS.org service: see your site's accessibility reports from AChecker, Lighthouse and Tingtun (PDFs) in WordPress.

== Description ==

Accessibility Compliance by ACHECKS is a companion plugin for WordPress users of ACHECKS.org, the leading web accessibility reporting solution.

Users require an active subscription to the ACHECKS service for their domain, which will run automated accessibility tests across the website and display the results within WordPress for your website administrators.

= Bringing the best of accessibility reporting to WordPress =

Accessibility Compliance by ACHECKS includes powerful features that make reporting on your website accessibility seamless.  Depending on your chosen plan, you will get:

* Web Reports for a Domain via AChecker
* PDF Reports for a Domain via Tingtun
* Lighthouse Mobile and/or Desktop

== External services ==

This plugin is the WordPress companion to the ACHECKS service (achecks.org), which scans websites for accessibility problems. It connects to ACHECKS to show the plans and your site's reports, and to Google Fonts for its icons. It sends nothing until an administrator opens one of the plugin's own pages.

= ACHECKS, from your website's server =

* When an administrator opens the plugin's Dashboard, WordPress requests this site's scan results from `https://achecks.org/api/v1/domain/`. The request carries the site's host name (for example example.com), the page number of the results list, the site's home URL as the referrer, the connection key saved in the plugin's Settings, and the standard WordPress user agent, which contains the WordPress version and the site's address.
* When ACHECKS answers with a new connection key for the site, the plugin saves it in its Settings.

= ACHECKS, from the administrator's browser =

* When the Dashboard shows the plans, the browser asks `https://achecks.org/currency` which currency to show the prices in. ACHECKS works this out from the IP address the request comes from.
* When an administrator opens the report for a page or PDF, the browser requests it from `https://achecks.org/api/v1/reports/`, sending the site's host name, the path of that page or PDF, and the connection key.

Like any browser request, these also carry the administrator's IP address and browser user agent, and the site's address as the referrer.

ACHECKS [terms of service](https://www.achecks.org/terms/) and [privacy policy](https://www.achecks.org/privacy/).

= Google Fonts, from the administrator's browser =

* The plugin's Dashboard and Settings pages load the Material Icons font from Google Fonts (`fonts.googleapis.com` and `fonts.gstatic.com`). With those requests Google receives the browser's IP address and user agent, and the site's address as the referrer. Nothing else is sent.

Google [privacy policy](https://policies.google.com/privacy), [terms of service](https://policies.google.com/terms) and [Google Fonts privacy FAQ](https://developers.google.com/fonts/faq/privacy).

== Installation ==

**Note**: Make sure that your website is live. If your website isn't live yet, ACHECKS can't show you any data.

= Installation from within WordPress =

1. Visit **Plugins > Add New**.
2. Search for **Accessibility Compliance by ACHECKS**.
3. Install and activate the Accessibility Compliance by ACHECKS plugin.

= Manual installation =

1. Upload the entire `accessibility-compliance` folder to the `/wp-content/plugins/` directory.
2. Visit **Plugins**.
3. Activate the Accessibility Compliance by ACHECKS plugin.

= After activation =

1. Visit the new **Accessibility Compliance** menu.
2. Subscribe to one of the plans presented on the Accessibility Compliance dashboard.
3. After subscription, you will soon start receiving reports on the Accessibility Compliance dashboard.

== Frequently Asked Questions ==

For more information, visit the [official Accessibility Compliance by ACHECKS webpage](https://www.achecks.org/accessibility-compliance-wordpress-plugin/).

= Can I setup ACHECKS on a local development environment, or websites/webpages that are not public? =

No, ACHECKS runs scans from external servers that require public access to your website.

= How long after I sign up will I get my first results? =

It may take up to an hour to start the initial scan of your website. How long it takes to complete depends on the size of your website. We cap it to 1000 pages however we can extend this upon request and depending on how many total pages are required to be indexed.

= Can I cancel my service at any time? =

Yes, ACHECKS is a prepaid subscription service that automatically renews at the end of the period. You can cancel your service at any time before the renewal date to avoid charges in the subsequent period. You will continue to have access to your reports after cancellation until the subscription expires.

= What are the minimum requirements for Accessibility Compliance by ACHECKS? =

In order to successfully install and use Accessibility Compliance by ACHECKS, your site must meet the following requirements:

* WordPress version 5.2+
* PHP version 5.6+
* Modern browser
* Is publicly accessible – it isn’t in maintenance mode, accessible only via password, or otherwise blocked
* REST API is available – Accessibility Compliance by ACHECKS must be able to communicate via REST API with ACHECKS services. To ensure that the REST API is available for your site, go to Tools > Site Health.
* An active subscription to the [ACHECKS](https://www.achecks.org) service.

= Where can I get additional support? =

Please create a new topic on our [WordPress.org support forum](https://wordpress.org/support/plugin/accessibility-compliance/). Be sure to follow the [support forum guidelines](https://wordpress.org/support/guidelines/) when posting.

== Changelog ==

= 0.0.4 =

* Fixed: the Dashboard showed a critical error when ACHECKS could not be reached, timed out or sent an unexpected reply. It now shows a message instead.
* Fixed: PHP warnings on the report list, for plans without Lighthouse and for PDF rows.
* Fixed: PDF reports now show their Tingtun results.
* Fixed: "Explanation" links in reports now open on achecks.org.
* Changed: the Dashboard says when this site has no ACHECKS subscription yet.
* Changed: the plugin's styles, scripts and icon font load only on its own pages, and its styles no longer reach other admin screens.
* Changed: the connection key is sanitized when it is saved, and the Settings page confirms the save.
* New: deleting the plugin removes its settings.
* New: the readme lists the external services the plugin connects to.

= 0.0.1 =

* Initial submission

== Upgrade Notice ==

= 0.0.4 =

Fixes a critical error on the Dashboard when ACHECKS cannot be reached, PHP warnings on the report list, and PDF reports. The plugin's files now load only on its own pages.
