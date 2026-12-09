# System map: connector

<!-- This repository's part of Ponty's system map. Themis reads it weekly to route tasks
     and support tickets. Update it when what the repository owns changes. -->

Verified against: 9ff119a (2026-12-07)

Ponty Connector is the WordPress plugin a customer installs on their own website so that job ads published in Ponty appear there as pages, lists and tables, each with an apply button. Ponty pushes every ad to the plugin, which stores it as a WordPress post; ended assignments can be kept as showcase (reference) jobs. The repository also holds the packaged plugin releases (zip files) and a local WordPress test setup.

## Functions
- Receiving job ads from Ponty (`pnty_jobs_api`, POST): creates or updates the ad as a WordPress post with title, text, excerpt, publish date, tags, contact person, location, region, address, language, video link and optional ad password. [backend, integrations]
- Removing job ads (`pnty_jobs_api/<assignment id>`, DELETE): deletes the post and its logo and hero image when Ponty withdraws the ad. [backend, integrations]
- API key check (`x-pnty-auth-2` header): a short-lived signed token verified against the API key saved in the plugin settings; a wrong key gives "Not authenticated to WordPress instance. Please check API keys." [backend, integrations]
- Job ad page (post type `pnty_job`): the single ad view with client logo, excerpt, apply button (top, bottom, both or hidden) and share buttons; a theme can replace it through the `pnty_single_job_filter` filter. [frontend]
- Showcase jobs, also called reference or terminated jobs (post type `pnty_job_showcase`): ended assignments shown under their own address. [frontend, backend]
- Job tables (shortcodes `pnty_jobs_table`, `pnty_showcase_table`): a table of ads with optional columns for organization, publish date, location and region, filtered by tag. [frontend]
- Job lists (shortcodes `pnty_jobs_list`, `pnty_showcase_list`): a list of ads with optional logo, hero image, excerpt, location and read-more link, filtered by tag. [frontend]
- Stand-alone apply button (shortcode `pnty_apply_btn`): embeds Ponty's application widget for a given organization and assignment on any page. [frontend, integrations]
- Client logo and fallback logo: downloads the client logo into the media library; a confidential ad shows the fallback logo chosen in the settings instead. [backend]
- Hero image: stores the ad's image as the post's featured image. [backend]
- Job tags (taxonomy `pnty_job_tag`): tags sent with the ad, used to filter lists and tables; tags starting with `_wp_` are stored as extra ad fields instead. [backend]
- Address of the job pages (URL slug): settings for the prefix of ads (default `jobs`) and of showcase jobs (default `showcase-jobs`). [backend]
- Sharing and search-engine metadata: optional Open Graph tags, JSON-LD JobPosting data, and share buttons for Facebook, LinkedIn and Twitter. [frontend]
- Webhooks on a new ad (`pnty_webhook_urls`): calls the customer's own addresses with the ad title and link when a new ad is published. [integrations]
- Settings page (WordPress admin, Settings, Ponty Connector): base settings, advanced settings and a built-in documentation tab listing shortcodes and ad fields. [frontend, backend]
- Block editor support: the "Ponty Fields" block binding source (`pnty/fields`), the block patterns "Job Page" and "Contact Card", and default single-job templates for block themes. [frontend, design]
- Elementor support: dynamic tags for logo, contact profile image and the text fields of an ad. [frontend]
- Developer hooks for the customer's web agency: `pnty_action_post_job`, `pnty_action_delete_job`, `pnty_field_value`. [backend]
- External stylesheet (`pnty_extcss`): a customer-supplied CSS file loaded on ad pages and lists. [frontend, design]
- Version and inventory checks (`pnty_version`, `pnty_ads`): report the installed plugin version and which ads the site currently holds. [backend, integrations]
- Translations (Swedish and English, text domain `pnty`). [frontend]
- Release packaging: version bump and building the plugin zip into `release/` with gulp. [devops]

