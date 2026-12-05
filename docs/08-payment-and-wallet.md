# Chapter 8: Payments, Wallet System and Refund Management

← Back to Main README

## 8.1 Introduction

Payment processing is a critical component of LoveDigitals Importation Hub. It provides the financial infrastructure required to support customer purchases, wallet funding, transaction tracking and refund management.

To deliver a reliable and flexible payment experience, I integrated Paystack into the backend and developed a dedicated customer wallet system supported by independent financial transaction records and administrative management functionality.

The payment architecture supports two primary checkout methods:

- Direct order payments through Paystack.
- Wallet-based payments using the customer's available wallet balance.

The implementation also incorporates payment verification, webhook processing, financial transaction safeguards and refund management.

All payment-related workflows documented in this chapter have been implemented, deployed and tested end-to-end in the production environment.

## 8.2 Payment Technology Stack

The payment and wallet infrastructure is built using the following technologies:

| Technology | Purpose |
|---|---|
| Paystack | Payment processing and refund integration |
| Axios | HTTP communication with the Paystack API |
| Node.js | Backend runtime environment |
| Express.js | Payment and wallet API routes |
| MongoDB | Persistent storage of financial records |
| Mongoose | Database modelling and data management |
| MongoDB Transactions | Atomic execution of supported financial operations |
| JWT | Authentication and protection of financial endpoints |

## 8.3 Paystack Integration

Paystack provides the external payment infrastructure for the application, enabling customers to make payments securely.

The backend communicates with the Paystack API through Axios requests. Payment operations are handled server-side to ensure that sensitive payment credentials are not exposed to the frontend.

The Paystack secret key is stored in the backend environment configuration:

```env
PAYSTACK_SECRET_KEY=your_paystack_secret_key
```

The secret key remains on the backend and is never exposed through the frontend application.

The integration supports:

- Payment initialisation.
- Payment verification.
- Transaction reference validation.
- Refund-related operations.
- Payment webhook processing.

![Paystack Payment Controller](PaystackPaymentController.jpg)

*Figure 8.1: Paystack API integration within the backend payment controller, including payment service configuration and order stock deduction protection.*

## 8.4 Direct Order Payment

The application supports direct order payments through Paystack.

When a customer selects Paystack during checkout, the frontend communicates with the backend to initiate the payment process.

The backend exposes the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/payments/initialize` | Initialise order payment |
| POST | `/api/payments/verify` | Verify payment |

### Payment Initialisation

When a customer initiates payment, the backend performs the following operations:

1. Receives the order and payment information.
2. Validates the relevant order details.
3. Communicates with the Paystack API.
4. Initialises the payment transaction.
5. Returns the payment information required by the frontend to continue the checkout process.

![Order Payment Initialization](OrderPaymentInitialization.jpg)

*Figure 8.2: Backend order payment initialization, including order validation and payment service configuration checks.*

### Payment Verification

After the customer completes payment, the backend verifies the transaction directly with Paystack.

The verification process checks critical transaction details, including:

- Payment status.
- Transaction reference.
- Amount paid.
- Currency.

The expected transaction currency is NGN.

Following successful verification, the backend updates the corresponding order payment information.

Important order fields include:

- `isPaid`
- `paymentStatus`
- `paymentReference`
- `paymentMethod`
- `paymentChannel`
- `paidAt`
- `receiptNumber`

The application also supports payment receipt email delivery and records `receiptSentAt` where applicable.

### Payment Return Route

The frontend uses the following route to handle the customer's return after completing a Paystack payment:

`/payment-return`

This route supports the payment return experience and communicates with the backend to complete payment verification.

## 8.5 Customer Wallet Architecture

In addition to direct Paystack payments, I developed a dedicated customer wallet system.

The wallet provides customers with an alternative payment method by allowing them to maintain a balance on the platform and use available funds during checkout.

The wallet is modelled separately from the customer's ordinary account information, allowing financial activities to be managed independently.

### Wallet Model

The Wallet model includes the following fields:

- User reference.
- Wallet balance.
- Currency.
- Wallet status.
- Creation timestamp.
- Update timestamp.

The wallet balance is stored using:

`balanceKobo`

This approach stores monetary values as integer amounts in kobo rather than relying on floating-point naira values.

For example:

| Naira | Kobo |
|---|---:|
| ₦100 | 10,000 |
| ₦1,000 | 100,000 |
| ₦5,000 | 500,000 |
| ₦10,000 | 1,000,000 |

The wallet uses NGN as its currency and supports active and frozen statuses.

![Wallet Model](WalletModel.jpg)

*Figure 8.3: MongoDB Wallet schema, showing the customer reference and balance storage in kobo.*

### Wallet Creation

The backend includes a utility named `getOrCreateWallet`.

It retrieves an existing wallet associated with a customer or creates one when no wallet exists.

Newly created wallets are initialised with a zero balance.

This ensures that customers can access their wallet functionality without requiring a separate manual wallet creation process.

### Wallet Balance Endpoint

`GET /api/wallet/my`

This protected endpoint retrieves the authenticated customer's wallet information, including the available balance and relevant wallet details.

## 8.6 Wallet Funding

Customers can fund their wallets through the integrated Paystack payment infrastructure.

The wallet funding functionality is exposed through the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/wallet/fund` | Initialise wallet funding |
| POST | `/api/wallet/verify-funding` | Verify wallet funding |

