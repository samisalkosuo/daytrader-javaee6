# Entities Module Documentation

## Overview

The Entities module contains the JPA 2.0 entity beans that represent the persistent domain model of the DayTrader application. These entities map to database tables and define the relationships between different business objects in the trading system.

**Module Location**: `javaee6/modules/entities/`  
**Package**: `org.apache.geronimo.daytrader.javaee6.entities`  
**Technology**: JPA 2.0 (Java Persistence API) with OpenJPA provider

## Module Structure

```
entities/
├── src/main/java/org/apache/geronimo/daytrader/javaee6/entities/
│   ├── AccountDataBean.java
│   ├── AccountProfileDataBean.java
│   ├── HoldingDataBean.java
│   ├── OrderDataBean.java
│   └── QuoteDataBean.java
└── src/main/resources/META-INF/
    └── persistence.xml
```

## Entity Beans

### 1. AccountDataBean

**Purpose**: Represents a user's trading account with balance and activity tracking.

**Table Name**: `accountejb`

#### Key Attributes

| Field | Type | Description |
|-------|------|-------------|
| accountID | Integer | Primary key, auto-generated |
| loginCount | int | Number of times user has logged in |
| logoutCount | int | Number of times user has logged out |
| lastLogin | Date | Timestamp of last login |
| creationDate | Date | Account creation timestamp |
| balance | BigDecimal | Current account balance |
| openBalance | BigDecimal | Initial account balance |
| profile | AccountProfileDataBean | One-to-One relationship with profile |
| orders | Collection<OrderDataBean> | One-to-Many relationship with orders |
| holdings | Collection<HoldingDataBean> | One-to-Many relationship with holdings |

#### Key Features

```java
@Entity(name = "accountejb")
@Table(name = "accountejb")
public class AccountDataBean implements Serializable {
    
    @TableGenerator(
        name="accountIdGen",
        table="keygenejb",
        pkColumnName="KEYNAME",
        valueColumnName="KEYVAL",
        pkColumnValue="account",
        allocationSize=1000
    )
    @Id
    @GeneratedValue(strategy=GenerationType.TABLE, generator="accountIdGen")
    private Integer accountID;
    
    @OneToOne(fetch=FetchType.LAZY)
    @JoinColumn(name="PROFILE_USERID")
    private AccountProfileDataBean profile;
    
    @OneToMany(mappedBy = "account", fetch=FetchType.EAGER)
    private Collection<OrderDataBean> orders;
    
    @OneToMany(mappedBy = "account", fetch=FetchType.LAZY)
    private Collection<HoldingDataBean> holdings;
}
```

#### Business Methods

- `login(String password)`: Authenticates user and updates login statistics
- `login()`: SSO login without password validation
- `logout()`: Updates logout count

#### Named Queries

- `accountejb.findByAccountid`: Find account by ID
- `accountejb.findByAccountid_eager`: Find account with eagerly loaded profile
- `accountejb.findByAccountid_eagerholdings`: Find account with eagerly loaded holdings
- `accountejb.findByBalance`: Find accounts by balance
- `accountejb.findByLogincount`: Find accounts by login count

---

### 2. AccountProfileDataBean

**Purpose**: Stores user profile information and authentication credentials.

**Table Name**: `accountprofileejb`

#### Key Attributes

| Field | Type | Description |
|-------|------|-------------|
| userID | String | Primary key, unique username |
| password | String | User password (should be encrypted) |
| fullName | String | User's full name |
| address | String | Mailing address |
| email | String | Email address |
| creditCard | String | Credit card number |

#### Key Features

```java
@Entity(name = "accountprofileejb")
@Table(name = "accountprofileejb")
public class AccountProfileDataBean implements Serializable {
    
    @Id
    @Column(name = "USERID", nullable = false)
    @NotNull
    private String userID;
    
    @Column(name = "PASSWORD")
    private String password;
    
    @Column(name = "FULLNAME")
    private String fullName;
    
    @Column(name = "ADDRESS")
    private String address;
    
    @Column(name = "EMAIL")
    private String email;
    
    @Column(name = "CREDITCARD")
    private String creditCard;
}
```

