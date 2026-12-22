# Troubleshooting NagataPress

Find the symptom, then go through the causes in order. Ask the user for what they see (the page source comment, the Live log line, the Errors tab, the message under a button) before guessing. MCP connection problems are in `connect-clients.md`, section 4.

## Contents

1. A language address does not open
2. A translated page still shows the original text
3. A run does not finish, pauses or reports errors
4. Error codes of the provider
5. A translation is wrong
6. The provider rejects the key or the model
7. Items rejected when an assistant submits a batch
8. License messages
9. Frequently asked questions

## 1. A language address does not open

`example.com/de/` gives a web server error page or "not found".

| Cause | Fix |
|---|---|
| Subdirectory format on Apache or LiteSpeed, and the rewrite block is missing from `.htaccess` (written only when WordPress can write the file, silently skipped otherwise). | Make `.htaccess` writable, then switch URL Format to another format and back to Subdirectory (clicking the selected format does nothing), or add the block below by hand. |
| Subdirectory format on nginx. | Keep the standard WordPress routing `try_files $uri $uri/ /index.php?$args;`. No extra block is needed. |
| Separate domains: the domain is not a server alias of the site, or lacks DNS or a certificate. | Set up DNS (A or CNAME), the server alias (ServerAlias, server_name, Domain Alias) and SSL for every domain. An unknown domain gets the server's own 404 before WordPress runs. |
| WordPress rewrite rules are stale. | Settings > Permalinks > Save Changes once. |
| Only one page's language address opens the source page instead (301). | The page is listed under Pages kept in the source language (Languages > URL Exclusions, 1.3.30): such a page is not translated and its language addresses redirect to it. Remove its line, then purge the page caches; the stored translations come back. |
| The same translated page answers on `www.` and on the bare host. | Before 1.3.30 both answered 200. Since 1.3.30 the twin gets a 301 to the host of the site address (Subdirectory format, GET and HEAD, only for that host pair). A site that removed `redirect_canonical` keeps the old behaviour: fix the host redirect at the server. |

The block for the Subdirectory format:

```
# BEGIN NagataPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([a-z]{2}(-[a-z]{2,4})?)(/.*)?$ /index.php [L,QSA]
</IfModule>
# END NagataPress
```

## 2. A translated page still shows the original text

In this order:

1. **Is the language translated?** The Translated column on Languages. A language without stored translations shows the original.
2. **Is a license key stored and translation on?** Without a stored key visitors get the original language, the floating switcher and hreflang disappear (a shortcode switcher stays and links to original pages). Check Show translations to visitors on the Overview (card Translations for visitors). Saving the Overview does not switch it on; saving target languages with a key stored does, except on a site that translates only through an assistant, where it stays off until someone switches it on (or the assistant does, with `nagatapress_set_translation_enabled`).
3. **Is the page cached?** Clear the caching plugin's cache (and Purge translation cache if needed; note that it also deletes stored translations identical to their source, except hand edits and, since 1.3.30, texts kept as they are on purpose by an assistant, by the AI on the Untranslated screen or by an import).
4. **Read the page source.** Search for `NagataPress`. The comment `<!-- NagataPress Translation: cache=... lang=de segments=... cached=... api=... skip=... -->` gives the number of texts (`segments`), found in the database (`cached`), missing (`api`) and stored identical to the original (`skip`). Missing texts stay in the original until translated. Other comments:
   - `NagataPress Translate: SKIP segment-limit`: more than 1,200 segments (filter `nagatapress_max_runtime_segments`), served untranslated.
   - `NagataPress Translate: SKIP no-lang`: not a target-language address. Normal on every source-language page.
   - `NagataPress Translate: SKIP no-segments`: nothing translatable.
