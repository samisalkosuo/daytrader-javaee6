# Web Module Documentation

## Overview

The Web module is the largest and most complex module in DayTrader, containing the presentation layer, business logic, and service implementations. It provides the web interface, EJB session beans, servlets, JSP pages, and the core trading services.

**Module Location**: `javaee6/modules/web/`  
**Package Base**: `org.apache.geronimo.daytrader.javaee6`  
**Packaging**: WAR (Web Application Archive)

## Module Structure

```
web/
├── src/main/java/
│   └── org/apache/geronimo/daytrader/javaee6/
│       ├── core/
│       │   ├── api/
│       │   │   └── TradeServices.java          # Service interface
│       │   ├── beans/
│       │   │   ├── MarketSummaryDataBean.java  # Market data
│       │   │   └── RunStatsDataBean.java       # Statistics
│       │   └── direct/
│       │       └── TradeDirect.java            # JDBC implementation
│       └── web/
│           ├── ejb3/
│           │   ├── TradeSLSBBean.java          # Stateless session bean
│           │   └── TradeMDB.java               # Message-driven bean
│           ├── prims/
│           │   └── PingServlet.java            # Diagnostic servlet
│           └── TradeAction.java                # Main action servlet
├── src/main/webapp/
│   ├── WEB-INF/
│   │   ├── web.xml                             # Deployment descriptor
│   │   ├── faces-config.xml                    # JSF configuration
│   │   └── ejb-jar.xml                         # EJB configuration
│   ├── *.jsp                                   # JSP pages
│   ├── images/                                 # Static images
│   └── docs/                                   # Documentation
└── src/main/resources/
    └── dbscripts/                              # Database scripts
```

## Core Components

### 1. TradeServices Interface

**Location**: `core/api/TradeServices.java`

**Purpose**: Defines the business service contract for all trading operations. This interface is implemented by multiple service providers (EJB, JDBC, etc.).

#### Key Methods

```java
public interface TradeServices extends Remote {
    
    // Market operations
    MarketSummaryDataBean getMarketSummary() throws Exception;
    
    // Trading operations
    OrderDataBean buy(String userID, String symbol, double quantity, 
                      int orderProcessingMode) throws Exception;
    OrderDataBean sell(String userID, Integer holdingID, 
                       int orderProcessingMode) throws Exception;
    
    // Order management
    void queueOrder(Integer orderID, boolean twoPhase) throws Exception;
    OrderDataBean completeOrder(Integer orderID, boolean twoPhase) throws Exception;
    void cancelOrder(Integer orderID, boolean twoPhase) throws Exception;
    void orderCompleted(String userID, Integer orderID) throws Exception;
    
    // Order queries
    Collection getOrders(String userID) throws Exception;
    Collection getClosedOrders(String userID) throws Exception;
    
    // Quote operations
    QuoteDataBean createQuote(String symbol, String companyName, 
                              BigDecimal price) throws Exception;
    QuoteDataBean getQuote(String symbol) throws Exception;
    Collection getAllQuotes() throws Exception;
    QuoteDataBean updateQuotePriceVolume(String symbol, BigDecimal newPrice, 
                                         double sharesTraded) throws Exception;
    
    // Portfolio operations
    Collection getHoldings(String userID) throws Exception;
    HoldingDataBean getHolding(Integer holdingID) throws Exception;
    
    // Account operations
    AccountDataBean getAccountData(String userID) throws Exception;
    AccountProfileDataBean getAccountProfileData(String userID) throws Exception;
    AccountProfileDataBean updateAccountProfile(AccountProfileDataBean profileData) 
                                               throws Exception;
    
    // Authentication
    AccountDataBean login(String userID, String password) throws Exception;
    AccountDataBean login(String userID) throws Exception;  // SSO
    void logout(String userID) throws Exception;
    
    // Registration
    AccountDataBean register(String userID, String password, String fullname,
                            String address, String email, String creditcard,
                            BigDecimal openBalance) throws Exception;
    
    // Administration
    RunStatsDataBean resetTrade(boolean deleteAll) throws Exception;
}
```

#### Service Implementations

1. **TradeSLSBBean** (EJB3 mode): Full EJB implementation with container services
2. **TradeDirect** (Direct mode): Direct JDBC implementation for performance
3. **TradeAction** (Web mode): Servlet-based implementation

---

### 2. TradeSLSBBean (Stateless Session Bean)

**Location**: `web/ejb3/TradeSLSBBean.java`

**Purpose**: EJB 3.1 stateless session bean providing the full Java EE implementation of TradeServices.

