# Requirements Document - POS Supermarket Backend

## Introduction

This document specifies the requirements for the POS Supermarket Backend, a Sales REST API that serves as the backend for a supermarket Point of Sale system. The backend integrates with an existing React+TypeScript frontend and consumes external Product and Customer APIs.

The system manages the complete sales lifecycle including product search, customer management, sale creation, checkout processing, payment handling, sale modification (freeze, resume, cancel), returns processing, and receipt generation.

## Glossary

- **POS_System**: The Point of Sale backend system that processes supermarket transactions
- **Sale**: A transaction entity representing a customer purchase, tracked through a defined lifecycle
- **Product_API**: External service providing product catalog, stock, and price information
- **Customer_API**: External service providing customer data and credit status information
- **Terminal**: The physical or virtual checkout station where sales are processed
- **Cashier**: The employee operating a terminal to process sales
- **Active_Sale**: A sale currently being built with items, not yet completed
- **Frozen_Sale**: A sale placed on hold, preserving items and totals for later resumption
- **Completed_Sale**: A sale that has been checked out with payment processed
- **Cancelled_Sale**: A sale that has been voided before completion
- **Returned_Sale**: A completed sale that has been fully or partially refunded
- **Line_Item**: An individual product entry within a sale, including quantity and price snapshot
- **Cart_Discount**: A discount applied at the sale level (not per-item)
- **Line_Discount**: A discount applied to a specific line item
- **Tax_Rate**: The applicable tax percentage for taxable items (default 19%)
- **Credit_Sale**: A sale where payment is made on customer credit (requires approved customer)
- **Cash_Sale**: A sale where payment is made immediately with cash
- **Return_Receipt**: A receipt documenting items returned from a completed sale
- **Credit_Note**: A document issued for credit sales that are returned, instead of cash refund
- **Transaction_ID**: A unique identifier generated for each completed sale
- **Credit_Reference_Number**: A unique identifier generated for credit sales

## Requirements

### Requirement 1: Product Search by Name

**User Story:** As a cashier, I want to search for products by name, so that I can quickly find products when the barcode is not available.

#### Acceptance Criteria

1. WHEN a name search query is provided, THE POS_System SHALL return all products whose name contains the query string (case-insensitive, partial match)
2. WHEN a name search query is provided, THE POS_System SHALL return products with fields: `id`, `name`, `barcode`, `unitPrice`, `stock`, `category`, `taxable`
3. WHEN the Product_API is unavailable, THE POS_System SHALL return HTTP 503 Service Unavailable with message "Product service temporarily unavailable"
4. WHEN a name search yields no results, THE POS_System SHALL return an empty list with HTTP 200 OK

### Requirement 2: Product Search by Barcode

**User Story:** As a cashier, I want to search for products by exact barcode, so that I can quickly add items using a barcode scanner.

#### Acceptance Criteria

1. WHEN a barcode search query is provided, THE POS_System SHALL return the product with exact barcode match
2. WHEN a barcode search query is provided, THE POS_System SHALL return the product with fields: `id`, `name`, `barcode`, `unitPrice`, `stock`, `category`, `taxable`
3. WHEN no product matches the barcode, THE POS_System SHALL return HTTP 404 Not Found with message "Product not found"
4. WHEN the Product_API is unavailable, THE POS_System SHALL return HTTP 503 Service Unavailable with message "Product service temporarily unavailable"

### Requirement 3: Product Search with Pagination

**User Story:** As a cashier, I want to search for products with pagination, so that I can browse large product catalogs efficiently.

#### Acceptance Criteria

1. WHEN a product search is performed, THE POS_System SHALL support pagination parameters `page` and `size`
2. WHEN pagination parameters are not provided, THE POS_System SHALL use default values: page=0, size=20
3. WHEN a category filter is provided, THE POS_System SHALL return only products in that category
4. WHEN multiple search criteria are provided, THE POS_System SHALL apply all filters (name, barcode, category) as AND conditions

### Requirement 4: Customer Search by Name

**User Story:** As a cashier, I want to search for customers by partial name, so that I can find customers for credit sales.

#### Acceptance Criteria

1. WHEN a name search query is provided, THE POS_System SHALL return all customers whose full name contains the query string (case-insensitive, partial match)
2. WHEN a name search query is provided, THE POS_System SHALL return customers with fields: `customerId`, `fullName`, `documentType`, `documentNumber`, `creditStatus`
3. WHEN the Customer_API is unavailable, THE POS_System SHALL return HTTP 503 Service Unavailable with message "Customer service temporarily unavailable"
4. WHEN a name search yields no results, THE POS_System SHALL return an empty list with HTTP 200 OK

### Requirement 5: Customer Search by Document Number

