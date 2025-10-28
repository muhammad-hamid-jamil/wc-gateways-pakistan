# Integration Guide

Complete step-by-step guide for integrating JazzCash and Easypaisa payment gateways with your WooCommerce store.

## Prerequisites

Before you begin, ensure you have:

1. Active merchant accounts with JazzCash and/or Easypaisa
2. Test credentials for sandbox environment
3. Production credentials for live environment
4. SSL certificate installed (HTTPS required for live payments)
5. WordPress 5.8+ with WooCommerce 6.0+ installed

## Getting Merchant Credentials

### JazzCash

Contact JazzCash to obtain:
- **Merchant ID**: Your unique merchant identifier
- **Integrity Salt**: Secret key for HMAC signature verification
- **Sandbox Endpoint Access**: For testing
- **Success Response Codes**: Usually `000` and `00`

Merchant portal: Contact JazzCash sales team

### Easypaisa

Contact Easypaisa to obtain:
- **Store ID**: Your unique store/merchant identifier
- **Hash Key**: Secret key for HMAC signature verification
- **Hash Algorithm**: SHA-256 or SHA-512 (confirm with Easypaisa)
- **Sandbox Endpoint Access**: For testing
- **Success Response Codes**: Usually `0000`, `00`, or `000`

Merchant portal: Contact Easypaisa business team

## Installation Steps

### 1. Upload Plugin

**Via WordPress Admin:**
1. Log in to WordPress admin panel
2. Navigate to Plugins → Add New
3. Click "Upload Plugin" button
4. Choose `wc-gateways-pk-v1.0.0.zip`
5. Click "Install Now"
6. Click "Activate" once installation completes

**Via FTP:**
1. Extract `wc-gateways-pk-v1.0.0.zip`
2. Upload the `wc-gateways-pk` folder to `/wp-content/plugins/`
3. Go to WordPress admin → Plugins
4. Find "WooCommerce Gateways - Pakistan" and click Activate

### 2. Verify Installation

After activation:
1. Go to WooCommerce → Settings → Payments
2. You should see two new payment methods:
   - JazzCash
   - Easypaisa
3. Both should be in disabled state initially

## JazzCash Configuration

### Basic Settings

1. Navigate to WooCommerce → Settings → Payments
2. Click "JazzCash" to expand settings
3. Configure the following:

**Enable/Disable**
- Check "Enable JazzCash Payment Gateway" to activate

**Title**
- Default: "JazzCash"
- This appears as the payment method name at checkout
- Customize if needed for your customers

**Description**
- Default: "Pay securely via JazzCash mobile wallet or internet banking."
- This appears below the payment method at checkout
- Customize to match your brand voice

### Merchant Credentials

**Merchant ID**
- Enter your JazzCash Merchant ID exactly as provided
- This is case-sensitive
- Example format: `MC12345`

**Integrity Salt**
- Enter your Integrity Salt exactly as provided
- This is your secret key for signature verification
- Never share this publicly
- Example format: `abc123xyz456`

### Environment Settings

**Endpoint**
- **Sandbox**: Use for testing with test credentials
- **Live**: Use for production with real credentials

Start with Sandbox, then switch to Live after testing.

**Success Codes**
- Default: `000,00`
- Comma-separated list of codes indicating successful payment
- Confirm these codes with JazzCash
- Most merchants use the default values

### Optional Settings

**Debug Mode**
- Enable to log all gateway events
- Useful for troubleshooting
- Logs appear at WooCommerce → Status → Logs
- Look for source: `jazzcash`
- Disable in production (or keep enabled for monitoring)

**Allowed Callback IPs**
- Optional: Restrict callbacks to specific IPs
- Enter comma-separated IP addresses
- Example: `203.101.161.0,203.101.162.0`
- Leave empty to allow all IPs (most common)
- Contact JazzCash for their callback server IPs

### Callback URL Configuration

The plugin displays your callback URL:
```
https://yourdomain.com/?wc-api=wc_gateway_jazzcash
```

**Important:** Copy this URL and configure it in your JazzCash merchant portal.

Steps:
1. Log in to JazzCash merchant portal
2. Navigate to integration settings
3. Add the callback URL
4. Save changes

### Testing JazzCash

1. Set Endpoint to "Sandbox"
2. Enter test Merchant ID and Integrity Salt
3. Enable Debug Mode
4. Create a test product
5. Complete checkout selecting JazzCash
6. You'll be redirected to JazzCash sandbox
7. Complete payment using test credentials
8. Verify order status updates correctly
9. Check logs for any errors

## Easypaisa Configuration

### Basic Settings

1. Navigate to WooCommerce → Settings → Payments
2. Click "Easypaisa" to expand settings
3. Configure the following:

**Enable/Disable**
- Check "Enable Easypaisa Payment Gateway" to activate

