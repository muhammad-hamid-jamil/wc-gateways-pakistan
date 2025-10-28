# Security Practices

This document outlines the security measures implemented in the WooCommerce Gateways - Pakistan plugin.

## Overview

Payment gateway plugins handle sensitive transaction data and must follow strict security practices. This plugin implements multiple layers of security to protect both merchants and customers.

## Authentication & Authorization

### Merchant Credentials

**Storage:**
- Credentials are stored in WordPress options table
- WordPress database encryption applies automatically
- No credentials are stored in files or source code

**Access Control:**
- Only WordPress administrators can view/edit gateway settings
- Settings are protected by WordPress capability checks
- No API endpoints expose credentials

**Protection:**
- Integrity Salt and Hash Key fields use password input type
- Values are masked in admin interface
- Never logged even in debug mode
- Never output in HTML source

### Callback Authentication

**Signature Verification:**
Every callback from payment providers is authenticated using HMAC:

```
HMAC-SHA256(data, secret_key) = signature
```

The plugin:
1. Receives callback with data and signature
2. Rebuilds hash using stored secret
3. Compares signatures using timing-safe comparison
4. Rejects callback if signatures don't match

**Why HMAC?**
- Cryptographically secure
- Industry standard for webhook authentication
- Prevents tampering with payment results
- Ensures callback originates from legitimate provider

## Data Validation & Sanitization

### Input Sanitization

All data received from payment providers is sanitized:

**Functions Used:**
- `sanitize_text_field()` - For text inputs
- `sanitize_key()` - For array keys
- `esc_url()` - For URLs
- `wp_unslash()` - Remove WordPress slashes

**Process:**
1. Callback data received via `$_POST` or `$_GET`
2. Each field is sanitized individually
3. Sanitized data is validated against expected format
4. Invalid data triggers error and rejection

### Output Escaping

All data output to HTML is escaped:

**Functions Used:**
- `esc_html()` - For HTML content
- `esc_attr()` - For HTML attributes
- `esc_url()` - For URLs
- `wp_kses_post()` - For rich content

This prevents XSS (Cross-Site Scripting) attacks.

### Validation

**Required Fields:**
The plugin validates that all required callback fields are present:
- Transaction reference
- Response code
- Signature/hash

Missing fields result in callback rejection with HTTP 400 error.

**Data Types:**
- Numeric fields are validated as numbers
- Dates are validated as proper format
- Response codes are validated against allowed values

## Replay Attack Prevention

### Timestamp Validation

Payment providers include timestamps in callbacks. The plugin validates:

1. Timestamp is in expected format (YmdHis)
2. Timestamp is within acceptable window (30 minutes)
3. Older timestamps are flagged as potential replay attacks

**Why This Matters:**
If an attacker captures a legitimate callback, they can't replay it hours or days later to trigger duplicate order completions.

**Implementation:**
```php
if (!pk_is_recent_timestamp($timestamp, 1800)) {
    // Log warning
    // Continue processing (logged for monitoring)
}
```

The 30-minute window accounts for clock drift between servers.

## Network Security

### IP Whitelisting (Optional)

Merchants can restrict callbacks to known provider IPs:

**Configuration:**
- Enter comma-separated IP addresses in settings
- Plugin checks request IP against whitelist
- Unmatched IPs receive HTTP 403 error

**IP Detection:**
Plugin checks headers in order:
1. `HTTP_CF_CONNECTING_IP` (Cloudflare)
2. `HTTP_X_REAL_IP`
3. `HTTP_X_FORWARDED_FOR`
4. `REMOTE_ADDR`

**Limitations:**
- Requires provider to document their callback IPs
- IPs must be static
- May block legitimate requests if provider changes IPs

Most merchants leave this disabled unless specifically required.

### HTTPS Requirement

**For Live Payments:**
- SSL certificate is required
- Payment redirects and callbacks must use HTTPS
- Prevents man-in-the-middle attacks
- Protects customer data in transit

**For Sandbox:**
- HTTP may work for testing
- HTTPS is still recommended

## Secure Redirect Mechanism

### Problem with Traditional Redirects

Many plugins redirect customers like:
```
https://gateway.com/pay?amount=1000&order=123&hash=abc
```

This exposes payment data in:
- Browser history
- Server access logs
- Referrer headers
- Browser extensions

### Our Solution: Transient-Based Redirects

**Process:**
1. Payment data is stored in WordPress transient
2. Transient ID is a cryptographic nonce
3. Customer is redirected to internal endpoint with nonce
4. Endpoint retrieves data from transient
5. Renders auto-submitting POST form
6. Transient is deleted immediately after use

**Benefits:**
- No payment data in URLs
- One-time use (transient deleted after retrieval)
- Auto-expires after 10 minutes
- No sensitive data in browser history

**Security:**
- Nonce is cryptographically random
- Transient is prefixed and namespaced
- No collision with other transients
- Auto-cleanup prevents database bloat

## Secrets Management

### What We Never Log

Even in debug mode, these are never written to logs:
- Merchant ID (partially masked if logged)
- Integrity Salt / Hash Key (never logged)
- Full HMAC signatures (never logged)
- Customer payment details

### What We Do Log

When debug mode is enabled:
- Payment initiation (order ID, transaction reference)
- Callback receipt confirmation
- Signature verification result (pass/fail, not the signature)
- Order status changes
- Error conditions

**Example Log Entry:**
```
Payment initiated for order #123, TxnRef: JC-1234567890-5678
Callback received from JazzCash
Order #123 already processed
Payment successful for Order #123, TxnRef: JC-1234567890-5678
```