**User Story:** As a cashier, I want to search for customers by exact document number, so that I can quickly find a specific customer.

#### Acceptance Criteria

1. WHEN a document number search query is provided, THE POS_System SHALL return the customer with exact document number match
2. WHEN a document number search query is provided, THE POS_System SHALL return the customer with fields: `customerId`, `fullName`, `documentType`, `documentNumber`, `creditStatus`
3. WHEN no customer matches the document number, THE POS_System SHALL return HTTP 404 Not Found with message "Customer not found"
4. WHEN the Customer_API is unavailable, THE POS_System SHALL return HTTP 503 Service Unavailable with message "Customer service temporarily unavailable"

### Requirement 6: Sale Creation

**User Story:** As a cashier, I want to create a new sale, so that I can begin processing a customer transaction.

#### Acceptance Criteria

1. WHEN a sale creation request is received, THE POS_System SHALL create a new sale in ACTIVE state
2. WHEN a sale is created, THE POS_System SHALL require the `terminalId` field
3. WHEN a sale is created, THE POS_System SHALL register the `cashierId` from the request header or authentication token
4. WHEN a sale is created, THE POS_System SHALL optionally accept a `customerId` field
5. WHEN a sale is created without items, THE POS_System SHALL initialize an empty item list
6. WHEN a sale is created, THE POS_System SHALL return HTTP 201 Created with the sale details including generated `saleId`

### Requirement 7: Sale Retrieval

**User Story:** As a cashier, I want to retrieve a sale by its ID, so that I can view or modify an existing sale.

#### Acceptance Criteria

1. WHEN a sale retrieval request is received with a valid `saleId`, THE POS_System SHALL return the complete sale details
2. WHEN a sale is retrieved, THE POS_System SHALL include all line items with fields: `productId`, `name`, `barcode`, `unitPrice`, `quantity`, `taxable`, `lineDiscountType`, `lineDiscountValue`
3. WHEN a sale is retrieved, THE POS_System SHALL include calculated totals with fields: `subtotal`, `lineDiscountTotal`, `cartDiscountAmount`, `discountTotal`, `taxableBase`, `taxAmount`, `grandTotal`
4. WHEN a sale retrieval request is received with an invalid `saleId`, THE POS_System SHALL return HTTP 404 Not Found with message "Sale not found"

### Requirement 8: Add Item to Sale

**User Story:** As a cashier, I want to add items to a sale, so that I can build the customer's purchase.

#### Acceptance Criteria

1. WHEN an item is added by `productId` or `barcode`, THE POS_System SHALL add the item to the ACTIVE sale
2. WHEN an item is added that already exists in the sale, THE POS_System SHALL increment the existing item's quantity by the requested amount
3. WHEN an item is added, THE POS_System SHALL validate that quantity is greater than or equal to 1
4. WHEN an item is added, THE POS_System SHALL validate available stock via the Product_API
5. WHEN an item is added, THE POS_System SHALL save the unit price snapshot from the Product_API at the time of addition
6. WHEN an item is added successfully, THE POS_System SHALL recalculate all sale totals
7. WHEN an item is added to a non-ACTIVE sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_SALE_STATE
8. WHEN the requested quantity exceeds available stock, THE POS_System SHALL return HTTP 409 Conflict with error code INSUFFICIENT_STOCK and available quantity

### Requirement 9: Update Item Quantity

**User Story:** As a cashier, I want to update the quantity of an item in a sale, so that I can adjust the customer's purchase.

#### Acceptance Criteria

1. WHEN an item quantity is updated, THE POS_System SHALL validate the new quantity is greater than or equal to 1
2. WHEN an item quantity is updated, THE POS_System SHALL validate available stock via the Product_API
3. WHEN an item quantity is updated, THE POS_System SHALL recalculate all sale totals
4. WHEN an item quantity is updated in a non-ACTIVE sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_SALE_STATE
5. WHEN the requested quantity exceeds available stock, THE POS_System SHALL return HTTP 409 Conflict with error code INSUFFICIENT_STOCK and available quantity
6. WHEN the item does not exist in the sale, THE POS_System SHALL return HTTP 404 Not Found with message "Item not found in sale"

### Requirement 10: Remove Item from Sale

**User Story:** As a cashier, I want to remove items from a sale, so that I can correct the customer's purchase.

#### Acceptance Criteria

1. WHEN an item is removed, THE POS_System SHALL delete the item from the ACTIVE sale
2. WHEN an item is removed, THE POS_System SHALL recalculate all sale totals
3. WHEN an item is removed from a non-ACTIVE sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_SALE_STATE
4. WHEN the item does not exist in the sale, THE POS_System SHALL return HTTP 404 Not Found with message "Item not found in sale"

### Requirement 11: Line Item Discount

