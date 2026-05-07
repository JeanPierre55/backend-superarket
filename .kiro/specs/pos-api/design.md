# Design Document - POS Supermarket Backend

## Overview

This document presents the technical design for the POS Supermarket Backend, a Sales REST API implementing a supermarket Point of Sale system. The backend integrates with an existing React+TypeScript frontend and consumes external Product and Customer APIs.

### Design Goals

1. **Clean Architecture**: Strict layer separation with business logic isolated in the service layer
2. **Frontend Compatibility**: DTOs designed to match existing frontend TypeScript interfaces
3. **Reliability**: Idempotency for critical operations, proper stock concurrency handling
4. **Testability**: High test coverage with mocked external dependencies
5. **Extensibility**: Plugin-ready architecture for future features

### Technology Stack

| Component | Technology |
|-----------|------------|
| Language | Java 17+ |
| Framework | Spring Boot 3.x |
| Build Tool | Maven |
| ORM | Spring Data JPA / Hibernate |
| Database (Dev/Test) | H2 In-Memory |
| Database (Prod) | PostgreSQL |
| Validation | Jakarta Bean Validation |
| HTTP Client | WebClient (Reactive) |
| API Documentation | SpringDoc OpenAPI + Swagger UI |
| Testing | JUnit 5, Mockito, WireMock |
| Coverage | JaCoCo |

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              React Frontend                                  │
│                    (TypeScript, Existing Implementation)                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      │ HTTP/REST
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           POS Backend API                                    │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        Controller Layer                               │   │
│  │  ProductController | CustomerController | SaleController             │   │
│  │  ReceiptController | FrozenSaleController                            │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                         Service Layer                                 │   │
│  │  ProductService | CustomerService | SaleService                      │   │
│  │  CheckoutService | ReturnService | ReceiptService                    │   │
│  │  TotalsCalculator | StateTransitionValidator                         │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│  ┌───────────────────────┐  ┌───────────────────────────────────────────┐   │
│  │   Repository Layer    │  │        Integration Layer                   │   │
│  │  SaleRepository       │  │  ProductApiClient | CustomerApiClient     │   │
│  │  ReceiptRepository    │  │  (WebClient-based, Circuit Breaker)        │   │
│  │  IdempotencyRepository│  └───────────────────────────────────────────┘   │
│  └───────────────────────┘                                                  │
│                                      │                                       │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                         Domain Layer                                  │   │
│  │  Sale | SaleItem | Receipt | Totals | Payment | Discount             │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                      Infrastructure Layer                             │   │
│  │  Exception Handling | CORS | OpenAPI | Mapping | Scheduling          │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
        ┌───────────────────┐             ┌───────────────────┐
        │   Product API     │             │   Customer API    │
        │   (External)      │             │   (External)      │
        └───────────────────┘             └───────────────────┘
```

### Layer Responsibilities

| Layer | Responsibility | Key Constraints |
|-------|----------------|-----------------|
| **Controller** | HTTP request/response handling, validation, DTO mapping | No business logic |
| **Service** | Business logic, orchestration, transactions | All business rules live here |
| **Repository** | Data persistence, queries | JPA/Hibernate only |
| **Integration** | External API communication | WebClient with retry/circuit breaker |
| **Domain** | Entity definitions, value objects, enums | Pure Java, framework-agnostic |
| **Infrastructure** | Cross-cutting concerns | Exception handling, CORS, scheduling |

### Package Structure

```
com.pos_system/
├── PosSystemApplication.java
├── controller/
│   ├── ProductController.java
│   ├── CustomerController.java
│   ├── SaleController.java
│   ├── ReceiptController.java
│   └── dto/
│       ├── request/
│       │   ├── CreateSaleRequest.java
│       │   ├── AddItemRequest.java
│       │   ├── UpdateItemRequest.java
│       │   ├── ApplyDiscountRequest.java
│       │   ├── CheckoutRequest.java
│       │   ├── PaymentRequest.java
│       │   ├── ReturnRequest.java
│       │   └── CancelRequest.java
│       └── response/
│           ├── ProductResponse.java
│           ├── CustomerResponse.java
│           ├── SaleResponse.java
│           ├── LineItemResponse.java
│           ├── TotalsResponse.java
│           ├── PaymentResponse.java
│           ├── ReceiptResponse.java
│           ├── FrozenSaleSummaryResponse.java
│           └── ErrorResponse.java
├── service/
│   ├── ProductService.java
│   ├── CustomerService.java
│   ├── SaleService.java
│   ├── CheckoutService.java
│   ├── ReturnService.java
│   ├── ReceiptService.java
│   ├── FrozenSaleService.java
│   ├── TotalsCalculator.java
│   └── StateTransitionValidator.java
├── domain/
│   ├── Sale.java
│   ├── SaleItem.java
│   ├── Receipt.java
│   ├── ReceiptLine.java
│   ├── Totals.java
│   ├── Payment.java
│   ├── Discount.java
│   ├── IdempotencyKey.java
│   └── enums/
│       ├── SaleState.java
│       ├── PaymentType.java
│       ├── DiscountType.java
│       ├── CreditStatus.java
│       └── DocumentType.java
├── repository/
│   ├── SaleRepository.java
│   ├── ReceiptRepository.java
│   └── IdempotencyKeyRepository.java
├── integration/
│   ├── ProductApiClient.java
│   ├── CustomerApiClient.java
│   ├── dto/
│   │   ├── ExternalProductDto.java
│   │   └── ExternalCustomerDto.java
│   └── exception/
│       ├── ExternalApiException.java
│       └── ExternalApiUnavailableException.java
├── mapper/
│   ├── SaleMapper.java
│   ├── ProductMapper.java
│   ├── CustomerMapper.java
│   └── ReceiptMapper.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── ErrorCode.java
│   ├── PosException.java
│   └── exceptions/
│       ├── InsufficientStockException.java
│       ├── InvalidStateTransitionException.java
│       ├── CustomerCreditNotApprovedException.java
│       ├── InvalidReturnQuantityException.java
│       ├── ReturnNotAllowedException.java
│       ├── InsufficientPaymentException.java
│       ├── InvalidDiscountValueException.java
│       ├── SaleNotFoundException.java
│       ├── ProductNotFoundException.java
│       ├── CustomerNotFoundException.java
│       ├── InvalidSaleStateException.java
│       └── ItemNotFoundException.java
├── config/
│   ├── WebClientConfig.java
│   ├── CorsConfig.java
│   ├── OpenApiConfig.java
│   ├── SchedulingConfig.java
│   └── properties/
│       ├── PosProperties.java
│       ├── ProductApiProperties.java
│       └── CustomerApiProperties.java
└── util/
    ├── MoneyCalculator.java
    └── TransactionIdGenerator.java
```

---

## Components and Interfaces

### Controller Layer

#### ProductController

```java
@RestController
@RequestMapping("/api/v1/products")
@Tag(name = "Products", description = "Product search operations")
public class ProductController {

    /**
     * Search products by name, barcode, and/or category with pagination.
     * Supports partial match for name, exact match for barcode.
     */
    @GetMapping
    public ResponseEntity<Page<ProductResponse>> searchProducts(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String barcode,
            @RequestParam(required = false) String category,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size);

    /**
     * Get product by exact barcode match.
     */
    @GetMapping("/by-barcode/{barcode}")
    public ResponseEntity<ProductResponse> getByBarcode(@PathVariable String barcode);
}
```

#### CustomerController

```java
@RestController
@RequestMapping("/api/v1/customers")
@Tag(name = "Customers", description = "Customer search operations")
public class CustomerController {

    /**
     * Search customers by name (partial match, case-insensitive).
     */
    @GetMapping
    public ResponseEntity<List<CustomerResponse>> searchCustomers(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String documentNumber);

    /**
     * Get customer by exact document number match.
     */
    @GetMapping("/by-document/{documentNumber}")
    public ResponseEntity<CustomerResponse> getByDocumentNumber(
            @PathVariable String documentNumber);
}
```

#### SaleController

```java
@RestController
@RequestMapping("/api/v1/sales")
@Tag(name = "Sales", description = "Sale management operations")
public class SaleController {

    /**
     * Create a new sale in ACTIVE state.
     */
    @PostMapping
    public ResponseEntity<SaleResponse> createSale(
            @RequestBody @Valid CreateSaleRequest request,
            @RequestHeader("X-Cashier-Id") String cashierId);

    /**
     * Retrieve sale by ID.
     */
    @GetMapping("/{saleId}")
    public ResponseEntity<SaleResponse> getSale(@PathVariable Long saleId);

    /**
     * Add item to sale.
     */
    @PostMapping("/{saleId}/items")
    public ResponseEntity<SaleResponse> addItem(
            @PathVariable Long saleId,
            @RequestBody @Valid AddItemRequest request);

    /**
     * Update item quantity or discount.
     */
    @PatchMapping("/{saleId}/items/{itemId}")
    public ResponseEntity<SaleResponse> updateItem(
            @PathVariable Long saleId,
            @PathVariable Long itemId,
            @RequestBody @Valid UpdateItemRequest request);

    /**
     * Remove item from sale.
     */
    @DeleteMapping("/{saleId}/items/{itemId}")
    public ResponseEntity<SaleResponse> removeItem(
            @PathVariable Long saleId,
            @PathVariable Long itemId);

    /**
     * Apply line discount to an item.
     */
    @PostMapping("/{saleId}/items/{itemId}/discount")
    public ResponseEntity<SaleResponse> applyLineDiscount(
            @PathVariable Long saleId,
            @PathVariable Long itemId,
            @RequestBody @Valid ApplyDiscountRequest request);

    /**
     * Apply cart-level discount.
     */
    @PostMapping("/{saleId}/discount")
    public ResponseEntity<SaleResponse> applyCartDiscount(
            @PathVariable Long saleId,
            @RequestBody @Valid ApplyDiscountRequest request);

    /**
     * Freeze sale.
     */
    @PostMapping("/{saleId}/freeze")
    public ResponseEntity<SaleResponse> freezeSale(@PathVariable Long saleId);

    /**
     * Resume frozen sale.
     */
    @PostMapping("/{saleId}/resume")
    public ResponseEntity<SaleResponse> resumeSale(@PathVariable Long saleId);

    /**
     * Cancel sale.
     */
    @PostMapping("/{saleId}/cancel")
    public ResponseEntity<SaleResponse> cancelSale(
            @PathVariable Long saleId,
            @RequestBody @Valid CancelRequest request);

