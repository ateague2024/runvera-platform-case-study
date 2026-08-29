# Runvera Platform Case Study

Runvera is a multi-tenant business platform I am building for service-based and product-based businesses that need more than a basic website or disconnected collection of tools.

The platform is designed to bring customer-facing websites, appointment booking, e-commerce, business management, staff access, and subscription-based software delivery into one system.

Runvera is currently in private development and pre-launch testing. It is not yet publicly available.

---

## Project Overview

Many small businesses rely on separate tools for:

- Websites
- Appointment booking
- Product sales
- Customer communication
- Staff access
- Order management
- Business settings
- Subscription billing

Runvera is being built to reduce that fragmentation by giving business owners a single platform for managing both their public presence and day-to-day operations.

The product supports different business models, including:

- Service-based businesses
- Businesses that offer both services and products
- Product-based businesses

---

## The Problem Runvera Solves

Small business owners often have to piece together multiple platforms that do not share the same data or workflow.

That can create problems such as:

- Re-entering business information across different tools
- Managing customers and orders in separate systems
- Paying for multiple disconnected services
- Switching between dashboards
- Difficulty maintaining a consistent brand
- Complicated setup for non-technical users

Runvera is designed to provide a more unified experience.

---

## My Role

I am the founder and primary developer of Runvera.

I have handled the project from product planning through implementation.

My responsibilities include:

- Defining the product concept
- Planning the application architecture
- Building the multi-tenant Flask application
- Designing onboarding and setup workflows
- Creating owner and staff permissions
- Developing booking and commerce features
- Building subscription and payment logic
- Creating business-facing dashboards
- Developing customer-facing business websites
- Designing database models and workflows
- Integrating Stripe
- Preparing the application for AWS deployment
- Testing and troubleshooting end-to-end behavior

---

## Core Product Capabilities

Runvera includes a broader feature set, but this public case study intentionally provides only a limited overview.

### Business Onboarding

Business owners can move through a guided setup process that collects the information needed to configure their account and public business presence.

### Owner Dashboard

Each business has access to a private dashboard for managing its operations and settings.

### Customer-Facing Business Site

The platform can generate a public-facing business website based on the selected business type, branding, and configuration.

### Multi-Tenant Structure

Runvera is designed so multiple independent businesses can operate within the same application while maintaining separate accounts, data, permissions, and public experiences.

### Subscription-Based Access

The platform is designed as a subscription SaaS product with access controlled by plan and account status.

---

## Technology Stack

### Backend

- Python
- Flask
- SQLAlchemy
- Jinja2

### Frontend

- HTML
- CSS
- JavaScript
- Bootstrap
- Responsive web design

### Database

- MySQL
- Relational data modeling
- Multi-tenant application workflows

### Integrations

- Stripe
- Payment and subscription workflows
- Webhook-based account status updates

### Cloud and Deployment

- AWS
- EC2
- Environment-based configuration
- Production server setup
- Domain and deployment planning

---

## High-Level Architecture

```text
Business Owner
      |
      v
Runvera Application
      |
      +---------------------------+
      |                           |
      v                           v
Private Business Dashboard   Public Business Site
      |                           |
      +-------------+-------------+
                    |
                    v
            Shared Application Layer
                    |
          +---------+---------+
          |                   |
          v                   v
     MySQL Database        Stripe
```

The application uses a shared platform architecture while keeping each business account and its data logically separated.

---

## Screenshots

### Marketing Homepage

![Runvera Marketing Homepage](runvera-homepage.png)

### Setup Wizard

![Runvera Setup Wizard](runvera-setup-wizard.png)

### Owner Dashboard

![Runvera Owner Dashboard](runver-owner-dashboard.png)

### Public Business Site

![Runvera Public Business Site](runvera-public-site.png)

---

## Design Goals

Runvera is being designed around several core goals:

- Keep setup simple for non-technical business owners
- Support different types of businesses
- Reduce dependence on disconnected tools
- Give owners one place to manage operations
- Provide a professional customer-facing website
- Support future growth without requiring a complete rebuild
- Keep business data separated by tenant
- Make important workflows understandable and manageable

---

## Challenges I Have Worked Through

### Multi-Tenant Application Design

The platform must support multiple businesses while ensuring each business only sees and manages its own information.

This affects:

- Database queries
- Permissions
- Dashboards
- Public pages
- Staff access
- Business configuration

### Flexible Business Types

A service business does not need the same workflow as a product-only business.

The platform has to support different combinations of:

- Booking
- Services
- Products
- Orders
- Staff
- Public content

without making the setup experience confusing.

### Subscription and Access Control

The application must respond correctly when an account is:

- Active
- In trial
- Past due
- Unpaid
- Canceled
- Inactive

This requires coordination between Stripe, application access, and business-facing messaging.

### Customer and Owner Experiences

Runvera serves two different audiences:

- Business owners managing operations
- Customers interacting with the public business site

Both sides need clear navigation and reliable workflows.

### Pre-Launch Testing

Because Runvera is not yet publicly launched, I am actively testing:

- Setup behavior
- Account access rules
- Payment failure scenarios
- Dashboard permissions
- Public-site behavior
- Logout and authentication flows
- Subscription gating
- Error handling

---

## What I Have Learned

Building Runvera has strengthened my experience in:

- SaaS product development
- Multi-tenant architecture
- Flask application design
- Database-driven business logic
- Role-based access control
- Subscription workflows
- Stripe integration
- Payment-state handling
- Business onboarding
- Dashboard development
- Production deployment planning
- Testing complex user flows
- Translating business needs into software

The project has also required me to think beyond individual features and focus on how the entire platform behaves as one product.

---

## Current Status

Runvera is currently in private development and pre-launch testing.

The platform is not yet publicly available.

Current work is focused on:

- Completing end-to-end testing
- Improving reliability
- Strengthening access controls
- Finalizing deployment readiness
- Preparing the product for initial users

---

## Repository Purpose

This repository is a limited public case study.

It is intended to demonstrate:

- The product concept
- My role in building the platform
- The technology stack
- The high-level architecture
- The type of business problem being solved
- The current development status

This repository does not include:

- Production source code
- Internal business logic
- Database models
- Detailed workflow rules
- Stripe configuration
- Webhook implementation
- Deployment configuration
- Environment variables
- Credentials
- Customer information
- Private platform administration tools
- Proprietary onboarding logic

---

## Proprietary Software Notice

Runvera is proprietary software owned by Teague Cloud & Code.

The production source code, internal architecture details, business logic, database structure, customer data, credentials, payment configuration, and deployment setup are private.

This repository does not grant permission to copy, reproduce, distribute, reverse engineer, or use Runvera’s proprietary features or branding.

---

## Developer

**Alphonso Teague**

Founder and Full-Stack Developer  
Teague Cloud & Code

- Website: [teaguecloudncode.com](https://www.teaguecloudncode.com)
- GitHub: [github.com/ateague2024](https://github.com/ateague2024)
- LinkedIn: [linkedin.com/in/alphonso-teague](https://www.linkedin.com/in/alphonso-teague)
