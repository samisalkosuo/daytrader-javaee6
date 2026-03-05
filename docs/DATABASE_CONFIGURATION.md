# Database Configuration and Plugins Documentation

## Overview

DayTrader supports multiple database vendors through a plugin-based architecture. Each database has its own datasource plugin and schema scripts, allowing flexible deployment across different database platforms.

**Supported Databases:**
- Apache Derby (default, embedded)
- IBM DB2
- MySQL
- Oracle
- PostgreSQL
- Microsoft SQL Server
- IBM Informix

## Plugin Architecture

### Plugin Structure

```
plugins/
├── daytrader-derby-datasource/      # Apache Derby
├── daytrader-db2-datasource/        # IBM DB2
├── daytrader-mysql-datasource/      # MySQL
├── daytrader-oracle-datasource/     # Oracle
├── daytrader-postgre-datasource/    # PostgreSQL
├── daytrader-sqlserver-datasource/  # SQL Server
├── daytrader-informix-datasource/   # Informix
├── daytrader-jetty/                 # Jetty web container
├── daytrader-tomcat/                # Tomcat web container
└── daytrader-jms/                   # JMS messaging
```

### Plugin Components

Each datasource plugin contains:

1. **POM Configuration**: Maven build configuration
2. **Geronimo Plan**: Datasource deployment descriptor
3. **TranQL Connector**: XA-capable JDBC resource adapter
4. **JDBC Driver**: Database-specific driver (some require manual installation)

---

## Database Plugins

### 1. Apache Derby (Default)

**Plugin**: `daytrader-derby-datasource`  
**Type**: Embedded database  
**Driver**: Included (Apache Derby Embedded)

#### Features

- **Zero Configuration**: Works out of the box
- **Embedded Mode**: Runs in same JVM as application
- **Development**: Ideal for development and testing
- **Portability**: Pure Java, cross-platform

#### Configuration

```xml
<dependency>
    <groupId>org.tranql</groupId>
    <artifactId>tranql-connector-derby-embed-xa</artifactId>
    <type>rar</type>
    <version>1.7</version>
</dependency>
```

#### Connection Properties

- **Database Name**: `DaytraderDatabase`
- **Create Database**: `true`
- **Connection URL**: `jdbc:derby:DaytraderDatabase;create=true`

#### Build Command

```bash
mvn clean install -P derby
```

---

### 2. MySQL

**Plugin**: `daytrader-mysql-datasource`  
**Type**: External database server  
**Driver**: MySQL Connector/J 5.1.10+ (manual installation required)

#### Driver Installation

```bash
# Download MySQL Connector/J from MySQL website
# Install to local Maven repository
mvn install:install-file \
    -Dfile=mysql-connector-java-5.1.10.jar \
    -DgroupId=mysql \
    -DartifactId=mysql-connector-java \
    -Dversion=5.1.10 \
    -Dpackaging=jar
```

#### Configuration

```xml
<dependency>
    <groupId>org.tranql</groupId>
    <artifactId>tranql-connector-mysql-xa</artifactId>
    <type>rar</type>
    <version>1.3</version>
</dependency>

<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.10</version>
</dependency>
```

#### Connection Properties

- **Server**: `localhost`
- **Port**: `3306`
- **Database**: `daytrader`
- **Connection URL**: `jdbc:mysql://localhost:3306/daytrader`

#### Build Command

```bash
mvn clean install -P mysql
```

---

### 3. IBM DB2

**Plugin**: `daytrader-db2-datasource`  
**Type**: External database server  
**Driver**: DB2 JDBC Driver (manual installation required)

#### Features

- **Enterprise Grade**: Production-ready
- **High Performance**: Optimized for large datasets
- **Advanced Features**: Partitioning, compression, etc.

#### Connection Properties

- **Server**: `localhost`
- **Port**: `50000`
- **Database**: `DAYTRADER`
- **Connection URL**: `jdbc:db2://localhost:50000/DAYTRADER`

