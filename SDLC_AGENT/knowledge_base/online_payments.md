# Online Payments — Domain Knowledge Base

This knowledge base provides general engineering context for online payment
systems. Payment rules vary by country, payment method, provider, and business
model; verify applicable requirements with qualified compliance and legal
experts before launch.

## Payment Lifecycle and Transaction States

A typical card payment moves through distinct stages: the customer submits a
payment, the provider authorizes or declines it, the merchant may capture an
authorization, and the payment network later settles funds. Authorization is
not the same as settlement or guaranteed receipt of funds. Model these stages
and their provider-specific states explicitly so users and operators can see
whether a payment is pending, authorized, captured, failed, refunded, or under
review.

Payment methods such as cards, bank transfers, and digital wallets can have
different confirmation times and reversal behavior. The user interface and
order workflow should communicate when an order is accepted, when payment is
still pending, and what happens if a payment is later reversed or disputed.

## Payment Provider and Network Integration

Use the payment provider's documented APIs and supported checkout flow. Hosted
checkout pages or provider-hosted fields can reduce the payment application's
exposure to raw card data, but do not by themselves remove all security or
compliance responsibilities. Confirm the integration's compliance scope with
the provider and a qualified assessor.

Use an idempotency mechanism for payment creation, capture, and refund
requests. A network timeout can occur after a provider has processed a
request, so blindly retrying without deduplication can charge or refund a
customer more than once. Keep a stable merchant-side operation identifier and
reconcile the final state with the provider.

Treat signed provider notifications, such as webhooks, as untrusted until
their signatures and timestamps have been verified using the provider's
documented procedure. Handle duplicate and out-of-order notifications safely,
and do not rely solely on a customer's browser redirect to confirm payment.
Provide a way to query the provider for the authoritative transaction status.

## Card Data and PCI DSS

The Payment Card Industry Data Security Standard (PCI DSS) applies to
organizations and systems that store, process, or transmit payment-card data.
The exact scope depends on the architecture and must be confirmed for the
specific integration. Prefer provider tokenization or hosted payment
components to avoid handling card numbers directly where practical.

Sensitive authentication data, including card verification codes, must not be
stored after authorization. Protect any payment account data that the
application is permitted to handle, restrict access to it, and avoid placing
payment credentials or full card numbers in application logs, analytics,
support tickets, or URLs.

## Customer Authentication and Regional Requirements

Use the authentication and payment-verification methods required by the
chosen provider, payment network, and operating regions. For example,
EMV 3-D Secure may be used for cardholder authentication, and Strong Customer
Authentication requirements may apply to some transactions in the European
Economic Area under PSD2, subject to applicable rules and exemptions.

Requirements differ across jurisdictions and can change. Identify where the
merchant and customers operate, which payment methods are offered, and which
parties are responsible for authentication, disclosures, receipts, and
complaint handling before finalizing requirements.

## Fraud, Disputes, and Refunds

Monitor transactions for suspicious patterns using proportionate controls,
such as velocity checks, risk signals from the provider, and review queues.
Define how suspected fraud is handled, how legitimate customers can resolve
false positives, and which actions require human review. Keep decision records
that support investigation without retaining unnecessary sensitive data.

Support full and partial refunds where the payment method and provider allow
them. Track the original transaction, refund requests, provider responses,
and final refund status so retries do not create duplicate refunds. Define an
operational process for disputes and chargebacks, including evidence
collection, response deadlines, and customer communication.

## Settlement, Reconciliation, and Financial Records

Reconcile provider transaction reports, fees, refunds, disputes, and
settlements with the merchant's order records and accounting ledger. Store
stable references that link each business order to provider operations and
settlement records. Detect missing, duplicated, delayed, or mismatched
transactions and make exceptions visible to operators.

Keep financial records accurate and access-controlled. Define retention and
deletion periods according to applicable accounting, privacy, and regulatory
requirements rather than retaining payment data indefinitely.

## Security, Privacy, and Auditability

Protect payment and customer data in transit and at rest using current
industry-standard controls. Apply least-privilege access, strong
authentication for administrative functions, secure secrets management, and
auditable changes to payment configuration. Never include API secrets or
authentication tokens in source control.

Collect only the personal data needed to complete and support a transaction.
Document the purposes for processing, retention periods, access roles, and
deletion behavior. Privacy obligations depend on the locations of the
business and customers, so identify the applicable laws and contractual
requirements during discovery.

Audit records should make it possible to trace important actions—such as
payment initiation, capture, refund, configuration changes, and operator
review—without exposing full payment credentials. Restrict access to logs and
protect them against unauthorized alteration.

## Reliability and Operational Resilience

Payment operations must tolerate provider errors, rate limits, timeouts, and
temporary outages. Use bounded retries with backoff only for operations that
are safe to retry, preserve idempotency across attempts, and surface
uncertain outcomes for reconciliation instead of reporting them as successful
or failed prematurely.

Define service-level objectives based on business needs, monitor payment
success and latency by provider and payment method, and alert on unusual
failure or reconciliation rates. Document incident procedures, provider
escalation paths, recovery expectations, and customer communications.

## User Experience and Accessibility

Show clear totals, currency, payment method, and any relevant fees before
confirmation. Provide accessible forms and understandable validation errors.
After submission, communicate whether the payment is confirmed, declined, or
still processing, and provide a safe way to check status without repeating
the payment.

Receipts and transaction history should use consistent identifiers and show
the date, amount, currency, and current status. Avoid exposing sensitive
payment information in notifications; use masked details where necessary.

## Testing and Release Readiness

Test successful, declined, pending, duplicate, delayed, reversed, refunded,
and disputed payment flows using provider-approved test environments. Include
network failures, invalid or repeated notifications, partial refunds, and
reconciliation mismatches in integration and recovery tests.

Before release, verify provider onboarding and any required network or
compliance assessments, review data flows and access controls, and test
monitoring and incident procedures. Reassess the integration when payment
providers, supported regions, payment methods, or relevant requirements
change.