#### Key Features

```java
@Stateless
@TransactionManagement(TransactionManagementType.CONTAINER)
@TransactionAttribute(TransactionAttributeType.REQUIRED)
public class TradeSLSBBean implements TradeServices {
    
    @PersistenceContext(unitName = "daytrader")
    private EntityManager entityManager;
    
    @Resource
    private SessionContext context;
    
    @Resource(name = "jms/QueueConnectionFactory")
    private ConnectionFactory queueConnectionFactory;
    
    @Resource(name = "jms/TradeBrokerQueue")
    private Queue tradeBrokerQueue;
    
    // Business methods implementation
}
```

#### Transaction Management

- **Container-Managed Transactions**: All methods run in transactions
- **Transaction Attribute**: REQUIRED (joins existing or creates new)
- **Rollback**: Automatic on unchecked exceptions
- **Two-Phase Commit**: Supported for distributed transactions

#### JPA Integration

```java
// Entity operations
AccountDataBean account = entityManager.find(AccountDataBean.class, accountID);
entityManager.persist(order);
entityManager.merge(quote);
entityManager.remove(holding);

// Named queries
TypedQuery<OrderDataBean> query = entityManager.createNamedQuery(
    "orderejb.findByAccountAccountid", OrderDataBean.class);
query.setParameter("accountAccountid", accountID);
List<OrderDataBean> orders = query.getResultList();
```

#### JMS Integration

```java
// Send order to broker queue for async processing
Connection conn = queueConnectionFactory.createConnection();
Session session = conn.createSession(false, Session.AUTO_ACKNOWLEDGE);
MessageProducer producer = session.createProducer(tradeBrokerQueue);

ObjectMessage message = session.createObjectMessage();
message.setObject(orderID);
message.setIntProperty("orderID", orderID);
message.setBooleanProperty("twoPhase", twoPhase);

producer.send(message);
```

---

### 3. TradeMDB (Message-Driven Bean)

**Location**: `web/ejb3/TradeMDB.java`

**Purpose**: Asynchronous order processing through JMS message-driven bean.

#### Configuration

```java
@MessageDriven(
    activationConfig = {
        @ActivationConfigProperty(
            propertyName = "destinationType",
            propertyValue = "javax.jms.Queue"
        ),
        @ActivationConfigProperty(
            propertyName = "destination",
            propertyValue = "jms/TradeBrokerQueue"
        )
    }
)
@TransactionManagement(TransactionManagementType.CONTAINER)
@TransactionAttribute(TransactionAttributeType.REQUIRED)
public class TradeMDB implements MessageListener {
    
    @PersistenceContext(unitName = "daytrader")
    private EntityManager entityManager;
    
    @Override
    public void onMessage(Message message) {
        // Process order asynchronously
    }
}
```

#### Message Processing Flow

```
1. Order submitted → Message sent to queue
2. TradeMDB receives message
3. Extract orderID from message
4. Complete order (buy/sell execution)
5. Update account balance
6. Create/remove holdings
7. Update order status
8. Commit transaction
```

#### Benefits

- **Asynchronous Processing**: Non-blocking order submission
- **Scalability**: Multiple MDB instances can process concurrently
- **Reliability**: JMS ensures message delivery
- **Transaction Support**: Full ACID properties

---

### 4. TradeDirect (JDBC Implementation)

**Location**: `core/direct/TradeDirect.java`

**Purpose**: Direct JDBC implementation bypassing EJB container for performance testing.

#### Key Features

```java
public class TradeDirect implements TradeServices {
    
    private DataSource dataSource;
    
    public TradeDirect() {
        try {
            InitialContext ctx = new InitialContext();
            dataSource = (DataSource) ctx.lookup(TradeConfig.DS_NAME);
        } catch (Exception e) {
            Log.error("TradeDirect initialization failed", e);
        }
    }
    
    // Direct JDBC implementation of all methods
}
```

#### JDBC Pattern

```java
public QuoteDataBean getQuote(String symbol) throws Exception {
    Connection conn = null;
    PreparedStatement stmt = null;
    ResultSet rs = null;
    
    try {
        conn = dataSource.getConnection();
        stmt = conn.prepareStatement(
            "SELECT * FROM quoteejb WHERE symbol = ?");
        stmt.setString(1, symbol);
        rs = stmt.executeQuery();
        
        if (rs.next()) {
            return new QuoteDataBean(
                rs.getString("symbol"),
                rs.getString("companyName"),
                rs.getDouble("volume"),
                rs.getBigDecimal("price"),
                // ... other fields
            );
        }
        return null;
    } finally {
        if (rs != null) rs.close();
        if (stmt != null) stmt.close();
        if (conn != null) conn.close();
    }
}
```