## Data and jobs
- Writes to the customer's WordPress database, not to a Ponty database: posts of type `pnty_job` and `pnty_job_showcase`.
- Ad fields in the WordPress post meta table (`postmeta`), keys prefixed `_pnty_` (for example `_pnty_assignment_id`, `_pnty_unique_id`, `_pnty_apply_btn`, `_pnty_logo_attachment_id`).
- Terms of the `pnty_job_tag` taxonomy.
- Media library attachments for client logos and hero images, stored in the site's upload directory.
- Plugin settings in WordPress options prefixed `pnty_` (API key, slugs, webhook addresses, fallback logo and display switches); they are deleted when the plugin is deactivated.
- No scheduled or queued jobs: everything happens during the request from Ponty or the page view.

## Serves
### Ponty staff
- `pnty_version` (plugin version) and `pnty_ads` (list of stored ads with assignment id and modification time), readable without the API key, for checking a customer's installation.

### Customers' users
- The Ponty Connector settings page and documentation tab in WordPress admin.
- The "Ponty jobs" and "Terminated Ponty jobs" post lists in WordPress admin, shortcodes, block patterns, block bindings and Elementor tags for whoever builds the customer's site.

### Candidates and the public
- Job ad pages, showcase job pages, job lists and tables on the customer's website, with apply button, share buttons and search-engine metadata.
- Password-protected ads (they are left out of lists and tables).

### Other services
- `pnty_jobs_api` (POST and DELETE), called by Ponty when an ad is published, changed or withdrawn; answers with success and the ad's public link.
- The WordPress REST API exposure of both post types (`jobs`, `showcase-jobs`) and the job tags.

## Depends on
- The Ponty system: sends the ads and the API key the customer pastes into the settings; no environment variable, the key is a WordPress option.
- Ponty's application widget script, loaded from Ponty by the `pnty_apply_btn` shortcode; the apply button of an ordinary ad arrives as ready-made markup in the ad data.
- WordPress (posts, media library, shortcodes, block editor, REST API) on the customer's own hosting.
- Elementor, optional: only when it is installed on the site.
- The customer's webhook addresses, called with cURL when a new ad is published.
- The logo address sent by Ponty, downloaded once per changed logo.
- Facebook, LinkedIn and Twitter share links.

## Not here
- End-user installation and usage guide: the public documentation site linked from the README.
- The API key: issued in the Ponty system ("You find the key while logged in to our system").
- The application form itself: rendered by Ponty's widget script, not by this plugin.

## Words people use
- Swedish: Ponty Connector, Pontyjobb, Avslutade Ponty-jobb, referens-annonser, referensjobb, aktiva annonser, annons, API-nyckel, Grundinställningar, Avancerade inställningar, Dokumentation, Tillgängliga shortcodes, Ansök här, ansökningsknapp, Plats för ansökningsknapp, Kundlogotyp, Reservlogotyp, konfidentiell, utdrag, delningsknappar för sociala medier, URL:er för webhooks, Extern cssfil, url-slug, Permalänk, Publiceringsdatum, Organisation, Plats, Region, Inga publicerade jobb, Pontyjobb-taggar, Ponty-fält, hero-bild, Standardmall för Ponty-jobbannonser, Shortcoden är inte inställd korrekt. Unverified: WordPress-plugin, WordPress-koppling, karriärsida, jobben syns inte på hemsidan, lediga tjänster.
- English: Ponty Connector, Ponty jobs, Terminated Ponty jobs, showcase ads, active ads, API key, Base settings, Advanced settings, Documentation, Available shortcodes, Apply here, Apply button position, Client logotype, Fallback logo, confidential, excerpt, social media share buttons, Webhook URLs, External css file, url slug, Open Graph, JSON-LD, Publish date, Organization, Location, Region, No published jobs, Ponty job tags, Ponty Fields, hero image, Job Page, Contact Card, Single Ponty Job, Shortcode not setup correctly, Not authenticated to WordPress instance. Unverified: WordPress plugin, career site, jobs not showing on the website.

## Stack
PHP WordPress plugin (no framework) with a little block-editor JavaScript; packaged with gulp into a zip and run on each customer's own WordPress site; local test setup with Docker Compose (WordPress, MySQL, nginx).
