# Technical Guide for Plugins V6.0

This guide is designed to help the development team understand the setup and usage of key plugins on the website, especially focusing on the Tourfic plugin, which handles the core booking functionalities.

## Overview of Key Plugins

1. **Tourfic - Hotel, Tour, and Vacation Booking Solution for WooCommerce**
**Documentation** - [Tourfic Documentation](https://themefic.com/docs/tourfic/)
   - **Purpose**: This is the primary plugin used for managing hotel and tour bookings. It integrates with WooCommerce to handle payments and bookings seamlessly.
   - **Key Features**:
     - Allows for creating and managing hotel listings, including room types, availability, pricing, and special offers.
     - Supports custom booking forms for capturing customer information.
     - Integrates with payment gateways for handling payments through WooCommerce.
   - **Configuration**:
     - Navigate to **Tourfic Settings** under the WordPress dashboard.
     - Set up **General Settings**, such as currency, booking rules, and default settings for room availability.
     - Use the **Email Templates** section to customize the emails sent to customers (e.g., booking confirmation, cancellation).
     - Adjust **Hotel & Room Settings** to define room types, capacities, pricing, and availability.

2. **WooCommerce**
   - **Purpose**: Handles all e-commerce functionalities, including processing payments for hotel and tour bookings.
   - **Key Features**:
     - Supports multiple payment gateways.
     - Integrates directly with the Tourfic plugin to process payments for bookings.
     - Manages order history, allowing admin users to view and manage bookings through the WooCommerce order system.
   - **Configuration**:
     - Ensure payment gateways (e.g., Stripe, PayPal) are set up under **WooCommerce > Settings > Payments**.
     - Customize checkout settings to align with the booking process.
     - Use the **Orders** section to track bookings and manage payment statuses.

3. **Contact Form 7**
   - **Purpose**: Manages contact forms, including support and inquiry forms for customers.
   - **Configuration**:
     - Create or edit forms under **Contact > Contact Forms**.
     - Use shortcodes to embed forms on various pages.
     - Integrate with email notifications to ensure that inquiries reach the right department.

4. **Yoast SEO**
   - **Purpose**: Optimizes the website for search engines, ensuring that hotel listings and other content are more discoverable.
   - **Key Features**:
     - Focus keyword analysis and readability scores.
     - Sitemap generation for better indexing.
   - **Configuration**:
     - Adjust SEO settings for pages and posts under the **Yoast SEO** section of each page.
     - Review the **SEO Analysis** to improve on-page SEO.

5. **WP Mail SMTP**
   - **Purpose**: Ensures that all emails sent from the WordPress site (including booking confirmations) reach the recipient’s inbox.
   - **Configuration**:
     - Set up the email provider (e.g., Gmail, SMTP server) under **WP Mail SMTP > Settings**.
     - Perform a test email to verify the configuration.
     - This plugin is critical for ensuring that booking-related emails (confirmation, cancellations, reminders) are not marked as spam.

6. **Elementor**
   - **Purpose**: Provides a drag-and-drop page builder to create custom layouts for landing pages, hotel listings, and booking pages.
   - **Configuration**:
     - Access the **Elementor** editor through any page or post to customize its layout.
     - Use **Elementor Templates** to create reusable sections for the website, such as hotel listings or booking forms.
     - Integrate elements like contact forms or booking widgets directly into pages.

7. **UpdraftPlus**
   - **Purpose**: Handles automatic backups of the website, ensuring that data can be restored in case of a failure.
   - **Configuration**:
     - Schedule automatic backups under **Settings > UpdraftPlus**.
     - Configure backups to a cloud service (e.g., Google Drive, Dropbox).
     - Perform manual backups before making major changes to the site, such as plugin updates.

## Tourfic Plugin Specifics

### Setting Up Hotel Listings
1. Navigate to **Tourfic > Hotels** to add or edit hotel listings.
2. For each hotel:
   - Define room types, including descriptions, images, pricing, and availability.
   - Set policies for cancellations and booking holds.
   - Use the **Extra Services** option to offer additional services like airport transfers.

### Managing Bookings
1. All bookings are managed under **Tourfic > Bookings**.
2. Use the search function to find bookings by booking ID or customer name.
3. Change booking statuses (e.g., CONFIRMED, ONHOLD, CANCELLED) directly from the booking overview.
4. Ensure inventory updates automatically reflect in the room availability after each booking.

### Customizing Booking Forms
1. Customize the booking forms using **Tourfic > Settings > Booking Form**.
2. Use custom fields to capture additional information, such as special requests from customers.
3. Ensure the booking forms are mobile-responsive for a better user experience.

### Handling Payments with WooCommerce
1. Ensure that **WooCommerce** is enabled as the payment processor for bookings.
2. Customers will be redirected to the WooCommerce checkout page for completing payments.
3. Set up automated email notifications for order confirmation and cancellations under **WooCommerce > Emails**.

## Troubleshooting Common Issues

1. **Email Delivery Issues**:
   - Verify that **WP Mail SMTP** is configured correctly and perform a test email.
   - Ensure the email templates in **Tourfic** are properly set up and have placeholders for customer details.

2. **Plugin Conflicts**:
   - Disable all plugins except **Tourfic** and **WooCommerce** to identify if another plugin is causing conflicts.
   - Re-enable plugins one by one and test the booking flow after each to pinpoint the conflicting plugin.
   - Keep all plugins updated to avoid compatibility issues.

3. **Booking Not Reflecting in Inventory**:
   - Ensure that the room availability is updated correctly in the **Tourfic** settings.
   - Check the booking status (CONFIRMED, ONHOLD) as only confirmed bookings should impact inventory.
   - Review any custom code that might affect booking logic or room counts.

---

This technical guide should help the development team effectively manage the plugins, especially Tourfic, and ensure smooth operation of the booking system.