#### Transaction Management

```java
// Manual transaction control
Connection conn = dataSource.getConnection();
conn.setAutoCommit(false);

try {
    // Execute multiple SQL statements
    // ...
    conn.commit();
} catch (Exception e) {
    conn.rollback();
    throw e;
} finally {
    conn.close();
}
```

---

### 5. TradeAction (Servlet Controller)

**Location**: `web/TradeAction.java`

**Purpose**: Main servlet controller handling HTTP requests and coordinating business operations.

#### Servlet Configuration

```java
@WebServlet(
    name = "TradeAppServlet",
    urlPatterns = {"/app"},
    loadOnStartup = 1
)
public class TradeAction extends HttpServlet {
    
    private TradeServices tradeServices;
    
    @Override
    public void init() throws ServletException {
        // Initialize based on runtime mode
        int mode = TradeConfig.getRunTimeMode();
        
        switch (mode) {
            case TradeConfig.EJB3:
                // Lookup EJB
                tradeServices = lookupEJB();
                break;
            case TradeConfig.DIRECT:
                // Use direct JDBC
                tradeServices = new TradeDirect();
                break;
            // ... other modes
        }
    }
}
```

#### Request Handling

```java
@Override
protected void doPost(HttpServletRequest request, 
                     HttpServletResponse response)
        throws ServletException, IOException {
    
    String action = request.getParameter("action");
    HttpSession session = request.getSession();
    
    try {
        if ("login".equals(action)) {
            doLogin(request, response);
        } else if ("buy".equals(action)) {
            doBuy(request, response);
        } else if ("sell".equals(action)) {
            doSell(request, response);
        }
        // ... other actions
    } catch (Exception e) {
        Log.error("Action failed: " + action, e);
        request.setAttribute("error", e.getMessage());
        forward(request, response, "/error.jsp");
    }
}
```

#### Action Methods

```java
private void doBuy(HttpServletRequest request, 
                   HttpServletResponse response) 
        throws Exception {
    
    String userID = (String) request.getSession().getAttribute("userID");
    String symbol = request.getParameter("symbol");
    double quantity = Double.parseDouble(request.getParameter("quantity"));
    
    OrderDataBean order = tradeServices.buy(
        userID, symbol, quantity, 
        TradeConfig.orderProcessingMode
    );
    
    request.setAttribute("order", order);
    forward(request, response, TradeConfig.getPage(TradeConfig.ORDER_PAGE));
}
```

---

### 6. Data Beans

#### MarketSummaryDataBean

**Purpose**: Aggregates market statistics and top performers.

```java
public class MarketSummaryDataBean implements Serializable {
    private BigDecimal TSIA;           // Trade Stock Index Average
    private BigDecimal openTSIA;       // Opening TSIA
    private double volume;             // Total trading volume
    private Collection<QuoteDataBean> topGainers;
    private Collection<QuoteDataBean> topLosers;
    private Date summaryDate;
    
    // Getters and setters
}
```

**Calculation**:
- TSIA: Average price of top 100 stocks
- Volume: Sum of all trading volumes
- Top Gainers: Stocks with highest price increase
- Top Losers: Stocks with highest price decrease

#### RunStatsDataBean

**Purpose**: Tracks runtime statistics for benchmark analysis.

```java
public class RunStatsDataBean implements Serializable {
    private int tradeUserCount;        // Total trade users
    private int tradeStockCount;       // Total stocks
    private int newUserCount;          // New users in run
    private int sumLoginCount;         // Total logins
    private int sumLogoutCount;        // Total logouts
    private int holdingCount;          // Total holdings
    private int orderCount;            // Total orders
    private int buyOrderCount;         // Buy orders
    private int sellOrderCount;        // Sell orders
    private int cancelledOrderCount;   // Cancelled orders
    private int openOrderCount;        // Open orders
    private int deletedOrderCount;     // Deleted orders
    
    // Getters and setters
}
```

---

### 7. PingServlet (Diagnostics)

**Location**: `web/prims/PingServlet.java`

**Purpose**: Diagnostic servlet for testing various Java EE components and configurations.

#### Ping Operations