5. **Is the text translatable at all?** Never translated: text nodes under three characters, numbers, symbols, exactly three capital letters (`EUR`, `FAQ`), a text starting with a URL or email address, the contents of scripts, styles, `noscript`, `code`, `pre`, `textarea` and `svg`, the admin bar, banners of remote cookie services (Cookiebot, iubenda, OneTrust, Usercentrics and similar; since 1.3.26 a banner a plugin prints into the page, such as Complianz, CookieYes, Cookie Notice, Borlabs or Cookie Law Info, is translated: start a new pass with `restart=true`), visitor comments, anything inside `notranslate` or an excluded section, Never Translate terms. Attribute values such as `alt` and `placeholder` are translated from two characters.
6. **Is the text drawn by JavaScript after load?** A small script swaps short whole texts it knows, not everything. Open the page in the visual editor and use Translate this page, or translate the text in the list.
7. **Is the text new?** New text needs auto-translate on publish, Translate on the post, the visual editor, or (on assistant-only sites) a new assistant pass with `restart: true`.
8. **Which texts are missing?** NagataPress > Untranslated (1.3.30): pick the language and click Check. It lists the shared texts, the texts captured on the site (cart, checkout, e-mails, search, 404) and the pages with missing texts, reading only what is stored. Write a translation, use Keep as is for a text that must stay, or translate the selected texts or pages (API provider only, after a cost preview). A text kept as it is, a hand edit and a text the AI returned unchanged are not listed again.
9. **Is the page kept in the source language?** A page listed under Pages kept in the source language (Languages > URL Exclusions) is never translated.

### The run says 100 % but parts of a page (footer, header, form, widget) are still in the source language

The menu or the content being translated proves that translation works. The percentage counts posts, not texts, so it can say 100 % while some texts of a page are missing. Clicking Translate again does not help: a run skips every post that is already marked as translated.