The application enforces a minimum wallet funding amount of ₦100.

### Wallet Funding Process

The wallet funding workflow follows these steps:

1. The customer enters the desired funding amount.
2. The backend validates the amount against the minimum funding requirement.
3. The amount is converted from naira to kobo.
4. Paystack payment is initialised.
5. The customer completes the payment.
6. The backend verifies the transaction with Paystack.
7. The wallet is credited following successful verification.
8. A corresponding wallet transaction record is created.

The application uses:

`utils/creditWalletFunding.js`

to support the wallet funding operation.

MongoDB transactions and idempotency safeguards help maintain consistency and prevent the same successful funding operation from being credited repeatedly.

![Wallet Funding Initialization](WalletFunding.jpg)

*Figure 8.4: Wallet funding initialization, including amount validation, minimum funding requirements and conversion from naira to kobo.*

### Wallet Return Route

The frontend uses:

`/wallet/return`

This route handles the customer's return after wallet funding and supports the subsequent funding verification flow.

## 8.7 Paystack Webhook Integration

The application includes a Paystack webhook endpoint:

`POST /api/refunds/paystack/webhook`

Webhooks allow Paystack to communicate relevant payment and refund events to the backend.

The implementation validates incoming webhook signatures using HMAC SHA-512 and the configured Paystack secret key.

Supported event types include:

- `charge.success`
- `refund.pending`
- `refund.processing`
- `refund.needs-attention`
- `refund.processed`
- `refund.failed`

Webhook processing enables the backend to receive and handle relevant payment and refund updates from Paystack.

This provides an additional mechanism for synchronising payment-related events between the external payment provider and the application.

## 8.8 Wallet-Based Order Checkout

One of the major features of the wallet architecture is the ability for customers to pay for orders directly using their available wallet balance.

The functionality is implemented in:

`controllers/walletCheckoutController.js`

The endpoint is:

`POST /api/wallet/pay-for-order`

### Wallet Checkout Validation

Before processing a wallet payment, the backend performs several validation checks:

- Confirms that the order exists.
- Verifies that the authenticated customer owns the order.
- Checks whether the order has already been paid.
- Checks whether the order has been cancelled.
- Validates pending payment restrictions.
- Confirms that the customer's wallet exists.
- Checks that the wallet is active.
- Verifies that the wallet has sufficient funds.

These checks help prevent unauthorised transactions and invalid payment attempts.

### Wallet Checkout Process

Following successful validation:

1. The order amount is calculated.
2. The available wallet balance is checked.
3. The required amount is debited from the wallet.
4. Stock quantities are updated.
5. Relevant cart information is cleared.
6. The order payment status is updated.
7. A corresponding wallet transaction is recorded.

The operation uses a MongoDB transaction to help maintain consistency across the related database updates.

### Idempotency

The wallet checkout process uses an idempotency key based on the order identifier:

`wallet-order-{orderId}`

This helps prevent duplicate wallet debits when the same order payment request is processed more than once.

The wallet debit utility is:

`utils/debitWallet.js`

## 8.9 Wallet Transaction History

The application maintains a separate transaction history for wallet activities.

Customers can retrieve their wallet transaction history through:

`GET /api/wallet/transactions`

The WalletTransaction model records financial activities that affect wallet balances.

Supported transaction types include:

- Funding.
- Purchase.
- Refund.
- Adjustment.
- Reversal.

Transaction records contain information such as:

- Transaction type.
- Credit or debit direction.
- Amount in kobo.
- Previous balance.
- Resulting balance.
- Transaction status.
- Related order or refund.
- Idempotency information.
- Additional metadata.

Separating transaction records from the wallet balance provides a traceable history of financial activities and makes it easier to inspect individual wallet operations.

## 8.10 Administrative Wallet Management

The application includes administrative wallet management functionality that provides authorised administrators with visibility and control over customer wallet records.

Administrators can retrieve customer wallets, inspect transaction histories and perform authorised wallet adjustments.