**User Story:** As a cashier, I want to apply discounts to individual items, so that I can provide promotions or price adjustments.

#### Acceptance Criteria

1. WHEN a line discount is applied, THE POS_System SHALL accept discount type: PERCENTAGE or FIXED
2. WHEN a line discount is applied, THE POS_System SHALL accept discount value: a positive number
3. WHEN a PERCENTAGE discount is applied, THE POS_System SHALL validate the value is between 0 and 100
4. WHEN a line discount is applied, THE POS_System SHALL store `lineDiscountType` and `lineDiscountValue` on the item
5. WHEN a line discount is applied, THE POS_System SHALL recalculate the item's discount amount and all sale totals
6. WHEN a line discount exceeds the item's total price, THE POS_System SHALL return HTTP 400 Bad Request with error code INVALID_DISCOUNT_VALUE

### Requirement 12: Cart Discount

**User Story:** As a cashier, I want to apply a discount to the entire sale, so that I can provide store-wide promotions or customer-specific discounts.

#### Acceptance Criteria

1. WHEN a cart discount is applied, THE POS_System SHALL accept discount type: PERCENTAGE or FIXED
2. WHEN a cart discount is applied, THE POS_System SHALL accept discount value: a positive number
3. WHEN a PERCENTAGE cart discount is applied, THE POS_System SHALL validate the value is between 0 and 100
4. WHEN a cart discount is applied, THE POS_System SHALL store the discount and recalculate all sale totals
5. WHEN a cart discount exceeds the sale subtotal, THE POS_System SHALL return HTTP 400 Bad Request with error code INVALID_DISCOUNT_VALUE

### Requirement 13: Totals Calculation

**User Story:** As a system, I want to calculate accurate totals, so that the customer is charged correctly.

#### Acceptance Criteria

1. WHEN totals are calculated, THE POS_System SHALL compute subtotal as the sum of (unitPrice × quantity) for all line items
2. WHEN totals are calculated, THE POS_System SHALL compute line discount total as the sum of all line item discounts
3. WHEN totals are calculated, THE POS_System SHALL compute discount total as line discount total plus cart discount amount
4. WHEN totals are calculated, THE POS_System SHALL compute taxable base as the sum of taxable items' prices after line discounts
5. WHEN totals are calculated, THE POS_System SHALL compute tax amount as taxable base multiplied by the configured tax rate (default 19%)
6. WHEN totals are calculated, THE POS_System SHALL compute grand total as subtotal plus tax amount minus discount total
7. WHEN money values are persisted or transmitted, THE POS_System SHALL use BigDecimal with scale 2
8. WHEN money values are calculated internally, THE POS_System SHALL use integer arithmetic in cents to avoid floating point errors

### Requirement 14: Tax Configuration

**User Story:** As a system administrator, I want to configure the tax rate, so that the system complies with local tax regulations.

#### Acceptance Criteria

1. WHEN no tax rate is configured, THE POS_System SHALL use a default tax rate of 19%
2. WHEN a tax rate is configured, THE POS_System SHALL apply the configured rate to all taxable items
3. WHEN a tax rate is changed, THE POS_System SHALL apply the new rate to new transactions only

### Requirement 15: Checkout Validation

**User Story:** As a system, I want to validate the sale before checkout, so that only valid sales are completed.

#### Acceptance Criteria

1. WHEN checkout is requested, THE POS_System SHALL validate the sale has at least one item
2. WHEN checkout is requested, THE POS_System SHALL validate payment data is complete
3. WHEN checkout is requested, THE POS_System SHALL validate stock availability for all items via the Product_API
4. WHEN checkout validation fails, THE POS_System SHALL return HTTP 400 Bad Request with appropriate error code and message
5. WHEN checkout validation fails due to insufficient stock, THE POS_System SHALL return HTTP 409 Conflict with error code INSUFFICIENT_STOCK and a list of affected products with their available quantities

### Requirement 16: Cash Payment Checkout

**User Story:** As a cashier, I want to process a cash payment checkout, so that the customer can complete their purchase with cash.

#### Acceptance Criteria

1. WHEN a cash payment checkout is requested, THE POS_System SHALL accept payment type CASH
2. WHEN a cash payment checkout is requested, THE POS_System SHALL accept an optional `customerId`
3. WHEN a cash payment checkout is requested, THE POS_System SHALL require `cashReceived` field
4. WHEN `cashReceived` is less than the grand total, THE POS_System SHALL return HTTP 400 Bad Request with error code INSUFFICIENT_PAYMENT
5. WHEN cash payment validation passes, THE POS_System SHALL calculate change as `cashReceived` minus grand total
6. WHEN cash payment checkout completes, THE POS_System SHALL transition the sale to COMPLETED state
7. WHEN cash payment checkout completes, THE POS_System SHALL deduct stock for all items via the Product_API
8. WHEN cash payment checkout completes, THE POS_System SHALL generate a unique `transactionId`
9. WHEN cash payment checkout completes, THE POS_System SHALL generate a receipt with all required details
10. WHEN cash payment checkout completes, THE POS_System SHALL return HTTP 200 OK with the completed sale and receipt details