#### Named Queries

- `accountprofileejb.findByUserid`: Find profile by user ID
- `accountprofileejb.findByAddress`: Find profiles by address
- `accountprofileejb.findByPasswd`: Find profiles by password
- `accountprofileejb.findByEmail`: Find profiles by email

---

### 3. QuoteDataBean

**Purpose**: Represents stock quote information with current pricing and trading data.

**Table Name**: `quoteejb`

#### Key Attributes

| Field | Type | Description |
|-------|------|-------------|
| symbol | String | Primary key, stock ticker symbol |
| companyName | String | Company name |
| volume | double | Trading volume |
| price | BigDecimal | Current stock price |
| open | BigDecimal | Opening price |
| low | BigDecimal | Day's low price |
| high | BigDecimal | Day's high price |
| change | double | Price change from previous close |

#### Key Features

```java
@Entity(name = "quoteejb")
@Table(name = "quoteejb")
public class QuoteDataBean implements Serializable {
    
    @Id
    @Column(name = "SYMBOL", nullable = false)
    @NotNull
    private String symbol;
    
    @Column(name = "COMPANYNAME")
    private String companyName;
    
    @Column(name = "VOLUME", nullable = false)
    @NotNull
    private double volume;
    
    @Column(name = "PRICE")
    private BigDecimal price;
    
    @Column(name = "OPEN1")
    private BigDecimal open;
    
    @Column(name = "LOW")
    private BigDecimal low;
    
    @Column(name = "HIGH")
    private BigDecimal high;
    
    @Column(name = "CHANGE1", nullable = false)
    @NotNull
    private double change;
}
```

#### Named Queries

- `quoteejb.findBySymbol`: Find quote by symbol
- `quoteejb.findByCompanyname`: Find quotes by company name
- `quoteejb.findByVolume`: Find quotes by volume
- `quoteejb.findByPrice`: Find quotes by price
- `quoteejb.findByChange`: Find quotes by price change
- `quoteejb.quoteForUpdate`: Lock quote for update

---

### 4. HoldingDataBean

**Purpose**: Represents a user's stock holding (portfolio position).

**Table Name**: `holdingejb`

#### Key Attributes

| Field | Type | Description |
|-------|------|-------------|
| holdingID | Integer | Primary key, auto-generated |
| quantity | double | Number of shares held |
| purchasePrice | BigDecimal | Price per share at purchase |
| purchaseDate | Date | Date of purchase |
| account | AccountDataBean | Many-to-One relationship with account |
| quote | QuoteDataBean | Many-to-One relationship with quote |

#### Key Features

```java
@Entity(name = "holdingejb")
@Table(name = "holdingejb")
public class HoldingDataBean implements Serializable {
    
    @TableGenerator(
        name="holdingIdGen",
        table="keygenejb",
        pkColumnName="KEYNAME",
        valueColumnName="KEYVAL",
        pkColumnValue="holding",
        allocationSize=1000
    )
    @Id
    @GeneratedValue(strategy=GenerationType.TABLE, generator="holdingIdGen")
    private Integer holdingID;
    
    @ManyToOne(fetch=FetchType.LAZY)
    @JoinColumn(name="ACCOUNT_ACCOUNTID")
    private AccountDataBean account;
    
    @ManyToOne(fetch=FetchType.EAGER)
    @JoinColumn(name="QUOTE_SYMBOL")
    private QuoteDataBean quote;
}
```

#### Named Queries

- `holdingejb.findByHoldingid`: Find holding by ID
- `holdingejb.findByPurchaseprice`: Find holdings by purchase price
- `holdingejb.findByQuantity`: Find holdings by quantity
- `holdingejb.findByPurchasedate`: Find holdings by purchase date
- `holdingejb.findByAccountAccountid`: Find holdings by account ID
- `holdingejb.findByQuoteSymbol`: Find holdings by stock symbol

---

### 5. OrderDataBean

**Purpose**: Represents a buy or sell order in the trading system.

**Table Name**: `orderejb`

#### Key Attributes

