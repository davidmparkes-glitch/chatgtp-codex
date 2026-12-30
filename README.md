# WordPress Contact Form

## Phase 2 development package

This repository contains the Phase 2 package archive in `releases/wordpress-contact-form-phase-2.zip.base64`.

The `.base64` file is a Base64-encoded copy of the ZIP archive. Decode it to `wordpress-contact-form-phase-2.zip` before installing it in WordPress. For example:

```sh
base64 --decode releases/wordpress-contact-form-phase-2.zip.base64 > wordpress-contact-form-phase-2.zip
```

A direct ZIP download is also available from the ChatGPT project response.

## Included in Phase 2

- Named forms with draft and published status
- Field builder with common contact form field types
- Shortcode-based form embedding
- Custom database tables for forms and submissions
- Basic nonce and honeypot checks
- WordPress `wp_mail()` administrator notifications and attempt logging

See the plugin `readme.txt` for the installation steps and the list of features still planned. This is a development build; test on a staging WordPress site before production use.