### Requirement 17: Credit Payment Checkout

**User Story:** As a cashier, I want to process a credit payment checkout, so that approved customers can purchase on credit.

#### Acceptance Criteria

1. WHEN a credit payment checkout is requested, THE POS_System SHALL require a `customerId`
2. WHEN a credit payment checkout is requested, THE POS_System SHALL validate the customer's `creditStatus` is APPROVED via the Customer_API
3. WHEN the customer's `creditStatus` is not APPROVED, THE POS_System SHALL return HTTP 422 Unprocessable Entity with error code CUSTOMER_CREDIT_NOT_APPROVED
4. WHEN credit payment validation passes, THE POS_System SHALL generate a unique `creditReferenceNumber`
5. WHEN credit payment checkout completes, THE POS_System SHALL transition the sale to COMPLETED state
6. WHEN credit payment checkout completes, THE POS_System SHALL deduct stock for all items via the Product_API
7. WHEN credit payment checkout completes, THE POS_System SHALL generate a unique `transactionId`
8. WHEN credit payment checkout completes, THE POS_System SHALL generate a receipt with all required details including credit reference
9. WHEN credit payment checkout completes, THE POS_System SHALL return HTTP 200 OK with the completed sale and receipt details

### Requirement 18: Payment Method UI Compatibility

**User Story:** As a frontend developer, I want the payment DTO to include UI-specific method fields, so that the frontend can display payment information appropriately.

#### Acceptance Criteria

1. WHEN a payment is processed, THE POS_System SHALL accept an optional `uiMethod` field with values: cash, card, mixed
2. WHEN `uiMethod` is mixed, THE POS_System SHALL accept `cashReceived` and `cardPaid` fields representing the payment breakdown
3. WHEN `uiMethod` is mixed, THE POS_System SHALL validate that `cashReceived` plus `cardPaid` equals the grand total
4. WHEN the business payment type is CASH, THE POS_System SHALL map `uiMethod` values (cash, card, mixed) for frontend display purposes
5. WHEN payment details are returned in responses, THE POS_System SHALL include the `uiMethod` field if provided

### Requirement 19: Sale Cancellation

**User Story:** As a cashier, I want to cancel a sale, so that I can void a transaction that will not be completed.

#### Acceptance Criteria

1. WHEN a cancellation is requested for an ACTIVE sale, THE POS_System SHALL cancel the sale
2. WHEN a cancellation is requested for a FROZEN sale, THE POS_System SHALL cancel the sale
3. WHEN a cancellation is requested, THE POS_System SHALL require a reason with maximum 255 characters
4. WHEN a sale is cancelled, THE POS_System SHALL transition the sale to CANCELLED state
5. WHEN a sale is cancelled, THE POS_System SHALL NOT modify stock in the Product_API
6. WHEN a cancellation is requested for a COMPLETED or RETURNED sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_STATE_TRANSITION
7. WHEN a cancellation completes, THE POS_System SHALL return HTTP 200 OK with the cancelled sale details

### Requirement 20: Freeze Sale

**User Story:** As a cashier, I want to freeze a sale, so that I can set it aside and serve another customer.

#### Acceptance Criteria

1. WHEN a freeze is requested for an ACTIVE sale, THE POS_System SHALL transition the sale to FROZEN state
2. WHEN a sale is frozen, THE POS_System SHALL preserve all items and calculated totals
3. WHEN a freeze is requested for a non-ACTIVE sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_STATE_TRANSITION
4. WHEN a sale is frozen, THE POS_System SHALL record the freeze timestamp
5. WHEN a freeze completes, THE POS_System SHALL return HTTP 200 OK with the frozen sale details

### Requirement 21: Resume Frozen Sale

**User Story:** As a cashier, I want to resume a frozen sale, so that I can continue processing a previously held transaction.

#### Acceptance Criteria

1. WHEN a resume is requested for a FROZEN sale, THE POS_System SHALL transition the sale to ACTIVE state
2. WHEN a sale is resumed, THE POS_System SHALL restore all items and totals for modification
3. WHEN a resume is requested for a non-FROZEN sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_STATE_TRANSITION
4. WHEN a resume completes, THE POS_System SHALL return HTTP 200 OK with the active sale details

### Requirement 22: List Frozen Sales

**User Story:** As a cashier, I want to list frozen sales by terminal, so that I can see all held transactions for my station.

#### Acceptance Criteria

