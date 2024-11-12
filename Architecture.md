# Overview
The Personal Finance Management System is a sophisticated cloud-based solution built using Angular with TypeScript for a dynamic and responsive front-end experience, and Spring Boot with Java for a powerful, scalable back-end service. The system utilizes Microsoft SQL Server for robust and structured data management, ensuring reliable storage and efficient querying of financial data. Deployment and user authorization are managed through Microsoft Azure, providing a secure and scalable cloud environment. Continuous integration and deployment are streamlined with GitHub Actions, ensuring automated and efficient updates. GitHub serves as the repository for source code management and collaboration. This architecture is designed to deliver a secure, scalable, and user-friendly platform for comprehensive personal finance management, including real-time net worth calculations, investment tracking, and advanced future projections.

# Technology Stack

## Frontend:
- **Angular (TypeScript):** For building a dynamic and responsive user interface with a modern single-page application framework.

## Backend:
- **Spring Boot (Java):** For handling server-side logic, building robust RESTful APIs, and managing business operations efficiently.

## Database:
- **Microsoft SQL Server:** For structured and reliable data storage, ensuring efficient management of financial data and transactions.

## Deployment & DevOps:
- **Microsoft Azure:** For deploying the application, managing resources, and handling user authorization in a secure and scalable cloud environment.
- **GitHub Actions:** For automating CI/CD pipelines, testing, and deployment processes, ensuring streamlined updates and maintenance.

## Security:
- **Azure Active Directory:** For secure user authentication and access control.
- **HTTPS/TLS:** For securing data in transit, ensuring safe communication between the client and server.

# Tools
**Version Control:** Git <br>
**Code Review & Collaboration:** GitHub <br>
**Issue Tracking & Project Management:** GitHub Issues <br>
**IDEs:**
- **Angular:** Visual Studio Code
- **Spring Boot:** IntelliJ IDEA

# Infrastructure
**Cloud Hosting Service:** Microsoft Azure <br>
**CI/CD Pipelines:** GitHub Actions <br>

# Solution Design
## 1. Context View
## 2. Container View

# Non-Functional Requirements

**Performance:**
- The system should handle up to 10,000 concurrent users without significant performance degradation.
- Page load times should be under 2 seconds for financial data and investment updates.
- Database queries should be optimized to return results within 500 milliseconds.

**Scalability:**
- The system should scale horizontally to accommodate an increasing number of users and financial data.
- Microsoft Azure services should automatically scale based on traffic and load.

**Availability:**
- The system should maintain 99.9% uptime, with redundancy and failover mechanisms in place.
- Implement multi-region deployments in Microsoft Azure for high availability of both application and database services.

**Security:**
- All data in transit must be encrypted using HTTPS/TLS.
- Data at rest should be encrypted using Azure’s encryption services for Microsoft SQL Server.
- Implement robust authentication and authorization mechanisms using Azure Active Directory to prevent unauthorized access.

**Usability:**
- The user interface should be intuitive and accessible, with a focus on providing a seamless financial management experience.
- The system should be responsive and functional across various devices and screen sizes.

**Maintainability:**
- The codebase should follow best practices for modularity and readability, allowing for easy updates and bug fixes.
- Implement comprehensive logging and monitoring using Azure Monitor for error detection and troubleshooting.

**Backup and Recovery:**
- Regular backups of the Microsoft SQL Server database should be automated and stored securely in Azure.
- The system should have a disaster recovery plan to restore functionality within 4 hours of a critical failure.

**Compliance:**
- The system should comply with relevant data protection regulations such as GDPR.
- Ensure that user data handling and storage practices meet industry standards and legal requirements.

**Interoperability:**
- The system should support integration with third-party financial services and APIs for enhanced functionality.
- Provide APIs for future integrations with other applications or services.

**Cost Efficiency:**
- Optimize resource usage on Microsoft Azure to minimize costs while maintaining performance and scalability.
- Regularly review and adjust Azure resource allocations to avoid unnecessary expenses.

# Assumptions

#### Implementation Assumptions:

1. **Stable Infrastructure:** It is assumed that the underlying infrastructure (Microsoft Azure, GitHub Actions, and Microsoft SQL Server) will be stable and reliable, with minimal disruptions or outages that could impact the deployment and performance of the application. <br>
2. **User Base:** It is assumed that the initial user base will consist of individuals seeking to manage personal finances, including expenses, savings, investments, and future projections, and the system will be designed to handle this user demographic effectively. <br>
3. **Compliance and Regulations:** It is assumed that the system will comply with data protection regulations such as GDPR and other relevant legal requirements. Compliance requirements will be integrated into the design and development processes. <br>
4. **Integration Points:** It is assumed that integration with third-party financial services and APIs (e.g., for investment tracking) will be straightforward and supported by well-documented APIs and standards, allowing for smooth integration. <br>
5. **Technology Stack Stability:** It is assumed that the chosen technology stack (Angular, Spring Boot, Microsoft SQL Server, Microsoft Azure, and GitHub Actions) will remain stable and supported throughout the development and operational lifecycle of the system, minimizing the need for major technology changes. <br>

#### Architecture Assumptions:

1. **Scalability of Azure Services:** It is assumed that Microsoft Azure services will effectively handle scaling requirements, both horizontally and vertically, to accommodate fluctuating traffic and a growing user base without significant manual intervention. <br>
2. **High Availability of SQL Server:** It is assumed that Microsoft SQL Server deployed on Azure will be configured with redundancy and failover mechanisms to ensure high availability and reliability of the database, minimizing the risk of data loss or downtime. <br>
3. **Efficient Load Balancing:** It is assumed that Azure Load Balancer integrated with the deployment will efficiently distribute incoming traffic across multiple instances, ensuring optimal performance and preventing any single point of failure. <br>
4. **Security Measures:** It is assumed that all security measures, including Azure Active Directory, encryption using Azure’s services, and HTTPS/TLS, will be properly configured and maintained to protect user data and application integrity from unauthorized access and attacks. <br>
5. **Data Integrity and Backup:** It is assumed that data integrity will be maintained through regular backups and monitoring, and that disaster recovery plans will be in place to restore the system and data quickly in case of any critical failures or data corruption. <br>