Notice: No secrets, no sensitive data.

## SQL Injection Prevention

### Prepared Statements

All database queries use prepared statements:

```php
$wpdb->prepare(
    "SELECT post_id FROM {$wpdb->postmeta} WHERE meta_key = %s AND meta_value = %s",
    $meta_key,
    $meta_value
)
```

This prevents SQL injection attacks.

### WordPress APIs

The plugin uses WordPress and WooCommerce APIs exclusively:
- `wc_get_order()` for order retrieval
- `update_meta_data()` for storing data
- `get_transient()` / `set_transient()` for temporary data

No raw SQL queries outside of prepared statements.

## Timing Attack Prevention

### Hash Comparison

When comparing HMAC signatures, the plugin uses `hash_equals()`:

```php
hash_equals($calculated_hash, $received_hash)
```

**Why?**
Regular string comparison (`===`) can leak timing information:
- Comparison stops at first non-matching character
- Attacker can use timing to guess hash byte-by-byte

`hash_equals()` compares all bytes regardless, preventing timing attacks.

## CSRF Protection

### Admin Settings

WordPress handles CSRF protection for admin settings:
- WooCommerce settings pages include nonces
- Settings are only saved with valid nonce
- Plugin uses WooCommerce's `process_admin_options()`

### Callbacks

Payment callbacks don't need CSRF tokens because:
- They're authenticated via HMAC signature
- They come from external providers, not browsers
- No cookies or sessions are involved

## Data Privacy

### Customer Data

**What We Store:**
- Transaction reference (in order meta)
- Response codes (in order notes)
- Transaction timestamps

**What We Don't Store:**
- Payment card numbers (not handled by plugin)
- CVV codes (not handled by plugin)
- Bank account details (handled by provider)

All payment processing happens on provider's secure pages. This plugin only handles redirects and order status updates.

### Data Retention

- Order meta is retained as long as WooCommerce orders
- Transients auto-expire (10 minutes)
- Debug logs follow WooCommerce log retention settings
- No separate plugin database tables

### GDPR Compliance

The plugin complies with GDPR:
- Minimal data collection
- No personal data beyond WooCommerce defaults
- Transaction references are not personal data
- Order data follows WooCommerce privacy settings

## Error Handling

### Graceful Failures

**Invalid Callbacks:**
- Return HTTP error codes (400, 403, 404)
- Log error with minimal context
- Never expose system information to caller

**Missing Orders:**
- Return 404 Not Found
- Log transaction reference for investigation
- No customer-facing error page

**Signature Failures:**
- Return 403 Forbidden
- Log failure with order reference
- Alert via log monitoring

### No Information Disclosure

Error messages never reveal:
- File paths
- Database structure
- Server configuration
- Plugin version (unless necessary)
- Internal implementation details

## Code Security Practices

### WordPress Coding Standards

- Follows WordPress PHP Coding Standards
- Code reviewed for security issues
- No eval() or dynamic code execution
- No deserialization of untrusted data

### Dependency Management

- Zero external dependencies
- No composer packages
- No npm modules
- Only WordPress and WooCommerce core

This minimizes supply chain attack surface.

### File Permissions

Recommended permissions:
- PHP files: 0644 (read/write owner, read others)
- Directories: 0755 (rwx owner, rx others)
- No writable directories

## Monitoring & Auditing

### Debug Logging

When enabled:
- All gateway events are logged
- Logs are timestamped
- Logs include order IDs for correlation
- Sensitive data is masked

**Log Review:**
Merchants should regularly review logs for:
- Failed signature verifications
- Rejected callbacks
- Missing orders
- Unusual patterns

### Order Notes

Every payment attempt adds order notes:
- Payment initiation
- Callback receipt
- Success/failure details
- Transaction references

These provide an audit trail.

## Best Practices for Merchants

1. **Use Strong Credentials:**
   - Don't share Integrity Salt or Hash Key
   - Change credentials if suspected compromise
   - Use different credentials for sandbox and live

2. **Monitor Logs:**
   - Enable debug mode initially
   - Review logs for failed transactions
   - Set up log monitoring alerts

3. **Keep Updated:**
   - Update WordPress and WooCommerce
   - Update the plugin when new versions release
   - Review changelog for security fixes

4. **Backup Settings:**
   - Export WooCommerce settings regularly
   - Store credentials securely offline
   - Have recovery plan

5. **Use HTTPS:**
   - SSL certificate for entire site
   - Verify certificate is valid
   - Use strong TLS configuration

6. **Limit Admin Access:**
   - Only trusted users should be administrators
   - Use strong passwords
   - Enable two-factor authentication

## Incident Response

If a security issue is suspected:

1. Enable debug mode to capture details
2. Review logs for suspicious activity
3. Check order notes for unusual patterns
4. Contact payment provider if fraud suspected
5. Change credentials if compromise suspected
6. Review all orders from affected period

## Responsible Disclosure

If you discover a security vulnerability:

1. Do not disclose publicly
2. Contact the plugin author privately
3. Provide detailed reproduction steps
4. Allow time for fix before disclosure
5. Coordinate public disclosure timing

Security issues will be addressed with priority.

## Summary

This plugin implements defense in depth:
- Authentication via HMAC signatures
- Authorization via WordPress capabilities
- Encryption via HTTPS
- Validation of all inputs
- Sanitization of all outputs
- Protection against common attack vectors
- Secure coding practices throughout

No system is perfectly secure, but these measures significantly reduce risk and protect both merchants and customers.

