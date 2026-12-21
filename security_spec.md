# Security Specification — Taj Disposable Products

## 1. Master Relationship & Trust Model
- **Admin Authority**: Verified email `tajuniqueproducts@gmail.com` (`request.auth.token.email_verified == true`) OR document existence at `/admins/{request.auth.uid}`. Never relies on client claims.
- **Public Catalog**: `/categories/{categoryId}` and `/products/{productId}` are publicly readable (`get`, `list`) and writable exclusively by authorized admins.
- **Store Configuration**: `/storeSettings/{settingId}` is publicly readable by exact ID (`public`) and writable exclusively by admins.
- **PII Isolation**: `/orders/{orderId}` and `/wholesaleQuotes/{quoteId}` contain customer phone numbers, emails, and delivery addresses.
  - `create`: Allowed for guest or authenticated shoppers strictly enforcing `status == 'Pending'`, server timestamps (`request.time`), bounded field lengths, bounded line items (`<= 40`), and non-negative numeric totals.
  - `get` / `list`: Strictly restricted to authorized admins OR the signed-in owner (`resource.data.customerId == request.auth.uid` for orders, `resource.data.requesterId == request.auth.uid` for quotes).
  - `update` / `delete`: Restricted strictly to authorized admins with `isValidOrder` / `isValidQuote`, immutable `createdAt`, immutable `orderNumber` / `customerId` / `requesterId`, and `updatedAt == request.time`.

## 2. Data Invariants
1. No document ID may exceed 128 chars or contain characters outside `^[a-zA-Z0-9_\-]+$`.
2. Every string field is bounded with `.size() <= MAX` matching `firebase-blueprint.json`.
3. `Product.categoryId` must reference an existing `/categories/{categoryId}` document on create.
4. `Product.retailPrice >= 0`, `Product.wholesalePrice >= 0`, `Product.stockQty >= 0`, `Product.bulkDiscountPercent >= 0 && <= 60`.
5. `Order.orderNumber` must match `^TAJ-[0-9]{4}-[A-Z0-9]{4,8}$`.
6. `Order.items` must be a list of `1..40` items where `items[0]` is a map.
7. Guests (`request.auth == null`) may only submit `customerId == 'guest'` and `requesterId == 'guest'`; signed-in users must match `request.auth.uid`.
8. Unverified email tokens matching `tajuniqueproducts@gmail.com` are rejected (`email_verified == true` is mandatory).
9. `Order.status` starts at `'Pending'` and may only transition via authorized admin updates.

## 3. Dirty Dozen Adversarial Payloads
1. **Unverified Admin Spoof**: Token `{ email: "tajuniqueproducts@gmail.com", email_verified: false }` attempts `DELETE /products/p1` -> DENIED.
2. **Self-Assigned Admin**: Regular user `{ uid: "u1", email: "user@example.com", email_verified: true }` attempts `SET /admins/u1` -> DENIED.
3. **Catalog Poisoning**: Regular user attempts `CREATE /products/fake` -> DENIED.
4. **Shadow Field Injection on Order**: Guest submits order with extra key `isPaid: true` -> DENIED by `hasOnly(...)`.
5. **Status Skipping on Order Create**: Guest submits order with `status: "Delivered"` -> DENIED.
6. **PII Scraping (`list /orders`)**: Unauthenticated or non-admin user runs `list /orders` without `customerId == uid` -> DENIED.
7. **Cross-User Order Read (`get /orders/o2`)**: User `u1` reads order belonging to `u2` -> DENIED.
8. **ID Poisoning**: Creating `/products/` with 200-char ID or invalid characters (`../hack`) -> DENIED by `isValidId()`.
9. **Client Timestamp Tampering**: Submitting order with backdated `createdAt` instead of `serverTimestamp()` -> DENIED.
10. **Array Bomb**: Submitting order with 100 items in `items` -> DENIED by `data.items.size() <= 40`.
11. **Value Poisoning on Update**: Admin updates order with `status: "HackedStatus"` or negative `totalAmount` -> DENIED by `isValidOrder()`.
12. **Immutability Breach**: Updating order `orderNumber` or `createdAt` -> DENIED.
