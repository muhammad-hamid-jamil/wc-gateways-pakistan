# Technical Overview

This document provides a high-level technical overview of the WooCommerce Gateways - Pakistan plugin architecture.

## Plugin Structure

```
wc-gateways-pk/
├── wc-gateways-pk.php          # Main plugin file
├── readme.txt                   # WordPress repository readme
├── assets/
│   └── icon.svg                # Payment gateway icon
└── includes/
    ├── helpers.php             # Shared utility functions
    ├── class-wc-gateway-jazzcash.php
    └── class-wc-gateway-easypaisa.php
```

## Core Components

### Main Plugin File

The main loader file handles:
- Plugin initialization and dependency checking
- WooCommerce compatibility declaration (HPOS support)
- Gateway registration via `woocommerce_payment_gateways` filter
- Rewrite endpoint for payment redirects
- Admin settings page links

### Gateway Classes

Both JazzCash and Easypaisa gateways extend `WC_Payment_Gateway`:

**Common Methods:**
- `__construct()` - Initialize settings and hooks
- `init_form_fields()` - Define admin settings
- `process_payment()` - Handle checkout submission
- `build_payment_fields()` - Prepare data for payment provider
- `handle_callback()` - Process IPN/callback from provider
- `verify_signature()` - Validate HMAC signatures
- `process_response()` - Update order based on payment result

### Helper Functions

Shared utility functions (prefixed with `pk_`):

- `pk_build_hash_string()` - Build string for HMAC calculation
- `pk_hmac_sha256()` / `pk_hmac_sha512()` - Generate HMAC hashes
- `pk_amount_to_paisa()` - Convert PKR to smallest unit
- `pk_redirect_url()` - Generate secure redirect URL
- `pk_find_order_by_meta()` - Locate order by transaction reference
- `pk_validate_hmac()` - Timing-safe signature comparison
- `pk_is_recent_timestamp()` - Replay attack prevention
- `pk_ip_whitelist_check()` - IP filtering

## Payment Flow Architecture

### 1. Checkout Initiation

When a customer chooses JazzCash or Easypaisa:
1. WooCommerce calls `process_payment()`
2. Plugin generates unique transaction reference
3. Reference is stored in order meta
4. Payment fields are built and signed
5. Redirect URL is generated using transients

### 2. Redirect Mechanism

Instead of exposing payment data in URLs:
1. Data is stored in a transient (10-minute TTL)
2. Customer is redirected to internal endpoint
3. Endpoint retrieves data and renders auto-POST form
4. Form automatically submits to payment provider
5. Transient is deleted after use (one-time)

This prevents payment data from appearing in browser history or server logs.

### 3. Callback Processing

When the payment provider sends a callback:
1. Plugin receives POST/GET request
2. Required fields are validated
3. IP whitelist check (if configured)
4. HMAC signature is verified
5. Timestamp is checked for replay attacks
6. Order is located by transaction reference
7. Order status is updated based on response code
8. Customer is redirected to appropriate page

## WooCommerce Integration

### Hooks Used

**Filters:**
- `woocommerce_payment_gateways` - Register gateway classes
- `plugin_action_links_{plugin}` - Add settings links

**Actions:**
- `plugins_loaded` - Initialize plugin
- `before_woocommerce_init` - Declare HPOS compatibility
- `init` - Register rewrite endpoints
- `template_redirect` - Handle redirect endpoint
- `woocommerce_update_options_payment_gateways_{id}` - Save settings
- `woocommerce_api_wc_gateway_{gateway}` - Handle callbacks

### Data Storage

**Order Meta:**
- `_jazzcash_txnref` - JazzCash transaction reference
- `_easypaisa_orderref` - Easypaisa order reference

**Transients:**
- `pk_redirect_{nonce}` - Temporary redirect data (10 min TTL)

### Settings API

Both gateways use WooCommerce's settings API:
- Text inputs for credentials
- Password fields for secrets
- Select dropdowns for environment/algorithm
- Checkboxes for debug mode
- Title sections for informational text

## Security Architecture

### Signature Verification

**JazzCash:**
- Uses HMAC-SHA256
- Integrity salt prepended to hash string
- Fixed field ordering per specification
- Case-insensitive comparison

**Easypaisa:**
- Supports HMAC-SHA256 or SHA512
- Configurable algorithm selection
- Fixed field ordering per MA specification
- Case-insensitive comparison

### Replay Attack Prevention

Callbacks include timestamps that are validated:
- Must be within 30 minutes of current time
- Prevents reuse of captured callbacks
- Logged as warning if outside window

### Data Sanitization

All input is sanitized using WordPress functions:
- `sanitize_text_field()` for text inputs
- `sanitize_key()` for array keys
- `esc_url()` for URLs
- `esc_html()` / `esc_attr()` for output

### Secrets Protection

Merchant credentials are:
- Stored in WordPress options (encrypted by DB)
- Never logged (even in debug mode)
- Not exposed in HTML source
- Used only for signature calculation

## Logging

Debug logging uses WooCommerce's built-in logger:
- Separate log sources: `jazzcash` and `easypaisa`
- Controlled by Debug Mode setting
- Sensitive data is masked or excluded
- Logs are viewable at WooCommerce → Status → Logs

## Compatibility

### WordPress Coding Standards

- Follows WordPress PHP Coding Standards (WPCS)
- Uses short array syntax
- Proper docblocks on all public methods
- Consistent naming conventions

### WooCommerce Features

- HPOS (Custom Order Tables) compatible
- Works with WooCommerce blocks
- Respects WooCommerce logging preferences
- Uses WooCommerce order API methods

### PHP Compatibility

- PHP 7.4+ required
- Tested with PHP 8.1
- Uses modern PHP features where beneficial
- No deprecated functions

## Extensibility

### Filters Available

```php
// Modify JazzCash icon
apply_filters( 'woocommerce_jazzcash_icon', $icon_url );

// Modify Easypaisa icon
apply_filters( 'woocommerce_easypaisa_icon', $icon_url );
```

### Customization Points

Developers can extend the plugin by:
- Filtering gateway icons
- Modifying helper function behavior
- Adding custom order notes
- Extending gateway classes

## Performance Considerations

- Transients auto-expire to prevent database bloat
- Order meta queries use indexed fields
- Minimal database queries per request
- No external API calls except to payment providers
- Efficient callback processing

## Error Handling

The plugin handles errors gracefully:
- Missing credentials: Admin notices
- Invalid callbacks: HTTP error codes
- Signature failures: Logged and rejected
- Order not found: Logged with transaction reference
- Network issues: Timeout handling

## Internationalization

- Text domain: `wc-pk`
- All strings wrapped in translation functions
- Domain path: `/languages`
- Compatible with WPML and Polylang

This architecture ensures security, reliability, and maintainability while providing a seamless payment experience for customers.