    /**
     * Process checkout.
     */
    @PostMapping("/{saleId}/checkout")
    public ResponseEntity<SaleResponse> checkout(
            @PathVariable Long saleId,
            @RequestBody @Valid CheckoutRequest request,
            @RequestHeader(value = "X-Idempotency-Key", required = false) String idempotencyKey);
}
```

#### FrozenSaleController

```java
@RestController
@RequestMapping("/api/v1/sales/frozen")
@Tag(name = "Frozen Sales", description = "Frozen sale management")
public class FrozenSaleController {

    /**
     * List frozen sales by terminal.
     */
    @GetMapping
    public ResponseEntity<List<FrozenSaleSummaryResponse>> listFrozenSales(
            @RequestParam String terminalId);
}
```

#### ReturnController

```java
@RestController
@RequestMapping("/api/v1/sales/{saleId}/returns")
@Tag(name = "Returns", description = "Return processing operations")
public class ReturnController {

    /**
     * Process full return.
     */
    @PostMapping("/full")
    public ResponseEntity<ReceiptResponse> processFullReturn(
            @PathVariable Long saleId,
            @RequestBody @Valid FullReturnRequest request,
            @RequestHeader(value = "X-Idempotency-Key", required = false) String idempotencyKey);

    /**
     * Process partial return.
     */
    @PostMapping("/partial")
    public ResponseEntity<ReceiptResponse> processPartialReturn(
            @PathVariable Long saleId,
            @RequestBody @Valid PartialReturnRequest request,
            @RequestHeader(value = "X-Idempotency-Key", required = false) String idempotencyKey);
}
```

#### ReceiptController

```java
@RestController
@RequestMapping("/api/v1/receipts")
@Tag(name = "Receipts", description = "Receipt retrieval operations")
public class ReceiptController {

    /**
     * Retrieve receipt by transaction ID.
     */
    @GetMapping("/{transactionId}")
    public ResponseEntity<ReceiptResponse> getReceipt(@PathVariable String transactionId);
}
```

### Service Layer Interfaces

#### SaleService

```java
public interface SaleService {
    Sale createSale(String terminalId, String cashierId, Long customerId);
    Sale getSale(Long saleId);
    Sale addItem(Long saleId, AddItemCommand command);
    Sale updateItemQuantity(Long saleId, Long itemId, int quantity);
    Sale removeItem(Long saleId, Long itemId);
    Sale applyLineDiscount(Long saleId, Long itemId, Discount discount);
    Sale applyCartDiscount(Long saleId, Discount discount);
    Sale freezeSale(Long saleId);
    Sale resumeSale(Long saleId);
    Sale cancelSale(Long saleId, String reason);
}
```

#### CheckoutService

```java
public interface CheckoutService {
    Sale checkout(Long saleId, CheckoutCommand command, String idempotencyKey);
}
```

#### ReturnService

```java
public interface ReturnService {
    Receipt processFullReturn(Long saleId, String reason, String idempotencyKey);
    Receipt processPartialReturn(Long saleId, PartialReturnCommand command, String idempotencyKey);
}
```

#### TotalsCalculator

```java
public interface TotalsCalculator {
    Totals calculate(Sale sale);
    Totals calculateForReturn(List<SaleItem> returnedItems, Sale originalSale);
}
```

### Integration Layer

#### ProductApiClient

```java
public interface ProductApiClient {
    Page<Product> searchProducts(String name, String barcode, String category, int page, int size);
    Optional<Product> findByBarcode(String barcode);
    Optional<Product> findById(Long productId);
    boolean validateStock(Long productId, int requestedQuantity);
    void deductStock(Long productId, int quantity);
    void restoreStock(Long productId, int quantity);
    void deductStockBatch(List<StockOperation> operations);
    void restoreStockBatch(List<StockOperation> operations);
}
```

#### CustomerApiClient

```java
public interface CustomerApiClient {
    List<Customer> searchByName(String name);
    Optional<Customer> findByDocumentNumber(String documentNumber);
    Optional<Customer> findById(Long customerId);
    CreditStatus getCreditStatus(Long customerId);
}
```

---

## Data Models

### Entity Definitions

#### Sale Entity

```java
@Entity
@Table(name = "sales")
public class Sale {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "terminal_id", nullable = false)
    private String terminalId;
    
    @Column(name = "cashier_id", nullable = false)
    private String cashierId;
    
    @Column(name = "customer_id")
    private Long customerId;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "state", nullable = false)
    private SaleState state = SaleState.ACTIVE;
    
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @Column(name = "frozen_at")
    private LocalDateTime frozenAt;
    
    @Column(name = "completed_at")
    private LocalDateTime completedAt;
    
    @Column(name = "cancelled_at")
    private LocalDateTime cancelledAt;
    
    @Column(name = "cancel_reason", length = 255)
    private String cancelReason;
    
    @Column(name = "transaction_id", unique = true)
    private String transactionId;
    
    @Column(name = "credit_reference_number")
    private String creditReferenceNumber;
    
    @OneToMany(mappedBy = "sale", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("id ASC")
    private List<SaleItem> items = new ArrayList<>();
    
    @Embedded
    private Discount cartDiscount;
    
    @Embedded
    private Totals totals;
    
    @Embedded
    private Payment payment;
    
    // Getters, setters, business methods
}
```

#### SaleItem Entity

```java
@Entity
@Table(name = "sale_items")
public class SaleItem {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "sale_id", nullable = false)
    private Sale sale;
    
    @Column(name = "product_id", nullable = false)
    private Long productId;
    
    @Column(name = "barcode", nullable = false)
    private String barcode;
    
    @Column(name = "name", nullable = false)
    private String name;
    
    @Column(name = "unit_price", nullable = false, precision = 19, scale = 2)
    private BigDecimal unitPrice;
    
    @Column(name = "quantity", nullable = false)
    private int quantity;
    
    @Column(name = "taxable", nullable = false)
    private boolean taxable;
    
    @Embedded
    private Discount discount;
    
    @Column(name = "returned_quantity", nullable = false)
    private int returnedQuantity = 0;
    
    @Column(name = "unit_price_in_cents")
    private Integer unitPriceInCents;  // For precise calculation
    
    // Computed fields (not persisted)
    @Transient
    private BigDecimal lineTotal;
    
    @Transient
    private BigDecimal discountAmount;
    
    // Getters, setters, business methods
}
```

#### Receipt Entity

```java
@Entity
@Table(name = "receipts")
public class Receipt {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "transaction_id", nullable = false, unique = true)
    private String transactionId;
    
    @Column(name = "original_transaction_id")
    private String originalTransactionId;  // For return receipts
    
    @Column(name = "receipt_type", nullable = false)
    @Enumerated(EnumType.STRING)
    private ReceiptType receiptType;
    
    @Column(name = "sale_id")
    private Long saleId;
    
    @Column(name = "terminal_id", nullable = false)
    private String terminalId;
    
    @Column(name = "cashier_id", nullable = false)
    private String cashierId;
    
    @Column(name = "store_name", nullable = false)
    private String storeName;
    
    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;
    
    @Column(name = "customer_name")
    private String customerName;
    
    @Column(name = "customer_document_type")
    @Enumerated(EnumType.STRING)
    private DocumentType customerDocumentType;
    
    @Column(name = "customer_document_number")
    private String customerDocumentNumber;
    
    @OneToMany(mappedBy = "receipt", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("id ASC")
    private List<ReceiptLine> lines = new ArrayList<>();
    
    @Embedded
    private Totals totals;
    
    @Embedded
    private Payment payment;
    
    @Column(name = "cash_received", precision = 19, scale = 2)
    private BigDecimal cashReceived;
    
    @Column(name = "change_amount", precision = 19, scale = 2)
    private BigDecimal changeAmount;
    
    @Column(name = "credit_reference_number")
    private String creditReferenceNumber;
    
    @Column(name = "credit_note_number")
    private String creditNoteNumber;  // For credit sale returns
    
    @Column(name = "return_reason")
    private String returnReason;
    
    @Column(name = "pending_sync", nullable = false)
    private boolean pendingSync = false;
    
    // Getters, setters, business methods
}
```

#### ReceiptLine Entity

```java
@Entity
@Table(name = "receipt_lines")
public class ReceiptLine {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "receipt_id", nullable = false)
    private Receipt receipt;
    
    @Column(name = "product_id")
    private Long productId;
    
    @Column(name = "barcode", nullable = false)
    private String barcode;
    
    @Column(name = "name", nullable = false)
    private String name;
    
    @Column(name = "unit_price", nullable = false, precision = 19, scale = 2)
    private BigDecimal unitPrice;
    
    @Column(name = "quantity", nullable = false)
    private int quantity;
    
    @Column(name = "taxable", nullable = false)
    private boolean taxable;
    
    @Column(name = "discount_type")
    @Enumerated(EnumType.STRING)
    private DiscountType discountType;
    
    @Column(name = "discount_value", precision = 19, scale = 2)
    private BigDecimal discountValue;
    
    @Column(name = "line_total", nullable = false, precision = 19, scale = 2)
    private BigDecimal lineTotal;
    
    @Column(name = "returned_quantity")
    private Integer returnedQuantity;  // For partial return receipts
    
    // Getters, setters, business methods
}
```

#### IdempotencyKey Entity

```java
@Entity
@Table(name = "idempotency_keys", 
       uniqueConstraints = @UniqueConstraint(columnNames = {"key_hash", "operation_type"}))
public class IdempotencyKey {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "key_hash", nullable = false)
    private String keyHash;  // SHA-256 hash of the idempotency key
    
    @Column(name = "operation_type", nullable = false)
    @Enumerated(EnumType.STRING)
    private OperationType operationType;
    
    @Column(name = "request_hash", nullable = false)
    private String requestHash;  // Hash of the request body for validation
    
    @Column(name = "response_body", columnDefinition = "TEXT", nullable = false)
    private String responseBody;  // Serialized JSON response
    
    @Column(name = "http_status", nullable = false)
    private int httpStatus;
    
    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;
    
    @Column(name = "expires_at", nullable = false)
    private LocalDateTime expiresAt;
    
    // Getters, setters
}
```

### Value Objects

#### Totals

```java
@Embeddable
public class Totals {
    
    @Column(name = "subtotal", precision = 19, scale = 2)
    private BigDecimal subtotal = BigDecimal.ZERO;
    
    @Column(name = "line_discount_total", precision = 19, scale = 2)
    private BigDecimal lineDiscountTotal = BigDecimal.ZERO;
    