1. WHEN a frozen sales list is requested with a `terminalId`, THE POS_System SHALL return all FROZEN sales for that terminal
2. WHEN frozen sales are listed, THE POS_System SHALL include for each sale: `saleId`, `createdAt`, `freezeTimestamp`, `itemCount`, `grandTotal`
3. WHEN no frozen sales exist for the terminal, THE POS_System SHALL return an empty list with HTTP 200 OK

### Requirement 23: Frozen Sale Expiration

**User Story:** As a system, I want to automatically cancel expired frozen sales, so that stale transactions do not persist indefinitely.

#### Acceptance Criteria

1. WHEN a frozen sale exceeds the configured expiration time, THE POS_System SHALL automatically cancel the sale
2. WHEN no expiration time is configured, THE POS_System SHALL use a default expiration of 2 hours
3. WHEN a frozen sale is automatically cancelled, THE POS_System SHALL set the reason to "Automatic cancellation: expired"
4. WHEN an automatic cancellation occurs, THE POS_System SHALL NOT modify stock in the Product_API

### Requirement 24: Full Return

**User Story:** As a cashier, I want to process a full return, so that a customer can return all items from a completed sale.

#### Acceptance Criteria

1. WHEN a full return is requested for a COMPLETED sale, THE POS_System SHALL process the return
2. WHEN a full return is requested, THE POS_System SHALL require a reason with maximum 255 characters
3. WHEN a full return is processed, THE POS_System SHALL transition the sale to RETURNED state
4. WHEN a full return is processed, THE POS_System SHALL restore all item stock via the Product_API
5. WHEN a full return is processed for a credit sale, THE POS_System SHALL issue a credit note instead of processing a cash refund
6. WHEN a full return is processed, THE POS_System SHALL generate a return receipt referencing the original `transactionId`
7. WHEN a full return is requested for a non-COMPLETED sale, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_STATE_TRANSITION
8. WHEN a full return completes, THE POS_System SHALL return HTTP 200 OK with the return receipt details

### Requirement 25: Partial Return

**User Story:** As a cashier, I want to process a partial return, so that a customer can return some items from a completed sale.

#### Acceptance Criteria

1. WHEN a partial return is requested for a COMPLETED or PARTIALLY_RETURNED sale, THE POS_System SHALL process the return
2. WHEN a partial return is requested, THE POS_System SHALL require a reason per item with maximum 255 characters each
3. WHEN a partial return is processed, THE POS_System SHALL validate that returned quantity does not exceed the pending return quantity for each item
4. WHEN returned quantity exceeds pending quantity, THE POS_System SHALL return HTTP 400 Bad Request with error code INVALID_RETURN_QUANTITY
5. WHEN a partial return is processed, THE POS_System SHALL restore stock for returned items only via the Product_API
6. WHEN a partial return is processed and all items are returned, THE POS_System SHALL transition the sale to RETURNED state
7. WHEN a partial return is processed and items remain, THE POS_System SHALL transition the sale to PARTIALLY_RETURNED state
8. WHEN a partial return is processed for a credit sale, THE POS_System SHALL issue a credit note for the returned amount
9. WHEN a partial return is processed, THE POS_System SHALL generate a partial return receipt referencing the original `transactionId`
10. WHEN a partial return is requested for a sale that is not COMPLETED or PARTIALLY_RETURNED, THE POS_System SHALL return HTTP 409 Conflict with error code INVALID_STATE_TRANSITION
11. WHEN a partial return completes, THE POS_System SHALL return HTTP 200 OK with the return receipt details

### Requirement 26: Return Restrictions

**User Story:** As a system, I want to enforce return restrictions, so that returns are only processed for valid transactions.

#### Acceptance Criteria

1. WHEN a return is requested for a RETURNED sale, THE POS_System SHALL return HTTP 409 Conflict with error code RETURN_NOT_ALLOWED
2. WHEN a return is requested for a CANCELLED sale, THE POS_System SHALL return HTTP 409 Conflict with error code RETURN_NOT_ALLOWED
3. WHEN a return is requested for a sale that never completed (ACTIVE, FROZEN), THE POS_System SHALL return HTTP 409 Conflict with error code RETURN_NOT_ALLOWED

### Requirement 27: Checkout Receipt Generation

**User Story:** As a cashier, I want to generate a receipt on checkout, so that the customer has proof of purchase.

#### Acceptance Criteria

