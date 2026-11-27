# Native Font Awesome

A lightweight Drupal module that serves **Font Awesome 6 Free** webfonts (Solid, Regular, Brands) 100% locally from your own web server with zero external CDN dependencies.

## Features

- **100% Self-Hosted:** No requests made to `cdnjs.cloudflare.com` or `use.fontawesome.com`. Fully compliant with GDPR / European privacy regulations.
- **High-Priority Loading:** Configured in `base:` CSS layer with negative weight (`weight: -100`) so that icon stylesheets are prioritized during aggregation.
- **Includes Font Awesome 6.5.1 Free:** Contains `.woff2` and `.ttf` files for Solid, Regular, Brands, and v4 compatibility.

## Requirements

- Drupal 10, 11 or 12.

## Installation

If the package is not available on Packagist, register the repository first:

```bash
composer config repositories.native_fontawesome vcs https://github.com/Javier-Macia/native_fontawesome
```

Using Composer:

```bash
composer require javierms/native_fontawesome
drush en native_fontawesome -y
```

## Usage

Enabling the module does not load the icons by itself. Add the library as a dependency in your custom theme or module `*.libraries.yml`, and attach that library where the icons are needed:

```yaml
my_library:
  dependencies:
    - native_fontawesome/fontawesome
```

In your Twig templates or HTML:

```html
<i class="fa-solid fa-gear"></i>
<i class="fa-brands fa-github"></i>
```

## License

- Module code: GNU General Public License v2.0 or later (GPL-2.0-or-later).
- Font Awesome icons: CC BY 4.0 (Fonticons, Inc.).
- Font Awesome webfonts: SIL Open Font License 1.1 (Fonticons, Inc.).
- Font Awesome CSS: MIT License (Fonticons, Inc.).
- Full Font Awesome license: [`webfonts/LICENSE.txt`](webfonts/LICENSE.txt).