```java
@WebServlet(name = "PingServlet", urlPatterns = {"/ping"})
public class PingServlet extends HttpServlet {
    
    // Test operations
    private void pingServlet()           // Basic servlet test
    private void pingJSP()               // JSP compilation test
    private void pingJDBC()              // Database connectivity
    private void pingJPA()               // JPA entity operations
    private void pingEJB()               // EJB invocation
    private void pingJMS()               // JMS messaging
    private void pingSession()           // HTTP session
    private void pingServlet2Session()   // Servlet to session
    private void pingServlet2JDBC()      // Servlet to JDBC
    private void pingServlet2EJB()       // Servlet to EJB
}
```

**Usage**: `http://localhost:8080/daytrader/ping?action=pingJDBC`

---

## Web Pages (JSP)

### Main Pages

1. **welcome.jsp**: Landing page
2. **register.jsp**: User registration form
3. **tradehome.jsp**: Main trading dashboard
4. **portfolio.jsp**: User portfolio view
5. **quote.jsp**: Stock quote display
6. **account.jsp**: Account information
7. **order.jsp**: Order confirmation
8. **config.jsp**: Configuration management
9. **runStats.jsp**: Runtime statistics

### JSP Structure

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt" %>

<html>
<head>
    <title>DayTrader - ${pageTitle}</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <%@ include file="header.jsp" %>
    
    <!-- Page content -->
    <c:if test="${not empty error}">
        <div class="error">${error}</div>
    </c:if>
    
    <!-- Main content -->
    
    <%@ include file="footer.jsp" %>
</body>
</html>
```

---

## Configuration Files

### web.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://java.sun.com/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee 
                             http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
         version="3.0">
    
    <display-name>DayTrader</display-name>
    
    <!-- Servlets -->
    <servlet>
        <servlet-name>TradeAppServlet</servlet-name>
        <servlet-class>org.apache.geronimo.daytrader.javaee6.web.TradeAction</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    
    <!-- Resource references -->
    <resource-ref>
        <res-ref-name>jdbc/TradeDataSource</res-ref-name>
        <res-type>javax.sql.DataSource</res-type>
        <res-auth>Container</res-auth>
    </resource-ref>
    
    <resource-ref>
        <res-ref-name>jms/QueueConnectionFactory</res-ref-name>
        <res-type>javax.jms.QueueConnectionFactory</res-type>
        <res-auth>Container</res-auth>
    </resource-ref>
    
    <!-- Security -->
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>Protected Area</web-resource-name>
            <url-pattern>/app/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>trader</role-name>
        </auth-constraint>
    </security-constraint>
    
    <login-config>
        <auth-method>FORM</auth-method>
        <form-login-config>
            <form-login-page>/login.jsp</form-login-page>
            <form-error-page>/loginError.jsp</form-error-page>
        </form-login-config>
    </login-config>
</web-app>
```

### persistence.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             version="2.0">
    
    <persistence-unit name="daytrader" transaction-type="JTA">
        <provider>org.apache.openjpa.persistence.PersistenceProviderImpl</provider>
        <jta-data-source>jdbc/TradeDataSource</jta-data-source>
        
        <class>org.apache.geronimo.daytrader.javaee6.entities.AccountDataBean</class>
        <class>org.apache.geronimo.daytrader.javaee6.entities.AccountProfileDataBean</class>
        <class>org.apache.geronimo.daytrader.javaee6.entities.QuoteDataBean</class>
        <class>org.apache.geronimo.daytrader.javaee6.entities.HoldingDataBean</class>
        <class>org.apache.geronimo.daytrader.javaee6.entities.OrderDataBean</class>
        
        <properties>
            <property name="openjpa.jdbc.SynchronizeMappings" value="buildSchema"/>
            <property name="openjpa.Log" value="DefaultLevel=WARN"/>
        </properties>
    </persistence-unit>
</persistence>
```

---

## Business Logic Patterns

### 1. Buy Order Flow

```
1. User submits buy request
2. TradeAction.doBuy() called
3. Validate user session
4. Call tradeServices.buy()
5. Create OrderDataBean
6. If SYNCH mode:
   - Complete order immediately
   - Debit account
   - Create holding
7. If ASYNCH mode:
   - Queue order to JMS
   - TradeMDB processes later
8. Return order confirmation
```

### 2. Sell Order Flow

```
1. User selects holding to sell
2. TradeAction.doSell() called
3. Validate holding ownership
4. Call tradeServices.sell()
5. Create OrderDataBean
6. If SYNCH mode:
   - Complete order immediately
   - Credit account
   - Remove holding
7. If ASYNCH mode:
   - Queue order to JMS
   - TradeMDB processes later