| Field | Type | Description |
|-------|------|-------------|
| orderID | Integer | Primary key, auto-generated |
| orderType | String | "buy" or "sell" |
| orderStatus | String | "open", "processing", "completed", "closed", "cancelled" |
| openDate | Date | When order was created |
| completionDate | Date | When order was completed |
| quantity | double | Number of shares |
| price | BigDecimal | Price per share |
| orderFee | BigDecimal | Transaction fee |
| account | AccountDataBean | Many-to-One relationship with account |
| quote | QuoteDataBean | Many-to-One relationship with quote |
| holding | HoldingDataBean | One-to-One relationship with holding (for sell orders) |

#### Key Features

```java
@Entity(name="orderejb")
@Table(name = "orderejb")
public class OrderDataBean implements Serializable {
    
    @TableGenerator(
        name="orderIdGen",
        table="keygenejb",
        pkColumnName="KEYNAME",
        valueColumnName="KEYVAL",
        pkColumnValue="order",
        allocationSize=1000
    )
    @Id
    @GeneratedValue(strategy=GenerationType.TABLE, generator="orderIdGen")
    private Integer orderID;
    
    @ManyToOne(fetch=FetchType.LAZY)
    @JoinColumn(name="ACCOUNT_ACCOUNTID")
    private AccountDataBean account;
    
    @ManyToOne(fetch=FetchType.EAGER)
    @JoinColumn(name="QUOTE_SYMBOL")
    private QuoteDataBean quote;
    
    @OneToOne(fetch=FetchType.LAZY)
    @JoinColumn(name = "HOLDING_HOLDINGID")
    private HoldingDataBean holding;
}
```

#### Business Methods

- `isBuy()`: Check if order is a buy order
- `isSell()`: Check if order is a sell order
- `isOpen()`: Check if order is open or processing
- `isCompleted()`: Check if order is completed
- `isCancelled()`: Check if order is cancelled
- `cancel()`: Cancel the order

#### Named Queries

- `orderejb.findByOrderid`: Find order by ID
- `orderejb.findByOrdertype`: Find orders by type
- `orderejb.findByOrderstatus`: Find orders by status
- `orderejb.findByAccountAccountid`: Find orders by account ID
- `orderejb.findByQuoteSymbol`: Find orders by stock symbol
- `orderejb.closedOrders`: Find closed orders for a user
- `orderejb.completeClosedOrders`: Update closed orders to completed

---

## Entity Relationships

### Relationship Diagram

```
AccountProfile (1) ←──→ (1) Account
                              │
                              ├──→ (Many) Order
                              │         │
                              │         └──→ (1) Quote
                              │         │
                              │         └──→ (1) Holding
                              │
                              └──→ (Many) Holding
                                        │
                                        └──→ (1) Quote
```

### Relationship Details

#### Account ↔ AccountProfile
- **Type**: One-to-One
- **Owner**: Account
- **Fetch**: LAZY
- **Join Column**: PROFILE_USERID

#### Account ↔ Order
- **Type**: One-to-Many
- **Owner**: Order
- **Fetch**: EAGER (for orders collection)
- **Mapped By**: account

#### Account ↔ Holding
- **Type**: One-to-Many
- **Owner**: Holding
- **Fetch**: LAZY
- **Mapped By**: account

#### Order ↔ Quote
- **Type**: Many-to-One
- **Owner**: Order
- **Fetch**: EAGER
- **Join Column**: QUOTE_SYMBOL

#### Order ↔ Holding
- **Type**: One-to-One
- **Owner**: Order
- **Fetch**: LAZY
- **Join Column**: HOLDING_HOLDINGID
- **Note**: Used for sell orders to reference the holding being sold

#### Holding ↔ Quote
- **Type**: Many-to-One
- **Owner**: Holding
- **Fetch**: EAGER
- **Join Column**: QUOTE_SYMBOL

## ID Generation Strategy

All entities use **TABLE** generation strategy with a shared key generator table:

```java
@TableGenerator(
    name="entityIdGen",
    table="keygenejb",           // Shared key table
    pkColumnName="KEYNAME",      // Column for entity name
    valueColumnName="KEYVAL",    // Column for current ID value
    pkColumnValue="entityname",  // Entity-specific key
    allocationSize=1000          // Pre-allocate 1000 IDs for performance
)
```

