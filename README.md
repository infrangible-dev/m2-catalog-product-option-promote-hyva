# Infrangible Catalog Product Option Promote Hyvä

Offers custom options that are not selected yet in the cart of stores with a Hyvä theme, like
[Catalog Product Option Promote](https://www.infrangible.dev/modules/catalog-product-option-promote) in Luma.

## Features

- The promoted options of each item below the item, until they are selected.
- All types of options are supported: text, file, drop-down, radio buttons, checkboxes, multiple select and date.
- The options are added with "Update Shopping Cart".

## How it works

The choice of the options and the calculation are in the base module. This module replaces its templates for the cart, and
adds the styles. Dates are selected with drop-downs, like on the product page of Hyvä. It needs no JavaScript and works
with the CSP version of the theme, too.

## Configuration

The options and the setting for the cart are in the admin, see the base module.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-option-promote` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-product-option-promote-hyva
bin/magento module:enable Infrangible_CatalogProductOptionPromoteHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product Option Promote Hyvä is licensed under the MIT License - see the LICENSE file for details.
