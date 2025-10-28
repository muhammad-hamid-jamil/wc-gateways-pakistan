# Demo Screenshots

This folder contains screenshots and visual demonstrations of the plugin in action.

## Required Screenshots

To complete the repository showcase, add the following screenshots:

### 1. Checkout Page
**Filename:** `demo-checkout.png`

**What to capture:**
- WooCommerce checkout page
- Payment methods section showing JazzCash and Easypaisa options
- Both gateways should be visible with their icons
- Customer should be at the payment selection step

**Caption for README:**
> Customers can choose between JazzCash and Easypaisa at checkout

---

### 2. JazzCash Settings
**Filename:** `demo-jazzcash-settings.png`

**What to capture:**
- WordPress admin: WooCommerce → Settings → Payments → JazzCash
- Settings panel expanded
- Show fields (but blur out actual credentials)
- Highlight the callback URL display

**Caption for README:**
> JazzCash configuration panel with merchant credentials and callback URL

---

### 3. Easypaisa Settings
**Filename:** `demo-easypaisa-settings.png`

**What to capture:**
- WordPress admin: WooCommerce → Settings → Payments → Easypaisa
- Settings panel expanded
- Show fields (but blur out actual credentials)
- Highlight the callback URL display

**Caption for README:**
> Easypaisa configuration panel with hash algorithm selection

---

### 4. Payment Redirect
**Filename:** `demo-redirect.png`

**What to capture:**
- The auto-submit redirect page that customers see
- Shows loading spinner and "Redirecting to payment gateway" message
- Clean, professional appearance

**Caption for README:**
> Secure redirect to payment provider's hosted checkout

---

### 5. Payment Gateway Page (JazzCash)
**Filename:** `demo-jazzcash-payment.png`

**What to capture:**
- JazzCash's actual payment page (sandbox is fine)
- Shows mobile wallet payment options
- Demonstrates professional integration

**Caption for README:**
> JazzCash hosted payment page (merchant-branded)

**Note:** Only use sandbox screenshots to avoid exposing real payment data

---

### 6. Payment Gateway Page (Easypaisa)
**Filename:** `demo-easypaisa-payment.png`

**What to capture:**
- Easypaisa's actual payment page (sandbox is fine)
- Shows mobile wallet payment options

**Caption for README:**
> Easypaisa hosted payment page

---

### 7. Order Success
**Filename:** `demo-order-success.png`

**What to capture:**
- Order received page after successful payment
- Shows order number and thank you message
- Demonstrates complete checkout flow

**Caption for README:**
> Order confirmation after successful payment

---

### 8. Order Admin View
**Filename:** `demo-order-admin.png`

**What to capture:**
- WordPress admin: Order details page
- Show order notes with payment transaction details
- Highlight JazzCash/Easypaisa transaction reference
- Show order status as "Processing" or "Completed"

**Caption for README:**
> Order details with payment gateway transaction information

---

### 9. Debug Logs
**Filename:** `demo-logs.png`

**What to capture:**
- WooCommerce → Status → Logs
- Show jazzcash or easypaisa log file
- Display sample log entries (payment initiated, callback received, etc.)
- Make sure no sensitive data is visible

**Caption for README:**
> Debug logging for troubleshooting (sensitive data is masked)

---

### 10. Plugins Page
**Filename:** `demo-plugins.png`

**What to capture:**
- WordPress Plugins page
- Show "WooCommerce Gateways - Pakistan" activated
- Highlight the settings links

**Caption for README:**
> Plugin activated with quick access to settings

---

## Screenshot Guidelines

### Do's:
- Use high-resolution screenshots (at least 1280x800)
- Use PNG format for better quality
- Show actual plugin interface (not mockups)
- Include browser chrome for context where helpful
- Blur or redact any real credentials
- Use sandbox data only

### Don'ts:
- Don't include real merchant credentials
- Don't show real customer data
- Don't include sensitive server information
- Don't use low-quality or pixelated images
- Don't edit screenshots to misrepresent functionality

## Optional Additions

### GIFs or Video Demos

Create short animated GIFs showing:
1. **Checkout Flow** - Customer selecting payment method to redirect
2. **Admin Configuration** - Quick tour of settings panel
3. **Order Processing** - Payment callback to order completion

Tools for creating GIFs:
- LICEcap (free, cross-platform)
- ScreenToGif (Windows)
- Kap (macOS)

Recommended specs:
- Duration: 5-15 seconds per GIF
- Size: Max 5MB per file
- Frame rate: 10-15 fps
- Resolution: 800-1000px width

### Badge Images

Consider adding badges for:
- WordPress version compatibility
- WooCommerce version compatibility
- PHP version requirement
- License type

These can be created using shields.io or similar services.

## Using Screenshots in README

Once you've added the images, update the main README.md:

```markdown
## Demo

### Checkout Page
![Checkout with payment options](demo/demo-checkout.png)

### Gateway Settings
![JazzCash configuration](demo/demo-jazzcash-settings.png)
![Easypaisa configuration](demo/demo-easypaisa-settings.png)

### Payment Flow
![Redirect to gateway](demo/demo-redirect.png)
![Order confirmation](demo/demo-order-success.png)
```

## Updating Screenshots

When the plugin UI changes:
1. Replace outdated screenshots
2. Keep filename consistent
3. Update captions if functionality changed
4. Maintain same resolution and format
5. Commit with descriptive message

## Privacy Note

Never include screenshots containing:
- Real merchant account IDs
- Actual integrity salts or hash keys
- Customer personal information
- Live transaction data
- Production server details

Always use test/sandbox environments for screenshots.