### Key Generator Table Schema

```sql
CREATE TABLE keygenejb (
    KEYNAME VARCHAR(250) NOT NULL PRIMARY KEY,
    KEYVAL INTEGER NOT NULL
);
```

This approach provides:
- **Database portability**: Works across all database vendors
- **Performance**: Pre-allocates IDs in batches of 1000
- **Concurrency**: Separate key ranges per entity type

## Validation

Entities use Bean Validation (JSR-303) annotations:

```java
@NotNull  // Field cannot be null
@Column(nullable = false)  // Database constraint
```

Key validated fields:
- All primary keys (@NotNull)
- Required business fields (accountID, quantity, volume, etc.)

## Fetch Strategies

### EAGER Fetching
Used for frequently accessed relationships:
- Order → Quote (always need quote info with order)
- Holding → Quote (always need quote info with holding)
- Account → Orders (for performance in certain queries)

### LAZY Fetching
Used for optional or large collections:
- Account → Profile (loaded on demand)
- Account → Holdings (can be large collection)
- Order → Account (not always needed)
- Order → Holding (only for sell orders)

## Named Queries

All entities define named queries for common access patterns:

```java
@NamedQueries({
    @NamedQuery(
        name = "entityejb.findByField",
        query = "SELECT e FROM entityejb e WHERE e.field = :field"
    )
})
```

Benefits:
- **Performance**: Queries are parsed once at deployment
- **Type Safety**: Compile-time checking
- **Maintainability**: Centralized query definitions
- **Optimization**: JPA provider can optimize

## Transaction Management

Entities participate in container-managed transactions:

1. **Persistence Context**: Extended or transaction-scoped
2. **Transaction Boundaries**: Defined by service layer
3. **Isolation Level**: Database default (typically READ_COMMITTED)
4. **Locking**: Optimistic locking available (commented out in code)

### Optimistic Locking (Optional)

```java
// Uncomment to enable optimistic locking
// @Version
// private Integer optLock;
```

## Best Practices Demonstrated

### 1. Serialization
All entities implement `Serializable` for:
- Remote EJB calls
- HTTP session storage
- Clustering support

### 2. Equals and HashCode
Proper implementation based on primary key:

```java
@Override
public boolean equals(Object object) {
    if (!(object instanceof EntityDataBean)) {
        return false;
    }
    EntityDataBean other = (EntityDataBean)object;
    return this.id != null && this.id.equals(other.id);
}

@Override
public int hashCode() {
    return (this.id != null ? this.id.hashCode() : 0);
}
```

### 3. ToString Methods
Useful for debugging and logging:
- `toString()`: Plain text representation
- `toHTML()`: HTML-formatted representation

### 4. Factory Methods
Static factory methods for testing:

```java
public static EntityDataBean getRandomInstance() {
    // Create entity with random test data
}
```

## Database Schema

The entities map to the following database schema:

