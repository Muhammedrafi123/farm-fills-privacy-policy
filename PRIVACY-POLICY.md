# Privacy Policy — Farm Fills Admin App

**Last updated:** 16 July 2026

This Privacy Policy explains how the **Farm Fills Admin** mobile application ("the App") handles information. The App is an **internal operations tool** used exclusively by authorized Farm Fills staff to manage orders, products, deliveries, and related business operations. It is not distributed to or intended for use by the general public or Farm Fills' customers.

> **Note to Farm Fills before publishing:** the bracketed items below (legal entity name, contact email, postal address) need to be filled in with your confirmed business details before this document is hosted publicly. Everything else describes the App's actual behavior as implemented in the codebase.

---

## 1. Who this policy covers

This policy applies to **[Farm Fills / legal entity name]** ("we", "us", "our"), the operator of the Farm Fills Admin App, and to the staff members who use it.

---

## 2. Information the App handles

The App is a front-end interface to Farm Fills' internal business systems. It does not run its own independent data-collection service; it displays and edits business records stored on Farm Fills' backend server, and performs the following data flows:

### 2.1 Business operations data
While using the App, authorized staff can view and manage:
- Customer records (name, phone number, delivery address, order history) as needed to fulfil orders
- Delivery staff accounts and assignments
- Product catalog, pricing, and margin configuration
- Orders, purchase, packing, billing, and delivery-route records
- Expense and profit/loss records

This data is stored on Farm Fills' backend database and is only presented within the App for staff to carry out their operational duties. The App itself does not sell, rent, or share this data with unrelated third parties.

### 2.2 Product images
When a staff member adds or edits a product, the App can request access to the device's **photo library** (not the camera) to select an image. Selected images are uploaded directly to **Cloudinary**, a third-party image hosting service, and the resulting image URL is stored against the product record. The App does not access, scan, or upload any other photos on the device beyond what the staff member explicitly selects.

### 2.3 Push notifications
The App uses **Expo's push notification service** (built on Firebase Cloud Messaging on Android) to alert staff about new orders. To enable this, the App registers the following with Farm Fills' backend:
- A device push token (issued by Expo/Firebase)
- The device platform (Android/iOS)
- A device label derived from the device name and model (e.g. "Pixel 7"), so staff can identify their own registered devices

This is used solely to deliver order-related push notifications to the correct device. Staff can disable notifications at any time through their device's system settings.

### 2.4 Sharing to WhatsApp and other apps
The App can generate images and text (such as invoices, receipts, and promotional menu price lists) and hand them to the device's standard **share sheet** at the staff member's request, so they can send them via WhatsApp or any other app installed on the device. This is a one-time, user-initiated action — the App does not automatically or silently send messages on a staff member's behalf.

### 2.5 What the App does *not* do
- The App does not access device location.
- The App does not access the camera (only the photo library, and only when a staff member chooses to add a product image).
- The App does not include any third-party analytics, advertising, or tracking SDKs.
- The App does not read contacts, call logs, SMS, or files unrelated to the product-image flow described above.

---

## 3. How information is used

Information handled by the App is used exclusively to operate the Farm Fills business — processing orders, managing deliveries, maintaining the product catalog, and notifying staff of operational events. It is not used for advertising, and it is not sold to third parties.

---

## 4. Third-party services

| Service | Purpose | Data involved |
|---|---|---|
| Farm Fills backend API | Core business data (orders, customers, products, etc.) | As described in §2.1 |
| Cloudinary | Hosting of product images | Images selected by staff |
| Expo push notification service / Firebase Cloud Messaging | Delivering push notifications | Push token, platform, device label |
| WhatsApp (or other installed apps) | Optional sharing of generated business documents | Only what the staff member chooses to share, at the moment they choose to share it |

Each of these services has its own privacy practices governing the data it processes on our behalf.

---

## 5. Data retention

Business records (orders, customers, products, etc.) are retained on Farm Fills' backend in line with normal business record-keeping needs. Push tokens are retained while a device remains registered for notifications and are removed when a staff member's device is unregistered.

---

## 6. Data security

Access to the App and the business data it displays is restricted to authorized Farm Fills staff. Data in transit between the App and Farm Fills' backend is transmitted over HTTPS.

---

## 7. Children's privacy

The App is a business tool intended solely for use by adult staff members of Farm Fills and is not directed at, nor knowingly used by, children.

---

## 8. Changes to this policy

We may update this Privacy Policy from time to time to reflect changes in the App's functionality. The "Last updated" date at the top of this document will reflect the most recent revision.

---

## 9. Contact us

If you have questions about this Privacy Policy or how the App handles information, contact us at:

- **Email:** [privacy@farmfills.com]
- **Phone:** +91 [contact number]
- **Address:** [registered business address]
