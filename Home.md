Welcome to the ie-bank-fe-2024 wiki!
# **IE Bank Corp - Bank Account Management System**

## **Overview**

This repository is part of the IE Bank Corp's initiative to manage and enhance the bank account management system. The system handles operations related to the creation, management, and monitoring of bank accounts.

## **Repositories**

- **Frontend**: [IE Bank FE 2024](https://github.com/daMS2005/ie-bank-fe-2024)
- **Backend**: [IE Bank BE 2024](https://github.com/daMS2005/ie-bank-be-2024)
- **Infrastructure**: [IE Bank Infra 2024](https://github.com/daMS2005/ie-bank-infra-2024)

## **Requirements**

### **Business Requirements**
1. **Home Page**: The web application must display a home page when accessing the root URL.
2. **Country Field for Bank Accounts**: Users must be able to create new bank accounts with an additional field for "Country" in the account data.

### **Technical Requirements**
1. **Software Requirements Specification (SRS)**: Ensure the system's requirements are properly documented.
2. **Unit & Functional Tests**: Implement comprehensive testing (Unit and Functional) for the backend API.
3. **GitHub Flow**: Utilize GitHub Flow as the branch-based workflow strategy for development.
4. **Monitoring**: Use Azure Application Insights to monitor application health and performance.
5. **UAT Environment Deployment**: Set up a **User Acceptance Testing (UAT)** environment that mirrors the Production environment for pre-release testing.

## **Logical Design**

The logical design describes the system's components and how they interact to fulfill business and technical requirements.

- **Frontend**: The user interface that allows users to interact with the bank account management system.
- **Backend**: Manages business logic, API requests, and data processing.
- **Database**: Stores account details, including the new "Country" field for bank accounts.
- **Infrastructure**: Supports deployment, scaling, and monitoring via Azure.

## **Development Process**

### **1. GitHub Flow**
- **Main Branch**: Represents the production-ready code.
- **Feature Branches**: Develop new features and fixes on separate branches before merging into the main branch.
- **Pull Requests**: Every change is reviewed via Pull Requests before merging to ensure code quality.

### **2. Unit & Functional Testing**
- Unit tests focus on individual functions within the backend API.
- Functional tests ensure that the API works as expected end-to-end, simulating real-world use cases.
- All tests are automated and run on every push via GitHub Actions CI/CD.

### **3. Monitoring with Azure Application Insights**
- **Azure Application Insights** provides real-time monitoring of application performance, error logging, and user behavior.
- Ensure that key performance metrics, such as response times and error rates, are tracked and visualized for developers and analysts.

## **Deployment Strategy**

### **User Acceptance Testing (UAT) Environment**
- The **UAT environment** replicates the production environment.
- This environment is used for the final testing of features before pushing them to production.

## **How to Contribute**

1. **Clone the Repository**

   ```bash
   git clone https://github.com/daMS2005/ie-bank-be-2024
