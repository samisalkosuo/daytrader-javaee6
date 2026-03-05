# DayTrader - Java EE 6 Performance Benchmark Application

[![Apache License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0)

## Overview

DayTrader is a comprehensive benchmark application for Java EE 6 platforms, developed by the Apache Geronimo project. It simulates an online stock trading system and is designed to measure and demonstrate the performance characteristics of Java EE application servers.

**Version:** 3.0.16-SNAPSHOT  
**License:** Apache License 2.0  
**Organization:** Apache Software Foundation

## What is DayTrader?

DayTrader is a performance benchmark sample application that demonstrates:

- **Java EE 6 Technologies**: Full utilization of EJB 3.1, JPA 2.0, Servlets 3.0, JSP 2.2, JMS 1.1, and JSF 2.0
- **Online Stock Trading**: Simulates a brokerage application with user accounts, stock quotes, portfolios, and trade orders
- **Performance Testing**: Provides a realistic workload for measuring application server performance
- **Multiple Runtime Modes**: Supports different deployment configurations for various testing scenarios

## Key Features

### Trading Operations
- User registration and authentication (with SSO support)
- Real-time stock quote retrieval
- Buy and sell stock orders
- Portfolio management
- Order history and tracking
- Market summary and statistics

### Technical Capabilities
- **JPA 2.0 Entities**: Persistent domain model with relationships
- **EJB 3.1 Session Beans**: Business logic implementation
- **JMS Messaging**: Asynchronous order processing
- **Web Interface**: JSP/Servlet-based user interface
- **Database Support**: Multiple database vendors (Derby, DB2, MySQL, Oracle, PostgreSQL, SQL Server, Informix)
- **Transaction Management**: Demonstrates container-managed transactions

## Architecture

DayTrader follows a modular, layered architecture:

```
┌─────────────────────────────────────┐
│     Web Layer (JSP/Servlets)       │
├─────────────────────────────────────┤
│   Business Logic (EJB Session)     │
├─────────────────────────────────────┤
│   Data Access (JPA 2.0 Entities)   │
├─────────────────────────────────────┤
│   Persistence (Database)            │
└─────────────────────────────────────┘
```

For detailed architecture information, see [Architecture Documentation](docs/ARCHITECTURE.md).

## Project Structure

```
daytrader-javaee6/
├── javaee6/                    # Main Java EE 6 application
│   ├── modules/
│   │   ├── entities/          # JPA 2.0 entity beans
│   │   ├── utils/             # Utility classes and helpers
│   │   └── web/               # Web module (WAR)
│   ├── assemblies/            # EAR assembly
│   └── plans/                 # Deployment plans
├── plugins/                    # Database-specific plugins
│   ├── daytrader-derby-datasource/
│   ├── daytrader-mysql-datasource/
│   ├── daytrader-db2-datasource/
│   ├── daytrader-oracle-datasource/
│   ├── daytrader-postgre-datasource/
│   ├── daytrader-sqlserver-datasource/
│   ├── daytrader-informix-datasource/
│   ├── daytrader-jetty/
│   ├── daytrader-tomcat/
│   └── daytrader-jms/
├── bin/                        # Database scripts
└── docs/                       # Documentation
```

## Documentation

- **[Architecture Guide](docs/ARCHITECTURE.md)** - System architecture and design patterns
- **[Entities Module](docs/ENTITIES_MODULE.md)** - JPA entities and data model
- **[Utils Module](docs/UTILS_MODULE.md)** - Utility classes and configuration
- **[Web Module](docs/WEB_MODULE.md)** - Web layer and business services
- **[Database Configuration](docs/DATABASE_CONFIGURATION.md)** - Database setup and plugins

## Quick Start

### Prerequisites

- Java Development Kit (JDK) 6 or higher
- Maven 3.x
- Apache Geronimo 3.0.0 or compatible Java EE 6 application server
- Supported database (Derby included by default)

### Building the Application

```bash
# Build with default MySQL profile
mvn clean install

# Build with specific database profile
mvn clean install -P derby
mvn clean install -P db2
mvn clean install -P oracle
```

### Database Setup

Database initialization scripts are provided in:
- `bin/dbscripts/` - Command-line scripts
- `javaee6/modules/web/src/main/resources/dbscripts/` - Web-accessible scripts

### Deployment

1. Build the application using Maven
2. Deploy the generated EAR file to your application server
3. Configure the appropriate datasource for your database
4. Access the application at: `http://localhost:8080/daytrader/`

## Technology Stack

### Java EE 6 Specifications
- **EJB 3.1** - Enterprise JavaBeans for business logic
- **JPA 2.0** - Java Persistence API with OpenJPA
- **Servlets 3.0** - Web request handling
- **JSP 2.2** - JavaServer Pages for UI
- **JSF 2.0** - JavaServer Faces (MyFaces implementation)
- **JMS 1.1** - Java Message Service for asynchronous processing
- **JTA 1.1** - Java Transaction API
- **Bean Validation 1.0** - Data validation

### Key Dependencies
- Apache OpenJPA 2.1.1
- Apache MyFaces 2.0.9
- Apache Geronimo Specs
- Apache Commons (Logging, DBCP, Collections, Lang)

## Database Support

DayTrader supports multiple database vendors through configurable datasource plugins:

- **Apache Derby** (default, embedded)
- **IBM DB2**
- **MySQL**
- **Oracle**
- **PostgreSQL**
- **Microsoft SQL Server**
- **IBM Informix**

Each database has dedicated schema creation scripts and datasource configurations.

## Performance Testing

DayTrader includes built-in performance monitoring and statistics:

- Transaction throughput measurement
- Response time tracking
- User session management
- Order processing metrics
- Database operation statistics

Access runtime statistics through the web interface or via the `RunStatsDataBean`.

## Development Team

### Developers
- Christopher Blythe (chblythe@apache.org)
- Jeff Genender (jgenender@apache.org)
- Matt Hogstrom (hogstrom@apache.org) - Performance Analysis
- Vincent Massol (vmassol@apache.org) - Build Engineer

### Contributors
- Stan (John) Cox - Original Developer
- Andrew Spyker - WSAppClient
- Forrest Xia - Java EE 6 features

## Contributing

Contributions are welcome! Please refer to the Apache Geronimo project guidelines for contribution procedures.

## Issue Tracking

Report issues at: http://issues.apache.org/jira/browse/DAYTRADER

## License

Licensed under the Apache License, Version 2.0. See the LICENSE file for details.

```
Copyright 2005-2026 The Apache Software Foundation

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## Resources

- **Apache Geronimo**: http://geronimo.apache.org/
- **Source Repository**: https://github.com/meetdestiny/daytrader.git
- **Continuous Integration**: http://ci.gbuild.org/continuum

## Support

For questions and support:
- Mailing List: scm@geronimo.apache.org
- Issue Tracker: http://issues.apache.org/jira/browse/DAYTRADER

---

**Note**: This is a benchmark application intended for performance testing and demonstration purposes. It should not be used as-is for production trading systems.