    @Column(name = "cart_discount_amount", precision = 19, scale = 2)
    private BigDecimal cartDiscountAmount = BigDecimal.ZERO;
    
    @Column(name = "discount_total", precision = 19, scale = 2)
    private BigDecimal discountTotal = BigDecimal.ZERO;
    
    @Column(name = "taxable_base", precision = 19, scale = 2)
    private BigDecimal taxableBase = BigDecimal.ZERO;
    
    @Column(name = "tax_amount", precision = 19, scale = 2)
    private BigDecimal taxAmount = BigDecimal.ZERO;
    
    @Column(name = "grand_total", precision = 19, scale = 2)
    private BigDecimal grandTotal = BigDecimal.ZERO;
    
    // Computed in cents for precision
    @Column(name = "subtotal_in_cents")
    private Integer subtotalInCents;
    
    @Column(name = "grand_total_in_cents")
    private Integer grandTotalInCents;
    
    // Getters, setters, builder
}
```

#### Discount

```java
@Embeddable
public class Discount {
    
    @Column(name = "discount_type")
    @Enumerated(EnumType.STRING)
    private DiscountType type;
    
    @Column(name = "discount_value", precision = 19, scale = 2)
    private BigDecimal value;
    
    // Getters, setters, factory methods
    
    public static Discount percentage(BigDecimal percentage) {
        return new Discount(DiscountType.PERCENTAGE, percentage);
    }
    
    public static Discount fixed(BigDecimal amount) {
        return new Discount(DiscountType.FIXED, amount);
    }
}
```

#### Payment

```java
@Embeddable
public class Payment {
    
    @Enumerated(EnumType.STRING)
    @Column(name = "payment_type", nullable = false)
    private PaymentType type;
    
    @Column(name = "ui_method")
    private String uiMethod;  // cash, card, mixed (for frontend compatibility)
    
    @Column(name = "cash_received", precision = 19, scale = 2)
    private BigDecimal cashReceived;
    
    @Column(name = "card_paid", precision = 19, scale = 2)
    private BigDecimal cardPaid;
    
    @Column(name = "change_amount", precision = 19, scale = 2)
    private BigDecimal changeAmount;
    
    // Getters, setters
}
```

### Enums

#### SaleState

```java
public enum SaleState {
    ACTIVE,           // Sale is being built
    FROZEN,           // Sale is on hold
    COMPLETED,        // Sale has been checked out
    CANCELLED,        // Sale was voided
    RETURNED,         // Sale was fully returned
    PARTIALLY_RETURNED  // Some items have been returned
}
```

#### PaymentType

```java
public enum PaymentType {
    CASH,    // Cash payment (immediate)
    CREDIT   // Customer credit (deferred)
}
```

#### DiscountType

```java
public enum DiscountType {
    PERCENTAGE,  // Percentage discount (0-100)
    FIXED        // Fixed amount discount
}
```

#### CreditStatus

```java
public enum CreditStatus {
    APPROVED,   // Customer can purchase on credit
    REJECTED,   // Customer cannot purchase on credit
    PENDING     // Credit status under review
}
```

#### DocumentType

```java
public enum DocumentType {
    DNI,        // National ID
    RUC,        // Tax ID (for businesses)
    PASSPORT,   // Passport
    CE          // Foreign resident card
}
```

#### ReceiptType

```java
public enum ReceiptType {
    CHECKOUT,        // Regular checkout receipt
    FULL_RETURN,     // Full return receipt
    PARTIAL_RETURN   // Partial return receipt
}
```

#### OperationType (for Idempotency)

```java
public enum OperationType {
    CHECKOUT,
    FULL_RETURN,
    PARTIAL_RETURN
}
```

### Entity Relationships

```
┌─────────────┐       ┌─────────────┐
│    Sale     │1    * │  SaleItem   │
│─────────────│───────│─────────────│
│ id          │       │ id          │
│ terminalId  │       │ sale_id (FK)│
│ cashierId   │       │ productId   │
│ customerId  │       │ barcode     │
│ state       │       │ name        │
│ ...         │       │ quantity    │
└─────────────┘       │ ...         │
                      └─────────────┘
         │
         │ 1
         │
         ▼ 1
┌─────────────┐       ┌──────────────┐
│  Receipt    │1    * │ ReceiptLine  │
│─────────────│───────│──────────────│
│ id          │       │ id           │
│ sale_id(FK) │       │ receipt_id(FK)│
│ transactionId│      │ productId    │
│ terminalId  │       │ barcode      │
│ ...         │       │ name         │
└─────────────┘       │ quantity     │
                      │ ...          │
                      └──────────────┘
```

---

## Database Schema

### Table Definitions

#### sales Table

```sql
CREATE TABLE sales (
    id BIGSERIAL PRIMARY KEY,
    terminal_id VARCHAR(50) NOT NULL,
    cashier_id VARCHAR(50) NOT NULL,
    customer_id BIGINT,
    state VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP,
    frozen_at TIMESTAMP,
    completed_at TIMESTAMP,
    cancelled_at TIMESTAMP,
    cancel_reason VARCHAR(255),
    transaction_id VARCHAR(36) UNIQUE,
    credit_reference_number VARCHAR(36),
    
    -- Discount fields
    discount_type VARCHAR(20),
    discount_value DECIMAL(19, 2),
    
    -- Totals fields
    subtotal DECIMAL(19, 2) DEFAULT 0.00,
    line_discount_total DECIMAL(19, 2) DEFAULT 0.00,
    cart_discount_amount DECIMAL(19, 2) DEFAULT 0.00,
    discount_total DECIMAL(19, 2) DEFAULT 0.00,
    taxable_base DECIMAL(19, 2) DEFAULT 0.00,
    tax_amount DECIMAL(19, 2) DEFAULT 0.00,
    grand_total DECIMAL(19, 2) DEFAULT 0.00,
    
    -- Payment fields
    payment_type VARCHAR(20),
    ui_method VARCHAR(20),
    cash_received DECIMAL(19, 2),
    card_paid DECIMAL(19, 2),
    change_amount DECIMAL(19, 2)
);

-- Indexes
CREATE INDEX idx_sales_terminal_id ON sales(terminal_id);
CREATE INDEX idx_sales_state ON sales(state);
CREATE INDEX idx_sales_transaction_id ON sales(transaction_id);
CREATE INDEX idx_sales_customer_id ON sales(customer_id);
CREATE INDEX idx_sales_created_at ON sales(created_at);
CREATE INDEX idx_sales_frozen_at ON sales(frozen_at) WHERE state = 'FROZEN';

-- Constraints
ALTER TABLE sales ADD CONSTRAINT chk_sales_cancel_reason 
    CHECK (state != 'CANCELLED' OR cancel_reason IS NOT NULL);
```

#### sale_items Table

```sql
CREATE TABLE sale_items (
    id BIGSERIAL PRIMARY KEY,
    sale_id BIGINT NOT NULL REFERENCES sales(id) ON DELETE CASCADE,
    product_id BIGINT NOT NULL,
    barcode VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    unit_price DECIMAL(19, 2) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity >= 1),
    taxable BOOLEAN NOT NULL DEFAULT false,
    
    -- Discount fields
    discount_type VARCHAR(20),
    discount_value DECIMAL(19, 2),
    
    returned_quantity INTEGER NOT NULL DEFAULT 0,
    unit_price_in_cents INTEGER
);

-- Indexes
CREATE INDEX idx_sale_items_sale_id ON sale_items(sale_id);
CREATE INDEX idx_sale_items_product_id ON sale_items(product_id);

-- Constraints
ALTER TABLE sale_items ADD CONSTRAINT chk_returned_quantity 
    CHECK (returned_quantity >= 0 AND returned_quantity <= quantity);
```

#### receipts Table

```sql
CREATE TABLE receipts (
    id BIGSERIAL PRIMARY KEY,
    transaction_id VARCHAR(36) NOT NULL UNIQUE,
    original_transaction_id VARCHAR(36),
    receipt_type VARCHAR(20) NOT NULL,
    sale_id BIGINT REFERENCES sales(id),
    terminal_id VARCHAR(50) NOT NULL,
    cashier_id VARCHAR(50) NOT NULL,
    store_name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    -- Customer fields
    customer_name VARCHAR(255),
    customer_document_type VARCHAR(20),
    customer_document_number VARCHAR(50),
    
    -- Payment fields
    payment_type VARCHAR(20),
    ui_method VARCHAR(20),
    cash_received DECIMAL(19, 2),
    card_paid DECIMAL(19, 2),
    change_amount DECIMAL(19, 2),
    
    -- Credit fields
    credit_reference_number VARCHAR(36),
    credit_note_number VARCHAR(36),
    
    -- Totals fields
    subtotal DECIMAL(19, 2) DEFAULT 0.00,
    line_discount_total DECIMAL(19, 2) DEFAULT 0.00,
    cart_discount_amount DECIMAL(19, 2) DEFAULT 0.00,
    discount_total DECIMAL(19, 2) DEFAULT 0.00,
    taxable_base DECIMAL(19, 2) DEFAULT 0.00,
    tax_amount DECIMAL(19, 2) DEFAULT 0.00,
    grand_total DECIMAL(19, 2) DEFAULT 0.00,
    
    -- Return fields
    return_reason VARCHAR(255),
    
    pending_sync BOOLEAN NOT NULL DEFAULT false
);

