# Wood Moon Enterprises – Website Development

A business website design and development project for **Wood Moon Enterprises**, a timber products supplier and woodworking workshop based in Homagama, Sri Lanka.

This project was developed as part of the **SE 2012 – Object Oriented Design and Analysis** module at the Sri Lanka Institute of Information Technology (SLIIT).

The proposed system aims to establish a professional online presence for the business, improve customer engagement, provide product and service information, and streamline customer inquiries and quotation management.

---

## 1. Project Overview

Wood Moon Enterprises operates in the timber products and woodworking industry, providing products and related services to customers.

The objective of this project is to design and develop a user-friendly business website that acts as a digital extension of the company's operations.

The website is designed to provide customers with convenient access to business information, product catalogues, services, quotation requests, company achievements, and contact facilities.

It also includes administrative functionality to manage website content, customer inquiries, quotations, products, and services.

### Client Information

| Category | Details |
|---|---|
| Client | Wood Moon Enterprises |
| Location | Homagama, Sri Lanka |
| Industry | Timber Products & Woodworking |
| Project Type | Business Website Development |
| Academic Module | SE 2012 – Object Oriented Design and Analysis |
| Institution | Sri Lanka Institute of Information Technology (SLIIT) |

---

## 2. Project Objectives

The main objectives of this project are:

- Establish a professional digital presence for Wood Moon Enterprises.
- Improve the company's visibility and accessibility to potential customers.
- Provide detailed information about available products and services.
- Enable customers to submit online quotation requests.
- Improve communication between customers and business administrators.
- Provide an administrative interface for managing website content.
- Build a maintainable and scalable website structure that can support future business requirements.

---

## 3. Main System Features

### 3.1 Business and Service Management

Provides functionality for administrators to manage the company's business services.

Features include:

- Add new business services.
- Upload relevant service images.
- Update service information and pricing.
- Delete outdated services.
- Display available services to customers.
- Search and filter services.

### 3.2 Product Catalogue Management

Provides an organized catalogue where customers can explore the products offered by Wood Moon Enterprises.

Features include:

- Browse available products.
- View product information.
- Explore product catalogue categories.
- Allow administrators to add new products.
- Manage and update product information.

### 3.3 Quotation Management System

Enables customers to request quotations for products and services through the website.

Customer functionalities:

- Submit quotation requests.
- Provide customer name and contact number.
- Enter quotation descriptions.
- Select products and provide relevant quantities.
- Add additional information or notes.

Administrator functionalities:

- View submitted quotation requests.
- Review customer requirements.
- Access quotation details.
- Manage quotation requests and their status.

### 3.4 User Authentication and Account Management

Provides account management functionality for customers and administrators.

Features include:

- Customer registration.
- Secure user login.
- Account management.
- Access to quotation-related features.
- Administrative user management.
- Password management.

### 3.5 Contact and Inquiry Management

Allows customers to communicate directly with Wood Moon Enterprises.

Features include:

- Online contact form.
- Customer inquiry submission.
- Message management.
- Administrator responses.
- Company contact information.
- Location map integration.
- Social media links.

### 3.6 Testimonials and Customer Feedback

Provides a mechanism for customers to share their experiences and feedback.

Features include:

- Submit customer testimonials.
- Submit feedback.
- Allow administrators to review submissions.
- Manage and moderate testimonials.
- Remove inappropriate or spam content.

### 3.7 FAQs and Company Information

Provides customers with useful business information.

Features include:

- Display frequently asked questions.
- Allow administrators to update FAQs.
- Display company information.
- Showcase company certificates and achievements.
- Present relevant business contact information.

---

## 4. System Users and Roles

The system is designed around two primary user roles.

### Customer

Customers can:

- Browse products and services.
- Register and log in.
- Submit quotation requests.
- View relevant quotation information.
- Send contact inquiries.
- Submit testimonials and feedback.
- Read FAQs and company information.

### Administrator

Administrators can:

- Manage products.
- Manage business services.
- Upload product and service images.
- View and manage quotation requests.
- Manage customer accounts.
- Review customer inquiries.
- Respond to messages.
- Manage testimonials and feedback.
- Update FAQs and company contact information.

---

## 5. Functional Requirements

The project identifies the following core functional requirements.

