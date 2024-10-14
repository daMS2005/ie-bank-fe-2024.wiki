# **Introduction**

## **Product Description**

The **Bank Account Management System** is designed to help users manage their bank accounts through an intuitive web interface. This system allows users to create, update, and monitor their bank accounts, while ensuring all necessary banking operations are securely managed.

- **Why the software is being developed:** The software is being upgraded to include additional features and enhance system security, usability, and scalability. These changes are driven by both user feedback and evolving business requirements.
  
- **Key features and capabilities:**
  - Display a home page at the root URL of the web application.
  - Allow users to add a new "Country" field when creating bank accounts.
  - Secure backend API with unit and functional tests.
  - Monitoring through Azure Application Insights.
  
- **Objectives:**
  - Improve the user experience by providing a modern, feature-rich interface.
  - Enhance security by implementing robust testing and monitoring strategies.
  - Deploy the application to a User Acceptance Testing (UAT) environment to ensure a bug-free, production-ready system.

This decision to develop a web-based system ensures that users can manage their bank accounts from any device with internet access while leveraging Azure’s infrastructure to support scalability and security.

---

# **Assumptions and Constraints**

## **Assumptions**

- **Availability of hardware/software platforms:** The application will be deployed on Microsoft Azure, utilizing Azure App Service and Azure Database for PostgreSQL for backend support.
  
- **Developments in technology:** The application assumes continued support for the frameworks and technologies being used (e.g., React for frontend, Node.js for backend, Azure for cloud hosting).

- **Availability of personnel:** It is assumed that qualified developers, testers, and operations teams will be available throughout the project.

- **Specific equipment:** Users will access the system via modern browsers on desktops and mobile devices, requiring no specialized hardware.

## **Constraints**

- **Standards imposed:** The application must adhere to Azure’s security standards and regulations, and development must follow internal company guidelines for coding and testing.

- **Schedule:** The project must be completed within the time allocated for the release, including UAT and production deployments.

- **Budget:** The cost of cloud infrastructure, including storage, bandwidth, and computing resources, must stay within the allocated budget.

- **Programming Languages:** The preferred language for backend development is **Node.js**, and the frontend will be built using **React**.

- **Security Requirements:** The application must follow company-wide security protocols, with a focus on data encryption, access control, and vulnerability monitoring.

---

# **General System Description**

## **System Context**

- **Frontend:** A React-based web application where users can interact with the bank account management system.
  
- **Backend:** A Node.js API handling all business logic, database interactions, and API requests.

- **Database:** Azure Database for PostgreSQL, which stores all bank account data, including the newly introduced “Country” field.

---

# **Infrastructure Architecture Design**