-- Indexes
CREATE INDEX idx_receipts_transaction_id ON receipts(transaction_id);
CREATE INDEX idx_receipts_sale_id ON receipts(sale_id);
CREATE INDEX idx_receipts_created_at ON receipts(created_at);
```

#### receipt_lines Table

```sql
CREATE TABLE receipt_lines (
    id BIGSERIAL PRIMARY KEY,
    receipt_id BIGINT NOT NULL REFERENCES receipts(id) ON DELETE CASCADE,
    product_id BIGINT,
    barcode VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    unit_price DECIMAL(19, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    taxable BOOLEAN NOT NULL DEFAULT false,
    discount_type VARCHAR(20),
    discount_value DECIMAL(19, 2),
    line_total DECIMAL(19, 2) NOT NULL,
    returned_quantity INTEGER
);

-- Indexes
CREATE INDEX idx_receipt_lines_receipt_id ON receipt_lines(receipt_id);
```

#### idempotency_keys Table

```sql
CREATE TABLE idempotency_keys (
    id BIGSERIAL PRIMARY KEY,
    key_hash VARCHAR(64) NOT NULL,
    operation_type VARCHAR(20) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    response_body TEXT NOT NULL,
    http_status INTEGER NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    
    CONSTRAINT uk_idempotency_key_operation UNIQUE (key_hash, operation_type)
);

-- Indexes
CREATE INDEX idx_idempotency_keys_expires_at ON idempotency_keys(expires_at);
```

---

## API Design

### RESTful Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | `/api/v1/products` | Search products | Query params | `Page<ProductResponse>` |
| GET | `/api/v1/products/by-barcode/{barcode}` | Get by barcode | - | `ProductResponse` |
| GET | `/api/v1/customers` | Search customers | Query params | `List<CustomerResponse>` |
| GET | `/api/v1/customers/by-document/{documentNumber}` | Get by document | - | `CustomerResponse` |
| POST | `/api/v1/sales` | Create sale | `CreateSaleRequest` | `SaleResponse` |
| GET | `/api/v1/sales/{saleId}` | Get sale | - | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/items` | Add item | `AddItemRequest` | `SaleResponse` |
| PATCH | `/api/v1/sales/{saleId}/items/{itemId}` | Update item | `UpdateItemRequest` | `SaleResponse` |
| DELETE | `/api/v1/sales/{saleId}/items/{itemId}` | Remove item | - | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/items/{itemId}/discount` | Line discount | `ApplyDiscountRequest` | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/discount` | Cart discount | `ApplyDiscountRequest` | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/freeze` | Freeze sale | - | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/resume` | Resume sale | - | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/cancel` | Cancel sale | `CancelRequest` | `SaleResponse` |
| POST | `/api/v1/sales/{saleId}/checkout` | Checkout | `CheckoutRequest` | `SaleResponse` |
| GET | `/api/v1/sales/frozen` | List frozen sales | Query params | `List<FrozenSaleSummaryResponse>` |
| POST | `/api/v1/sales/{saleId}/returns/full` | Full return | `FullReturnRequest` | `ReceiptResponse` |
| POST | `/api/v1/sales/{saleId}/returns/partial` | Partial return | `PartialReturnRequest` | `ReceiptResponse` |
| GET | `/api/v1/receipts/{transactionId}` | Get receipt | - | `ReceiptResponse` |


### Request DTOs

#### CreateSaleRequest

```java
public record CreateSaleRequest(
    @NotBlank String terminalId,
    Long customerId
) {}
```

#### AddItemRequest

```java
public record AddItemRequest(
    Long productId,
    String barcode,
    @Min(1) int quantity
) {}
```

#### UpdateItemRequest

```java
public record UpdateItemRequest(
    @Min(1) Integer quantity,
    DiscountDto discount
) {}
```

#### ApplyDiscountRequest

```java
public record ApplyDiscountRequest(
    @NotNull DiscountType discountType,
    @NotNull @DecimalMin(value = "0.0") BigDecimal discountValue
) {}
```

#### CheckoutRequest

```java
public record CheckoutRequest(
    PaymentDto payment,
    Long customerId
) {}

public record PaymentDto(
    @NotNull PaymentType type,
    String uiMethod,           // cash, card, mixed (for frontend)
    BigDecimal cashReceived,   // Required for CASH type
    BigDecimal cardPaid,       // Required for mixed uiMethod
    Long customerId            // Required for CREDIT type
) {}
```

#### FullReturnRequest

```java
public record FullReturnRequest(
    @NotBlank @Size(max = 255) String reason
) {}
```

#### PartialReturnRequest

```java
public record PartialReturnRequest(
    @NotNull List<ReturnItemDto> items
) {}

public record ReturnItemDto(
    @NotNull Long itemId,
    @Min(1) int quantity,
    @NotBlank @Size(max = 255) String reason
) {}
```

#### CancelRequest

```java
public record CancelRequest(
    @NotBlank @Size(max = 255) String reason
) {}
```

### Response DTOs

#### ProductResponse (Frontend Compatible)

```java
public record ProductResponse(
    Long id,
    String barcode,
    String name,
    String category,
    BigDecimal unitPrice,
    boolean taxable,
    int stock
) {}
```

**Maps to Frontend TypeScript:**
```typescript
interface Product {
  id: number;
  barcode: string;
  name: string;
  category: string;
  unitPrice: number;
  taxable: boolean;
  stock: number;
}
```

#### CustomerResponse

```java
public record CustomerResponse(
    Long customerId,
    String fullName,
    DocumentType documentType,
    String documentNumber,
    CreditStatus creditStatus
) {}
```

#### SaleResponse

```java
public record SaleResponse(
    Long saleId,
    String terminalId,
    String cashierId,
    Long customerId,
    SaleState state,
    LocalDateTime createdAt,
    LocalDateTime frozenAt,
    String transactionId,
    String creditReferenceNumber,
    List<LineItemResponse> items,
    TotalsResponse totals,
    PaymentResponse payment,
    DiscountDto cartDiscount
) {}
```

#### LineItemResponse (Frontend Compatible)

```java
public record LineItemResponse(
    Long itemId,
    Long productId,
    String name,
    String barcode,
    BigDecimal unitPrice,
    int quantity,
    boolean taxable,
    DiscountType lineDiscountType,
    BigDecimal lineDiscountValue
) {}
```

**Maps to Frontend TypeScript:**
```typescript
interface CartLine {
  productId: number;
  name: string;
  barcode: string;
  unitPrice: number;
  quantity: number;
  taxable: boolean;
  lineDiscountType?: 'PERCENTAGE' | 'FIXED';
  lineDiscountValue?: number;
}
```

#### TotalsResponse (Frontend Compatible)

```java
public record TotalsResponse(
    BigDecimal subtotal,
    BigDecimal lineDiscountTotal,
    BigDecimal cartDiscountAmount,
    BigDecimal discountTotal,
    BigDecimal taxableBase,
    BigDecimal taxAmount,
    BigDecimal grandTotal
) {}
```

**Maps to Frontend TypeScript:**
```typescript
interface Totals {
  subtotal: number;
  lineDiscountTotal: number;
  cartDiscountAmount: number;
  discountTotal: number;
  taxableBase: number;
  taxAmount: number;
  grandTotal: number;
}
```

#### PaymentResponse

```java
public record PaymentResponse(
    PaymentType type,
    String uiMethod,
    BigDecimal cashReceived,
    BigDecimal cardPaid,
    BigDecimal changeAmount,
    String creditReferenceNumber
) {}
```

#### ReceiptResponse (Frontend Compatible)

```java
public record ReceiptResponse(
    String transactionId,
    LocalDateTime createdAt,
    String cashierLabel,
    List<ReceiptLineResponse> lines,
    TotalsResponse totals,
    PaymentResponse payment,
    boolean pendingSync,
    
    // Additional receipt fields
    String storeName,
    String terminalId,
    String customerName,
    String customerDocument,
    String originalTransactionId,  // For returns
    String creditNoteNumber        // For credit returns
) {}
```

**Maps to Frontend TypeScript:**
```typescript
interface Receipt {
  transactionId: string;
  createdAt: string;
  cashierLabel: string;
  lines: ReceiptLine[];
  totals: Totals;
  payment: Payment;
  pendingSync: boolean;
}
```

#### FrozenSaleSummaryResponse

```java
public record FrozenSaleSummaryResponse(
    Long saleId,
    LocalDateTime createdAt,
    LocalDateTime freezeTimestamp,
    int itemCount,
    BigDecimal grandTotal
) {}
```

#### ErrorResponse

```java
public record ErrorResponse(
    LocalDateTime timestamp,
    int status,
    String error,
    String code,
    String message,
    String path,
    Map<String, Object> details
) {}
```

### Error Response Example

```json
{
  "timestamp": "2024-01-15T14:30:00Z",
  "status": 409,
  "error": "Conflict",
  "code": "INSUFFICIENT_STOCK",
  "message": "Requested quantity exceeds available stock",
  "path": "/api/v1/sales/123/items",
  "details": {
    "products": [
      {
        "productId": 456,
        "productName": "Organic Milk 1L",
        "requested": 10,
        "available": 5
      }
    ]
  }
}
```

---

## Integration Design

### Product API Client

```java
@Component
public class ProductApiClientImpl implements ProductApiClient {

    private final WebClient webClient;
    private final ProductApiProperties properties;
    private final CircuitBreaker circuitBreaker;
    
    public ProductApiClientImpl(
            WebClient.Builder webClientBuilder,
            ProductApiProperties properties,
            CircuitBreakerRegistry circuitBreakerRegistry) {
        this.webClient = webClientBuilder
            .baseUrl(properties.getBaseUrl())
            .build();
        this.properties = properties;
        this.circuitBreaker = circuitBreakerRegistry.circuitBreaker("product-api");
    }
    
    @Override
    public Page<Product> searchProducts(String name, String barcode, String category, 
                                         int page, int size) {
        return circuitBreaker.executeSupplier(() -> {
            // Build query parameters
            UriComponentsBuilder builder = UriComponentsBuilder.newInstance()
                .queryParam("page", page)
                .queryParam("size", size);
            
            if (name != null) builder.queryParam("name", name);
            if (barcode != null) builder.queryParam("barcode", barcode);
            if (category != null) builder.queryParam("category", category);
            
            // Execute request
            return webClient.get()
                .uri(builder.build().toUriString())
                .retrieve()
                .bodyToMono(new ParameterizedTypeReference<Page<Product>>() {})
                .block(Duration.ofSeconds(properties.getTimeoutSeconds()));
        });
    }
    
    @Override
    public void deductStockBatch(List<StockOperation> operations) {
        circuitBreaker.executeRunnable(() -> {
            webClient.post()
                .uri("/stock/deduct-batch")
                .bodyValue(operations)
                .retrieve()
                .bodyToMono(Void.class)
                .block(Duration.ofSeconds(properties.getTimeoutSeconds()));
        });
    }
}
```

### Customer API Client

```java
@Component
public class CustomerApiClientImpl implements CustomerApiClient {

    private final WebClient webClient;
    private final CustomerApiProperties properties;
    private final CircuitBreaker circuitBreaker;
    
    @Override
    public List<Customer> searchByName(String name) {
        return circuitBreaker.executeSupplier(() -> {
            return webClient.get()
                .uri(uriBuilder -> uriBuilder
                    .queryParam("name", name)
                    .build())
                .retrieve()
                .bodyToMono(new ParameterizedTypeReference<List<Customer>>() {})
                .block(Duration.ofSeconds(properties.getTimeoutSeconds()));
        });
    }
    
    @Override
    public CreditStatus getCreditStatus(Long customerId) {
        return circuitBreaker.executeSupplier(() -> {
            return webClient.get()
                .uri("/{id}/credit-status", customerId)
                .retrieve()
                .bodyToMono(CreditStatus.class)
                .block(Duration.ofSeconds(properties.getTimeoutSeconds()));
        });
    }
}
```

### Circuit Breaker Configuration

```java
@Configuration
public class CircuitBreakerConfig {

    @Bean
    public CircuitBreakerRegistry circuitBreakerRegistry() {
        io.github.resilience4j.circuitbreaker.CircuitBreakerConfig config = 
            io.github.resilience4j.circuitbreaker.CircuitBreakerConfig.custom()
                .failureRateThreshold(50)
                .waitDurationInOpenState(Duration.ofSeconds(30))
                .permittedNumberOfCallsInHalfOpenState(5)
                .slidingWindowSize(10)
                .slidingWindowType(SlidingWindowType.COUNT_BASED)
                .recordExceptions(IOException.class, WebClientException.class)
                .ignoreExceptions(BusinessException.class)
                .build();
        
        return CircuitBreakerRegistry.of(config);
    }
}
```

### Retry Strategy

```java
@Configuration
public class RetryConfig {

    @Bean
    public RetryRegistry retryRegistry() {
        io.github.resilience4j.retry.RetryConfig config = 
            io.github.resilience4j.retry.RetryConfig.custom()
                .maxAttempts(3)
                .waitDuration(Duration.ofMillis(500))
                .retryOnException(e -> e instanceof WebClientException 
                    && !(e instanceof WebClientResponseException.BadRequest))
                .build();
        
        return RetryRegistry.of(config);
    }
}
```

### External API Error Handling

```java
@Component
public class ApiClientErrorHandler {

    public <T> T handleExternalApiCall(Supplier<T> call, String apiName) {
        try {
            return call.get();
        } catch (WebClientResponseException.ServiceUnavailable e) {
            throw new ExternalApiUnavailableException(
                apiName + " service temporarily unavailable");
        } catch (WebClientResponseException.NotFound e) {
            return null; // Let caller handle not found
        } catch (WebClientResponseException e) {
            throw new ExternalApiException(
                apiName + " returned error: " + e.getStatusCode(), e);
        } catch (CallNotPermittedException e) {
            throw new ExternalApiUnavailableException(
                apiName + " circuit breaker is open");
        }
    }
}
```

---

## Service Layer Design

### CheckoutService Implementation

```java
@Service
@Transactional
public class CheckoutServiceImpl implements CheckoutService {

    private final SaleRepository saleRepository;
    private final ProductApiClient productApiClient;
    private final CustomerApiClient customerApiClient;
    private final TotalsCalculator totalsCalculator;
    private final IdempotencyKeyRepository idempotencyRepository;
    private final TransactionIdGenerator transactionIdGenerator;
    
    @Override
    public Sale checkout(Long saleId, CheckoutCommand command, String idempotencyKey) {
        // 1. Check idempotency (if key provided)
        if (idempotencyKey != null) {
            Optional<Sale> cached = checkIdempotency(idempotencyKey, saleId);
            if (cached.isPresent()) {
                return cached.get();
            }
        }
        
        // 2. Get and validate sale
        Sale sale = saleRepository.findByIdWithItems(saleId)
            .orElseThrow(() -> new SaleNotFoundException(saleId));
        
        validateSaleState(sale);
        validateItems(sale);
        validatePayment(command, sale);
        
        // 3. Validate stock availability
        validateStockAvailability(sale);
        
        // 4. Process based on payment type
        if (command.payment().type() == PaymentType.CREDIT) {
            validateAndProcessCreditPayment(command, sale);
        } else {
            validateAndProcessCashPayment(command, sale);
        }
        
        // 5. Deduct stock (may fail due to concurrency)
        try {
            deductStock(sale);
        } catch (InsufficientStockException e) {
            // Rollback handled by @Transactional
            throw e;
        }
        
        // 6. Complete the sale
        sale.setState(SaleState.COMPLETED);
        sale.setCompletedAt(LocalDateTime.now());
        sale.setTransactionId(transactionIdGenerator.generate());
        
        // 7. Recalculate and save
        totalsCalculator.calculate(sale);
        Sale savedSale = saleRepository.save(sale);
        
        // 8. Store idempotency key result
        if (idempotencyKey != null) {
            storeIdempotencyResult(idempotencyKey, saleId, savedSale);
        }
        
        return savedSale;
    }
    
    private void validateStockAvailability(Sale sale) {
        for (SaleItem item : sale.getItems()) {
            boolean available = productApiClient.validateStock(
                item.getProductId(), 
                item.getQuantity()
            );
            if (!available) {
                throw new InsufficientStockException(
                    item.getProductId(), 
                    item.getQuantity(), 
                    0 // Available quantity from API
                );
            }
        }
    }
    
    private void deductStock(Sale sale) {
        List<StockOperation> operations = sale.getItems().stream()
            .map(item -> new StockOperation(
                item.getProductId(), 
                item.getQuantity()
            ))
            .toList();
        
        productApiClient.deductStockBatch(operations);
    }
}
```

### TotalsCalculator Implementation

```java
@Service
public class TotalsCalculatorImpl implements TotalsCalculator {

    private final PosProperties posProperties;
    
    @Override
    public Totals calculate(Sale sale) {
        // Use integer arithmetic in cents for precision
        int subtotalCents = 0;
        int lineDiscountTotalCents = 0;
        int taxableBaseCents = 0;
        
        for (SaleItem item : sale.getItems()) {
            int unitPriceCents = item.getUnitPrice()
                .multiply(BigDecimal.valueOf(100))
                .intValue();
            int lineTotalCents = unitPriceCents * item.getQuantity();
            
            // Calculate line discount
            int lineDiscountCents = calculateLineDiscountCents(item, lineTotalCents);
            lineDiscountTotalCents += lineDiscountCents;
            
            int lineNetCents = lineTotalCents - lineDiscountCents;
            subtotalCents += lineTotalCents;
            
            // Add to taxable base if item is taxable
            if (item.isTaxable()) {
                taxableBaseCents += lineNetCents;
            }
        }
        
        // Calculate cart discount
        int cartDiscountCents = calculateCartDiscountCents(sale, subtotalCents);
        int discountTotalCents = lineDiscountTotalCents + cartDiscountCents;
        
        // Calculate tax
        int taxableBaseAfterCartDiscount = taxableBaseCents 
            - calculateTaxableCartDiscountProportion(
                taxableBaseCents, subtotalCents, cartDiscountCents);
        int taxAmountCents = (int) (taxableBaseAfterCartDiscount 
            * posProperties.getTaxRate().doubleValue() / 100);
        
        // Calculate grand total
        int grandTotalCents = subtotalCents + taxAmountCents - discountTotalCents;
        
        // Convert back to BigDecimal with scale 2
        return Totals.builder()
            .subtotal(centsToDecimal(subtotalCents))
            .lineDiscountTotal(centsToDecimal(lineDiscountTotalCents))
            .cartDiscountAmount(centsToDecimal(cartDiscountCents))
            .discountTotal(centsToDecimal(discountTotalCents))
            .taxableBase(centsToDecimal(taxableBaseAfterCartDiscount))
            .taxAmount(centsToDecimal(taxAmountCents))
            .grandTotal(centsToDecimal(grandTotalCents))
            .subtotalInCents(subtotalCents)
            .grandTotalInCents(grandTotalCents)
            .build();
    }
    
    private int calculateLineDiscountCents(SaleItem item, int lineTotalCents) {
        if (item.getDiscount() == null) {
            return 0;
        }
        
        if (item.getDiscount().getType() == DiscountType.PERCENTAGE) {
            return (int) (lineTotalCents 
                * item.getDiscount().getValue().doubleValue() / 100);
        } else {
            return item.getDiscount().getValue()
                .multiply(BigDecimal.valueOf(100))
                .intValue();
        }
    }
    
    private int calculateCartDiscountCents(Sale sale, int subtotalCents) {
        if (sale.getCartDiscount() == null) {
            return 0;
        }
        
        if (sale.getCartDiscount().getType() == DiscountType.PERCENTAGE) {
            return (int) (subtotalCents 
                * sale.getCartDiscount().getValue().doubleValue() / 100);
        } else {
            return sale.getCartDiscount().getValue()
                .multiply(BigDecimal.valueOf(100))
                .intValue();
        }
    }
    
    private BigDecimal centsToDecimal(int cents) {
        return BigDecimal.valueOf(cents, 2);
    }
}
```

### State Transition Validator

```java
@Component
public class StateTransitionValidator {

    private static final Map<SaleState, Set<SaleState>> VALID_TRANSITIONS = Map.of(
        SaleState.ACTIVE, Set.of(
            SaleState.FROZEN, 
            SaleState.COMPLETED, 
            SaleState.CANCELLED
        ),
        SaleState.FROZEN, Set.of(
            SaleState.ACTIVE, 
            SaleState.CANCELLED
        ),
        SaleState.COMPLETED, Set.of(
            SaleState.PARTIALLY_RETURNED, 
            SaleState.RETURNED
        ),
        SaleState.PARTIALLY_RETURNED, Set.of(
            SaleState.PARTIALLY_RETURNED, 
            SaleState.RETURNED
        )
    );
    
    public void validate(Sale sale, SaleState targetState) {
        SaleState currentState = sale.getState();
        
        if (!canTransition(currentState, targetState)) {
            throw new InvalidStateTransitionException(currentState, targetState);
        }
    }
    
    public boolean canTransition(SaleState from, SaleState to) {
        return VALID_TRANSITIONS.getOrDefault(from, Set.of()).contains(to);
    }
    
    public void validateIsActive(Sale sale) {
        if (sale.getState() != SaleState.ACTIVE) {
            throw new InvalidSaleStateException(
                sale.getId(), 
                SaleState.ACTIVE, 
                sale.getState()
            );
        }
    }
    
    public void validateCanReturn(Sale sale) {
        if (sale.getState() != SaleState.COMPLETED 
            && sale.getState() != SaleState.PARTIALLY_RETURNED) {
            throw new ReturnNotAllowedException(sale.getId(), sale.getState());
        }
    }
}
```

---

## Concurrency and Idempotency

### Stock Concurrency Handling

**Strategy: Optimistic Locking at External API Level**

The stock deduction is delegated to the Product API, which should handle atomic stock updates. The checkout flow:

1. **Pre-validation**: Check stock availability before checkout
2. **Atomic Deduction**: Call batch stock deduction endpoint
3. **Failure Handling**: If deduction fails, the transaction rolls back

```java
@Service
public class StockService {

    private final ProductApiClient productApiClient;
    
    @Transactional
    public void deductStockForCheckout(Sale sale) {
        List<StockOperation> operations = sale.getItems().stream()
            .map(item -> new StockOperation(
                item.getProductId(), 
                item.getQuantity()
            ))
            .toList();
        
        try {
            // Product API should implement atomic deduction
            productApiClient.deductStockBatch(operations);
        } catch (InsufficientStockException e) {
            // Transaction will rollback, sale not completed
            throw e;
        }
    }
}
```

**Alternative: Pessimistic Locking (if Product API doesn't support atomic deduction)**

```java
@Service
public class StockServiceWithLocking {

    private final ProductLockRepository lockRepository;
    private final ProductApiClient productApiClient;
    
    @Transactional
    public void deductStockForCheckout(Sale sale) {
        // Acquire locks in consistent order to prevent deadlocks
        List<Long> productIds = sale.getItems().stream()
            .map(SaleItem::getProductId)
            .sorted()
            .toList();
        
        // Lock products
        for (Long productId : productIds) {
            lockRepository.acquireLock(productId);
        }
        
        try {
            // Validate and deduct
            validateAndDeduct(sale);
        } finally {
            // Release locks
            for (Long productId : productIds) {
                lockRepository.releaseLock(productId);
            }
        }
    }
}
```

### Idempotency Key Implementation

```java
@Service
public class IdempotencyService {

    private final IdempotencyKeyRepository repository;
    private final ObjectMapper objectMapper;
    private final PosProperties properties;
    
    @Transactional
    public <T> Optional<T> checkAndGetCached(String key, OperationType operation) {
        String keyHash = hashKey(key);
        
        Optional<IdempotencyKey> stored = repository
            .findByKeyHashAndOperationType(keyHash, operation);
        
        if (stored.isPresent()) {
            IdempotencyKey idempotencyKey = stored.get();
            
            // Check if expired
            if (idempotencyKey.getExpiresAt().isBefore(LocalDateTime.now())) {
                repository.delete(idempotencyKey);
                return Optional.empty();
            }
            
            // Deserialize cached response
            try {
                T response = objectMapper.readValue(
                    idempotencyKey.getResponseBody(),
                    new TypeReference<T>() {}
                );
                return Optional.of(response);
            } catch (JsonProcessingException e) {
                // Corrupted cache, delete and reprocess
                repository.delete(idempotencyKey);
                return Optional.empty();
            }
        }
        
        return Optional.empty();
    }
    
    @Transactional
    public void storeResponse(String key, OperationType operation, 
                              Object response, int httpStatus) {
        String keyHash = hashKey(key);
        String responseJson;
        
        try {
            responseJson = objectMapper.writeValueAsString(response);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Failed to serialize idempotency response", e);
        }
        
        IdempotencyKey idempotencyKey = IdempotencyKey.builder()
            .keyHash(keyHash)
            .operationType(operation)
            .requestHash("")  // Can add request hash validation
            .responseBody(responseJson)
            .httpStatus(httpStatus)
            .createdAt(LocalDateTime.now())
            .expiresAt(LocalDateTime.now()
                .plusHours(properties.getIdempotencyRetentionHours()))
            .build();
        
        repository.save(idempotencyKey);
    }
    
    private String hashKey(String key) {
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] hash = digest.digest(key.getBytes(StandardCharsets.UTF_8));
            return Hex.encodeHexString(hash);
        } catch (NoSuchAlgorithmException e) {
            throw new RuntimeException("Failed to hash idempotency key", e);
        }
    }
}
```

### Transaction Boundaries

```java
@Service
public class CheckoutServiceImpl implements CheckoutService {