### Administrative Wallet Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/wallet/admin/all` | Retrieve customer wallets |
| GET | `/api/wallet/admin/:userId` | View a customer's wallet |
| GET | `/api/wallet/admin/:userId/transactions` | View wallet transactions |
| POST | `/api/wallet/admin/:userId/adjust` | Adjust a wallet balance |

### Wallet Adjustments

The wallet adjustment functionality supports administrative credit and debit operations.

The implementation includes:

- A maximum adjustment amount of ₦1,000,000.
- Adjustment reason.
- Transaction direction.
- Idempotency information.
- Administrator identification.
- Corresponding transaction records.

These records provide an audit trail for administrative wallet changes and improve visibility into financial adjustments performed on customer accounts.

## 8.11 Refund Management

Refund management was implemented to support situations where customers are eligible to receive money back for their orders.

The refund architecture supports three refund methods:

1. Paystack refunds.
2. Manual refunds.
3. Wallet refunds.

Before processing a refund, the refund controller validates that the relevant cancellation request has been approved and that the original order was paid.

This helps ensure that refund operations are associated with eligible orders and approved cancellation requests.

### 8.11.1 Paystack Refunds

The administrative endpoint is:

`POST /api/refunds/admin/paystack/:orderId`

This endpoint initiates a refund through the Paystack integration.

The application also supports webhook updates for relevant refund processing events, allowing the backend to handle changes communicated by Paystack.

### 8.11.2 Manual Refunds

The administrative endpoint is:

`POST /api/refunds/admin/manual/:orderId`

This method records manual refund information, including bank or supported transfer details.

The endpoint records the refund operation and its supporting information.

It is important to distinguish this process from an actual bank transfer: the endpoint records the manual refund but does not independently execute an external bank transfer.

### 8.11.3 Wallet Refunds

The administrative endpoint is:

`POST /api/refunds/admin/wallet/:orderId`

This method credits the customer's wallet when a wallet refund is selected.

Before processing, the backend validates:

- The original order.
- The order payment status.
- The approved cancellation request.
- The remaining refundable amount.
- The customer's wallet status.

The operation uses a MongoDB transaction and idempotency safeguards to maintain consistency between the wallet credit and the associated refund records.

## 8.12 Refund Status Management

The refund system supports the following statuses:

- `pending`
- `processing`
- `needs_attention`
- `processed`
- `failed`

These statuses provide visibility into the progress and outcome of refund operations.

The administrative refund endpoints include:

`GET /api/refunds/admin`

and:

`GET /api/refunds/admin/order/:orderId`

These endpoints allow administrators to retrieve refund records and inspect refund information associated with individual orders.

## 8.13 Production Implementation and Testing

The payment and wallet system represents a fully integrated part of the application's backend infrastructure rather than a collection of isolated API endpoints.

The payment-related workflows documented in this chapter have been implemented, deployed and tested end-to-end in the production environment.

The implemented functionality includes:

- Paystack order payment initialisation.
- Order payment verification.
- Payment status updates.
- Payment receipt handling.
- Wallet creation and balance retrieval.
- Wallet funding.
- Wallet funding verification.
- Paystack webhook processing.
- Wallet-based order checkout.
- Wallet transaction history.
- Administrative wallet management.
- Wallet adjustments.
- Paystack refunds.
- Manual refund processing.
- Wallet refunds.
- Refund status management.

Production testing was important because financial operations require more than confirming that individual API endpoints return successful responses.

The complete workflow must operate correctly across the frontend, backend, payment provider and database.

## 8.14 Financial Integrity and Transaction Safeguards

Financial integrity is an important consideration in the design of the wallet and refund architecture.

The application incorporates several safeguards to help protect financial records and maintain consistency across payment operations.

These include:

- Storing monetary values in kobo.
- Validating wallet balances.
- Preventing negative balances.
- Checking order ownership.
- Verifying payment status.
- Validating refundable amounts.
- Using MongoDB transactions for supported operations.
- Implementing idempotency keys.
- Maintaining separate wallet transaction records.
- Validating Paystack webhook signatures.

Together, these safeguards help reduce the risk of duplicate transactions, unauthorised financial operations and inconsistent wallet records.

## 8.15 Conclusion

The payment and wallet infrastructure is one of the major functional components of LoveDigitals Importation Hub.

By integrating Paystack with a dedicated customer wallet architecture, I implemented a flexible financial system that supports direct order payments, wallet funding, wallet-based checkout, transaction history, administrative wallet management and refund processing.

The implementation combines external payment processing with internal financial record management, transaction safeguards and administrative oversight.

With the payment-related workflows deployed and tested end-to-end in production, the platform has a financial foundation capable of supporting its current shopping operations and future expansion.

---

← Previous: Authentication and Security | Back to Main README | Next: Deployment and AWS Infrastructure →