![Infrastructure Diagram](#)  !![image](https://github.com/user-attachments/assets/e90aa5a8-1f77-4196-9ce1-1c1a65bcc551)

**Components:**
- **Azure App Service**: Hosts the web application and API.
- **Azure Database for PostgreSQL**: Manages persistent storage of account data.
- **Azure Application Insights**: Monitors performance and logs errors for analysis.

Each environment (development, UAT, and production) will have its own instance of these components for isolated testing and deployment.

---

# **Environments Design**

- **Local Development Environment**: Used by developers to code and run unit tests. Includes mock databases and local services for testing.
  
- **Cloud Development Environment**: Mirrors the local environment but runs on Azure infrastructure, allowing cloud-specific testing.

- **User Acceptance Testing (UAT) Environment**: Fully replicates the production environment and is used by business analysts and testers for final verification before deployment.

---

# **Release Strategy**

The release strategy follows the **GitHub Flow** workflow:
1. **Development**: Code is written in feature branches and reviewed through pull requests.
2. **Staging (UAT)**: After merging into the `main` branch, code is deployed to the UAT environment for testing.
3. **Production**: Once UAT testing is complete, code is deployed to the production environment.

Deployment is automated through GitHub Actions, ensuring each environment receives the necessary updates, and appropriate infrastructure configurations are in place.

---

# **Functional Requirements**

1. Display a home page at the root URL.
2. Provide a form for creating new bank accounts, including a "Country" field.
3. Validate user inputs for all fields (e.g., account number, country).
4. Save new account data into the PostgreSQL database.
5. Ensure unique account numbers across the database.
6. Update existing account details, including the country.
7. Delete bank accounts from the system.
8. List all bank accounts on a summary page.
9. Provide search functionality for bank accounts by account number or country.
10. Authenticate users before allowing access to account data.
11. Log all actions (create, update, delete) for audit purposes.
12. Implement pagination for large sets of account data.
13. Provide error messages for invalid operations.
14. Integrate with Azure Application Insights for performance tracking.
15. Implement retry logic for failed database writes.
16. Securely store sensitive data using encryption.
17. Implement account-specific error handling (e.g., invalid account number).
18. Support multiple languages (e.g., English, Spanish).
19. Provide access-level controls (e.g., admin vs. user).
20. Allow export of account data as CSV.

---

# **Non-Functional Requirements**

## **Security**

1. Implement Azure AD for user authentication in each environment.
2. Encrypt all sensitive data (e.g., passwords) at rest and in transit.
3. Use role-based access control (RBAC) to manage user permissions.
4. Enable IP restrictions for the backend API.
5. Continuously monitor for vulnerabilities using Azure Security Center.

## **Availability and Reliability**

1. Maintain 99.9% uptime during business hours.
2. Schedule maintenance windows during off-peak hours.
3. Ensure at least one replica of the database is available for failover.
4. Minimize downtime by deploying zero-downtime updates.
5. Implement regular health checks and auto-scaling to handle high traffic.

## **Recoverability**

1. Perform daily backups of all databases.
2. Implement automated disaster recovery processes with a 1-hour recovery point objective (RPO).
3. Ensure the system can be restored from backups within 4 hours (RTO).
4. Test disaster recovery plans quarterly.
5. Replicate data across multiple Azure regions.

## **Business Continuity**

1. Ensure essential services are available during disasters.
2. Create a communication plan for stakeholders in the event of a major outage.
3. Prioritize recovery of critical services like authentication and database access.
4. Develop alternative access methods (e.g., API) during outages.
5. Monitor real-time service availability via dashboards.

## **Cost Management**

1. Monitor usage of Azure resources and scale services dynamically to control costs.
2. Optimize database queries to reduce compute resource usage.
3. Use Azure Cost Management tools to generate monthly spending reports.
4. Set up budget alerts to avoid unexpected overages.
5. Reduce resource consumption during off-peak hours.

## **System Maintenance and Support**

1. Use Azure Monitor and Application Insights for proactive maintenance alerts.
2. Ensure regular patching of all dependencies and servers.
3. Provide 24/7 support for critical production issues.
4. Maintain clear documentation for debugging and troubleshooting.
5. Set up automated scaling and self-healing features in Azure.

---

# **Software Modeling**

## **Use Case and Sequential Model**

# **Use Case: Register Bank Account User**

# **Use Case: Register User**

**Summary**  
In order to manage bank accounts and perform banking transactions, a new user must register with the system using basic account details.

## **Basic Flow**  
1. The use case starts when a user indicates they want to register.
2. The system requests the user to enter the following information:
   - **Account Name**
   - **Account Number**
   - **Account Balance**
   - **Account Currency**
   - **Country**
   - **Account Status**
3. The user enters the required information.
4. The system validates that the account number is unique.
5. The system stores the information in the **Bank Account Database**.
6. The system starts a session for the user and displays the **Bank Account Dashboard**.

## **Alternative Flows**  
- **Step 4:** If the account number is not unique, the system displays an error message and prompts the user to re-enter a different account number (returns to step 2).

## **Extension Points**  
- None.

## **Preconditions**  
- None. Any new user can initiate the registration process.

## **Postconditions**  
- The user is successfully registered, and the bank account is stored in the system. The user can now access their account details and perform operations based on the account status.

## **Business Rules**  
- The account number must be unique across all bank accounts in the system.
- The account status (e.g., Active, Suspended) must be specified during registration.

---

# **Bank Account Details Table**

| **Account Name**    | **Account Number**  | **Account Balance** | **Account Currency** | **Country**  | **Account Status** | **Actions**     |
|---------------------|---------------------|---------------------|----------------------|--------------|--------------------|-----------------|
| John Doe            | 123456789           | $5,000              | USD                  | United States| Active              | View/Edit/Delete|
| Jane Smith          | 987654321           | €2,500              | EUR                  | Germany      | Active              | View/Edit/Delete|
| Daniel Mora         | 555666777           | $10,000             | USD                  | Dominican Republic | Suspended         | View/Edit/Delete|


## **Alternative Flows**  
- **Step 4:** If the username is not unique, the system displays an error message and prompts the user to re-enter a unique username (returns to step 2).
- **Step 5:** If the user does not enter a required field, a message is displayed, and the user is asked to complete the missing information (returns to step 4).

## **Extension Points**  
- **Register Preferences:** The system could allow the user to set preferences during or after registration (e.g., notification settings, preferred language).

## **Preconditions**  
- None. Any new user can initiate the registration process.

## **Postconditions**  
- The user is successfully registered and can now access the system to manage bank accounts and perform banking operations according to their access level.

## **Business Rules**  
- A registered user's location is determined based on the **Country** they specify during registration.
- Access levels determine the level of access to data and services:
  - **Level 0:** A user can access only basic account information.
  - **Level 1:** The user can access banking operations like creating or updating accounts.
  - **Level 2:** The user has full access to all available features, including transaction history and administrative tasks.

The default access level for new users is **Level 0**.

  
**Basic Flow**:
1. User opens the bank account registration page.
2. User fills in the required fields (Account number, Country).
3. System validates input data.
4. System stores the account data and redirects the user to the confirmation page.

---

# **Software Quality Assurance (SQA) Requirements**

## **Test Plan**
- **Testing Approach**: Each major feature will be tested using unit and functional tests, both locally and in the cloud. Tests will focus on input validation, business logic correctness, and overall system stability.
  
- **Tests to be Performed**: All CRUD operations for bank accounts, input validation, API integration, security measures, and failover testing.

## **Data flow diagram**
![image](https://github.com/user-attachments/assets/e199a5c6-c544-4138-b920-789827f17fd3)
## **Entity Relationship Diagram** 
![image](https://github.com/user-attachments/assets/f9ab8895-5d98-4b31-9a3f-d3e86c1015d0)


# **Bank Account Management Workflow**

## **Create Account Process**
Open Webpage
    |
Go to Accounts Page
    |
Click on Create Account button
    |
Enter Account Name
    |
Enter Account Currency
    |
Enter Account Country
    |
Click Submit Button
    |
Account Created 



## **Delete Account Process**

```plaintext
Open Webpage
    |
Go to Accounts Page
    |
Click on the Delete Button
Next to Desired Account
    |
Account Deleted 

## **Edit Account Process**


Open Webpage
    |
Go to Accounts Page
    |
Click on the Edit Button
Next to Desired Account
    |
Enter New Value
    |
Click Update Button
    |
Account Edited 



---