    @Transactional(isolation = Isolation.READ_COMMITTED)
    @Override
    public Sale checkout(Long saleId, CheckoutCommand command, String idempotencyKey) {
        // Transaction starts here
        
        // 1. Load sale with items (SELECT FOR UPDATE if needed)
        Sale sale = saleRepository.findByIdWithLock(saleId)
            .orElseThrow(() -> new SaleNotFoundException(saleId));
        
        // 2. Business validation (within transaction)
        validateCheckout(sale, command);
        
        // 3. External stock deduction (outside this transaction's scope)
        // This is a separate transaction boundary
        deductStockWithRetry(sale);
        
        // 4. Complete sale (committed at end of method)
        completeSale(sale, command);
        
        return saleRepository.save(sale);
        
        // Transaction commits here
    }
}
```

**Transaction Boundary Diagram:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     Checkout Transaction                         │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 1. Load Sale (with pessimistic lock if needed)           │   │
│  │ 2. Validate sale state                                   │   │
│  │ 3. Validate payment                                       │   │
│  │ 4. Validate customer credit (if credit payment)          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                              ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 5. External: Stock Deduction (Product API)               │   │
│  │    - Separate HTTP call                                   │   │
│  │    - If fails: Transaction rolls back                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                              ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 6. Update sale state to COMPLETED                         │   │
│  │ 7. Generate transaction ID                                │   │
│  │ 8. Create receipt                                         │   │
│  │ 9. Save all changes                                        │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                              ▼                                    │
│                      Transaction Commits                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Configuration

### Application Properties Structure

```yaml
# application.yml
spring:
  application:
    name: pos-system-api
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  jackson:
    serialization:
      write-dates-as-timestamps: false
    property-naming-strategy: LOWER_CAMEL_CASE