| Cause | How to tell | Fix |
|---|---|---|
| A page cache shows an old copy. | Logged out (private window) the page differs from logged in. | Purge the caching plugin's cache. |
| Texts that only the theme or builder adds (footer and header templates, forms, widgets, related products) are caught only when the run requests the live pages. If the server could not request its own pages (firewall or bot protection, HTTP authentication on staging, a `localhost` setup), they were skipped. | The page source comment shows `api=` above 0; the Errors tab or the Live log shows page errors. | On the post list, use the row action Fix translation for that page and language, or open the page with NagataPress Editor and click Translate this page. Fix the blocked self-requests for future runs; Settings > Hosting check shows whether the server reaches itself (section 3). |
| The post was marked translated while some texts were missing (Sync translation status marks a post at 80 % coverage). | Scan & Fix > Deep scan lists pages with incomplete coverage. | Fix translation on those posts, or Reset on the language (reruns everything, stored texts are reused, only the gaps are billed). |
| The text is shown only after an interaction (a form's error or success message) or drawn by JavaScript. | Not in the page source. | Translate it in the visual editor after triggering it, or translate the string in the list. |
| A coupon or checkout message, or a page opened by a script or a button (after the cart is emptied, for example), is in the language of the shop. | The plugin is older than 1.3.33. | Update. A message without a translation is queued and translated by the next run or pass. |
| Stored, but identical to the source. | `skip=` above 0 in the comment. | Scan & Fix > Fix identical, then Fix translation or Reset; save texts that must stay by hand. Since 1.3.30 Fix identical keeps texts kept as they are on purpose (by an assistant over MCP, by the AI on the Untranslated screen, by an import), so they are not asked and billed again. |
| On an assistant-only site, the texts were added after the last pass. | The status of the assistant tools says `pass_done`. | Ask the assistant for a new pass with `restart: true`. |
| Right after a plugin update, a few texts with numbers or product names show the original again. | The update re-keyed the stored translations (one stored text now serves every count of a plural category and every product name). A translation it could not convert safely, such as a number written out as a word or a product name translated differently from the product's own translation, was set aside, so that text needs one new translation. | A new assistant pass with `restart: true` (the update reopens the passes), or Fix translation / Reset for API runs. |

## 3. A run does not finish, pauses or reports errors

Most messages appear in the Live log of the Bulk translation screen.

**First step for a stalled pass, a run that does not move, page errors on the Errors tab (`HTTP 403`, `cURL error 28`) or errors in the Shop texts table: Settings > Hosting check > Run the check (1.3.30).** It takes a few seconds and tells in each row OK, note or problem:

| Row | When it is a problem or a note, and what to do |
|---|---|
| The server loads its own pages | A firewall, bot protection, a security plugin, HTTP authentication (staging) or a `localhost` setup answers the server's own request with an error. Bulk runs skip theme texts and the shop texts cannot be collected. Let the server request its own pages. Meanwhile the card offers Read these pages in this browser (404 page, search results, and on a shop My account and Lost password as a visitor who is not signed in); the cart, the checkout and the signed-in account still need the server's own requests. The offer also appears when only some steps failed to load, and the Shop texts table on Bulk translation links to the card. |
| REST API answers from the server itself | A cache, firewall or plugin that disables the REST API is in the way (also stops the MCP connection). |
| REST API answers in this browser | The browser's request to `/wp-json/` fails or returns something other than the NagataPress JSON. |
| Scheduled work (WP-Cron) | Problem when the oldest due event is more than 15 minutes late (2 hours when `DISABLE_WP_CRON` is set and the host calls `wp-cron.php`): let the host call `wp-cron.php` every few minutes, or find what blocks the server's own requests. Background runs need it. |
| PHP memory limit, PHP time limit | Note below 128 MB or below 30 seconds: the shop collection and the bulk run work in slices that need at least 30 seconds. Ask the host to raise them. |
| PHP OPcache | Off: every request compiles the PHP files again. Ask the host to switch it on. |

The card changes nothing and stores nothing.

**Billing errors pause the translation (1.3.30).** What you see: the job is paused ("Insufficient credits or expired subscription. Add credits and resume.") and the alert names the provider: "{Provider} refused the request for billing reasons: the account has no credit left, has reached a spend limit, or its plan does not include API use. Waiting does not help: add credit or change the plan or limit, then resume the translation or save the AI settings.", followed by the provider's own words. Cause: HTTP 402, or an error body that names a billing code (OpenAI `insufficient_quota`, Anthropic `billing_error`, spend limit codes; also on HTTP 429), at any of the five providers; Mistral's free tier (a request limit of 0) counts too. NagataPress stops asking that provider for an hour instead of retrying every few minutes, the page being translated waits instead of counting as an error, and an OpenRouter payment error no longer tries the fallback models. Do: add credit, raise the limit or change the plan at the provider, then click Translate on the language (Languages) or save the settings on AI Provider; both lift the stop at once, otherwise it ends by itself after an hour. A model test on AI Provider only reports the error and does not stop the site. Pages already translated are kept.

| What you see | Meaning and fix |
|---|---|
| Partial progress with the Translate button again; the Dashboard says NagataPress could not translate. | The provider refused the requests. Read Last answers from the AI provider on Bulk translation, fix the key, credit or model, click Translate. |
| "Insufficient credits or expired subscription. Add credits and resume." | Add credit at the provider, click Translate. Since 1.3.30 this is also the pause for any billing error (spend limit, a plan without API access): see the billing paragraph above. |
| "The AI provider refused every attempt for a long time (rate limit, key or model). Check the AI settings and resume." | 20 waits in a row paused the run. Check the provider account and the Model. |
| "Waiting for the AI provider (rate limit); next attempt in N s." | Normal; it continues by itself. |
| "The server is busy (...); continuing in N s." | Load, database or the site is slow. Set Pace to Gentle (small hosting) or use WP-CLI at a quiet hour. Thresholds: load per CPU 1.5, DB ping 250 ms, options write 1 s, own page 10 s; pause 3 minutes (filters in `developers.md`). |
| "Translations could not be written to the database; trying again in N s. See the PHP error log." | Check the PHP error log and the database's free space. |
| Errors tab: "Page returned an error" (`HTTP 403`, `HTTP 500`...), "Page took too long to load" (`cURL error 28`), "Page returned empty content", "No URL found for this page" | The run could not read the page. Check password protection, maintenance mode, a firewall or bot protection blocking the server's requests to itself, HTTP auth on staging; Settings > Hosting check shows it. Then Retry errors. 404 and 410 do not count as failures. |
| Errors tab with a short code | See section 4. |
| "AI translation is paused: ..." | License, see section 8. |
| Progress does not move | Background work needs WP-Cron (or a system cron calling it) and a site that can request its own pages. Keep Languages or Bulk translation open (both restart a stalled job), or run `wp nagatapress translate --lang=all --resume`. Run Settings > Hosting check first. |
| "This site translates with your own assistant (MCP), so a bulk run has nothing to call. ..." | No API key is saved; the site translates only through an assistant. Run the assistant, or add a provider key. |
| "Set up an AI provider, or switch on translation with your own assistant (MCP) on the AI Provider page, before you translate." | Nothing is set up. |

To continue after fixing the cause, click Translate on the language again (on the Languages screen; Bulk translation only follows the job): translated pages are skipped, so only the rest is processed. Pages that were marked translated with gaps need Fix translation or Reset (see section 2).

## 4. Error codes of the provider

Shown on the Errors tab and in Last answers from the AI provider:

| Code | Meaning |
|---|---|
| `unconfigured` | No AI provider with a saved key. |
| `auth` | The provider rejected the key. |
| `quota` | Credit or quota used up; since 1.3.30 also any billing error (a spend limit, a plan without API access): the translation pauses, see section 3. |
| `model` | The provider does not serve the model; pick another. |
| `transport` | The provider could not be reached or answered with an error. |
| `parse` | The answer could not be read. |
| `blocked` | The provider blocked or refused the request or returned nothing usable. Since 1.3.30 a refused batch is reported ("declined to translate a batch of texts") and not retried; the texts stay untranslated and another model or provider may translate them. |
| `misaligned` | The answer had a different number of items than the request; refused. |
| `truncated` | The answer was cut off (too long for the model). Since 1.3.30 the batch is split right away instead of being sent and paid for again; a batch of one text that is still cut off is not sent again and the alert says to pick a model with a larger output limit or a smaller batch size. |
| `translation_failed` | No usable translation for part of the page. |
| `failed` | Failed without a more precise reason; read Last answers. |
| `empty` | Google Gemini returned nothing usable. |
| `malformed` | Google Gemini's answer could not be read. |

A page whose provider answered nothing at all (no key, refused key, no credit, no connection) is recorded as failed, not done, and nothing stored is deleted before the provider answers.

## 5. A translation is wrong

| Problem | Fix |
|---|---|
| One text is wrong. | Correct it in the visual editor; the edit is protected. |
| A term varies from page to page. | Add it to the Glossary, then Fix translation on pages that already have the old wording. |
| A brand or product name gets translated. | Add it under Never Translate (Languages > Content Exclusions). |
| The tone does not fit. | Translation Style > Contextual with the brand context (Overview). |
| A text is identical to the original. | Scan & Fix > Fix identical, then run the language again. If it must stay as it is, save it by hand in the visual editor or use Keep as is on the Untranslated screen so it is not sent again (and billed again). Fix identical and Clear cache no longer delete texts kept as they are on purpose (1.3.30). |
| Numbers or prices look wrong. | They are placeholders refilled from each occurrence's source in their order; edit in the visual editor keeping the same values in the same order. |
| The word next to a number has the wrong form ("1 items", "5 položky"). | One translation serves every number of the same plural category, so the translation of that category is wrong. Correct it in the visual editor on a page that shows such a number, or let the assistant correct it (`nagatapress_get_translations`, `nagatapress_fix_translations`). |
| A product or category name inside a sentence is wrong. | The name is filled in from the name's own translation. Correct the name (its product title or term), not every sentence that contains it. |
| A page mixes two languages. | Fix translation on the post list, or Delete page translations and translate again. |

## 6. The provider rejects the key or the model

- Key refused: it must belong to the selected provider tab, be copied whole, and the account needs credit. The message under Test & Save quotes the provider.
- "Saved, but {model} did not answer the test translation: ... Your setting is kept as you chose it; translation falls back to another model until you pick a different one.": the key works but the model does not. Pick another Model. Until then NagataPress substitutes a reachable model per request and says so; it rechecks the model list daily. Since 1.3.29 the reason is the provider's own error message. OpenAI GPT-5 and GPT-6 models need 1.3.29 or later: earlier versions failed every call with HTTP 400 "Unsupported value: 'temperature'"; on an older version pick a GPT-4.1 or GPT-4o model (they retire on 14 January 2027, and GPT-5 models on 11 December 2026), or update.
- A model the provider withdraws while translations run: the Model setting is left alone. The run (also a WP-CLI run) goes on with a model the key can reach and shows "Your provider no longer offers {model} to this API key. Your setting has been left alone; translations are running on {model} until you pick a new model in the AI settings." Pick another model on AI Provider. Since 1.3.30 the replacement is remembered for a day, so a key that may not read the model list costs one refused request a day instead of one per batch; saving the AI settings forgets it. A saved model is moved to its successor only on its retirement date (the model lists show it as "(until YYYY-MM-DD)"). An unknown or retired Mistral model (error 1500) switches to a working model like a missing one does.
- Google (Gemini) key messages: "This Google API key is not valid. Copy it again from Google AI Studio, ..." means a mistyped or wrong key; "Google refused this key (permission denied). ..." means Google no longer accepts unrestricted keys and blocks unrestricted ones that were not used for a long time: restrict the key to the Gemini API in Google AI Studio or create a new one there. A key restricted by IP address or HTTP referrer is refused as well.
- Reasoning effort: Claude 5 and later, GPT-5 and GPT-6 and Mistral reasoning models are asked for low or no reasoning effort; a model that refuses it gets the batch once more without it. Change it with the filter `nagatapress_reasoning_effort` (`developers.md`). Gemini 3.8 Flash, Gemini 4 and Gemini 3.7 Flash no longer start with the unsupported thinking level "minimal" (1.3.30).
- After a move to a site with different WordPress security keys, the stored API key (and license key) cannot be decrypted: enter them again. Keep `AUTH_KEY` and `AUTH_SALT` the same on a copy to avoid this.
- Costs higher than expected: AI Provider > Translation costs (tokens and cost per month and model); the warning "This is one of the most expensive models available" marks the top price band; use Count words before large runs.

## 7. Items rejected when an assistant submits a batch

The same reasons apply to `nagatapress_submit_batch` and `nagatapress_fix_translations`. A reason may carry a detail after a colon.

| Reason | Meaning |
|---|---|
| `empty` | Empty translation. |
| `untranslated` | Identical to the source; send `keep: true` for text that must stay. |
| `tokens` | A `{{#}}`, `{{$}}` or `{{@}}` token was missing or added, typically a number written out ("two" for `{{#}}`), a price with its value, or a customer's name instead of `{{@}}`. |
| `token_numbers` | Two or more numbers or prices of a text came back without the numbers of their tokens (`{{#1}}`, `{{$2}}`, 1.3.31). Return each token as it was given. |
| `names` | A name token `{{N1}}`, `{{N2}}`... was missing, repeated or renumbered, or the name was written out. Each name token of the text exactly once; the name is filled in from its own translation. |
| `placeholders` | An inline marker such as `<t1>` was missing, changed or added. |
| `html` | The translation has more HTML tags than the source (1.3.31), or a script or `javascript:` link was added. |
| `damaged` | Looks like broken output. |
| `odd_character: <char> U+XXXX` | A character of another script or alphabet that the source does not have (a Cyrillic letter in a Latin word, a full-width space). |
| `excluded_term: keep X exactly as written` | A Never Translate term was dropped or changed. |
| `rekeyed` | The batch was handed out before an update changed how the text is keyed; call `nagatapress_get_batch` again. |
| `unknown_id` | Not part of the batch (or already accepted). With `fix_translations`: no stored translation with that id in this language. |
| `manual_edit` | `fix_translations` only: a person edited the translation by hand; an administrator can replace it with `overwrite_manual`. |
| `bad_item`, `store_failed` | `fix_translations` only: an item without `id` or `tr`; the database refused the write. |

Fix and resubmit with the same batch ID. A batch older than 24 hours is unknown: call `nagatapress_get_batch` again. Details: `mcp-translation.md`.

## 8. License messages

New AI work stops with "AI translation is paused:" plus a reason; visitors keep getting stored translations.

| Reason | Fix |
|---|---|
| the NagataPress license has expired | Renew (Renew or upgrade link). |
| the NagataPress license has been disabled | Contact support. |
| the NagataPress license is not active on this site | License screen, activate a valid key. |
| the (plan name) period has ended | A one-time license ended: switch to a subscription or lifetime license. |
| the NagataPress license could not be verified for more than 7 days | Allow outgoing HTTPS from the server, then Check again. |
| the license key stored on this site cannot be read | The WordPress security keys changed (site moved or copied). License screen: enter the key again; no need to deactivate first. |
| no NagataPress license is activated on this site | Activate a key. |

Activation messages: "License key not found." (check the key), "Invalid license key format.", "This license has reached its activation limit. Deactivate it on another site first." (lists the sites), "License service temporarily unavailable...", "Connection error: ..." (outgoing HTTPS blocked).

A site copied with different security keys shows **key cannot be read** in the status bar, the Overview and the License screen (before 1.3.24: "active", an unreachable license server, no updates, and Deactivate answered "No license to deactivate"). AI work pauses at once and no updates are offered; visitors keep the translations. Enter the key again on the License screen, which also brings updates back. Deactivate works too, but the license server cannot be told, so the earlier activation still counts toward the limit.

## 9. Frequently asked questions

- **Deactivating the plugin?** Visitors see the original only; language addresses show the original or 404, switcher, hreflang and sitemap disappear, a `[nagatapress]` shortcode shows as text. Nothing is deleted; reactivating restores everything. Deleting the plugin keeps the translations too (it removes settings and MCP sign-ins).
- **License expired?** Visitors notice nothing; new AI work pauses.
- **Without an API key?** Yes, with an assistant over MCP (experimental), or OpenRouter's free models (rate limited).
- **Speed impact?** A page view reads stored translations and its own cache; no AI call. Runs pause when the server is busy.
- **Replace WPML or Polylang?** Yes when every language has the same structure (one-to-one translation). Not for language-specific pages or different content per language. NagataPress > Migration imports their translations (also with the old plugin deactivated), removes their translated copies with a backup and Undo, imports 301 redirects and keeps old language prefixes and hosts leading to the new addresses (1.3.30; `setup-and-features.md`, section 13).
- **Page builders and ACF?** Yes, the rendered page is translated, so Bricks, Elementor, Breakdance, Oxygen, Beaver Builder, Divi, WPBakery, Cornerstone, Zion, SiteOrigin, Gutenberg and ACF text fields all work.
- **Leave a page out?** Since 1.3.30 list its source address under Pages kept in the source language (Languages > URL Exclusions): no translation, no hreflang, switcher or sitemap entry, and its language addresses redirect (301) to it. To leave out only a text or a section, use Never Translate, Exclude Sections or the `notranslate` class.
- **A visitor lands on another language than the page they opened?** Browser language (Languages) is on: the visitor's browser sent a first-time visitor to the language of the browser, once, and remembered it in the cookie `nagatapress_lang`. Switch the option off to stop it; a choice in the switcher always wins.
- **Call NagataPress from a theme or a feed?** The public PHP functions of 1.3.30, see `developers.md`, section 2.
- **Change provider later?** Yes; stored translations stay.
- **Moving or staging to production?** Copy database and files; translations travel with the database and addresses follow the new domain. Deactivate the license on the old site first, re-enter the API key if security keys differ.
- **Right-to-left?** Arabic, Hebrew, Persian and Urdu switch automatically.
- **Limits?** No limit on languages or pages; a page over 1,200 segments is served untranslated unless the limit is raised.
