# DayTrader Architecture Documentation

## Table of Contents
- [Overview](#overview)
- [Architecture Layers](#architecture-layers)
- [Component Diagram](#component-diagram)
- [Data Model](#data-model)
- [Design Patterns](#design-patterns)
- [Technology Stack](#technology-stack)
- [Deployment Architecture](#deployment-architecture)

## Overview

DayTrader implements a classic multi-tier Java EE 6 architecture, demonstrating enterprise patterns and best practices for building scalable, transactional applications. The application simulates an online stock trading system with full support for user management, portfolio tracking, and order processing.

### Key Architectural Goals

1. **Performance Benchmarking**: Measure Java EE server capabilities under realistic workloads
2. **Technology Demonstration**: Showcase Java EE 6 specifications in action
3. **Scalability**: Support concurrent users and high transaction volumes
4. **Modularity**: Separate concerns across distinct layers and modules
5. **Database Portability**: Support multiple database vendors

## Architecture Layers

DayTrader follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   JSP Pages  │  │   Servlets   │  │  JSF Beans   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Business Logic Layer                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           TradeServices Interface                     │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Trade (EJB)  │  │ TradeDirect  │  │ TradeAction  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Data Access Layer (JPA)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Account    │  │    Order     │  │   Holding    │      │
│  │   Entity     │  │   Entity     │  │   Entity     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │    Quote     │  │   Profile    │                         │
│  │   Entity     │  │   Entity     │                         │
│  └──────────────┘  └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Persistence Layer                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Relational Database                      │   │
│  │  (Derby, MySQL, DB2, Oracle, PostgreSQL, etc.)       │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Layer Responsibilities

#### 1. Presentation Layer
- **Location**: `javaee6/modules/web/src/main/webapp/`
- **Components**: JSP pages, Servlets, JSF managed beans
- **Responsibilities**:
  - User interface rendering
  - HTTP request/response handling
  - Session management
  - Input validation and formatting
  - Navigation control

#### 2. Business Logic Layer
- **Location**: `javaee6/modules/web/src/main/java/.../core/`
- **Components**: EJB session beans, service interfaces, business objects
- **Responsibilities**:
  - Business rule enforcement
  - Transaction coordination
  - Service orchestration
  - Order processing logic
  - Market calculations

#### 3. Data Access Layer
- **Location**: `javaee6/modules/entities/`
- **Components**: JPA 2.0 entity beans
- **Responsibilities**:
  - Object-relational mapping
  - Entity lifecycle management
  - Relationship management
  - Query execution (JPQL)

#### 4. Persistence Layer
- **Components**: JDBC datasources, database schemas
- **Responsibilities**:
  - Data storage and retrieval
  - Transaction management (ACID)
  - Referential integrity
  - Query optimization

## Component Diagram

### Module Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    DayTrader EAR                             │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Web Module (WAR)                       │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │  Servlets & JSPs                             │  │     │
│  │  │  - TradeAppServlet                           │  │     │
│  │  │  - TradeScenarioServlet                      │  │     │
│  │  │  - PingServlet (diagnostics)                 │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │  Business Services                           │  │     │
│  │  │  - TradeAction                               │  │     │
│  │  │  - TradeDirect (JDBC)                        │  │     │
│  │  │  - Trade (EJB)                               │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │  EJB Session Beans                           │  │     │
│  │  │  - TradeSLSBBean                             │  │     │
│  │  │  - TradeMDB (Message-Driven Bean)            │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │           Entities Module (JAR)                     │     │
│  │  - AccountDataBean                                  │     │
│  │  - AccountProfileDataBean                           │     │
│  │  - OrderDataBean                                    │     │
│  │  - HoldingDataBean                                  │     │
│  │  - QuoteDataBean                                    │     │
│  └────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │            Utils Module (JAR)                       │     │
│  │  - Log (logging utility)                            │     │
│  │  - TradeConfig (configuration)                      │     │
│  │  - FinancialUtils                                   │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Service Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  TradeServices Interface                     │
│  (Common API for all service implementations)                │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Trade      │   │ TradeDirect  │   │ TradeAction  │
│   (EJB 3.1)  │   │   (JDBC)     │   │  (Servlet)   │
└──────────────┘   └──────────────┘   └──────────────┘
│                   │                   │
│ - Full EJB       │ - Direct JDBC     │ - Web tier
│ - Container      │ - No EJB          │ - Session
│   managed        │ - Manual TX       │   based
│ - Distributed    │ - Lightweight     │ - HTTP only
└──────────────┘   └──────────────┘   └──────────────┘
```

## Data Model

### Entity Relationship Diagram

```
┌─────────────────────┐
│  AccountProfile     │
│─────────────────────│
│ PK: userID          │
│     password        │
│     fullName        │
│     address         │
│     email           │
│     creditCard      │
└─────────────────────┘
          │ 1
          │
          │ 1
┌─────────────────────┐
│     Account         │
│─────────────────────│
│ PK: accountID       │
│ FK: profile_userID  │
│     loginCount      │
│     logoutCount     │
│     lastLogin       │
│     creationDate    │
│     balance         │
│     openBalance     │
└─────────────────────┘
          │ 1
          │
          ├──────────────────┐
          │ *                │ *
          ▼                  ▼
┌─────────────────────┐  ┌─────────────────────┐
│     Holding         │  │      Order          │
│─────────────────────│  │─────────────────────│
│ PK: holdingID       │  │ PK: orderID         │
│ FK: account_id      │  │ FK: account_id      │
│ FK: quote_symbol    │  │ FK: quote_symbol    │
│     purchasePrice   │  │ FK: holding_id      │
│     purchaseDate    │  │     orderType       │
│     quantity        │  │     orderStatus     │
└─────────────────────┘  │     openDate        │
          │              │     completionDate  │
          │ *            │     quantity        │
          │              │     price           │
          │              │     orderFee        │
          │              └─────────────────────┘
          │ *
          ▼
┌─────────────────────┐
│       Quote         │
│─────────────────────│
│ PK: symbol          │
│     companyName     │
│     volume          │
│     price           │
│     open            │
│     low             │
│     high            │
│     change          │
└─────────────────────┘
```

### Entity Descriptions

#### AccountProfileDataBean
- **Purpose**: User profile and authentication information
- **Key Fields**: userID (PK), password, fullName, email, address, creditCard
- **Relationships**: One-to-One with Account

#### AccountDataBean
- **Purpose**: User account and balance information
- **Key Fields**: accountID (PK), balance, openBalance, loginCount, logoutCount
- **Relationships**: 
  - One-to-One with AccountProfile
  - One-to-Many with Holding
  - One-to-Many with Order

#### QuoteDataBean
- **Purpose**: Stock quote information
- **Key Fields**: symbol (PK), companyName, price, volume, high, low, open, change
- **Relationships**: 
  - One-to-Many with Holding
  - One-to-Many with Order

#### HoldingDataBean
- **Purpose**: User's stock holdings (portfolio)
- **Key Fields**: holdingID (PK), quantity, purchasePrice, purchaseDate
- **Relationships**: 
  - Many-to-One with Account
  - Many-to-One with Quote

#### OrderDataBean
- **Purpose**: Buy/sell orders
- **Key Fields**: orderID (PK), orderType, orderStatus, quantity, price, orderFee
- **Relationships**: 
  - Many-to-One with Account
  - Many-to-One with Quote
  - One-to-One with Holding (for sell orders)

## Design Patterns

### 1. Service Layer Pattern
- **Implementation**: TradeServices interface with multiple implementations
- **Purpose**: Abstracts business logic from presentation layer
- **Benefits**: Flexibility to switch between EJB, JDBC, or other implementations

### 2. Data Access Object (DAO) Pattern
- **Implementation**: JPA entities with named queries
- **Purpose**: Encapsulates data access logic
- **Benefits**: Database independence, testability

### 3. Session Facade Pattern
- **Implementation**: TradeSLSBBean (Stateless Session Bean)
- **Purpose**: Provides coarse-grained interface to business logic
- **Benefits**: Reduces network overhead, manages transactions

### 4. Transfer Object Pattern
- **Implementation**: DataBean classes (AccountDataBean, OrderDataBean, etc.)
- **Purpose**: Transfers data between layers
- **Benefits**: Reduces remote calls, serializable

### 5. Message-Driven Bean Pattern
- **Implementation**: TradeMDB for asynchronous order processing
- **Purpose**: Decouples order submission from order completion
- **Benefits**: Scalability, reliability, asynchronous processing

### 6. Factory Pattern
- **Implementation**: Entity creation methods (getRandomInstance)
- **Purpose**: Centralized object creation
- **Benefits**: Consistency, testability

## Technology Stack

### Java EE 6 Specifications

```
┌─────────────────────────────────────────────────────────────┐
│                    Java EE 6 Platform                        │
├─────────────────────────────────────────────────────────────┤
│  EJB 3.1          │  Session Beans, MDB, Annotations        │
│  JPA 2.0          │  OpenJPA, Entity Relationships          │
│  Servlets 3.0     │  Async support, Annotations             │
│  JSP 2.2          │  Expression Language, Tag Libraries     │
│  JSF 2.0          │  MyFaces, Facelets                      │
│  JMS 1.1          │  Message Queues, Topics                 │
│  JTA 1.1          │  Container-managed Transactions         │
│  Bean Validation  │  JSR-303 Validation                     │
│  CDI 1.0          │  Dependency Injection                   │
└─────────────────────────────────────────────────────────────┘
```

### Implementation Stack

- **Application Server**: Apache Geronimo 3.0.0
- **Persistence Provider**: Apache OpenJPA 2.1.1
- **JSF Implementation**: Apache MyFaces 2.0.9
- **Web Container**: Tomcat 7 or Jetty 8
- **JMS Provider**: Apache ActiveMQ
- **Build Tool**: Apache Maven 3.x

## Deployment Architecture

### Standard Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                   Application Server                         │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Web Container                          │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │         DayTrader WAR                        │  │     │
│  │  │  - Servlets, JSPs, Static Resources          │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────┘     │
│  ┌────────────────────────────────────────────────────┐     │
│  │              EJB Container                          │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │         Session Beans & MDBs                 │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────┘     │
│  ┌────────────────────────────────────────────────────┐     │
│  │           JPA Persistence Context                   │     │
│  │  ┌──────────────────────────────────────────────┐  │     │
│  │  │         Entity Manager & Entities            │  │     │
│  │  └──────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    JMS Provider                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  Trade Broker Queue (Order Processing)             │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Database Server                           │
│  ┌────────────────────────────────────────────────────┐     │
│  │  DayTrader Schema (Tables, Indexes, Constraints)   │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Runtime Modes

DayTrader supports multiple runtime configurations:

1. **EJB Mode**: Full Java EE with EJB session beans
2. **Direct Mode**: JDBC-based, bypassing EJB container
3. **Web Mode**: Servlet-based with session state

### Transaction Flow

```
User Request
    │
    ▼
[Servlet/JSP]
    │
    ▼
[TradeAction/Service]
    │
    ├─→ [Begin Transaction]
    │
    ├─→ [Business Logic]
    │       │
    │       ├─→ [JPA Entity Operations]
    │       │       │
    │       │       └─→ [Database SQL]
    │       │
    │       └─→ [JMS Message Send] (optional)
    │
    ├─→ [Commit Transaction]
    │
    └─→ [Return Result]
    │
    ▼
Response to User
```

## Performance Considerations

### Optimization Strategies

1. **Connection Pooling**: JDBC connection pools for database access
2. **Statement Caching**: Prepared statement caching
3. **Lazy Loading**: JPA lazy fetch for relationships
4. **Eager Loading**: Strategic eager fetching for frequently accessed data
5. **Query Optimization**: Named queries with proper indexing
6. **Caching**: Second-level cache for read-heavy entities (Quote)
7. **Asynchronous Processing**: JMS for order processing
8. **Stateless Design**: Stateless session beans for scalability

### Monitoring Points

- Transaction response times
- Database query performance
- JMS queue depths
- Connection pool utilization
- Memory usage and GC patterns
- Thread pool statistics

## Security Architecture

### Authentication
- Form-based authentication
- SSO (Single Sign-On) support
- Password validation

### Authorization
- Role-based access control (RBAC)
- Container-managed security
- Declarative security constraints

### Data Protection
- Encrypted password storage (application-level)
- Secure session management
- SQL injection prevention (parameterized queries)

## Scalability & High Availability

### Horizontal Scaling
- Stateless session beans enable clustering
- Database connection pooling
- Load balancer support

### Vertical Scaling
- Thread pool tuning
- JVM heap optimization
- Connection pool sizing

### High Availability
- Database replication
- Application server clustering
- JMS message persistence

## Summary

DayTrader's architecture demonstrates enterprise Java best practices:

- **Layered Architecture**: Clear separation of concerns
- **Standard APIs**: Java EE 6 specifications throughout
- **Flexible Design**: Multiple implementation strategies
- **Performance Focus**: Optimized for benchmarking
- **Database Portability**: Support for multiple vendors
- **Scalability**: Designed for concurrent users and high throughput

The modular design allows for easy extension, testing, and performance analysis, making it an ideal benchmark application for Java EE platforms.