| ID | Requirement | Description |
|---|---|---|
| FR1 | User Authentication | Users can register, log in and manage accounts. |
| FR2 | Product Management | Administrators can create, update and delete products. |
| FR3 | Service Management | Administrators can manage the services list. |
| FR4 | Quotation Requests | Registered users can request quotations. |
| FR5 | Contact System | Users can send inquiries through a contact form. |
| FR6 | Certificates | Users can view company achievements and certifications. |
| FR7 | Testimonials & FAQs | Users can read or post reviews and view FAQs. |

---

## 6. Non-Functional Requirements

The system also considers the following quality requirements.

| ID | Requirement | Description |
|---|---|---|
| NFR1 | Usability | Responsive design across devices. |
| NFR2 | Security | Passwords should be stored securely using hashing. |
| NFR3 | Performance | Target page loading time of less than 3 seconds. |
| NFR4 | Reliability | Target system uptime of at least 99%. |
| NFR5 | Scalability | Support increased traffic and product data. |
| NFR6 | Maintainability | Allow website content and features to be updated easily. |

---

## 7. System Design and UML Modelling

Object-oriented analysis and design principles were applied to understand the system requirements and model the interactions between users and system components.

The project documentation includes the following UML diagrams:

### 7.1 Use Case Diagrams

Illustrate the interactions between customers, administrators and the website system.

The diagrams cover:
- Customer interactions.
- Administrator operations.
- Product and service management.
- Quotation management.
- Authentication.
- Contact and feedback management.

### 7.2 Activity Diagrams

Activity diagrams represent the workflows of the major system modules.

The documented workflows include:

- Business and service management.
- Product catalogue and quotation requests.
- Authentication and quotation management.
- Contact and feedback management.

### 7.3 Class Diagram

The class diagram illustrates the proposed object-oriented structure and relationships between the main system entities.

The documented classes include:

- Admin
- User
- Product
- Quotation
- Feedback
- Testimonial
- FAQ
- ContactInfo

These diagrams provide a structured representation of the system architecture, responsibilities and relationships.

---

## 8. Website Navigation Structure

The proposed website includes the following main navigation sections:

1. Home
2. About Us
3. Products
4. Services
5. Quotation
6. Certificates
7. Contact Us

These sections are designed to help customers easily access the company's products, services and business information.

---

## 9. Project Documentation

The repository contains the project-related design and documentation materials.

The academic report covers:

- Client requirements and project scope.
- Functional and non-functional requirements.
- Use case diagrams.
- Detailed use case scenarios.
- Activity diagrams.
- Object-oriented class diagram.
- System design and project conclusion.

Refer to the `documentation/` directory for the project report and supporting documents.

---

## 10. Repository Structure

```text
Wood-Moon-Enterprises/
│
├── README.md
│
├── documentation/
│   ├── Project_Report.pdf
│   └── README.md
│
├── diagrams/
│   ├── use-case-diagrams/
│   ├── activity-diagrams/
│   ├── class-diagram/
│   └── README.md
│
├── system-design/
│   ├── business-management/
│   ├── quotation-management/
│   ├── authentication/
│   ├── contact-feedback/
│   └── README.md
│
├── images/
│   ├── website-screenshots/
│   ├── design-images/
│   └── README.md
│
└── source-code/
    └── README.md
```

*The folders above represent the recommended organization for the project materials. Add implementation files and screenshots as they become available.*

---

## 11. Future Improvements

Potential future enhancements include:

- Online product ordering and e-commerce functionality.
- Online payment integration.
- Improved quotation tracking.
- Advanced product search and filtering.
- Customer account dashboards.
- Automated email notifications.
- Enhanced analytics for administrators.
- Additional business management modules.

---

## 12. Project Team

Developed as a group academic project for the Object Oriented Design and Analysis module.

**Institution:** Sri Lanka Institute of Information Technology (SLIIT)

**Module:** SE 2012 – Object Oriented Design and Analysis

**Client:** Wood Moon Enterprises, Homagama, Sri Lanka.

---

## 13. Acknowledgements

We would like to acknowledge Wood Moon Enterprises for providing the opportunity to understand its business requirements and develop a proposed digital solution.

We also acknowledge the guidance and academic support provided throughout the SE 2012 project.

---

## 14. Disclaimer

This repository documents an academic website development project. Features and requirements described in this README are based on the project design and documentation. The presence of a feature in the requirements does not necessarily indicate that it has been fully implemented or deployed.

The project is intended for educational and portfolio purposes.