1. WHEN checkout completes, THE POS_System SHALL generate a receipt with: store name, `terminalId`, `cashierId`, date/time
2. WHEN checkout completes with a customer, THE POS_System SHALL include customer info (full name, document type, document number) in the receipt
3. WHEN checkout completes, THE POS_System SHALL include all lines with: product name, barcode, unit price, quantity, line discount (if applicable), line total
4. WHEN checkout completes, THE POS_System SHALL include in the receipt: subtotal, tax amount, discounts, grand total
5. WHEN checkout completes, THE POS_System SHALL include the payment method and relevant payment details
6. WHEN checkout completes with cash payment, THE POS_System SHALL include `cashReceived` and change amount in the receipt
7. WHEN checkout completes with credit payment, THE POS_System SHALL include `creditReferenceNumber` in the receipt
8. WHEN checkout completes, THE POS_System SHALL include a unique `transactionId` in the receipt
9. WHEN a receipt is generated, THE POS_System SHALL store the receipt for later retrieval

### Requirement 28: Return Receipt Generation

**User Story:** As a cashier, I want to generate a receipt for returns, so that the customer has proof of the return transaction.

#### Acceptance Criteria

1. WHEN a return is processed, THE POS_System SHALL generate a return receipt with: store name, `terminalId`, `cashierId`, date/time
2. WHEN a return is processed, THE POS_System SHALL include the original `transactionId` in the receipt
3. WHEN a return is processed, THE POS_System SHALL include all returned items with: product name, barcode, unit price, returned quantity, line total
4. WHEN a return is processed, THE POS_System SHALL include in the receipt: subtotal, tax amount, discounts, grand total for returned items
5. WHEN a return is processed for a credit sale, THE POS_System SHALL include the credit note reference in the receipt
6. WHEN a return receipt is generated, THE POS_System SHALL store the receipt for later retrieval

### Requirement 29: Receipt Retrieval

**User Story:** As a cashier, I want to retrieve a receipt by transaction ID, so that I can reprint or view a past transaction.

#### Acceptance Criteria

1. WHEN a receipt retrieval request is received with a valid `transactionId`, THE POS_System SHALL return the complete receipt
2. WHEN a receipt retrieval request is received with an invalid `transactionId`, THE POS_System SHALL return HTTP 404 Not Found with message "Receipt not found"
3. WHEN a receipt is retrieved, THE POS_System SHALL include all receipt fields as specified in checkout and return receipt requirements

### Requirement 30: Error Response Standardization

**User Story:** As a frontend developer, I want consistent error responses, so that I can handle errors uniformly in the UI.

#### Acceptance Criteria

1. WHEN an error occurs, THE POS_System SHALL return a JSON error response with fields: `timestamp`, `status`, `error`, `code`, `message`, `path`, `details`
2. WHEN an error occurs, THE POS_System SHALL use the defined functional error code catalog

### Requirement 31: Error Code Catalog

**User Story:** As a frontend developer, I want defined error codes, so that I can implement specific error handling logic.

#### Acceptance Criteria

1. WHEN stock is insufficient, THE POS_System SHALL return error code INSUFFICIENT_STOCK
2. WHEN a state transition is invalid, THE POS_System SHALL return error code INVALID_STATE_TRANSITION
3. WHEN customer credit is not approved, THE POS_System SHALL return error code CUSTOMER_CREDIT_NOT_APPROVED
4. WHEN return quantity exceeds pending quantity, THE POS_System SHALL return error code INVALID_RETURN_QUANTITY
5. WHEN return is not allowed for the sale state, THE POS_System SHALL return error code RETURN_NOT_ALLOWED
6. WHEN payment is insufficient, THE POS_System SHALL return error code INSUFFICIENT_PAYMENT
7. WHEN discount value is invalid, THE POS_System SHALL return error code INVALID_DISCOUNT_VALUE
8. WHEN a sale is not found, THE POS_System SHALL return error code SALE_NOT_FOUND
9. WHEN a product is not found, THE POS_System SHALL return error code PRODUCT_NOT_FOUND
10. WHEN a customer is not found, THE POS_System SHALL return error code CUSTOMER_NOT_FOUND
11. WHEN sale state is invalid for the operation, THE POS_System SHALL return error code INVALID_SALE_STATE
12. WHEN an item is not found in sale, THE POS_System SHALL return error code ITEM_NOT_FOUND

### Requirement 32: CORS Configuration

**User Story:** As a frontend developer, I want CORS enabled for local development, so that the frontend can communicate with the backend during development.

#### Acceptance Criteria

1. WHEN a request is received from `http://localhost:5173`, THE POS_System SHALL allow cross-origin requests
2. WHEN CORS is configured, THE POS_System SHALL allow methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
3. WHEN CORS is configured, THE POS_System SHALL allow headers: Authorization, Content-Type, X-Requested-With
4. WHEN CORS is configured, THE POS_System SHALL allow credentials

### Requirement 33: Development Profile Configuration

**User Story:** As a developer, I want a development profile with H2 database and ready-to-use defaults, so that I can quickly start the application locally.