**Title**
- Default: "Easypaisa"
- Customize if needed

**Description**
- Default: "Pay securely via Easypaisa mobile wallet or internet banking."
- Customize to match your brand

### Merchant Credentials

**Store ID**
- Enter your Easypaisa Store/Merchant ID
- Case-sensitive
- Example format: `12345`

**Hash Key**
- Enter your Hash Key exactly as provided
- This is your secret key
- Never share publicly

### Environment Settings

**Endpoint**
- **Sandbox**: For testing
- **Live**: For production

**Hash Algorithm**
- **SHA-256**: Most common
- **SHA-512**: If specifically required by Easypaisa
- Confirm with your Easypaisa account manager

**Success Codes**
- Default: `0000,00,000`
- Confirm these codes with Easypaisa
- Different merchants may have different codes

### Optional Settings

**Debug Mode**
- Enable for troubleshooting
- Logs appear at WooCommerce → Status → Logs
- Look for source: `easypaisa`

**Allowed Callback IPs**
- Optional IP whitelisting
- Leave empty for most setups

### Callback URL Configuration

The plugin displays your callback URL:
```
https://yourdomain.com/?wc-api=wc_gateway_easypaisa
```

Configure this in your Easypaisa merchant portal.

### Testing Easypaisa

Same process as JazzCash:
1. Use sandbox mode
2. Test credentials
3. Enable debug logging
4. Complete test transaction
5. Verify order updates
6. Review logs

## Going Live

### Pre-Launch Checklist

- [ ] Test both gateways in sandbox mode
- [ ] Verify callback URLs are configured correctly
- [ ] SSL certificate is installed and working
- [ ] Live credentials obtained from providers
- [ ] Success codes confirmed
- [ ] Debug mode tested and understood
- [ ] Order status updates verified
- [ ] Customer email notifications working
- [ ] Refund/cancellation process understood

### Launch Steps

1. Switch both gateways to "Live" endpoint
2. Update credentials to production values
3. Save settings
4. Optionally disable debug mode (or keep for monitoring)
5. Test with small real transaction
6. Monitor logs and order notes
7. Verify callback processing
8. Confirm customer experience

## Troubleshooting

### Payment Not Processing

Check:
- Merchant credentials are correct
- Endpoint matches credentials (sandbox vs live)
- Callback URL is configured at provider
- SSL is working (for live mode)
- WooCommerce is active and updated

### Callback Failures

Check:
- Signature verification (ensure credentials match)
- IP whitelist (if enabled, ensure provider IPs are allowed)
- Callback URL is reachable from internet
- No firewall blocking provider IPs
- Server PHP error logs

### Order Status Not Updating

Check:
- Success codes match what provider sends
- Debug logs for callback receipt
- Order meta contains transaction reference
- WooCommerce order system is functioning

### Debug Logs

Enable debug mode and check logs:
1. Go to WooCommerce → Status → Logs
2. Look for `jazzcash-{date}.log` or `easypaisa-{date}.log`
3. Review for:
   - Payment initiation messages
   - Callback receipt confirmations
   - Signature verification results
   - Order status update events
   - Error messages

### Getting Help

If issues persist:
1. Review all settings carefully
2. Verify credentials with provider
3. Check provider documentation
4. Contact provider support
5. Review WordPress/WooCommerce system status

## Advanced Configuration

### Custom Success Codes

If your provider uses different success codes:
1. Contact your account manager for the list
2. Update the Success Codes field
3. Use comma separation: `000,00,123`
4. Save and test

### IP Whitelisting

To restrict callbacks to specific IPs:
1. Contact provider for their callback server IPs
2. Enter in Allowed Callback IPs field
3. Use comma separation
4. Test thoroughly

### Hash Algorithm Selection (Easypaisa)

If Easypaisa requires SHA-512:
1. Confirm with your account manager
2. Select SHA-512 in Hash Algorithm dropdown
3. Ensure hash key is correct for this algorithm
4. Test in sandbox first

## Security Best Practices

1. **Never share credentials** in emails, tickets, or public forums
2. **Use HTTPS** for all payment pages
3. **Keep credentials secure** - store only in WooCommerce settings
4. **Enable debug mode** only when needed
5. **Review logs regularly** for suspicious activity
6. **Update plugin** when new versions are available
7. **Backup settings** before making changes
8. **Test in sandbox** before going live

## Maintenance

Regular tasks:
- Review logs weekly
- Check for failed payments
- Verify callback processing
- Update credentials when rotated
- Test after WordPress/WooCommerce updates
- Monitor provider status pages

## Support Contacts

- **JazzCash Support**: Contact via merchant portal
- **Easypaisa Support**: Contact via merchant portal
- **Plugin Issues**: Contact plugin vendor

Keep your merchant account contact information handy for quick support access.

