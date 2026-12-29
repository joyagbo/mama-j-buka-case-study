# Case Study: Mama J Buka, a Digital Menu and Ordering App

**Role:** Developer (build, deployment, maintenance)
**Client:** Mama J Buka, a restaurant in Asaba, Delta State, Nigeria
**Live site:** [www.mamajbuka.com.ng](https://www.mamajbuka.com.ng)
**Stack:** React, Vite, Firebase (Firestore and Auth), Paystack, Cloudinary, Vercel
**Status:** Live in production with real customers
**Source:** Private repository, because it is client work

## Overview

I built a mobile-first ordering app for a local restaurant. Customers browse the menu, choose pickup or delivery, pay online with Paystack, and send their order to the restaurant through a prefilled WhatsApp message. The restaurant starts cooking once that message arrives.
 
The app includes an admin panel where the owner can edit dishes, categories, photos, opening hours and delivery zones. Changes appear on the live site without a redeploy.

Since launch the app has processed **200+ paid orders**

## The problem

The restaurant took orders through phone calls and WhatsApp chats. That meant:

- Customers asked the same questions repeatedly: what's available, what does it cost, do you deliver to my area
- Orders were written down by hand, with room for mistakes in items, totals and addresses
- Payment was often settled after the food was ready, which meant chasing money
- The menu lived in the owner's head and in screenshots

## The solution

**Customer flow**

1. The customer browses by category or search, with popular dishes first
2. They choose pickup or delivery, and for delivery pick a zone with its fee
3. Dishes that need a swallow choice ask for it before going into the cart
4. They enter their name and phone number, and an address for delivery
5. They pay in the Paystack popup
6. After payment, one button opens WhatsApp with the full order prefilled: items, swallow choices, address, total and payment reference
6. The restaurant receives the message and starts cooking

**Owner flow:** log in to the admin panel and edit dishes, categories, photos, opening hours and delivery zones. Changes go live immediately through Firestore.

<table align="center">
  <tr>
    <td align="center"><img src="images/menu.png" alt="Menu with categories, search and dishes" width="200" /><br/><sub>1. Browse the menu</sub></td>
    <td align="center"><img src="images/order-type.png" alt="Choosing pickup or delivery" width="200" /><br/><sub>2. Choose pickup or delivery</sub></td>
    <td align="center"><img src="images/cart.png" alt="Order summary with totals and checkout form" width="200" /><br/><sub>3. Review the order and checkout</sub></td>
    <td align="center"><img src="images/success.png" alt="Payment successful screen with the WhatsApp button" width="200" /><br/><sub>4. Send the order on WhatsApp</sub></td>
  </tr>
</table>
 
**What the restaurant receives** on WhatsApp, with the payment reference included (customer details are made up for this screenshot):
 
<p align="center">
  <img src="images/whatsapp-order.png" alt="Prefilled WhatsApp order message with items, fees, total paid and payment reference" width="320" />
</p>
 
**The owner's admin panel** lets her manage categories and menu items without a developer:
 
<p align="center">
  <img src="images/admin.png" alt="Admin panel with categories and menu items" width="240" />
</p>

## Technical decisions

**Payments go to the client's account.** The app uses only Paystack's public key in the browser. Payment details and secret keys never touch my code, and the money lands directly in the client's own Paystack account.
 
**WhatsApp as the order handoff.** The restaurant starts cooking after receiving the WhatsApp message, so the app ends there. The trade-off is that the app can't know whether the customer actually pressed send. To cover that gap, the order details (customer name, phone, items with swallow choices, order type, address and note) are attached to each Paystack payment as custom fields. Even if the WhatsApp message never arrives, the restaurant can open the payment in Paystack and see what was ordered and where it goes. The payment reference in the WhatsApp message also lets staff match the two.
 
**A short checkout form.** The form asks only for name, phone and, for delivery, an address. I decided not to ask for an email address, because every extra field makes it more likely that a customer abandons the order.
 
**Firestore instead of a custom backend.** For a menu edited by one person, a managed database with live listeners was the right size. Menu, hours and delivery zones load from Firestore, and the app uses Firestore's local browser cache so data can load from the device when the connection is slow.
 
**Keeping the security surface small.** Sign-up in Firebase Auth is disabled, so only the owner's account exists. Firestore rules allow public reads of the menu and settings, and require authentication for writes. I plan to rewrite the rules when order saving is added, giving customers create-only access to an orders collection and keeping reads admin-only.
 
**Pickup option.** I added pickup at the client's request, alongside delivery.

## The refactor

`App.jsx` had grown to about 1,000 lines mixing layout, cart logic, payment code, styles and message formatting. Because the app was live, I refactored it in small steps, each tested and committed separately, with a rule that **refactor commits must not change behaviour**:
 
- Styles moved to `styles.js`
- Currency formatting, the WhatsApp message builder and form validation moved to `utils/`
- The cart drawer was split into focused components: order type chooser, cart list, order summary, checkout form, checkout footer and success screen
- Firebase loading moved into a `useMenu` hook
- Unused state, imports and commented-out code were removed
 
`App.jsx` is now roughly half its original size, and each part can be read and changed on its own. I tested a full payment on my machine with Paystack's test key before merging to production through a pull request, keeping the commit history visible.

## Working with a live client
 
Customer-facing wording and screens are the client's decision.
 
I'm also adding protective changes that customers shouldn't notice in normal use. On a development branch, I have a guard that drops dishes deleted from the menu out of the cart and blocks any invalid total before payment. I also have validation for Nigerian phone numbers and a minimum delivery address length.

## Results

- Live and used daily by a real restaurant
- **200+ paid orders** processed through the app since launch
- The owner updates prices, dishes and delivery fees herself, with no developer in the loop
- A codebase that is clearly split up and ready for the next features

## What's next

1. **Separate preview environments:** a separate Firebase project and the Paystack test key for previews.
2. **Admin panel hardening:** error handling and validation on saves, and splitting it into smaller components.
3. **Smaller improvements:** keeping the cart across reloads, a closed-hours notice, larger small text, and loading admin code only for the owner to reduce the bundle size customers download.
## Tech summary

React, Vite, Firebase Firestore, Firebase Authentication, Paystack, Cloudinary, Vercel, Git and GitHub.

---

*I'm Joy Agbo, a backend developer (Node.js, MongoDB, MySQL) building full-stack projects.*