#### Acceptance Criteria

1. WHEN the dev profile is active, THE POS_System SHALL use an H2 in-memory database
2. WHEN the dev profile is active, THE POS_System SHALL enable the H2 console at `/h2-console`
3. WHEN the dev profile is active, THE POS_System SHALL use default configuration values for tax rate, expiration time, and other settings
4. WHEN the dev profile is active, THE POS_System SHALL log detailed request/response information for debugging

### Requirement 34: API Documentation

**User Story:** As a frontend developer, I want OpenAPI documentation with Swagger UI, so that I can explore and test the API.

#### Acceptance Criteria

1. WHEN the application is running, THE POS_System SHALL expose OpenAPI documentation at the standard endpoint
2. WHEN the application is running, THE POS_System SHALL provide Swagger UI for interactive API exploration
3. WHEN the OpenAPI documentation is generated, THE POS_System SHALL include realistic examples for all request and response schemas
4. WHEN the OpenAPI documentation is generated, THE POS_System SHALL include descriptions for all endpoints, parameters, and schemas

### Requirement 35: Stock Concurrency Handling

**User Story:** As a system, I want to handle stock concurrency during checkout, so that overselling does not occur under concurrent load.

#### Acceptance Criteria

1. WHEN checkout is requested and stock validation passes, THE POS_System SHALL attempt to deduct stock atomically
2. WHEN stock deduction fails due to concurrent modification, THE POS_System SHALL return HTTP 409 Conflict with error code INSUFFICIENT_STOCK and affected products
3. WHEN stock deduction fails after payment validation, THE POS_System SHALL NOT complete the sale and SHALL NOT charge the customer
4. WHEN retry is appropriate for transient failures, THE POS_System SHALL document the recommended retry strategy for clients

### Requirement 36: Idempotency for Critical Operations

**User Story:** As a system, I want idempotent checkout and return operations, so that duplicate requests do not cause duplicate transactions.

#### Acceptance Criteria

1. WHEN a checkout request includes an idempotency key, THE POS_System SHALL return the same result for duplicate requests with the same key
2. WHEN a return request includes an idempotency key, THE POS_System SHALL return the same result for duplicate requests with the same key
3. WHEN an idempotency key is reused after the original request completes, THE POS_System SHALL return the original response without reprocessing
4. WHEN an idempotency key is provided, THE POS_System SHALL store the key and response for a configurable retention period

### Requirement 37: Product DTO Frontend Compatibility

**User Story:** As a frontend developer, I want the product DTO to match the existing frontend types, so that integration requires minimal changes.

#### Acceptance Criteria

1. WHEN a product is returned, THE POS_System SHALL use field names: `id`, `barcode`, `name`, `category`, `unitPrice`, `taxable`, `stock`
2. WHEN a product is returned, THE POS_System SHALL match the field types defined in the frontend TypeScript interface

### Requirement 38: Line and Totals DTO Frontend Compatibility

**User Story:** As a frontend developer, I want the line item and totals DTOs to match the existing frontend types, so that integration requires minimal changes.

#### Acceptance Criteria

1. WHEN a line item is returned, THE POS_System SHALL include fields: `productId`, `name`, `barcode`, `unitPrice`, `quantity`, `taxable`, `lineDiscountType`, `lineDiscountValue`
2. WHEN totals are returned, THE POS_System SHALL include fields: `subtotal`, `lineDiscountTotal`, `cartDiscountAmount`, `discountTotal`, `taxableBase`, `taxAmount`, `grandTotal`
3. WHEN a sale or receipt is returned, THE POS_System SHALL include complete line items and calculated totals

### Requirement 39: Layer Separation

**User Story:** As a developer, I want clear layer separation, so that the codebase is maintainable and testable.

#### Acceptance Criteria

1. WHEN the application is implemented, THE POS_System SHALL separate code into layers: controller, service, domain, repository, integration clients, mapper, exception handler
2. WHEN a controller is implemented, THE POS_System SHALL NOT contain business logic in the controller layer
3. WHEN a service is implemented, THE POS_System SHALL contain all business logic in the service layer
4. WHEN an integration client is implemented, THE POS_System SHALL isolate external API communication in dedicated client classes

### Requirement 40: Unit Testing

**User Story:** As a developer, I want comprehensive unit tests, so that I can verify business logic correctness.

#### Acceptance Criteria

1. WHEN unit tests are executed, THE POS_System SHALL test business rule coverage including: payment validation, credit validation, stock validation, discount calculation, return limits, state transitions
2. WHEN unit tests are executed, THE POS_System SHALL mock external APIs (Product_API, Customer_API) using Mockito
3. WHEN unit tests are executed, THE POS_System SHALL verify service layer behavior with mocked dependencies

### Requirement 41: Integration Testing

