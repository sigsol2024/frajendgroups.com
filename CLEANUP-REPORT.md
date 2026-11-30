# Frajend Groups Static Clone: Initial Audit and Cleanup

Date: 2026-11-30

## Initial audit

- Deployable site root: `frajendgroups.com/` (captured homepage `index.html`).
- Before cleanup the site tree contained 722 files: 53 HTML pages, 28 JSON files, 85 CSS, 52 JavaScript, 390 WebP, 44 PNG, 14 EOT, 10 WOFF, 7 WOFF2, 8 SVG, 7 GIF, 1 JPG and 2 PHP-extension captures.
- Site pages include company/service pages, feeds, WordPress REST/oEmbed captures, a crawler error page, and `l.html`. Most first-party resources remain under `wp-content` and `wp-includes` and are referenced by relative paths. This is a captured WordPress-rendered site, not yet a reauthored/normalized static site.
- Parent directory contained HTTrack cache/logs, two small GIFs, and a separate top-level `index.html`. These were moved out of the deployable root and preserved in quarantine/archive.
- WordPress assets and generated Elementor/add-on resources are extensively referenced; no broad resource deletion or path rewrite was safe from this pass.

## Security report

| Original path | Type / observation | Confidence | Assessment | Quarantine | Functionality impact |
|---|---|---:|---|---|---|
| `frajendgroups.com/xmlrpc.php` | PHP-extension capture; contents are the plain text “XML-RPC server accepts POST requests only.” | Medium | Obsolete WordPress endpoint capture; no evidence of executable PHP payload in captured bytes. Exclude from static deployment. | `frajend-security-quarantine/server-remnants/xmlrpc.php` | None identified for static pages. |
| `frajendgroups.com/xmlrpc0db0.php` | PHP-extension capture containing a WordPress RSD XML document advertising XML-RPC endpoints. | Medium | Obsolete WordPress discovery metadata; not evidence of malicious code. Exclude from deployment. | `frajend-security-quarantine/server-remnants/xmlrpc0db0.php` | None identified for static pages. |
| `wp-content/uploads/img/bg.html` | HTML page-not-found capture stored under uploads. | Low | Likely crawler/error capture; inspect origin before deletion. | Preserved in site tree. | Unknown; no direct dependency established. |
| `Error pJS - No image.html` | HTML page-not-found capture with normal site header/assets. | Low | Likely crawler diagnostic capture. | Preserved in site tree. | No dependency established. |

Pattern checks found no confirmed malicious redirect, encoded payload, `eval`/`Function` loader, or service worker in the inspected text assets. These checks are not proof the clone is malware-free. Third-party embeds/scripts and plugin libraries remain part of the captured page and warrant browser-level review before deployment. The contact page contains an iframe, likely an embedded contact/map feature; verify its destination in a browser.

## Cleanup report

- Moved `hts-cache/`, `hts-log.txt`, parent `backblue.gif`, `fade.gif`, and parent `index.html` to `frajend-security-quarantine/httrack-artifacts/` (preserved, not deleted).
- Moved the two XML-RPC captures to `frajend-security-quarantine/server-remnants/`.
- No site assets were deleted, deduplicated, or rewritten.
- No HTML/CSS/JS content was modified.
- Kept WordPress-named asset directories because pages reference them.

## Functionality and unresolved issues

- Captured HTML pages and static references were inventoried; full browser checks of desktop/mobile layouts and interactive features were not performed in this pass.
- Internal link and asset integrity has not yet been exhaustively validated; captured pages include feeds/API responses and possibly crawler error pages in addition to user-facing pages.
- Contact form submission, if present, may depend on WordPress/PHP and needs browser or endpoint validation. No static-compatible replacement was invented.
- Static deployable content should be published from `frajendgroups.com/`, excluding PHP files (the two PHP captures have been quarantined). The remaining captured WordPress REST/feed/oEmbed files are static data but likely unnecessary for the public site; retain until their references and SEO purpose are confirmed.
- No `.htaccess`, `.user.ini`, service worker, or executable binaries were identified by extension inventory.

## Static cleanup actions (2026-11-30)

The deployable directory now contains only the 14 confirmed content pages as HTML. 39 non-content HTML captures were moved, not deleted, to the sibling `frajend-security-quarantine/site-captures/` directory, with their original relative paths preserved: 14 shortlink redirects, 9 feeds, 5 page-not-found captures under plausible page names, 10 other error captures, and 1 WordPress REST root capture. The separate HTTrack root capture remains under `httrack-artifacts/`.

On the 14 content pages, obsolete WordPress metadata pointing to feeds, REST/oEmbed endpoints, generator details, shortlinks, XML-RPC discovery, and pingbacks was removed. Page text, page-specific folders, CSS/JS/image references, and image files were left in place. No image files were removed or consolidated.

Keep the existing `wp-content` and `wp-includes` paths for now: the captured pages reference them directly. The static pages still include captured WordPress/Elementor scripts and config containing REST/AJAX endpoint strings; those features need browser review before being treated as fully static. Google Maps and social/font providers remain third-party dependencies.
