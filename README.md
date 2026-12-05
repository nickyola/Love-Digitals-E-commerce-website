
# LoveDigitals Importation Hub

<p align="center">
  <strong>A modern, full-stack e-commerce platform engineered for seamless digital commerce.</strong>
</p>

<p align="center">
  <a href="https://lovedigitals.online">🌐 Live Website</a> ·
  <a href="#project-overview">Project Overview</a> ·
  <a href="#product-showcase">Product Showcase</a> ·
  <a href="#technology-stack">Technology Stack</a> ·
  <a href="#system-architecture">System Architecture</a> ·
  <a href="#project-documentation">Documentation</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-Build_Tool-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-Framework-000000?logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonaws&logoColor=white" alt="AWS" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Paystack-Payments-00C3F7" alt="Paystack" />
  <img src="https://img.shields.io/badge/Cloudinary-Media_Storage-3448C5?logo=cloudinary&logoColor=white" alt="Cloudinary" />
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

---

## Table of Contents

| No. | Section |
|:---:|---|
| 01 | [Project Overview](#project-overview) |
| 02 | [Project Motivation](#project-motivation) |
| 03 | [Product Showcase](#product-showcase) |
| 04 | [Key Features](#key-features) |
| 05 | [Technology Stack](#technology-stack) |
| 06 | [System Architecture](#system-architecture) |
| 07 | [Deployment and Infrastructure](#deployment-and-infrastructure) |
| 08 | [Security](#security) |
| 09 | [Project Documentation](#project-documentation) |
| 10 | [Future Development](#future-development) |
| 11 | [Live Application](#live-application) |
| 12 | [Author's Note](#authors-note) |

---

## Project Overview

**LoveDigitals Importation Hub** is a full-stack e-commerce platform I designed, developed and deployed to provide customers with a convenient way to discover products, shop online, manage orders and make payments.

The platform combines a retail shopping experience with the technical foundation for a broader multi-vendor marketplace.

Built with React and Vite on the frontend, Node.js and Express on the backend, and MongoDB for data management, the application is deployed on AWS infrastructure and integrates services for payment processing, authentication, media storage and real-time communication.

Beyond the shopping experience, the project demonstrates the engineering involved in building and maintaining a production web application — from frontend development and backend architecture to cloud infrastructure, deployment automation, security and monitoring.

My goal was to build a practical, scalable foundation that can support a growing online shopping business while delivering a smooth and responsive customer experience.

---

## Project Motivation

I wanted to build something beyond another ordinary e-commerce website.

The idea was to create a platform with its own identity, a responsive shopping experience and practical features that make online shopping easier for customers.

More importantly, I wanted to take an idea through the complete software development lifecycle — from planning and architecture to implementation, deployment and production troubleshooting.

The development process challenged me across several areas of software engineering, including:

- Frontend engineering and responsive interface development.
- Backend development and REST API design.
- Database architecture and data modelling.
- Authentication and application security.
- Payment gateway and wallet integration.
- Real-time communication.
- Cloud infrastructure and AWS deployment.
- CI/CD automation.
- Production monitoring and troubleshooting.
- Technical documentation and maintenance.

From the initial stages of development to deploying the application, this project has been a practical journey of learning, engineering, problem-solving and turning an idea into a working product.

---

## Product Showcase

The following screenshots showcase key areas of the LoveDigitals Importation Hub application, including the customer storefront, product catalogue, shopping experience and administrative environment.

### 1. Storefront and Homepage

<p align="center">
  <img src="docs/Home.jpeg" alt="LoveDigitals Importation Hub homepage" width="100%" />
</p>

The customer-facing homepage introduces the store, highlights featured products and provides navigation into the shopping experience.

### 2. Product Categories

<p align="center">
  <img src="docs/Category.jpeg" alt="LoveDigitals product categories" width="100%" />
</p>

A structured category experience that helps customers discover products and navigate the catalogue.

### 3. Product Catalogue

<p align="center">
  <img src="docs/Products.jpeg" alt="LoveDigitals product catalogue" width="100%" />
</p>

The product catalogue presents available products and supports product discovery across the store.

### 4. Shopping Cart

<p align="center">
  <img src="docs/Cart.jpeg" alt="LoveDigitals shopping cart and order summary" width="100%" />
</p>

The shopping cart provides customers with an organised view of selected products and their order summary before checkout.

### 5. Administrative Dashboard

<p align="center">
  <img src="docs/Admin.jpeg" alt="LoveDigitals administrative dashboard" width="100%" />
</p>

The administrative dashboard provides an overview of important store operations and management activities.

### 6. Customer Management

<p align="center">
  <img src="docs/Customers.jpeg" alt="LoveDigitals customer management interface" width="100%" />
</p>

Administrative customer management functionality for viewing and managing customer records.

### 7. Store Settings

<p align="center">
  <img src="docs/Settings.jpeg" alt="LoveDigitals administrative settings interface" width="100%" />
</p>

The administrative settings area provides configuration options for managing the application.

---

## Key Features

### Customer Experience

- User registration and email OTP verification.
- Google authentication.
- Secure login and password recovery.
- Product browsing and category navigation.
- Product search and detailed product views.
- Shopping cart and wishlist.
- Order placement and order tracking.
- Customer wallet.
- Payment processing and verification.
- Notifications and customer support.
- Customer profile and address management.

### Payment and Wallet System

- Paystack payment integration.
- Wallet creation and funding.
- Wallet balance verification.
- Wallet-based order checkout.
- Transaction history.
- Administrative wallet management.
- Refund processing through supported payment methods.
- Payment webhook signature verification.
- Transaction safeguards and idempotency handling.

**Production testing:** The payment and wallet routes and flows have been tested end-to-end in the production environment.

### Administration

The administrative functionality provides tools for managing important platform operations, including:

- Administrative dashboard.
- Product and category management.
- Customer management.
- Order management.
- Cancellation and refund management.
- Wallet administration.
- Reports and activity records.
- Store settings.
- Customer support management.

### Real-Time Communication

- Socket.IO integration.
- Real-time messaging infrastructure.
- Online-user tracking.
- Customer and administrator communication.

---

## Technology Stack

The platform uses a combination of frontend, backend, database, cloud and third-party technologies.

### Frontend

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
</p>

- React
- Vite
- JavaScript
- CSS
- React Router DOM
- React Context API
- React Icons

### Backend and Database

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Mongoose-880000" alt="Mongoose" />
</p>

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- REST API architecture

### Authentication, Payments and Integrations

<p>
  <img src="https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Google_OAuth-4285F4?logo=google&logoColor=white" alt="Google OAuth" />
  <img src="https://img.shields.io/badge/Paystack-00C3F7" alt="Paystack" />
  <img src="https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white" alt="Cloudinary" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Nodemailer-22A699" alt="Nodemailer" />
  <img src="https://img.shields.io/badge/Mailtrap-Testing-22A699" alt="Mailtrap" />
</p>

- JSON Web Tokens (JWT)
- bcryptjs
- Google OAuth
- Paystack
- Cloudinary
- Socket.IO
- Nodemailer
- Mailtrap for email testing

### Cloud Infrastructure and DevOps

<p>
  <img src="https://img.shields.io/badge/AWS_EC2-FF9900?logo=amazonec2&logoColor=white" alt="AWS EC2" />
  <img src="https://img.shields.io/badge/AWS_VPC-232F3E?logo=amazonaws&logoColor=white" alt="AWS VPC" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/PM2-2B037A" alt="PM2" />
  <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Certbot-003A70" alt="Certbot" />
  <img src="https://img.shields.io/badge/Datadog-632CA6?logo=datadog&logoColor=white" alt="Datadog" />
</p>

- Amazon Web Services (AWS)
- EC2
- Virtual Private Cloud (VPC)
- Security Groups
- Ubuntu
- Nginx
- PM2
- Git and GitHub
- GitHub Actions
- SSH-based server deployment
- MobaXterm
- Certbot and Let's Encrypt
- Datadog

### SEO and Search Visibility

<p>
  <img src="https://img.shields.io/badge/Google_Search_Console-458CF5?logo=googlesearchconsole&logoColor=white" alt="Google Search Console" />
  <img src="https://img.shields.io/badge/XML-Sitemap-orange" alt="XML Sitemap" />
  <img src="https://img.shields.io/badge/SEO-Technical_SEO-4285F4" alt="Technical SEO" />
</p>

- Search engine metadata.
- Canonical URL configuration.
- Open Graph metadata.
- `robots.txt`.
- `sitemap.xml`.
- Google Search Console.

### Technology Summary

| Area | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JWT, bcryptjs, Google OAuth |
| Payments | Paystack |
| Media Storage | Cloudinary |
| Real-Time Communication | Socket.IO |
| Email | Nodemailer, Mailtrap for testing |
| Cloud | AWS EC2, VPC, Security Groups |
| Server | Ubuntu, Nginx, PM2 |
| CI/CD | GitHub Actions |
| SSL | Certbot, Let's Encrypt |
| Monitoring | Datadog |
| Version Control | Git, GitHub |
| SEO | Google Search Console, metadata, robots.txt, sitemap.xml |

---

## System Architecture

LoveDigitals Importation Hub follows a client-server architecture in which the frontend communicates with the backend through secure HTTP API requests.

The production environment separates the frontend and backend across dedicated AWS EC2 instances, while MongoDB Atlas provides managed database hosting.

### Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React and Vite | User interface and client-side application |
| Frontend Hosting | AWS EC2 and Nginx | Frontend hosting and delivery |
| Backend | Node.js and Express | Business logic and API operations |
| Backend Hosting | AWS EC2 and PM2 | Backend hosting and process management |
| Database | MongoDB Atlas | Application data storage |
| Authentication | JWT and Google OAuth | User identity and access |
| Payments | Paystack | Payment processing |
| Media Storage | Cloudinary | Image and media management |
| Real-Time Services | Socket.IO | Real-time communication |
| CI/CD | GitHub Actions | Automated deployment workflows |

### High-Level Architecture Diagram

```mermaid
flowchart TD
    A[Customer / Administrator] --> B[React + Vite Frontend]
    B --> C[HTTPS API Requests]
    C --> D[Node.js + Express Backend]

    I[AWS EC2 - Frontend] --> K[Nginx]
    K --> B

    J[AWS EC2 - Backend] --> L[PM2]
    L --> D

    D --> E[(MongoDB Atlas)]
    D --> F[Paystack]
    D --> G[Cloudinary]
    D --> H[Socket.IO]

    M[GitHub Repository] --> N[GitHub Actions]
    N --> I
    N --> J
```

### Architecture Overview

- The frontend provides the customer and administrative interfaces.
- Nginx serves the frontend application from the frontend EC2 environment.
- The frontend communicates with the backend through HTTPS API requests.
- Express handles application logic, authentication, payments and other backend operations.
- MongoDB Atlas stores application data.
- Paystack handles payment processing.
- Cloudinary manages product images and other media assets.
- Socket.IO supports real-time communication.
- PM2 manages the backend application process.
- GitHub Actions automates the configured deployment workflows.

---

## Deployment and Infrastructure

The application is deployed on Amazon Web Services (AWS).

The production environment uses separate EC2 instances for the frontend and backend, allowing both application components to run independently.

### Production Infrastructure

The production setup includes:

- AWS EC2 instances.
- Custom VPC and Security Group configuration.
- Ubuntu server environments.
- Nginx for frontend delivery and server configuration.
- PM2 for backend process management.
- MongoDB Atlas for database hosting.
- Domain and DNS configuration.
- HTTPS using Let's Encrypt SSL certificates.
- GitHub Actions for automated deployment workflows.

### Production URLs

| Component | URL |
|---|---|
| Live Website | [https://lovedigitals.online](https://lovedigitals.online) |
| Backend API | [https://api.lovedigitals.online](https://api.lovedigitals.online) |

### Deployment Workflow

The deployment process includes:

1. Preparing the frontend production build.
2. Configuring the AWS server environments.
3. Deploying the frontend application.
4. Deploying and running the backend API.
5. Connecting the backend to MongoDB Atlas.
6. Configuring domain names and DNS records.
7. Setting up HTTPS certificates.
8. Managing the backend process with PM2.
9. Configuring GitHub Actions workflows for deployment.
10. Verifying the production application and its integrations.

### CI/CD Automation

GitHub Actions is used to automate configured frontend and backend deployment workflows.

The workflows support:

- Frontend production builds.
- Deployment of frontend build files to the frontend EC2 environment.
- Backend deployment through SSH.
- Updating the backend application on the server.
- Restarting the backend process with PM2.

This reduces the need to manually repeat deployment steps whenever changes are ready for production.

---

## Security

Security considerations were incorporated throughout the development of LoveDigitals Importation Hub.

Some of the implemented measures include:

- Password hashing with bcryptjs.
- JWT-based authentication.
- Protected application routes.
- Administrator access controls.
- Email verification.
- Password recovery verification.
- Helmet security middleware.
- Environment-based secret management.
- Paystack webhook signature verification.
- Payment verification and idempotency safeguards.

The backend is responsible for enforcing access permissions on protected operations. Frontend route protection complements these backend controls.

Security remains an ongoing responsibility as the platform evolves and additional functionality is introduced.

---

## Project Documentation

The technical documentation for LoveDigitals Importation Hub is organized into ten chapters.

Each chapter covers a specific part of the planning, architecture, implementation, deployment or maintenance process.

**Select any chapter below to open its full documentation.**

| Chapter | Documentation | Link |
|:---:|---|---|
| 01 | Project Overview | [Read Chapter 01](docs/01-project-overview.md) |
| 02 | Business Requirements and Functional Features | [Read Chapter 02](docs/02-business-requirements.md) |
| 03 | System Architecture and Technology Stack | [Read Chapter 03](docs/03-system-architecture.md) |
| 04 | Frontend Architecture and Responsive Design | [Read Chapter 04](docs/04-frontend-architecture.md) |
| 05 | Backend Architecture and API Structure | [Read Chapter 05](docs/05-backend-architecture.md) |
| 06 | Database Architecture and Data Models | [Read Chapter 06](docs/06-database-architecture.md) |
| 07 | Authentication, Authorisation and Security | [Read Chapter 07](docs/07-authentication-and-security.md) |
| 08 | Payments, Wallet System and Refund Management | [Read Chapter 08](docs/08-payment-and-wallet.md) |
| 09 | Deployment, AWS Infrastructure and CI/CD | [Read Chapter 09](docs/09-deployment-and-infrastructure.md) |
| 10 | SEO, Search Visibility and Maintenance | [Read Chapter 10](docs/10-seo-and-maintenance.md) |

### Documentation Navigation

| Explore | Documentation |
|---|---|
| Start here | [Chapter 01 — Project Overview](docs/01-project-overview.md) |
| Understand the architecture | [Chapter 03 — System Architecture](docs/03-system-architecture.md) |
| Explore the frontend | [Chapter 04 — Frontend Architecture](docs/04-frontend-architecture.md) |
| Understand the backend | [Chapter 05 — Backend Architecture](docs/05-backend-architecture.md) |
| Explore the database | [Chapter 06 — Database Architecture](docs/06-database-architecture.md) |
| Review payment implementation | [Chapter 08 — Payments and Wallet](docs/08-payment-and-wallet.md) |
| Explore deployment | [Chapter 09 — AWS Infrastructure](docs/09-deployment-and-infrastructure.md) |

---

## Future Development

LoveDigitals Importation Hub is designed with room for further expansion.

Some of the areas I intend to develop include:

### Multi-Vendor Marketplace

- Fully operational seller experience.
- Seller registration, verification and approval.
- Seller dashboards.
- Seller product management workflows.
- Seller order and earnings management.

### China Sourcing and Preorder Marketplace

One of the broader business goals behind LoveDigitals Importation Hub is to make shopping from China easier for Nigerians.

The long-term vision includes:

- Expanded China sourcing and preorder capabilities.
- Integration with Nigerian preorder agents operating in China.
- Access to product sourcing opportunities at competitive prices.
- A more convenient process for Nigerians who want to purchase products from Chinese marketplaces.

These features represent the platform's future direction and are not presented as fully operational functionality in the current retail application.

---

## Live Application

Explore the deployed application:

<p align="center">
  <a href="https://lovedigitals.online">
    <strong>🌐 Visit LoveDigitals Importation Hub</strong>
  </a>
</p>

| Component | Link |
|---|---|
| Live Website | [https://lovedigitals.online](https://lovedigitals.online) |
| Backend API | [https://api.lovedigitals.online](https://api.lovedigitals.online) |
| GitHub Repository | [LoveDigitals Importation Hub](https://github.com/nickyola/Love-Digitals-E-commerce-website) |

---

## Author's Note

Building LoveDigitals Importation Hub has been a major part of my growth as a software engineer.

From designing the interface and developing the backend to integrating payments, configuring AWS infrastructure, implementing deployment automation and troubleshooting production issues, every stage challenged me to think critically and improve my engineering skills.

It was not always easy. There were debugging sessions, unexpected errors, infrastructure challenges and moments when I had to step back, rethink an approach and rebuild.

But I kept learning, improving and pushing forward until the idea became a live application.

This project represents my practical experience across:

- Full-stack software development.
- Backend engineering and API design.
- Database architecture.
- Cloud engineering and AWS infrastructure.
- DevOps and CI/CD automation.
- Application security.
- Production deployment and maintenance.

Most importantly, it represents what is possible when an idea is supported by curiosity, consistency, determination and the willingness to keep learning.

---

<p align="center">
  <strong>LoveDigitals Importation Hub</strong>
</p>

<p align="center">
  <em>Built with determination, patience and plenty of debugging. 😂</em>
</p>

<p align="center">
  <strong>LoveDigitals — Where Innovation Meets Engineering.</strong>
</p>

<p align="center">
  <a href="#table-of-contents">↑ Back to Top</a>
</p>
