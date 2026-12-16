# 0.1.14

**To update, install the new .xpi over the existing version. Do not uninstall the old version first.**

Download the .xpi file below. In Zotero, open Tools → Plugins, click the gear icon, choose Install Add-on From File and select the downloaded file. If you already clicked Remove, close the Plugins window and restart Zotero before installing.

- PubPeer lookups now group up to 10 DOIs per request and match comments by DOI.
- After a rate limit response (HTTP 429), the plugin pauses direct PubPeer requests for at least one minute and respects longer Retry-After delays.
- A dash means the comment count is unavailable. The plugin retries when the item is displayed again after an hour. Confirmed counts, including zero, remain cached for seven days.

# 0.1.13

- The refresh button appears only when you hover over the Status cell or move keyboard focus into it.
- PubPeer, X and Bluesky counts now display without repeated refresh buttons.
- To refresh multiple papers, select them and choose RetractionRisk > Refresh selected papers from the context menu.
- The seven-day cache and warning rules are unchanged.

Download the XPI below. In Zotero, open Tools > Plugins, click the gear icon and choose Install Add-on From File. Select the downloaded XPI to install or update manually.

# 0.1.12

- Successful query results are cached for seven days, including results with unavailable sources.
- Expired results are refreshed when papers are displayed again.
- Manual refresh bypasses the seven-day cache.
- Failed queries wait one hour before automatic retry.
- Preserves warning colours, English labels and platform-coloured counts.

Download the XPI and install it in Zotero via Tools → Plugins → Install Add-on From File.

# 0.1.11

- Colour warning indicators with updated PubPeer and social-media rules.
- Yellow threshold of 50 combined negative X/Bluesky mentions, or PubPeer comments.
- English labels, menus and tooltips.
- Platform-coloured counts and narrower default columns.
- Installation range: Zotero 7–10; cross-version desktop verification remains pending.

Download the XPI asset below, then install it from Zotero’s Plugins window. Automatic updates are not enabled for this release.

- Privacy: diagnostics use fixed error messages instead of upstream free text.
