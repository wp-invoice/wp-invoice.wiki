## Getting Started with WP-Invoice Settings

This page covers the settings found under the "Main" tab on the WP-Invoice settings page. These include basic and more advanced functionalities like business data, styling settings, tax handling etc.

* * *

## Advanced Settings

These settings control advanced features that have to do with billing, installation features, design issues and general actions for administrators and developers.

*   **Allow Partial Payments:** If this box is checked then you can allow clients to pay a part of the total amount of their pending payments. Note: The partial payments system does not appear if minimum allowed payment on any invoice is greater than the invoice’s balance.
*   **Show recurring billing options:** If checked, recurring billing options appear in the publish metabox when you are creating or editing an invoice. Only check it if you are interested in accepting recurring payments from your clients.
*   **Enforce HTTPS on invoice pages:** Only check this box if your have enabled HTTPS (encryption) on your server and wish to force HTTPS encryption on the invoice pages. If you have no idea what HTTPS is better leave it unchecked.
*   **Minimum user level to manage WP-Invoice:** Created for multi-user sites. Sets the minimum WordPress user level that is necessary for a user to be able to change WP-Invoice settings and create / edit invoices. If you do not allow registrations on your site you can ignore it, although it is recommended that you set it to “**Administrator**”.
*   **Using GoDaddy Hosting:** If you are running WordPress from GoDaddy, set this field to “**Yes**”. GoDaddy requires a special proxy for credit card transactions that is enabled if set to “**Yes**”.
*   **Use custom templates:** If checked, WP-Invoice will create a folder called “wpi” in your active template’s folder and save custom templates for invoices there.
*   **Install/re-install templates:** If checked, WP-Invoice will attempt to install or overwrite the templates described above inside the “wpi” folder in your active theme’s directory. Useful if you have unsuccessfully tried to edit these templates and now they don’t work anymore.

[![Advanced Settings & Checkout SSL](https://storage.googleapis.com/media.usabilitydynamics.com/Screen-Shot-2011-12-09-at-5.19.43-PM.png)](https://storage.googleapis.com/media.usabilitydynamics.com/Screen-Shot-2011-12-09-at-5.19.43-PM.png)![](//storage.googleapis.com/media.usabilitydynamics.com/Screen-Shot-2011-12-09-at-5.09.09-PM.png)

* * *

## Business Settings

These settings will define how your business data appears on invoices, quotes and PDF invoices.

*   **Business Name:** Enter your business name here. This field defaults to the blog name you chose during WordPress’ installation.
*   **Business Address: **Enter your business address here. It will appear on the invoices and quotes you send.
*   **Business Phone:** Enter your business phone here. It will appear on the invoices and quotes you send.
*   **Email Address: **Enter your email address here. It will appear on the invoices and quotes you send.

* * *

## Tax Handling

Here you can set when tax calculation is done (depends on your country’s fiscal system) and you can define a global default tax.

*   **Calculate Taxable Subtotal:** Choose “**Before Discount**” to be taxed on the invoice total before discount is calculated or “**After Discount**” to be taxed on the invoice total after discount is calculated. Default value is “**After Discount**”. By calculating the Taxable Subtotal before discount, your client gets billed the same amount but you pay more taxes. For example, on an invoice with a total of **$100**, with **10%** discount and **20% VAT** we would have:

*   **After Discount:** Total is $100 - 10% = $90 so the amount you will be taxed would be 20% of $90 = **$18 **and your client will be billed$90 +$18 =** $108**.
*   **Before Discount:** Total is $100 so the tax amount would be 20% of $100 = **$20** while your client will be billed the same ($120 - 10% =  $120 - $12 =  **$108)**

*   **Use Global Tax:** If checked a field appears in which you have to set a **global tax** value. This tax will be applied by default to all invoices and is helpful with situations in which you only use a specific tax amount for all or most of your invoices. You can still change the invoice-specific tax when you edit your invoices.

[![Tax Handling & Advanced Settings](https://storage.googleapis.com/media.usabilitydynamics.com/Screen-Shot-2011-12-09-at-5.19.19-PM.png)](https://storage.googleapis.com/media.usabilitydynamics.com/Screen-Shot-2011-12-09-at-5.19.19-PM.png)

## Display Styles

Here you can set, enable or disable the WP-Invoice default style settings. Only change the default values if you are an advanced user who understands CSS styles and is able to create their own stylesheets.

*   **Do not load theme specific styles**: WP-Invoice includes specific CSS files that make invoices look good on the default Twenty Ten and Twenty Eleven themes. If you check this box, the specific stylesheets for the default themes will not be loaded. Generally, check it if you are not using either the Twenty Ten or the Twenty Eleven theme. Advanced users can create their own stylesheets for their themes using the css files located in wp-invoice/core/theme-specific.
*   **Load default CSS styles on the front-end**: If this is checked then the default WP-Invoice styling (included in wpi-default-style.css) will be used on the front-end to display invoices. Only disable it if you are and advanced user and want to style invoices on your own.

* * *