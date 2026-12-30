# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.20.1] 2026-12-30

### Fixed

- Fixed admin order edit form becoming unsubmittable when invoicing details are not filled in
- Fixed empty einvoice operator field detection at legacy checkout
- Fixed order-pay test so it selects Laskuhari as the payment method if another one is pre-selected

## [1.20.0] 2026-12-18

### Fixed

- Fixed rounding errors caused by WooCommerce's default rounding of VAT amounts at row level

### Changed

- A rounding row is no longer added to the invoice in case of rounding errors. The rounding error is instead spread across the invoice rows. Maximum allowed rounding error is still 0,05 EUR.
- Raised minimum PHP version requirement to 7.4

## [1.19.0] 2026-11-30

### Added

- Added support for Block Checkout

### Fixed

- Fixed sending invoice as an attachment to the order confirmation

### Changed

- A business ID field is not added to the checkout form fields automatically anymore when it is required for other invoicing methods than electronic invoice. It is instead shown in the Laskuhari payment method form whenever required.
- An email address field is now always shown in the Laskuhari payment method form for email invoicing method, but it defaults to the billing email in the main checkout form.

## [1.18.1] 2026-11-07

### Changed

- Telia and CGI are now listed as separate einvoice operators even though they have the same operator code
- Product sync and product export REST API sends variation SKU only if specifically set on variation to avoid overwriting existing products

### Added

- Product sync and product export REST API now include product barcode
- Added download invoice button to My Account > Orders page

## [1.17.1] 2026-10-09

### Fixed

- Fixed improper order meta handling that caused slowness in the order list view due to an excess number of SQL queries
- Fixed detection of Laskuhari invoicing meta fields from checkout form fields

## [1.17.0] 2026-09-01

### Added

- Added VAT rate validation when creating invoice in order to avoid invalid VAT rates being sent when the user forgets to click "Recalculate totals" after modifying order row totals manually.

### Changed

- Replaced the previous automatic webhook creation checkbox setting with explicit create/delete webhook actions.

## [1.16.0] 2026-08-23

### Added

- Added support for new webhook format

### Fixed

- Fixed automatic webhook creation

## [1.15.4] 2026-08-17

### Changed

- Switched API authentication method

## [1.15.3] 2026-02-27

### Fixed

- Some invoice sum calculations were based on the `view` context instead of `edit` context causing issues for some customers.
- Invoicing method form validation was not done when paying for an order with Laskuhari after a failed payment with another payment method.

## [1.15.2] 2026-01-07

### Added

- Support for 13.5 % VAT

### Changed

- The filter `laskuhari_customer_can_use_billing` is now applied always to check if billing is enabled, even when billing is not set to be enabled based on customer. This allows disabling billing from specific customers, even if by default billing is enabled for everyone.

## [1.15.1] 2025-11-26

### Fixed

- Laskuhari nonce was checked on every bulk action, not only Laskuhari actions. This broke bulk actions of some other plugins.

### Changed

- Discouraged caching of invoice downloads with a dummy timestamp in the query string and a `Cache-Control: no-store` header.

## [1.15.0] 2025-10-24

### Added

- The customer can now edit their own invoicing details in the My Account section
- The default invoicing reference ("Viitteenne") can now be edited through the customer edit page in the admin section
- eInvoice operator select box now uses `select2` so you can search for an operator
- All Laskuhari-required invoicing fields, if added to the checkout form, will be used instead of adding custom form fields
- Send name of email recipient to the Laskuhari API when sending an invoice
- Send PHP version to the Laskuhari API when creating an invoice

## [1.14.0] 2025-06-19

### Changed

- Coupons starting with an underscore are not added as a separate discount row
- The filter `laskuhari_invoice_row_payload` now takes in more arguments (`?WC_Order_Item $item, int $order_id, string $type`) so invoice row information can be changed based on order details and row type
- The filter `laskuhari_invoice_surcharge` now takes in more arguments (`float $order_subtotal, string $send_method, ?WC_Cart $cart, ?WC_Order $order, bool $includes_tax`) so that changes to the invoicing surcharge can be made based on order/cart details

### Added

- Nonce checking for invoice creation and sending actions to prevent accidental double invoicing

### Removed

- Removed the filter `laskuhari_disable_invoice_surcharge`. The same behavior can be achieved now through `laskuhari_invoice_surcharge` by setting the surcharge to zero.

## [1.13.0] 2025-02-05

### Changed

- When WP Cron is disabled with `DISABLE_WP_CRON`, the plugin will now call `/wp-cron.php` asynchronously when there are Laskuhari jobs in queue so that invoices are processed in a timely manner.

### Added

- An option for disabling using WP Cron for delaying invoice generation at checkout (before always on)
- A warning when trying to send an invoice without address info
- Checks for einvoice address validity at checkout

## [1.12.3] 2024-08-16

### Fixed

- Fixed compatibility with PHP 7.2

### Added

- Added GitHub workflow to check for PHP compatibility automatically

## [1.12.2] 2024-08-15

### Fixed

- Improved error handling for Laskuhari API requests

### Changed

- Updated Finvoice operators list

## [1.12.1] 2024-05-20

### Fixed

- Unit price and discount was wrongly calculated from total row price, leading to incorrect values on invoice reows

## [1.12.0] 2024-05-10

### Added

- Support for the new 25.5 % VAT (and future VAT rates with decimals)
- End-to-end tests for orders with different VAT percentages
- End-to-end tests for checking that invoice amounts match order amounts

### Changed

- Coupon discounts are now added per VAT rate when order includes products with various VAT rates
- The product price of an order line item is now read directly from the item meta, not from the product database