**User Story:** As a developer, I want comprehensive integration tests, so that I can verify end-to-end flows.

#### Acceptance Criteria

1. WHEN integration tests are executed, THE POS_System SHALL test complete flows: cash checkout flow, credit checkout flow, freeze/resume flow, cancellation flow, full return flow, partial return flow
2. WHEN integration tests are executed, THE POS_System SHALL use SpringBootTest with H2 database and WireMock for external APIs
3. WHEN integration tests are executed, THE POS_System SHALL test error scenarios: Product_API failure (HTTP 503), customer credit not approved (HTTP 422)
4. WHEN integration tests are executed, THE POS_System SHALL verify HTTP status codes, response structure, and data persistence

### Requirement 42: Test Coverage

**User Story:** As a developer, I want minimum test coverage, so that the codebase is well-tested.

#### Acceptance Criteria

1. WHEN tests are executed, THE POS_System SHALL achieve minimum 80% total code coverage
2. WHEN tests are executed, THE POS_System SHALL achieve minimum 90% service layer code coverage
3. WHEN the build is executed, THE POS_System SHALL generate a JaCoCo coverage report

---

## State Transition Summary

| Current State | Event | Target State |
|---------------|-------|--------------|
| (none) | Create sale | ACTIVE |
| ACTIVE | Checkout success | COMPLETED |
| ACTIVE | Cancel | CANCELLED |
| ACTIVE | Freeze | FROZEN |
| FROZEN | Resume | ACTIVE |
| FROZEN | Cancel | CANCELLED |
| COMPLETED | Full return | RETURNED |
| COMPLETED | Partial return | PARTIALLY_RETURNED |
| PARTIALLY_RETURNED | Partial return (all remaining) | RETURNED |
| PARTIALLY_RETURNED | Partial return (items remain) | PARTIALLY_RETURNED |

---

## Error Code Catalog

| Code | HTTP Status | Description |
|------|-------------|-------------|
| INSUFFICIENT_STOCK | 409 | Requested quantity exceeds available stock |
| INVALID_STATE_TRANSITION | 409 | Sale state does not allow the requested operation |
| CUSTOMER_CREDIT_NOT_APPROVED | 422 | Customer credit status is not APPROVED |
| INVALID_RETURN_QUANTITY | 400 | Return quantity exceeds pending quantity |
| RETURN_NOT_ALLOWED | 409 | Sale state does not allow returns |
| INSUFFICIENT_PAYMENT | 400 | Payment amount is less than grand total |
| INVALID_DISCOUNT_VALUE | 400 | Discount value is invalid |
| SALE_NOT_FOUND | 404 | Sale does not exist |
| PRODUCT_NOT_FOUND | 404 | Product does not exist |
| CUSTOMER_NOT_FOUND | 404 | Customer does not exist |
| INVALID_SALE_STATE | 409 | Sale is not in the required state for the operation |
| ITEM_NOT_FOUND | 404 | Item does not exist in the sale |

---

## API Endpoints Summary

| Method{}
 | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/v1/products | Search products by name, barcode, category with pagination |
| GET | /api/v1/customers | Search customers by name or document number |
| POST | /api/v1/sales | Create a new sale |
| GET | /api/v1/sales/{saleId} | Retrieve sale details |
| POST | /api/v1/sales/{saleId}/items | Add item to sale |
| PATCH | /api/v1/sales/{saleId}/items/{itemId} | Update item quantity or discount |
| DELETE | /api/v1/sales/{saleId}/items/{itemId} | Remove item from sale |
| POST | /api/v1/sales/{saleId}/freeze | Freeze sale |
| POST | /api/v1/sales/{saleId}/resume | Resume frozen sale |
| GET | /api/v1/sales/frozen | List frozen sales by terminal |
| POST | /api/v1/sales/{saleId}/checkout | Process checkout |
| POST | /api/v1/sales/{saleId}/cancel | Cancel sale |
| POST | /api/v1/sales/{saleId}/returns/full | Process full return |
| POST | /api/v1/sales/{saleId}/returns/partial | Process partial return |
| GET | /api/v1/receipts/{transactionId} | Retrieve receipt |

---

## External API Dependencies

### Product API

| Operation | Description |
|-----------|-------------|
| Search by name | Partial match, case-insensitive |
| Search by barcode | Exact match |
| Get by ID | Retrieve single product |
| Validate stock | Check availability |
| Deduct stock | Reserve/consume stock |
| Restore stock | Return stock on returns/cancellations |

### Customer API

| Operation | Description |
|-----------|-------------|
| Search by name | Partial match, case-insensitive |
| Search by document number | Exact match |
| Get by ID | Retrieve single customer |
| Get credit status | Check APPROVED/REJECTED/PENDING |
