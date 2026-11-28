# E-commerce Module

Load when the site type is E-commerce (or includes a store).

## Contents
1. Product model
2. Admin sections
3. Orders module
4. Admin dashboard additions
5. Customer order panel
6. E-commerce security

## 1. Product model

```text
Product
├── Title, Slug, SKU
├── Description, Short Description
├── Price, Discount Price
├── Inventory
├── Categories, Brand
├── Attributes, Variants
├── Images, Image Alt Text
├── Related Products
└── SEO Title, SEO Description, SEO Metadata
```

## 2. Admin sections

Products, Categories, Brands, Orders, Customers, Discounts, Inventory (where applicable to the project).

## 3. Orders module

The Admin Panel must include a complete Orders Management section.

Order data: order number, customer info, ordered products, quantities, prices, discounts, taxes where applicable, shipping cost, total, payment method, payment status, order status, shipping info, customer notes, admin notes, created/updated dates.

Admin capabilities: search, filter, sort, paginate, view details, change order status, update payment status where appropriate, cancel, mark shipped, mark delivered, process refunds where the payment architecture supports it.

Default statuses (the status system must be extensible, so model it so new statuses can be added without a rewrite):

```text
PENDING  PAID  PROCESSING  SHIPPED  DELIVERED  CANCELLED  REFUNDED  PAYMENT_FAILED
```

## 4. Admin dashboard additions

Total orders, today's orders, pending orders, completed orders, revenue, recent orders, top products, sales trends, order trends. Use charts where they help.

## 5. Customer order panel

"My Orders": view orders and details, ordered products, quantities, total, payment status, order status, shipping info, order history.

Customers may access only their own orders. Enforce ownership server-side on every order read: a customer changing `/orders/123` to `/orders/124` must get nothing. Scope queries by the authenticated user id, not just by the path id, and return a not-found rather than a forbidden that confirms existence.

## 6. E-commerce security

Never trust client-provided: product prices, discounts, totals, payment status, inventory, customer ownership.

- Recalculate order totals server-side from database prices, validated discounts, and server-side shipping/tax rules.
- Validate quantities (positive integers, within stock and sane limits).
- Payment status changes come only from verified payment-provider webhooks or authorized admin actions, never from client requests.
- Restrict order status transitions to authorized roles and valid transitions.
- Protect order APIs against IDOR, broken access control, price manipulation, quantity manipulation, payment-status spoofing and unauthorized status changes.
- Inventory decrement should be atomic/transactional to avoid overselling.
