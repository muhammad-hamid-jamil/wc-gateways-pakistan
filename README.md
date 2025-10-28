# WooCommerce Gateways - Pakistan

Professional payment gateway integration for JazzCash and Easypaisa on WooCommerce stores.

## Overview

This plugin adds two of Pakistan's most widely used payment methods to your WooCommerce store. Customers can pay using JazzCash or Easypaisa mobile wallets and internet banking, with full support for hosted checkout and secure callback verification.

Built for WordPress 5.8+ and WooCommerce 6.0+, this plugin handles payment redirects, signature verification, and order status updates automatically.

## Supported Payment Gateways

### JazzCash
- Mobile wallet payments
- Internet banking integration
- MWALLET transaction type
- HMAC-SHA256 signature verification
- Configurable success codes

### Easypaisa
- Mobile wallet payments
- MA (Merchant Account) integration
- HMAC-SHA256/SHA512 support
- Configurable success codes
- Auto-redirect options

## Key Features

**Security First**
- HMAC signature verification on all callbacks
- Replay attack prevention via timestamp validation
- Optional IP address whitelisting
- Timing-safe hash comparison
- No merchant secrets exposed in HTML or logs

**Developer Friendly**
- Clean, documented code following WordPress standards
- WooCommerce High-Performance Order Storage (HPOS) compatible
- Proper sanitization and escaping throughout
- Debug logging with sensitive data masking
- Translatable with text domain `wc-pk`

**Merchant Tools**
- Sandbox and live environment support
- Configurable success response codes
- Clear callback URLs displayed in settings
- Order notes with transaction details
- Debug mode for troubleshooting

## Installation

1. Download the plugin ZIP file
2. Log in to your WordPress admin panel
3. Navigate to Plugins → Add New → Upload Plugin
4. Choose the ZIP file and click Install Now
5. Click Activate once installation completes

The plugin requires WooCommerce to be installed and active.

## Configuration

### JazzCash Setup

1. Go to WooCommerce → Settings → Payments → JazzCash
2. Enable the gateway
3. Enter your Merchant ID (from JazzCash)
4. Enter your Integrity Salt (from JazzCash)
5. Select endpoint: Sandbox for testing, Live for production
6. Configure success codes (default: `000,00`)
7. Copy the Callback URL and add it to your JazzCash merchant portal
8. Save changes

**Callback URL Format:**
```
https://yourdomain.com/?wc-api=wc_gateway_jazzcash
```

### Easypaisa Setup

1. Go to WooCommerce → Settings → Payments → Easypaisa
2. Enable the gateway
3. Enter your Store ID (from Easypaisa)
4. Enter your Hash Key (from Easypaisa)
5. Select hash algorithm: SHA-256 or SHA-512
6. Select endpoint: Sandbox for testing, Live for production
7. Configure success codes (default: `0000,00,000`)
8. Copy the Callback URL and add it to your Easypaisa merchant portal
9. Save changes

**Callback URL Format:**
```
https://yourdomain.com/?wc-api=wc_gateway_easypaisa
```

## How It Works

1. Customer selects JazzCash or Easypaisa at checkout
2. Order is created with pending status
3. Customer is redirected to payment provider's secure hosted page
4. Customer completes payment using mobile wallet or internet banking
5. Payment provider sends callback to your site with transaction result
6. Plugin verifies signature and updates order status
7. Customer is redirected back to your site (success or failure page)

The entire process is handled automatically with proper error handling and logging.

## Demo

### Checkout Page
![Checkout with payment options](demo/demo-checkout.png)

### Gateway Settings
![JazzCash configuration panel](demo/demo-jazzcash-settings.png)
![Easypaisa configuration panel](demo/demo-easypaisa-settings.png)

### Payment Flow
![Redirect to payment gateway](demo/demo-redirect.png)

## Documentation

Detailed technical documentation is available in the `/docs` folder:

- [Technical Overview](docs/technical-overview.md) - Plugin architecture and file structure
- [Integration Guide](docs/integration-guide.md) - Step-by-step merchant setup
- [Security Practices](docs/security-practices.md) - How the plugin handles security

## Requirements

- WordPress 5.8 or higher
- WooCommerce 6.0 or higher
- PHP 7.4 or higher
- SSL certificate (HTTPS) for production use
- Active merchant accounts with JazzCash and/or Easypaisa

## Security & Compliance

This plugin implements industry-standard security measures:

- **Signature Verification**: Every callback is verified using HMAC before processing
- **Replay Protection**: Timestamps are validated to prevent replay attacks
- **IP Whitelisting**: Optional restriction of callback sources by IP address
- **Data Sanitization**: All input is sanitized and validated
- **Secure Redirects**: Payment data is stored in transients, not URLs
- **No Secret Logging**: Merchant credentials are never written to logs

All payment processing happens on the provider's secure hosted pages. Your site never handles raw payment card data.

## Testing

Use sandbox mode to test your integration before going live:

1. Set both gateways to Sandbox mode
2. Use test credentials from your payment provider
3. Enable Debug Mode to view detailed logs
4. Test complete checkout flow with test transactions
5. Verify callback handling and order status updates
6. Check logs at WooCommerce → Status → Logs

Once testing is complete, switch to Live mode and update credentials.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and updates.

## Support

For integration help or technical questions:
- Check the documentation in `/docs`
- Review the integration guide
- Enable debug logging to troubleshoot issues

## License

This plugin is proprietary software. The full source code is available to license holders only.

## Author

**Muhammad Hamid Jamil**
- GitHub: [@muhammad-hamid-jamil](https://github.com/muhammad-hamid-jamil)

## Compatibility

- Tested with WooCommerce up to 8.5
- Compatible with WordPress block editor
- Works with WooCommerce HPOS (High-Performance Order Storage)
- PHP 8.1+ ready

## Notes

This is a showcase repository. The complete plugin source code is not included here. 

For licensing inquiries or to purchase the plugin, please contact the author.

