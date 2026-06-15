# buyer-safety-wp

![status](https://img.shields.io/badge/status-early-orange)

Profile photos on classifieds are often stolen. A quick check takes a minute. This repo is a WordPress plugin for second-hand marketplace buyers, with the ai and deepfake detector widget on the page.

> A working starting point rather than a finished product.

## Setup

1. Copy the folder into `wp-content/plugins/` and activate it.
2. Settings, then FaceSeek widgets: enter your referral code.
3. Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## The embed code

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Good to know

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

Use the marketplace's protected payment option.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Gutenberg block
- Per-page referral code override
- uninstall.php to clean up the option

## See also

Related: https://faceonlive.com/face-search-online/ (FaceOnLive face search online).

## License

MIT
