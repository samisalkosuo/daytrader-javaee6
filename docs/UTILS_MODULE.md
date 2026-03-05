# Utils Module Documentation

## Overview

The Utils module provides utility classes and configuration management for the DayTrader application. It contains helper classes for logging, configuration, statistics tracking, and common utility functions used throughout the application.

**Module Location**: `javaee6/modules/utils/`  
**Package**: `org.apache.geronimo.daytrader.javaee6.utils`  
**Dependencies**: Minimal - only Java EE specs and Apache Commons Logging

## Module Structure

```
utils/
└── src/main/java/org/apache/geronimo/daytrader/javaee6/utils/
    ├── Log.java              # Logging utility
    ├── TradeConfig.java      # Configuration management
    ├── KeyBlock.java         # Key generation utility
    ├── MDBStats.java         # Message-driven bean statistics
    └── TimerStat.java        # Performance timing utility
```

## Utility Classes

### 1. TradeConfig

**Purpose**: Central configuration management for the entire DayTrader application. Manages runtime parameters, workload mixes, and application settings.

#### Key Responsibilities

- **Runtime Mode Configuration**: EJB3, Direct (JDBC), Session modes
- **Workload Management**: Scenario mixes and operation percentages
- **Database Scaling**: User and quote limits
- **Random Data Generation**: Test data creation
- **Performance Tuning**: Various optimization parameters

#### Runtime Modes

```java
public static final int EJB3 = 0;      // Full EJB3 mode
public static final int DIRECT = 1;    // Direct JDBC mode
public static final int SESSION3 = 2;  // Session EJB3 to Direct
public static final int JDBC = 3;      // Web JDBC mode
public static final int JPA = 4;       // Web JPA mode
```

**Mode Descriptions:**

| Mode | Description | Use Case |
|------|-------------|----------|
| EJB3 | Full Java EE with EJB session beans | Standard enterprise deployment |
| DIRECT | Direct JDBC without EJB container | Performance testing, lightweight |
| SESSION3 | EJB session beans calling direct JDBC | Hybrid approach |
| JDBC | Web tier with direct JDBC | Web-only deployment |
| JPA | Web tier with JPA | Modern persistence approach |

#### Order Processing Modes

```java
public static final int SYNCH = 0;           // Synchronous processing
public static final int ASYNCH_2PHASE = 1;   // Asynchronous with 2-phase commit
```

#### Workload Mixes

```java
// Operation types
public final static int HOME_OP = 0;
public final static int QUOTE_OP = 1;
public final static int LOGIN_OP = 2;
public final static int LOGOUT_OP = 3;
public final static int REGISTER_OP = 4;
public final static int ACCOUNT_OP = 5;
public final static int PORTFOLIO_OP = 6;
public final static int BUY_OP = 7;
public final static int SELL_OP = 8;
public final static int UPDATEACCOUNT_OP = 9;

// Scenario mixes (percentages for each operation)
private static int scenarioMixes[][] = {
    //    h    q    l    o    r    a    p    b    s    u
    { 20, 40, 0, 4, 2, 10, 12, 4, 4, 4 }, // STANDARD
    { 20, 40, 0, 4, 2, 7, 7, 7, 7, 6 },   // High Volume
};
```

**Standard Mix Breakdown:**
- 20% Home page views
- 40% Quote lookups
- 4% Logout operations
- 2% New registrations
- 10% Account views
- 12% Portfolio views
- 4% Buy orders
- 4% Sell orders
- 4% Account updates

#### Database Scaling Parameters

```java
private static int MAX_USERS = 500;      // Maximum number of users
private static int MAX_QUOTES = 1000;    // Maximum number of stock quotes
private static int MAX_HOLDINGS = 10;    // Maximum holdings per user
```

#### Random Data Generation Methods

```java
// User data
public static String rndUserID()           // Random user ID
public static String rndNewUserID()        // New user ID with timestamp
public static String rndFullName()         // Random full name
public static String rndEmail(String uid)  // Random email address
public static String rndAddress()          // Random address
public static String rndCreditCard()       // Random credit card number
public static String rndBalance()          // Initial balance ($1,000,000)

// Trading data
public static String rndSymbol()           // Random stock symbol
public static String rndSymbols()          // Multiple random symbols
public static float rndPrice()             // Random stock price
public static float rndQuantity()          // Random share quantity
public static BigDecimal getRandomPriceChangeFactor()  // Price change factor

// General utilities
public static int rndInt(int i)            // Random integer 0 to i-1
public static float rndFloat(int i)        // Random float 0 to i
public static BigDecimal rndBigDecimal(float f)  // Random BigDecimal
public static boolean rndBoolean()         // Random boolean
```