#### Build Command

```bash
mvn clean install -P db2
```

---

### 4. Oracle

**Plugin**: `daytrader-oracle-datasource`  
**Type**: External database server  
**Driver**: Oracle JDBC Driver (manual installation required)

#### Connection Properties

- **Server**: `localhost`
- **Port**: `1521`
- **SID/Service**: `ORCL`
- **Connection URL**: `jdbc:oracle:thin:@localhost:1521:ORCL`

#### Build Command

```bash
mvn clean install -P oracle
```

---

### 5. PostgreSQL

**Plugin**: `daytrader-postgre-datasource`  
**Type**: External database server  
**Driver**: PostgreSQL JDBC Driver

#### Connection Properties

- **Server**: `localhost`
- **Port**: `5432`
- **Database**: `daytrader`
- **Connection URL**: `jdbc:postgresql://localhost:5432/daytrader`

#### Build Command

```bash
mvn clean install -P postgre
```

---

### 6. Microsoft SQL Server

**Plugin**: `daytrader-sqlserver-datasource`  
**Type**: External database server  
**Driver**: SQL Server JDBC Driver (manual installation required)

#### Connection Properties

- **Server**: `localhost`
- **Port**: `1433`
- **Database**: `daytrader`
- **Connection URL**: `jdbc:sqlserver://localhost:1433;databaseName=daytrader`

#### Build Command

```bash
mvn clean install -P sqlserver
```

---

### 7. IBM Informix

**Plugin**: `daytrader-informix-datasource`  
**Type**: External database server  
**Driver**: Informix JDBC Driver (manual installation required)

#### Connection Properties

- **Server**: `localhost`
- **Port**: `9088`
- **Database**: `daytrader`
- **Connection URL**: `jdbc:informix-sqli://localhost:9088/daytrader:INFORMIXSERVER=ol_informix1150`

#### Build Command

```bash
mvn clean install -P informix
```

---

## Database Schema

### Schema Location

Database scripts are provided in multiple locations:

```
# Command-line scripts
bin/dbscripts/
├── derby/
├── db2/
├── mysql/
├── oracle/
├── sqlserver/
├── informix/
└── postgre/

# Web-accessible scripts
javaee6/modules/web/src/main/resources/dbscripts/
└── [same structure as above]

# Webapp scripts
javaee6/modules/web/src/main/webapp/dbscripts/
└── [same structure as above]
```

### Schema Files

Each database directory contains:

1. **Table.ddl**: Table creation statements
2. **Index.ddl**: Index creation statements (optional)
3. **Constraint.ddl**: Foreign key constraints (optional)
4. **Load.sql**: Initial data loading (optional)

### Core Tables

#### 1. KEYGENEJB

**Purpose**: ID generation for entities

```sql
CREATE TABLE KEYGENEJB (
    KEYNAME VARCHAR(250) NOT NULL PRIMARY KEY,
    KEYVAL INTEGER NOT NULL
);
```

**Initial Values**:
- `account`: Starting account ID
- `holding`: Starting holding ID
- `order`: Starting order ID

#### 2. ACCOUNTPROFILEEJB

**Purpose**: User profile and authentication

```sql
CREATE TABLE ACCOUNTPROFILEEJB (
    USERID VARCHAR(250) NOT NULL PRIMARY KEY,
    PASSWD VARCHAR(250),
    FULLNAME VARCHAR(250),
    ADDRESS VARCHAR(250),
    EMAIL VARCHAR(250),
    CREDITCARD VARCHAR(250)
);
```

#### 3. ACCOUNTEJB

**Purpose**: User account and balance

