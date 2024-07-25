# Software Requirements Specification
## 1. Introduction
### 1.1. Purpose of the document
This document serves as the software requirements specification for a new information system aimed at enhancing the inventory management process for businesses. The purpose of this system is to assist with the tracking and management of products, monitor inventory levels, manage supplier information, and generate reports. By doing so, it aims to improve efficiency, reduce errors, and provide better oversight of inventory activities.
### 1.2. Definitions, acronyms, and abbreviations
BIMS - Bussiness Inventory Management System
### 1.3. Intended audience
The target audience for this specification includes project managers, designers, developers, and testers.
### 1.4. Scope
Small and medium-sized businesses often find themselves overwhelmed by extensive documentation and complex reporting requirements. Managing inventory products and tracking deliveries from the correct suppliers can be challenging and cumbersome. The Business Inventory Management System (BIMS) is designed to streamline these processes, offering a user-friendly solution that simplifies inventory management. BIMS provides users with access to various functions based on their authorization level, ensuring that each user can efficiently perform their designated tasks while maintaining the overall integrity and security of the system.

The scope of this project includes the development of a user-friendly interface for all types of users, a backend to handle data processing and storage, and a reporting module to provide insights into inventory operations. The system is intended to be scalable and flexible to adapt to the growing needs of businesses.

By implementing the Business Inventory Management System, businesses will be able to improve their inventory accuracy, reduce operational costs, and enhance overall productivity.
### 1.5. References
Jelvix' Software Requirements Specification Example and Guide, Kyrylo Iusov, 2024, [Online].\
Available: https://jelvix.com/blog/software-requirements-specification
## 2. Overall description
### 2.1. Product perspective
The Business Inventory Management System (BIMS) is a software solution designed to enhance the efficiency and accuracy of inventory management for small and medium-sized businesses. This system includes features for managing product information, tracking inventory levels, handling supplier details, and generating detailed reports. BIMS operates as a desktop application on the user's computer, with a centralized database to ensure data consistency and reliability.

The application is intended to run on individual workstations, while the centralized database will store all relevant data. Direct interaction with other systems is not anticipated; however, indirect dependencies may exist based on integration needs with external systems for data import/export or reporting purposes.

By centralizing data and providing a user-friendly interface, BIMS aims to reduce the complexity and manual effort involved in inventory management, thereby allowing businesses to focus more on their core operations and strategic goals.
### 2.2. Product features
**1. Product management**
* Add, edit, and delete products.
* Attach product details and descriptions to enhance product information.
* Assign products to specific categories for better organization.
* Track product information such as name, category, quantity, price, and supplier.

**2. Supplier management**
* Add, edit, and delete suppliers.
* Track supplier details such as name, contact information, payment terms, and products supplied.
* Monitor supplier performance through ratings.
* Manage purchase orders and track order history with each supplier.
* Set preferred suppliers for specific products to streamline reordering processes.

**3. Inventory tracking**
* View current inventory levels in real time.
* Update inventory quantities based on purchases and sales.
* View individual product information such as stock location, reorder status, and expiration dates.

**4. Notifications and alerts**
* Generate alerts for low stock levels, overstock situations, and upcoming expiration dates.
* Configure alerts for critical events such as inventory discrepancies or supplier delays.
* Receive notifications via email or in-app messages.

**5. User management**
* Add, edit, and delete user accounts with different roles and permissions.
* Assign specific access rights to users based on their roles (e.g. manager, employee).
* Implement secure authentication mechanisms to protect sensitive data.
### 2.3. User classes and characteristics
**1. Employee**
* Description:
  * Employees are the primary users responsible for day-to-day operations involving inventory management. They handle tasks such as updating inventory levels, processing orders, and managing product details.
* Responsibilities:
  * Add, edit, and delete products.
  * Update inventory quantities based on purchases and sales.
  * Perform routine inventory audits.
* Permissions:
  * Access to product management features.
  * Ability to update and view inventory levels.
  * Cannot access administrative settings, user management, or supplier management features.

**2. Manager**
* Description:
  * Managers oversee the overall inventory management process, making strategic decisions based on data provided by the system. They are responsible for high-level supervision, reporting, and system administration.
* Responsibilities:
  * Oversee and verify the accuracy of inventory updates performed by employees.
  * Monitor supplier performance and manage supplier relationships.
  * Manage supplier details and process incoming deliveries.
  * Ensure compliance with company policies and procedures.
  * Manage user accounts and set permissions for employees.
* Permissions:
  * Manage supplier information and track performance metrics.
  * Access to administrative settings, including user management.
  * Authority to configure notifications and alerts.
## 3. Implementation information
The software solution accessible on this webpage is a presentation of an implementation of BIMS for a fictional company named _Sunrise_. All of the products, suppliers, users, and the inventory itself are fictional and are made for presentation purposes. All of the images and logos used inside the application are generated by DALL-E.
## 4. User interfaces
### 4.1. Logo
![Logo](https://github.com/matteo-lez/Business-Inventory-Management-System/blob/master/Documentation/Images/logo.png)
### 4.2. Image-2
### 4.3. Image-3