server:
  port: 8080

# POS-specific configuration
pos:
  store:
    name: "SuperMart Express"
  tax:
    rate: 19.0
  frozen-sale:
    expiration-hours: 2
  idempotency:
    retention-hours: 24

# External APIs
product-api:
  base-url: ${PRODUCT_API_URL:http://localhost:8081}
  timeout-seconds: 10
  retry:
    max-attempts: 3
    backoff-millis: 500

customer-api:
  base-url: ${CUSTOMER_API_URL:http://localhost:8082}
  timeout-seconds: 10
  retry:
    max-attempts: 3
    backoff-millis: 500
```

### Profile: Development

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:posdb;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password: 
  h2:
    console:
      enabled: true
      path: /h2-console
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  sql:
    init:
      mode: always

logging:
  level:
    com.pos_system: DEBUG
    org.springframework.web: DEBUG
    org.hibernate.SQL: DEBUG

pos:
  store:
    name: "Dev Store"
  tax:
    rate: 19.0
```

### Profile: Test

```yaml
# application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password: 
  jpa:
    hibernate:
      ddl-auto: create-drop

product-api:
  base-url: http://localhost:9999  # WireMock
  timeout-seconds: 5

customer-api:
  base-url: http://localhost:9998  # WireMock
  timeout-seconds: 5
```

### Profile: Production

```yaml
# application-prod.yml
spring:
  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
  jpa:
    hibernate:
      ddl-auto: validate

logging:
  level:
    com.pos_system: INFO
    org.springframework: WARN

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

### Configuration Properties Class

```java
@Configuration
@ConfigurationProperties(prefix = "pos")
@Data
public class PosProperties {
    private StoreProperties store = new StoreProperties();
    private TaxProperties tax = new TaxProperties();
    private FrozenSaleProperties frozenSale = new FrozenSaleProperties();
    private IdempotencyProperties idempotency = new IdempotencyProperties();
    
    @Data
    public static class StoreProperties {
        private String name = "SuperMart";
    }
    
    @Data
    public static class TaxProperties {
        private BigDecimal rate = BigDecimal.valueOf(19.0);
    }
    
    @Data
    public static class FrozenSaleProperties {
        private int expirationHours = 2;
    }
    
    @Data
    public static class IdempotencyProperties {
        private int retentionHours = 24;
    }
}
```

---

## Error Handling

### Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private final MessageSource messageSource;
    
    @ExceptionHandler(PosException.class)
    public ResponseEntity<ErrorResponse> handlePosException(
            PosException ex, HttpServletRequest request) {
        ErrorCode errorCode = ex.getErrorCode();
        
        ErrorResponse response = new ErrorResponse(
            LocalDateTime.now(),
            errorCode.getHttpStatus().value(),
            errorCode.getHttpStatus().getReasonPhrase(),
            errorCode.getCode(),
            ex.getMessage(),
            request.getRequestURI(),
            ex.getDetails()
        );
        
        return ResponseEntity
            .status(errorCode.getHttpStatus())
            .body(response);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException ex, HttpServletRequest request) {
        
        Map<String, String> fieldErrors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                FieldError::getDefaultMessage,
                (a, b) -> a
            ));
        
        ErrorResponse response = new ErrorResponse(
            LocalDateTime.now(),
            HttpStatus.BAD_REQUEST.value(),
            "Validation Failed",
            "VALIDATION_ERROR",
            "Request validation failed",
            request.getRequestURI(),
            Map.of("fieldErrors", fieldErrors)
        );
        
        return ResponseEntity.badRequest().body(response);
    }
    
    @ExceptionHandler(WebClientResponseException.ServiceUnavailable.class)
    public ResponseEntity<ErrorResponse> handleExternalApiUnavailable(
            WebClientResponseException.ServiceUnavailable ex,
            HttpServletRequest request) {
        
        ErrorResponse response = new ErrorResponse(
            LocalDateTime.now(),
            HttpStatus.SERVICE_UNAVAILABLE.value(),
            "Service Unavailable",
            "EXTERNAL_SERVICE_UNAVAILABLE",
            "External service temporarily unavailable",
            request.getRequestURI(),
            Map.of()
        );
        
        return ResponseEntity
            .status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(response);
    }
}
```

### Error Code Enum

```java
public enum ErrorCode {
    
    // Stock errors
    INSUFFICIENT_STOCK("INSUFFICIENT_STOCK", HttpStatus.CONFLICT, 
        "Requested quantity exceeds available stock"),
    
    // State errors
    INVALID_STATE_TRANSITION("INVALID_STATE_TRANSITION", HttpStatus.CONFLICT,
        "Sale state does not allow the requested operation"),
    INVALID_SALE_STATE("INVALID_SALE_STATE", HttpStatus.CONFLICT,
        "Sale is not in the required state for the operation"),
    RETURN_NOT_ALLOWED("RETURN_NOT_ALLOWED", HttpStatus.CONFLICT,
        "Sale state does not allow returns"),
    
    // Customer errors
    CUSTOMER_CREDIT_NOT_APPROVED("CUSTOMER_CREDIT_NOT_APPROVED", 
        HttpStatus.UNPROCESSABLE_ENTITY,
        "Customer credit status is not APPROVED"),
    CUSTOMER_NOT_FOUND("CUSTOMER_NOT_FOUND", HttpStatus.NOT_FOUND,
        "Customer not found"),
    
    // Return errors
    INVALID_RETURN_QUANTITY("INVALID_RETURN_QUANTITY", HttpStatus.BAD_REQUEST,
        "Return quantity exceeds pending quantity"),
    
    // Payment errors
    INSUFFICIENT_PAYMENT("INSUFFICIENT_PAYMENT", HttpStatus.BAD_REQUEST,
        "Payment amount is less than grand total"),
    
    // Discount errors
    INVALID_DISCOUNT_VALUE("INVALID_DISCOUNT_VALUE", HttpStatus.BAD_REQUEST,
        "Discount value is invalid"),
    
    // Not found errors
    SALE_NOT_FOUND("SALE_NOT_FOUND", HttpStatus.NOT_FOUND,
        "Sale not found"),
    PRODUCT_NOT_FOUND("PRODUCT_NOT_FOUND", HttpStatus.NOT_FOUND,
        "Product not found"),
    ITEM_NOT_FOUND("ITEM_NOT_FOUND", HttpStatus.NOT_FOUND,
        "Item not found in sale"),
    RECEIPT_NOT_FOUND("RECEIPT_NOT_FOUND", HttpStatus.NOT_FOUND,
        "Receipt not found"),
    
    // External service errors
    PRODUCT_SERVICE_UNAVAILABLE("PRODUCT_SERVICE_UNAVAILABLE", 
        HttpStatus.SERVICE_UNAVAILABLE,
        "Product service temporarily unavailable"),
    CUSTOMER_SERVICE_UNAVAILABLE("CUSTOMER_SERVICE_UNAVAILABLE", 
        HttpStatus.SERVICE_UNAVAILABLE,
        "Customer service temporarily unavailable");
    
    private final String code;
    private final HttpStatus httpStatus;
    private final String defaultMessage;
    
    // Constructor, getters
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

This feature involves significant business logic (totals calculation, state transitions, payment validation, discount calculation) that is suitable for property-based testing. Let me analyze the acceptance criteria for testable properties.<tool_call>prework<arg_key>featureName</arg_key><arg_value>pos-api


### Property Reflection

After analyzing all acceptance criteria, I've identified the following property groups that can be consolidated:

**Totals Calculation Properties** (Requirements 13.1-13.6): These can be combined into a single comprehensive property that verifies the entire totals calculation formula for any sale.

**State Transition Properties** (Requirements 8.7, 9.4, 10.3, 19.6, 20.3, 21.3, 24.7): These can be consolidated into properties about valid state transitions.

**Item Modification Properties** (Requirements 8.1, 8.2, 8.6, 9.3, 10.1, 10.2): These can be combined into properties about item operations on ACTIVE sales.

**Discount Application Properties** (Requirements 11.4, 11.5, 12.4): These can be combined into properties about discount application and totals recalculation.

**Idempotency Properties** (Requirements 36.1-36.4): These can be consolidated into a single comprehensive idempotency property.

### Property 1: Totals Calculation Correctness

*For any* sale with any combination of items, discounts, and tax settings, the totals calculation SHALL satisfy:
- `subtotal = sum(unitPrice × quantity)` for all items
- `lineDiscountTotal = sum of all line item discounts`
- `discountTotal = lineDiscountTotal + cartDiscountAmount`
- `taxableBase = sum of taxable items' net prices` (after line discounts, proportionally reduced by cart discount)
- `taxAmount = taxableBase × taxRate / 100`
- `grandTotal = subtotal + taxAmount - discountTotal`

**Validates: Requirements 13.1, 13.2, 13.3, 13.4, 13.5, 13.6**

### Property 2: Totals Always Recalculated After Item Changes

*For any* sale in ACTIVE state and any item operation (add, update quantity, remove, apply discount), the totals SHALL be recalculated and stored.

**Validates: Requirements 8.6, 9.3, 10.2, 11.5, 12.4**

### Property 3: Item Merging on Duplicate Addition

*For any* sale with an existing item, adding the same product again SHALL increment the existing item's quantity rather than creating a duplicate item.

**Validates: Requirements 8.2**

### Property 4: Operations Require Correct Sale State

*For any* sale and any state-dependent operation:
- Adding, updating, or removing items requires ACTIVE state
- Freezing requires ACTIVE state
- Resuming requires FROZEN state
- Cancelling requires ACTIVE or FROZEN state
- Returns require COMPLETED or PARTIALLY_RETURNED state

When state is invalid, the operation SHALL return INVALID_SALE_STATE or INVALID_STATE_TRANSITION error.

**Validates: Requirements 8.7, 9.4, 10.3, 19.6, 20.3, 21.3, 24.7**

### Property 5: New Sale Initialization

*For any* newly created sale:
- State SHALL be ACTIVE
- Items list SHALL be empty
- A unique saleId SHALL be generated

**Validates: Requirements 6.1, 6.5, 6.6**

### Property 6: Price Snapshot Preservation

*For any* item added to a sale, the unit price at time of addition SHALL be preserved regardless of subsequent price changes in the Product API.

**Validates: Requirements 8.5**

### Property 7: Checkout State Transition and ID Generation

*For any* successful checkout:
- Sale state SHALL transition to COMPLETED
- A unique transactionId SHALL be generated
- For credit payments, a unique creditReferenceNumber SHALL be generated

**Validates: Requirements 16.6, 16.8, 17.4**

### Property 8: Change Calculation for Cash Payments

*For any* cash payment where `cashReceived >= grandTotal`, the change SHALL equal `cashReceived - grandTotal`.

**Validates: Requirements 16.5**

### Property 9: Insufficient Payment Detection

*For any* cash payment where `cashReceived < grandTotal`, the operation SHALL return INSUFFICIENT_PAYMENT error.

**Validates: Requirements 16.4**

### Property 10: Freeze and Resume Round-Trip

*For any* ACTIVE sale, after freeze and resume operations:
- State SHALL return to ACTIVE
- All items SHALL be preserved
- All totals SHALL be preserved

**Validates: Requirements 20.1, 20.2, 21.1, 21.2**

### Property 11: Frozen Sale Timestamp Recording

*For any* sale that is frozen, the `frozenAt` timestamp SHALL be recorded.

**Validates: Requirements 20.4**

### Property 12: Cancellation State Transition

*For any* ACTIVE or FROZEN sale, cancellation SHALL transition the sale to CANCELLED state.

**Validates: Requirements 19.1, 19.2, 19.4**

### Property 13: Full Return State Transition and Stock Restoration

*For any* COMPLETED sale, a full return SHALL:
- Transition the sale to RETURNED state
- Restore all item stock via the Product API

**Validates: Requirements 24.1, 24.3, 24.4**

### Property 14: Partial Return State Transition

*For any* COMPLETED or PARTIALLY_RETURNED sale with a partial return:
- If all items are returned: state transitions to RETURNED
- If items remain: state transitions to PARTIALLY_RETURNED

**Validates: Requirements 25.6, 25.7**

### Property 15: Partial Return Quantity Validation

*For any* item in a sale, the partial return quantity SHALL NOT exceed `original quantity - already returned quantity`.

**Validates: Requirements 25.3, 25.4**

### Property 16: Credit Sale Return Generates Credit Note

*For any* credit sale return, a credit note number SHALL be generated instead of cash refund processing.

**Validates: Requirements 24.5**

### Property 17: Return Receipt References Original Transaction

*For any* return, the generated receipt SHALL reference the original transactionId.

**Validates: Requirements 24.6**

### Property 18: Idempotency for Checkout and Returns

*For any* checkout or return operation with the same idempotency key:
- The same response SHALL be returned for duplicate requests
- The response SHALL be cached for the configured retention period

**Validates: Requirements 36.1, 36.2, 36.3, 36.4**

### Property 19: Money Value Precision

*For any* calculated money value:
- When persisted or transmitted, use BigDecimal with scale 2
- Internal calculation in cents SHALL produce equivalent results to BigDecimal scale 2

**Validates: Requirements 13.7, 13.8**

### Property 20: Receipt Completeness

*For any* completed checkout, the generated receipt SHALL contain:
- All required sale fields (store name, terminalId, cashierId, date/time)
- All line items with complete details
- All calculated totals
- Payment details relevant to payment type

**Validates: Requirements 16.9**

### Property 21: DTO Field Mapping

*For any* product, line item, or totals returned in a response, all required fields SHALL be present matching the frontend TypeScript interfaces.

**Validates: Requirements 1.2, 7.2, 7.3, 37.1, 38.1, 38.2**

### Property 22: Discount Storage and Application

*For any* item or sale with a discount applied:
- The discount type and value SHALL be stored on the entity
- The discount amount SHALL be included in totals calculation

**Validates: Requirements 11.4, 12.4**

---

## Testing Strategy

### Testing Approach Overview

This feature involves significant business logic suitable for both property-based testing and example-based testing. The testing strategy follows a dual approach:

- **Property-Based Tests**: Validate universal properties across all inputs (totals calculation, state transitions, discount application, idempotency)
- **Example-Based Tests**: Validate specific scenarios, edge cases, and integration points
- **Integration Tests**: Validate external API interactions with WireMock

### Property-Based Testing

**Library**: jqwik (Java) - preferred for its tight JUnit 5 integration

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with comment referencing design property
- Tag format: `@PropertyTag("Feature: pos-api, Property {N}: {property name}")`

**Property Test Implementation Example**:

```java
import net.jqwik.api.*;

class TotalsCalculatorPropertyTest {

    @Property
    @PropertyTag("Feature: pos-api, Property 1: Totals Calculation Correctness")
    void totalsCalculationCorrectness(
            @ForAll("saleGenerator") Sale sale,
            @ForAll("taxRate") BigDecimal taxRate
    ) {
        TotalsCalculator calculator = new TotalsCalculatorImpl(taxRate);
        Totals totals = calculator.calculate(sale);
        
        // Verify subtotal
        BigDecimal expectedSubtotal = sale.getItems().stream()
            .map(item -> item.getUnitPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        assertThat(totals.getSubtotal()).isEqualByComparingTo(expectedSubtotal);
        
        // Verify tax calculation
        BigDecimal expectedTax = totals.getTaxableBase()
            .multiply(taxRate)
            .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
        assertThat(totals.getTaxAmount()).isEqualByComparingTo(expectedTax);
        
        // Verify grand total formula
        BigDecimal expectedGrandTotal = totals.getSubtotal()
            .add(totals.getTaxAmount())
            .subtract(totals.getDiscountTotal());
        assertThat(totals.getGrandTotal()).isEqualByComparingTo(expectedGrandTotal);
    }
    
    @Provide
    Arbitrary<Sale> saleGenerator() {
        return Arbitraries.create(() -> {
            Sale sale = new Sale();
            sale.setItems(itemListGenerator().sample());
            sale.setCartDiscount(discountGenerator().sample().orElse(null));
            return sale;
        });
    }
    
    @Provide
    Arbitrary<BigDecimal> taxRate() {
        return Arbitraries.bigDecimals()
            .between(BigDecimal.ZERO, BigDecimal.valueOf(100))
            .ofScale(2);
    }
}
```

**Property Test Coverage**:

| Property | Test File | Priority |
|----------|-----------|----------|
| Property 1: Totals Calculation | `TotalsCalculatorPropertyTest.java` | High |
| Property 2: Totals Recalculation | `SaleServicePropertyTest.java` | High |
| Property 3: Item Merging | `SaleServicePropertyTest.java` | High |
| Property 4: State Validation | `StateTransitionValidatorPropertyTest.java` | High |
| Property 5: New Sale Init | `SaleServicePropertyTest.java` | Medium |
| Property 6: Price Snapshot | `SaleServicePropertyTest.java` | High |
| Property 7: Checkout Completion | `CheckoutServicePropertyTest.java` | High |
| Property 8: Change Calculation | `CheckoutServicePropertyTest.java` | Medium |
| Property 9: Insufficient Payment | `CheckoutServicePropertyTest.java` | Medium |
| Property 10: Freeze/Resume Round-Trip | `SaleServicePropertyTest.java` | High |
| Property 11: Frozen Timestamp | `SaleServicePropertyTest.java` | Low |
| Property 12: Cancellation | `SaleServicePropertyTest.java` | Medium |
| Property 13: Full Return | `ReturnServicePropertyTest.java` | High |
| Property 14: Partial Return State | `ReturnServicePropertyTest.java` | High |
| Property 15: Partial Return Quantity | `ReturnServicePropertyTest.java` | High |
| Property 16: Credit Note | `ReturnServicePropertyTest.java` | Medium |
| Property 17: Return Receipt | `ReturnServicePropertyTest.java` | Medium |
| Property 18: Idempotency | `IdempotencyServicePropertyTest.java` | High |
| Property 19: Money Precision | `TotalsCalculatorPropertyTest.java` | High |
| Property 20: Receipt Completeness | `ReceiptServicePropertyTest.java` | Medium |
| Property 21: DTO Mapping | `MapperPropertyTest.java` | Medium |
| Property 22: Discount Application | `DiscountServicePropertyTest.java` | High |

### Unit Testing

**Framework**: JUnit 5 + Mockito

**Coverage Requirements**:
- Overall: minimum 80%
- Service layer: minimum 90%

**Unit Test Categories**:

1. **Service Layer Tests**: Test business logic with mocked dependencies
2. **Validation Tests**: Test Bean Validation constraints
3. **Mapper Tests**: Test DTO mapping completeness
4. **Calculator Tests**: Test totals calculation logic

**Example Unit Test**:

```java
@ExtendWith(MockitoExtension.class)
class CheckoutServiceTest {

    @Mock
    private SaleRepository saleRepository;
    
    @Mock
    private ProductApiClient productApiClient;
    
    @Mock
    private CustomerApiClient customerApiClient;
    
    @Mock
    private TotalsCalculator totalsCalculator;
    
    @InjectMocks
    private CheckoutServiceImpl checkoutService;
    
    @Test
    @DisplayName("Should complete cash payment checkout successfully")
    void shouldCompleteCashPaymentCheckout() {
        // Given
        Sale sale = createTestSale(SaleState.ACTIVE);
        CheckoutCommand command = new CheckoutCommand(
            new PaymentDto(PaymentType.CASH, "cash", BigDecimal.valueOf(100), null, null),
            null
        );
        
        when(saleRepository.findByIdWithItems(anyLong()))
            .thenReturn(Optional.of(sale));
        when(productApiClient.validateStock(anyLong(), anyInt()))
            .thenReturn(true);
        when(productApiClient.deductStockBatch(anyList()))
            .thenAnswer(invocation -> null);
        
        // When
        Sale result = checkoutService.checkout(1L, command, null);
        
        // Then
        assertThat(result.getState()).isEqualTo(SaleState.COMPLETED);
        assertThat(result.getTransactionId()).isNotNull();
        verify(productApiClient).deductStockBatch(anyList());
    }
}
```

### Integration Testing

**Framework**: SpringBootTest + WireMock

**Test Containers**:
- H2 in-memory database
- WireMock for Product API and Customer API

**Integration Test Scenarios**:

1. **Cash Checkout Flow**: Complete end-to-end cash checkout
2. **Credit Checkout Flow**: Complete end-to-end credit checkout with customer validation
3. **Freeze/Resume Flow**: Sale freeze and resume operations
4. **Cancellation Flow**: Sale cancellation
5. **Full Return Flow**: Complete return processing
6. **Partial Return Flow**: Partial return processing
7. **Error Scenarios**:
   - Product API unavailable (503)
   - Customer credit not approved (422)
   - Insufficient stock (409)

**WireMock Setup Example**:

```java
@SpringBootTest
@AutoConfigureWireMock(port = 0)
class CheckoutIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;
    
    @LocalServerPort
    private int port;
    
    @Test
    void shouldCompleteCashCheckoutFlow() {
        // WireMock Product API
        stubFor(get(urlPathEqualTo("/api/products"))
            .willReturn(aResponse()
                .withHeader("Content-Type", "application/json")
                .withBody(createProductResponseJson())));
        
        stubFor(post(urlPathEqualTo("/api/stock/deduct-batch"))
            .willReturn(aResponse().withStatus(200)));
        
        // Create sale
        CreateSaleRequest createRequest = new CreateSaleRequest("T01", null);
        ResponseEntity<SaleResponse> createResponse = restTemplate.postForEntity(
            "/api/v1/sales", createRequest, SaleResponse.class);
        
        assertThat(createResponse.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Long saleId = createResponse.getBody().saleId();
        
        // Add items
        AddItemRequest addRequest = new AddItemRequest(1L, null, 2);
        ResponseEntity<SaleResponse> addResponse = restTemplate.postForEntity(
            "/api/v1/sales/" + saleId + "/items", addRequest, SaleResponse.class);
        
        assertThat(addResponse.getStatusCode()).isEqualTo(HttpStatus.OK);
        
        // Checkout
        CheckoutRequest checkoutRequest = new CheckoutRequest(
            new PaymentDto(PaymentType.CASH, "cash", BigDecimal.valueOf(100), null, null),
            null
        );
        ResponseEntity<SaleResponse> checkoutResponse = restTemplate.postForEntity(
            "/api/v1/sales/" + saleId + "/checkout", checkoutRequest, SaleResponse.class);
        
        assertThat(checkoutResponse.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(checkoutResponse.getBody().state()).isEqualTo(SaleState.COMPLETED);
    }
}
```

### Test Coverage Configuration

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.10</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
        <execution>
            <id>check</id>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                        </limits>
                    </rule>
                    <rule>
                        <element>PACKAGE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.90</minimum>
                            </limit>
                        </limits>
                        <includes>
                            <include>com.pos_system.service</include>
                        </includes>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

---

## Security Considerations

### Authentication Approach (Placeholder)

The current implementation uses a simple header-based approach for cashier identification. Future authentication will integrate with:

- OAuth 2.0 / JWT tokens
- Role-based access control (RBAC)
- Terminal-based authentication

### CashierId Extraction

```java
@Component
public class CashierIdExtractor {

    private static final String CASHIER_ID_HEADER = "X-Cashier-Id";
    
    public String extractCashierId(HttpServletRequest request) {
        // Current: Simple header extraction
        String cashierId = request.getHeader(CASHIER_ID_HEADER);
        
        if (cashierId == null || cashierId.isBlank()) {
            throw new MissingCashierIdException();
        }
        
        return cashierId;
        
        // Future: Extract from JWT token
        // String token = extractBearerToken(request);
        // return jwtParser.extractCashierId(token);
    }
}
```

### CORS Configuration

```java
@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        
        // Development origins
        configuration.setAllowedOrigins(List.of(
            "http://localhost:5173",  // Vite dev server
            "http://localhost:3000"   // Alternative dev server
        ));
        
        configuration.setAllowedMethods(List.of(
            "GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"
        ));
        
        configuration.setAllowedHeaders(List.of(
            "Authorization",
            "Content-Type",
            "X-Requested-With",
            "X-Cashier-Id",
            "X-Idempotency-Key"
        ));
        
        configuration.setAllowCredentials(true);
        configuration.setMaxAge(3600L);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", configuration);
        
        return source;
    }
}
```

### Security Best Practices

1. **Input Validation**: All inputs validated via Jakarta Bean Validation
2. **SQL Injection Prevention**: Use JPA parameterized queries
3. **Error Messages**: Generic error messages for security-sensitive operations
4. **Logging**: Log security-relevant events (authentication failures, authorization violations)
5. **Rate Limiting**: Consider rate limiting for checkout and return endpoints (future)

---

## Implementation Priorities

### Phase 1: Core Sale Management
1. Sale entity, repository, and service
2. Create sale, retrieve sale
3. Add/update/remove items
4. Totals calculation

### Phase 2: Checkout and Payment
1. Checkout service with cash payment
2. Credit payment validation
3. Stock deduction integration
4. Receipt generation

### Phase 3: Sale Lifecycle
1. Freeze and resume
2. Cancellation
3. Frozen sale expiration (scheduled task)

### Phase 4: Returns
1. Full return processing
2. Partial return processing
3. Credit note generation

### Phase 5: Polish and Testing
1. Comprehensive test coverage
2. OpenAPI documentation
3. Error handling refinement
4. Performance optimization