```sql
CREATE TABLE ACCOUNTEJB (
    ACCOUNTID INTEGER NOT NULL PRIMARY KEY,
    PROFILE_USERID VARCHAR(250),
    LOGINCOUNT INTEGER NOT NULL,
    LOGOUTCOUNT INTEGER NOT NULL,
    LASTLOGIN TIMESTAMP,
    CREATIONDATE TIMESTAMP,
    BALANCE DECIMAL(14, 2),
    OPENBALANCE DECIMAL(14, 2),
    FOREIGN KEY (PROFILE_USERID) REFERENCES ACCOUNTPROFILEEJB(USERID)
);
```

#### 4. QUOTEEJB

**Purpose**: Stock quotes

```sql
CREATE TABLE QUOTEEJB (
    SYMBOL VARCHAR(250) NOT NULL PRIMARY KEY,
    COMPANYNAME VARCHAR(250),
    VOLUME DOUBLE NOT NULL,
    PRICE DECIMAL(14, 2),
    OPEN1 DECIMAL(14, 2),
    LOW DECIMAL(14, 2),
    HIGH DECIMAL(14, 2),
    CHANGE1 DOUBLE NOT NULL
);
```

#### 5. HOLDINGEJB

**Purpose**: User stock holdings

```sql
CREATE TABLE HOLDINGEJB (
    HOLDINGID INTEGER NOT NULL PRIMARY KEY,
    ACCOUNT_ACCOUNTID INTEGER,
    QUOTE_SYMBOL VARCHAR(250),
    QUANTITY DOUBLE NOT NULL,
    PURCHASEPRICE DECIMAL(14, 2),
    PURCHASEDATE TIMESTAMP,
    FOREIGN KEY (ACCOUNT_ACCOUNTID) REFERENCES ACCOUNTEJB(ACCOUNTID),
    FOREIGN KEY (QUOTE_SYMBOL) REFERENCES QUOTEEJB(SYMBOL)
);
```

#### 6. ORDEREJB

**Purpose**: Buy and sell orders

```sql
CREATE TABLE ORDEREJB (
    ORDERID INTEGER NOT NULL PRIMARY KEY,
    ACCOUNT_ACCOUNTID INTEGER,
    QUOTE_SYMBOL VARCHAR(250),
    HOLDING_HOLDINGID INTEGER,
    ORDERTYPE VARCHAR(250),
    ORDERSTATUS VARCHAR(250),
    OPENDATE TIMESTAMP,
    COMPLETIONDATE TIMESTAMP,
    QUANTITY DOUBLE NOT NULL,
    PRICE DECIMAL(14, 2),
    ORDERFEE DECIMAL(14, 2),
    FOREIGN KEY (ACCOUNT_ACCOUNTID) REFERENCES ACCOUNTEJB(ACCOUNTID),
    FOREIGN KEY (QUOTE_SYMBOL) REFERENCES QUOTEEJB(SYMBOL),
    FOREIGN KEY (HOLDING_HOLDINGID) REFERENCES HOLDINGEJB(HOLDINGID)
);
```

### Indexes

Recommended indexes for performance:

```sql
-- Account lookups
CREATE INDEX IDX_ACCOUNT_PROFILE ON ACCOUNTEJB(PROFILE_USERID);

-- Order queries
CREATE INDEX IDX_ORDER_ACCOUNT ON ORDEREJB(ACCOUNT_ACCOUNTID);
CREATE INDEX IDX_ORDER_STATUS ON ORDEREJB(ORDERSTATUS);
CREATE INDEX IDX_ORDER_SYMBOL ON ORDEREJB(QUOTE_SYMBOL);

-- Holding queries
CREATE INDEX IDX_HOLDING_ACCOUNT ON HOLDINGEJB(ACCOUNT_ACCOUNTID);
CREATE INDEX IDX_HOLDING_SYMBOL ON HOLDINGEJB(QUOTE_SYMBOL);
```

---

## Database Setup

### Derby (Embedded)

```bash
# No setup required - database created automatically
# Database files stored in: ./DaytraderDatabase/
```

### MySQL