#### Stock Price Management

```java
// Penny stock recovery (when price drops to $0.01)
public static BigDecimal PENNY_STOCK_PRICE = new BigDecimal(0.01);
public static BigDecimal PENNY_STOCK_RECOVERY_MIRACLE_MULTIPLIER = new BigDecimal(600.0);

// Maximum stock price (prevents overflow)
public static BigDecimal MAXIMUM_STOCK_PRICE = new BigDecimal(400);
public static BigDecimal MAXIMUM_STOCK_SPLIT_MULTIPLIER = new BigDecimal(0.5);
```

**Price Change Logic:**
- Prices vary by ±20% randomly
- If price drops to $0.01, it's multiplied by 600 to recover
- If price exceeds $400, it can be split (multiplied by 0.5)

#### Configuration Methods

```java
// Get/Set runtime mode
public static int getRunTimeMode()
public static void setRunTimeMode(int value)

// Get/Set order processing mode
public static int getOrderProcessingMode()
public static void setOrderProcessingMode(int value)

// Get/Set database limits
public static int getMAX_USERS()
public static void setMAX_USERS(int value)
public static int getMAX_QUOTES()
public static void setMAX_QUOTES(int value)

// Trace and debugging
public static boolean getTrace()
public static void setTrace(boolean value)
public static boolean getActionTrace()
public static void setActionTrace(boolean value)

// Performance tuning
public static boolean getUpdateQuotePrices()
public static void setUpdateQuotePrices(boolean value)
public static int getMarketSummaryInterval()
public static void setMarketSummaryInterval(int seconds)
```

#### Servlet Configuration

```java
public static void setConfigParam(String parm, String value)
```

Allows servlets to set configuration parameters from initialization parameters:
- `runTimeMode`: Set runtime mode
- `orderProcessingMode`: Set order processing mode
- `workloadMix`: Set workload scenario
- `maxUsers`: Set maximum users
- `maxQuotes`: Set maximum quotes
- `primIterations`: Set prime number iterations for CPU load
- `WebInterface`: Set web interface type (JSP, JSP-Images)
- `CachingType`: Set caching strategy

#### User Selection Strategy

TradeConfig implements a "card deck" approach for selecting users:

```java
private static ArrayList deck = null;  // Shuffled deck of user IDs
private static int card = 0;           // Current card position

private static synchronized String getNextUserIDFromDeck() {
    int numUsers = getMAX_USERS();
    if (deck == null) {
        deck = new ArrayList(numUsers);
        for (int i = 0; i < numUsers; i++)
            deck.add(i, new Integer(i));
        java.util.Collections.shuffle(deck, r0);
    }
    if (card >= numUsers)
        card = 0;
    return "uid:" + deck.get(card++);
}
```

**Benefits:**
- Even distribution of load across users
- Prevents hot spots
- Realistic user access patterns

---

### 2. Log

**Purpose**: Centralized logging utility with support for different log levels and trace modes.

#### Key Features

```java
public class Log {
    // Logging methods
    public static void log(String message)
    public static void error(String message)
    public static void error(String message, Throwable e)
    public static void trace(String message)
    public static void debug(String message)
    public static void stat(String message)
    
    // Trace control
    public static boolean doTrace()
    public static boolean doActionTrace()
    public static void setTrace(boolean value)
    public static void setActionTrace(boolean value)
    
    // Utility methods
    public static void printObject(Object o)
    public static void printCollection(Collection c)
}
```

#### Log Levels

1. **ERROR**: Error conditions with stack traces
2. **LOG**: General informational messages
3. **TRACE**: Detailed execution traces
4. **DEBUG**: Debug-level information
5. **STAT**: Performance statistics

#### Usage Examples

```java
// Simple logging
Log.log("Processing order: " + orderID);

// Error logging with exception
try {
    // ... operation
} catch (Exception e) {
    Log.error("Failed to process order", e);
}

// Trace logging (only if trace enabled)
if (Log.doTrace()) {
    Log.trace("Entering method", param1, param2);
}

// Collection printing
Log.printCollection("User holdings:", holdings);
```

#### Trace Modes

- **General Trace**: All trace statements
- **Action Trace**: Only business action traces
- **Conditional**: Check `doTrace()` or `doActionTrace()` before logging

#### Integration with TradeConfig

```java
public static boolean getTrace() {
    return TradeConfig.getTrace();
}

public static boolean getActionTrace() {
    return TradeConfig.getActionTrace();
}
```

---