8. Return order confirmation
```

### 3. Quote Update Flow

```
1. Timer or manual trigger
2. Select quotes to update
3. Calculate price change (±20%)
4. Check for penny stock ($0.01)
5. If penny stock, multiply by 600
6. Check for maximum price ($400)
7. If over max, split (multiply by 0.5)
8. Update quote in database
9. Optionally publish change event
```

---

## Performance Optimization

### 1. Connection Pooling

```java
// DataSource provides pooled connections
@Resource(name = "jdbc/TradeDataSource")
private DataSource dataSource;

Connection conn = dataSource.getConnection();
// Use connection
conn.close();  // Returns to pool
```

### 2. Statement Caching

```java
// Use PreparedStatements for caching
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM quoteejb WHERE symbol = ?");
stmt.setString(1, symbol);
```

### 3. Batch Operations

```java
PreparedStatement stmt = conn.prepareStatement(
    "UPDATE quoteejb SET price = ? WHERE symbol = ?");

for (Quote quote : quotes) {
    stmt.setBigDecimal(1, quote.getPrice());
    stmt.setString(2, quote.getSymbol());
    stmt.addBatch();
}

stmt.executeBatch();
```

### 4. Lazy Loading

```java
// JPA lazy loading for collections
@OneToMany(mappedBy = "account", fetch = FetchType.LAZY)
private Collection<HoldingDataBean> holdings;

// Only loaded when accessed
account.getHoldings().size();
```

---

## Error Handling

### Exception Strategy

```java
try {
    // Business operation
    OrderDataBean order = tradeServices.buy(userID, symbol, quantity, mode);
    request.setAttribute("order", order);
    forward(request, response, "/order.jsp");
    
} catch (javax.ejb.EJBException e) {
    // EJB container exception
    Log.error("EJB exception in buy operation", e);
    rollbackTransaction();
    request.setAttribute("error", "System error. Please try again.");
    forward(request, response, "/error.jsp");
    
} catch (IllegalArgumentException e) {
    // Validation error
    Log.error("Invalid buy parameters", e);
    request.setAttribute("error", e.getMessage());
    forward(request, response, "/quote.jsp");
    
} catch (Exception e) {
    // General error
    Log.error("Unexpected error in buy operation", e);
    request.setAttribute("error", "An error occurred. Please contact support.");
    forward(request, response, "/error.jsp");
}
```

---

## Testing Support

### Scenario Servlet

```java
@WebServlet(name = "TradeScenarioServlet", urlPatterns = {"/scenario"})
public class TradeScenarioServlet extends HttpServlet {
    
    @Override
    protected void doGet(HttpServletRequest request, 
                        HttpServletResponse response) {
        // Get random user
        String userID = TradeConfig.getUserID();
        
        // Get scenario action based on workload mix
        char action = TradeConfig.getScenarioAction(false);
        
        // Execute action
        switch (action) {
            case 'h': doHome(); break;
            case 'q': doQuote(); break;
            case 'b': doBuy(); break;
            case 's': doSell(); break;
            // ... other actions
        }
    }
}
```

---

## Dependencies

```xml
<dependencies>
    <!-- Internal modules -->
    <dependency>
        <groupId>org.apache.geronimo.daytrader.javaee6</groupId>
        <artifactId>entities</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.geronimo.daytrader.javaee6</groupId>
        <artifactId>utils</artifactId>
    </dependency>
    
    <!-- Java EE APIs -->
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-servlet_3.0_spec</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-ejb_3.1_spec</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jpa_2.0_spec</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.geronimo.specs</groupId>
        <artifactId>geronimo-jms_1.1_spec</artifactId>
    </dependency>
    
    <!-- JSF -->
    <dependency>
        <groupId>org.apache.geronimo.bundles</groupId>
        <artifactId>myfaces-bundle</artifactId>
    </dependency>
    
    <!-- Utilities -->
    <dependency>
        <groupId>org.json</groupId>
        <artifactId>json</artifactId>
    </dependency>
</dependencies>
```

---

## Summary

The Web module is the heart of DayTrader, providing:

- **Multiple Service Implementations**: EJB, JDBC, and hybrid modes
- **Complete Trading Operations**: Buy, sell, quotes, portfolio management
- **Asynchronous Processing**: JMS-based order processing
- **Web Interface**: JSP-based user interface
- **Diagnostic Tools**: Comprehensive ping servlets
- **Performance Options**: Multiple runtime modes for testing
- **Transaction Management**: Full ACID support
- **Security**: Form-based authentication and authorization

The modular design allows for flexible deployment and performance testing across different Java EE configurations.