```bash
# 1. Create database
mysql -u root -p
CREATE DATABASE daytrader CHARACTER SET utf8 COLLATE utf8_general_ci;
CREATE USER 'daytrader'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON daytrader.* TO 'daytrader'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# 2. Run schema scripts
mysql -u daytrader -p daytrader < bin/dbscripts/mysql/Table.ddl

# 3. Load initial data (optional)
mysql -u daytrader -p daytrader < bin/dbscripts/mysql/Load.sql
```

### PostgreSQL

```bash
# 1. Create database
psql -U postgres
CREATE DATABASE daytrader;
CREATE USER daytrader WITH PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE daytrader TO daytrader;
\q

# 2. Run schema scripts
psql -U daytrader -d daytrader -f bin/dbscripts/postgre/Table.ddl

# 3. Load initial data (optional)
psql -U daytrader -d daytrader -f bin/dbscripts/postgre/Load.sql
```

### Oracle

```bash
# 1. Create user and tablespace
sqlplus sys/password@ORCL as sysdba
CREATE TABLESPACE daytrader_data DATAFILE 'daytrader_data.dbf' SIZE 100M;
CREATE USER daytrader IDENTIFIED BY password DEFAULT TABLESPACE daytrader_data;
GRANT CONNECT, RESOURCE TO daytrader;
EXIT;

# 2. Run schema scripts
sqlplus daytrader/password@ORCL @bin/dbscripts/oracle/Table.ddl

# 3. Load initial data (optional)
sqlplus daytrader/password@ORCL @bin/dbscripts/oracle/Load.sql
```

### DB2

```bash
# 1. Create database
db2 CREATE DATABASE DAYTRADER USING CODESET UTF-8 TERRITORY US

# 2. Connect and run scripts
db2 CONNECT TO DAYTRADER
db2 -tvf bin/dbscripts/db2/Table.ddl

# 3. Load initial data (optional)
db2 -tvf bin/dbscripts/db2/Load.sql
```

### SQL Server

```bash
# 1. Create database (using sqlcmd or SSMS)
sqlcmd -S localhost -U sa -P password
CREATE DATABASE daytrader;
GO
USE daytrader;
GO

# 2. Run schema scripts
:r bin\dbscripts\sqlserver\Table.ddl
GO

# 3. Load initial data (optional)
:r bin\dbscripts\sqlserver\Load.sql
GO
```

---

## Initial Data Population

### Using Web Interface

1. Deploy DayTrader application
2. Access: `http://localhost:8080/daytrader/config`
3. Click "Create DayTrader Database Tables"
4. Click "Populate DayTrader Database"
5. Configure number of users and quotes

### Using SQL Scripts

```sql
-- Insert key generator seeds
INSERT INTO KEYGENEJB VALUES ('account', 0);
INSERT INTO KEYGENEJB VALUES ('holding', 0);
INSERT INTO KEYGENEJB VALUES ('order', 0);

-- Insert sample users (uid:0 to uid:499)
-- Insert sample quotes (s:0 to s:999)
-- See Load.sql scripts for complete data
```

### Programmatic Population

```java
// Use TradeAction servlet
http://localhost:8080/daytrader/config?action=buildDB
http://localhost:8080/daytrader/config?action=populateDB
```

---

## DataSource Configuration

### JNDI Name

```java
// Standard JNDI name used by application
public static String DS_NAME = "java:comp/env/jdbc/TradeDataSource";
```

### Connection Pool Settings

Recommended settings for production:

```xml
<config-property-setting name="MinSize">10</config-property-setting>
<config-property-setting name="MaxSize">100</config-property-setting>
<config-property-setting name="BlockingTimeoutMilliseconds">5000</config-property-setting>
<config-property-setting name="IdleTimeoutMinutes">15</config-property-setting>
```

### Transaction Settings

```xml
<config-property-setting name="TransactionIsolation">READ_COMMITTED</config-property-setting>
<config-property-setting name="XATransaction">true</config-property-setting>
```

---

## Database-Specific Considerations

### Derby