### 3. KeyBlock

**Purpose**: Manages blocks of unique keys for entity ID generation, providing efficient key allocation.

#### Key Features

```java
public class KeyBlock {
    private int blockSize;
    private int nextKey;
    private int upperBound;
    
    public KeyBlock(int blockSize)
    public synchronized int getNextKey()
    public synchronized void allocateNewBlock(int newUpperBound)
}
```

#### Usage Pattern

```java
// Create key block with size 1000
KeyBlock accountKeys = new KeyBlock(1000);

// Get next key
int nextAccountID = accountKeys.getNextKey();

// When block exhausted, allocate new block
accountKeys.allocateNewBlock(newUpperBound);
```

#### Benefits

- **Performance**: Reduces database round-trips for ID generation
- **Concurrency**: Thread-safe key allocation
- **Efficiency**: Pre-allocates keys in blocks

---

### 4. MDBStats

**Purpose**: Tracks statistics for Message-Driven Bean (MDB) operations, particularly for asynchronous order processing.

#### Key Features

```java
public class MDBStats implements Serializable {
    private int statCount = 0;
    private long totalTime = 0;
    private long minTime = Long.MAX_VALUE;
    private long maxTime = 0;
    
    public synchronized void addStat(long time)
    public synchronized void reset()
    public int getCount()
    public long getTotalTime()
    public long getMinTime()
    public long getMaxTime()
    public long getAvgTime()
}
```

#### Tracked Metrics

- **Count**: Number of messages processed
- **Total Time**: Cumulative processing time
- **Min Time**: Fastest message processing time
- **Max Time**: Slowest message processing time
- **Avg Time**: Average processing time

#### Usage Example

```java
MDBStats orderStats = new MDBStats();

// Record processing time
long startTime = System.currentTimeMillis();
// ... process message
long endTime = System.currentTimeMillis();
orderStats.addStat(endTime - startTime);

// Get statistics
System.out.println("Processed: " + orderStats.getCount());
System.out.println("Avg time: " + orderStats.getAvgTime() + "ms");
```

---

### 5. TimerStat

**Purpose**: High-precision timing utility for performance measurement and benchmarking.

#### Key Features

```java
public class TimerStat {
    private long startTime;
    private long endTime;
    private long elapsedTime;
    
    public void start()
    public void stop()
    public long getElapsedTime()
    public void reset()
}
```

#### Usage Example

```java
TimerStat timer = new TimerStat();

timer.start();
// ... operation to measure
timer.stop();

System.out.println("Operation took: " + timer.getElapsedTime() + "ms");
```

---

## Configuration Files

### persistence.xml (if present)

The utils module may reference persistence configuration, though the actual persistence.xml is typically in the entities module.

## Dependencies

```xml
<dependencies>
    <!-- Java EE Specifications -->
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jta_1.1_spec</artifactId>
        <scope>provided</scope>
    </dependency>
    
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jms_1.1_spec</artifactId>
        <scope>provided</scope>
    </dependency>
    
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jpa_2.0_spec</artifactId>
        <scope>provided</scope>
    </dependency>
    
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-annotation_1.1_spec</artifactId>
        <scope>provided</scope>
    </dependency>
    
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-ejb_3.1_spec</artifactId>
        <scope>provided</scope>
    </dependency>
    
    <!-- Apache Commons Logging -->
    <dependency>
        <groupId>commons-logging</groupId>
        <artifactId>commons-logging</artifactId>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Common Usage Patterns

### 1. Initializing Configuration

```java
// Set runtime mode
TradeConfig.setRunTimeMode(TradeConfig.EJB3);

// Set database limits
TradeConfig.setMAX_USERS(1000);
TradeConfig.setMAX_QUOTES(2000);

// Enable tracing
TradeConfig.setTrace(true);
TradeConfig.setActionTrace(true);
```

### 2. Generating Test Data

```java
// Create random user
String userID = TradeConfig.rndNewUserID();
String fullName = TradeConfig.rndFullName();
String email = TradeConfig.rndEmail(userID);
String address = TradeConfig.rndAddress();
String creditCard = TradeConfig.rndCreditCard();
BigDecimal balance = new BigDecimal(TradeConfig.rndBalance());

// Create random order
String symbol = TradeConfig.rndSymbol();
float quantity = TradeConfig.rndQuantity();
BigDecimal price = TradeConfig.rndBigDecimal(100.0f);
```

### 3. Scenario-Based Testing

```java
// Get next action based on workload mix
char action = TradeConfig.getScenarioAction(false);