```sql
-- Key generator table
CREATE TABLE keygenejb (
    KEYNAME VARCHAR(250) PRIMARY KEY,
    KEYVAL INTEGER
);

-- Account profile
CREATE TABLE accountprofileejb (
    USERID VARCHAR(250) PRIMARY KEY,
    PASSWORD VARCHAR(250),
    FULLNAME VARCHAR(250),
    ADDRESS VARCHAR(250),
    EMAIL VARCHAR(250),
    CREDITCARD VARCHAR(250)
);

-- Account
CREATE TABLE accountejb (
    ACCOUNTID INTEGER PRIMARY KEY,
    PROFILE_USERID VARCHAR(250),
    LOGINCOUNT INTEGER,
    LOGOUTCOUNT INTEGER,
    LASTLOGIN TIMESTAMP,
    CREATIONDATE TIMESTAMP,
    BALANCE DECIMAL(14,2),
    OPENBALANCE DECIMAL(14,2),
    FOREIGN KEY (PROFILE_USERID) REFERENCES accountprofileejb(USERID)
);

-- Quote
CREATE TABLE quoteejb (
    SYMBOL VARCHAR(250) PRIMARY KEY,
    COMPANYNAME VARCHAR(250),
    VOLUME DOUBLE,
    PRICE DECIMAL(14,2),
    OPEN1 DECIMAL(14,2),
    LOW DECIMAL(14,2),
    HIGH DECIMAL(14,2),
    CHANGE1 DOUBLE
);

-- Holding
CREATE TABLE holdingejb (
    HOLDINGID INTEGER PRIMARY KEY,
    ACCOUNT_ACCOUNTID INTEGER,
    QUOTE_SYMBOL VARCHAR(250),
    QUANTITY DOUBLE,
    PURCHASEPRICE DECIMAL(14,2),
    PURCHASEDATE TIMESTAMP,
    FOREIGN KEY (ACCOUNT_ACCOUNTID) REFERENCES accountejb(ACCOUNTID),
    FOREIGN KEY (QUOTE_SYMBOL) REFERENCES quoteejb(SYMBOL)
);

-- Order
CREATE TABLE orderejb (
    ORDERID INTEGER PRIMARY KEY,
    ACCOUNT_ACCOUNTID INTEGER,
    QUOTE_SYMBOL VARCHAR(250),
    HOLDING_HOLDINGID INTEGER,
    ORDERTYPE VARCHAR(250),
    ORDERSTATUS VARCHAR(250),
    OPENDATE TIMESTAMP,
    COMPLETIONDATE TIMESTAMP,
    QUANTITY DOUBLE,
    PRICE DECIMAL(14,2),
    ORDERFEE DECIMAL(14,2),
    FOREIGN KEY (ACCOUNT_ACCOUNTID) REFERENCES accountejb(ACCOUNTID),
    FOREIGN KEY (QUOTE_SYMBOL) REFERENCES quoteejb(SYMBOL),
    FOREIGN KEY (HOLDING_HOLDINGID) REFERENCES holdingejb(HOLDINGID)
);
```

## Dependencies

```xml
<dependencies>
    <!-- JPA 2.0 Specification -->
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jpa_2.0_spec</artifactId>
    </dependency>
    
    <!-- Bean Validation -->
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-validation_1.0_spec</artifactId>
    </dependency>
    
    <!-- Utils module -->
    <dependency>
        <groupId>org.apache.geronimo.daytrader.javaee6</groupId>
        <artifactId>utils</artifactId>
    </dependency>
    
    <!-- OpenJPA (provided by container) -->
    <dependency>
        <groupId>org.apache.openjpa</groupId>
        <artifactId>openjpa</artifactId>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Usage Examples

### Creating a New Account

```java
AccountProfileDataBean profile = new AccountProfileDataBean(
    "user123", "password", "John Doe",
    "123 Main St", "john@example.com", "1234-5678-9012-3456"
);

AccountDataBean account = new AccountDataBean(
    0, 0, new Date(), new Date(),
    new BigDecimal("10000.00"), new BigDecimal("10000.00"),
    "user123"
);
account.setProfile(profile);

entityManager.persist(profile);
entityManager.persist(account);
```

### Querying Holdings

```java
TypedQuery<HoldingDataBean> query = entityManager.createNamedQuery(
    "holdingejb.findByAccountAccountid",
    HoldingDataBean.class
);
query.setParameter("accountAccountid", accountId);
List<HoldingDataBean> holdings = query.getResultList();
```

### Creating an Order

```java
OrderDataBean order = new OrderDataBean(
    "buy", "open", new Date(), null,
    100.0, quote.getPrice(), new BigDecimal("15.95"),
    account, quote, null
);

entityManager.persist(order);
```

## Summary

The Entities module provides:

- **Complete Domain Model**: All business entities for trading system
- **JPA 2.0 Compliance**: Standard persistence annotations
- **Relationship Management**: Proper bidirectional relationships
- **Performance Optimization**: Strategic fetch strategies
- **Database Portability**: Works with multiple database vendors
- **Type Safety**: Strong typing with validation
- **Maintainability**: Clean, well-documented code

The entities form the foundation of the DayTrader application's data layer, providing a robust and efficient persistence mechanism for the trading system.