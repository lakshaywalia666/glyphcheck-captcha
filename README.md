# GlyphCheck CAPTCHA

A standalone PHP image challenge for the portfolio. Each six-character code contains at least one uppercase letter, one lowercase letter and one digit. A custom pixel alphabet and PHP GD draw the image. PHP checks each answer in the visitor’s session. Challenges expire after three minutes and are consumed on submission or replacement.

Run with PHP 8.1 or later and the GD extension enabled.

```sh
php -S 127.0.0.1:18429 -t public
```

Open [GlyphCheck locally](http://127.0.0.1:18429/).