switch (action) {
    case 'h': // Home
        // Display home page
        break;
    case 'q': // Quote
        // Get stock quote
        break;
    case 'b': // Buy
        // Execute buy order
        break;
    case 's': // Sell
        // Execute sell order
        break;
    // ... other actions
}
```

### 4. Performance Monitoring

```java
// Track MDB statistics
MDBStats stats = new MDBStats();

// Process messages
for (Message msg : messages) {
    TimerStat timer = new TimerStat();
    timer.start();
    
    // Process message
    processMessage(msg);
    
    timer.stop();
    stats.addStat(timer.getElapsedTime());
}

// Report statistics
Log.log("Messages processed: " + stats.getCount());
Log.log("Average time: " + stats.getAvgTime() + "ms");
Log.log("Min time: " + stats.getMinTime() + "ms");
Log.log("Max time: " + stats.getMaxTime() + "ms");
```

### 5. Conditional Logging

```java
// Only log if trace is enabled
if (Log.doTrace()) {
    Log.trace("Processing order", orderID, symbol, quantity);
}

// Action-specific tracing
if (Log.doActionTrace()) {
    Log.trace("Executing buy order", userID, symbol);
}
```

## Configuration Best Practices

### 1. Runtime Mode Selection

- **Development**: Use DIRECT mode for faster iteration
- **Testing**: Use EJB3 mode for full Java EE testing
- **Performance**: Compare modes to identify bottlenecks
- **Production**: Use EJB3 for enterprise features

### 2. Database Scaling

- **Small Tests**: 100 users, 200 quotes
- **Medium Tests**: 500 users, 1000 quotes (default)
- **Large Tests**: 5000+ users, 10000+ quotes
- **Stress Tests**: 50000+ users, 100000+ quotes

### 3. Workload Tuning

- **Standard Mix**: Balanced operations (default)
- **High Volume**: More buy/sell operations
- **Custom Mix**: Modify `scenarioMixes` array for specific scenarios

### 4. Trace Management

- **Development**: Enable full trace
- **Testing**: Enable action trace only
- **Performance**: Disable all tracing
- **Production**: Disable tracing, enable error logging

## Thread Safety

### Thread-Safe Components

- `TradeConfig.getNextUserIDFromDeck()`: Synchronized
- `TradeConfig.incrementScenarioCount()`: Synchronized
- `TradeConfig.incrementSellDeficit()`: Synchronized
- `KeyBlock.getNextKey()`: Synchronized
- `MDBStats.addStat()`: Synchronized

### Shared State

Most TradeConfig fields are static and shared across all threads. Modifications should be done during initialization, not during runtime operations.

## Performance Considerations

### 1. Random Number Generation

- Uses `java.util.Random` with system time seed
- Single shared instance for consistency
- Thread-safe but may cause contention under high load

### 2. User Selection

- Card deck approach provides O(1) selection
- Shuffled once, then cycled through
- Resets automatically when exhausted

### 3. Configuration Access

- Static fields provide fast access
- No synchronization needed for reads
- Modifications should be infrequent

## Testing Support

### Random Data Generation

The utils module provides extensive support for generating test data:

```java
// Generate complete user profile
String userID = TradeConfig.rndNewUserID();
AccountProfileDataBean profile = new AccountProfileDataBean(
    userID,
    "password",
    TradeConfig.rndFullName(),
    TradeConfig.rndAddress(),
    TradeConfig.rndEmail(userID),
    TradeConfig.rndCreditCard()
);

// Generate random quote
QuoteDataBean quote = new QuoteDataBean(
    TradeConfig.rndSymbol(),
    "Company " + TradeConfig.rndInt(1000),
    TradeConfig.rndFloat(1000000),
    TradeConfig.rndBigDecimal(100.0f),
    TradeConfig.rndBigDecimal(100.0f),
    TradeConfig.rndBigDecimal(100.0f),
    TradeConfig.rndBigDecimal(100.0f),
    TradeConfig.rndFloat(10.0f)
);
```

## Summary

The Utils module provides essential infrastructure for DayTrader:

- **Configuration Management**: Centralized control of runtime parameters
- **Logging**: Flexible, level-based logging with trace support
- **Test Data Generation**: Comprehensive random data creation
- **Performance Monitoring**: Statistics tracking and timing utilities
- **Workload Management**: Scenario-based operation mixes
- **Thread Safety**: Synchronized access to shared resources

These utilities are used throughout the application to:
- Configure runtime behavior
- Generate test data
- Monitor performance
- Log operations
- Manage workload scenarios

The module is designed to be lightweight, with minimal dependencies, making it suitable for use across all layers of the application.