**Pros:**
- Zero configuration
- Embedded mode
- Perfect for development

**Cons:**
- Single JVM access
- Limited scalability
- Not for production

**Best For:** Development, testing, demos

### MySQL

**Pros:**
- Open source
- Good performance
- Wide adoption

**Cons:**
- Requires separate server
- Limited enterprise features

**Best For:** Small to medium deployments

### PostgreSQL

**Pros:**
- Open source
- ACID compliant
- Advanced features

**Cons:**
- Requires separate server
- More complex setup

**Best For:** Production deployments

### Oracle

**Pros:**
- Enterprise features
- High performance
- Excellent scalability

**Cons:**
- Commercial license
- Complex setup
- Higher cost

**Best For:** Large enterprise deployments

### DB2

**Pros:**
- Enterprise features
- High performance
- IBM support

**Cons:**
- Commercial license
- Complex setup

**Best For:** IBM environments

### SQL Server

**Pros:**
- Windows integration
- Good tooling
- Microsoft support

**Cons:**
- Commercial license
- Windows-centric

**Best For:** Microsoft environments

---

## Troubleshooting

### Connection Issues

```java
// Enable JDBC logging
TradeConfig.setTrace(true);

// Check datasource lookup
InitialContext ctx = new InitialContext();
DataSource ds = (DataSource) ctx.lookup("java:comp/env/jdbc/TradeDataSource");
Connection conn = ds.getConnection();
```

### Schema Issues

```sql
-- Verify tables exist
SELECT table_name FROM information_schema.tables 
WHERE table_schema = 'daytrader';

-- Check constraints
SELECT constraint_name, table_name 
FROM information_schema.table_constraints 
WHERE table_schema = 'daytrader';
```

### Performance Issues

```sql
-- Check for missing indexes
EXPLAIN SELECT * FROM orderejb WHERE account_accountid = 123;

-- Analyze table statistics
ANALYZE TABLE orderejb;

-- Check connection pool
-- Monitor active connections in application server console
```

---

## Migration Between Databases

### Export Data

```bash
# Derby to SQL
ij> CALL SYSCS_UTIL.SYSCS_EXPORT_TABLE(null, 'ACCOUNTEJB', 'account.csv', null, null, null);

# MySQL dump
mysqldump -u daytrader -p daytrader > daytrader_backup.sql

# PostgreSQL dump
pg_dump -U daytrader daytrader > daytrader_backup.sql
```

### Import Data

```bash
# Derby from SQL
ij> CALL SYSCS_UTIL.SYSCS_IMPORT_TABLE(null, 'ACCOUNTEJB', 'account.csv', null, null, null, 0);

# MySQL restore
mysql -u daytrader -p daytrader < daytrader_backup.sql

# PostgreSQL restore
psql -U daytrader daytrader < daytrader_backup.sql
```

---

## Best Practices

### Development

1. Use Derby for local development
2. Keep schema scripts in version control
3. Test with multiple databases
4. Use connection pooling

### Testing

1. Use dedicated test database
2. Reset data between test runs
3. Test with production-like data volumes
4. Monitor query performance

### Production

1. Use enterprise database (Oracle, DB2, PostgreSQL)
2. Configure appropriate connection pool sizes
3. Enable database monitoring
4. Regular backups
5. Index optimization
6. Query performance tuning

---

## Summary

DayTrader's plugin-based database architecture provides:

- **Flexibility**: Support for 7+ database vendors
- **Portability**: Easy switching between databases
- **Development**: Zero-config Derby for development
- **Production**: Enterprise databases for production
- **Standards**: JCA connectors with XA support
- **Performance**: Optimized schemas and indexes

The modular design allows developers to:
- Develop with Derby
- Test with MySQL/PostgreSQL
- Deploy to Oracle/DB2 in production
- Switch databases without code changes

All database-specific configuration is externalized through plugins and deployment descriptors, maintaining application portability across different database platforms.