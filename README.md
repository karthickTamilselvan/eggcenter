# Egg Center Management Application

## Overview

The Egg Center Management Application is a web-based platform designed to digitize and streamline the daily operations of an egg distribution business. The application enables sellers and administrators to manage inventory, sales, customer collections, tray tracking, expenses, reconciliations, and reporting from a centralized system.

The solution aims to replace manual record-keeping methods, improve operational visibility, reduce reconciliation errors, and provide real-time business insights. The application is planned as a responsive web application with future support for mobile installations and offline synchronization.

---

# Objectives

* Digitize daily egg center operations.
* Manage seller inventory and stock movements.
* Track customer purchases, credits, and tray balances.
* Simplify seller day-end reconciliation.
* Provide comprehensive reporting and analytics.
* Enable SMS notifications for customer transactions.
* Support multilingual usage (English, Tamil, Tanglish).

---

# User Roles

## Seller

Sellers are responsible for daily sales operations, customer management, collections, inventory handling, expense tracking, and day closing activities.

## Admin

Administrators are responsible for user management, pricing, expense category management, reconciliation, reporting, and overall system administration.

---

# Functional Requirements

## 1. Day Opening

### Description

A seller starts the day by collecting stock from the Egg Center.

### Activities

* Load egg inventory.
* Load Color Trays inventory.
* Load SE Trays inventory.
* Record opening stock allocation.

### Business Rules

* Seller cannot start the day without loading stock.
* Seller can only have one active day open at a time.

---

## 2. Customer Management

### Area Management

* Select existing area.
* Create a new area if it does not exist.

### Customer Creation

* Create customer profile.
* Associate customer with an area.
* Store customer contact information.

### Business Rules

* New customers and areas can only be created while the seller's day is open.

---

## 3. Sales Management

### New Customer Sales

#### Data Entry

* Customer Details
* Number of Eggs Sold
* Color Trays Issued
* SE Trays Issued
* Amount Received

#### System Functions

* Calculate total bill amount.
* Record payment.
* Calculate customer credit if payment is partial.
* Generate invoice.
* Send SMS notification to customer and owner.

### Existing Customer Sales

#### Additional Features

* Display outstanding customer credit.
* Display tray balances.
* Update customer balances after sale.

### Sales with Collection

A seller can perform sales and collections in a single transaction.

#### Additional Inputs

* Returned Color Trays
* Returned SE Trays
* Damaged Color Trays
* Damaged SE Trays
* Credit Amount Collected

#### System Functions

* Update tray balances.
* Update credit balances.
* Generate consolidated invoice.
* Send SMS notification.

---

## 4. Collection Management

### Tray Collection

#### Data Entry

* Returned Color Trays
* Returned SE Trays
* Damaged Color Trays
* Damaged SE Trays

#### System Functions

* Update tray balances.
* Record damages.
* Generate receipt.

### Credit Collection

#### Data Entry

* Amount Collected

#### System Functions

* Update customer credit balance.
* Generate collection receipt.
* Send SMS notification.

---

## 5. Expense Management

### Description

Sellers can record expenses incurred during daily operations.

### Data Entry

* Expense Category
* Amount
* Remarks / Reason

### System Functions

* Record expense transaction.
* Update seller cash-in-hand.
* Include expense in reconciliation.

### Business Rules

* Seller can record expenses throughout the day.
* Expense amount can exceed collection amount.

---

## 6. Inventory Management

### Stock Top-Up

Sellers may return to the Egg Center during the day to obtain additional stock.

#### Data Entry

* Additional Eggs Taken
* Additional Color Trays Taken
* Additional SE Trays Taken

#### System Functions

* Update seller inventory.
* Update Egg Center inventory.

### Stock Return

#### Data Entry

##### Trays

* Returned Color Trays
* Returned SE Trays
* Damaged Color Trays
* Damaged SE Trays

##### Eggs

* Damaged Eggs Count

##### Amount

* Cash Returned

#### System Functions

* Update inventory balances.
* Update cash balances.
* Update reconciliation records.

---

## 7. Day Closing

### Description

Seller completes reconciliation and closes the day.

### Data Entry

#### Tray Information

* Returned Color Trays
* Returned SE Trays
* Damaged Color Trays
* Damaged SE Trays

#### Egg Information

* Damaged Egg Count

#### Financial Information

* Cash Handed Over

### System Functions

* Perform inventory reconciliation.
* Perform financial reconciliation.
* Generate day closing summary.
* Close seller day.

### Business Rules

* Day cannot be reopened once closed.
* Reconciliation must pass before closure.
* Seller must receive successful closure confirmation.

---

# Admin Functions

## User Management

### Features

* Create User
* Edit User
* Activate User
* Suspend User
* Reset Password

---

## Pricing Management

### Features

* Set Daily Egg Price
* Update Daily Egg Price
* View Price History

### Business Rules

* All price changes must be audit logged.

---

## Expense Category Management

### Description

Admin can manage expense categories available to sellers.

### Features

* Create Expense Category
* Edit Expense Category
* Activate Expense Category
* Deactivate Expense Category
* View Expense Categories

### Default Categories

* Tea
* Food
* Fuel
* Police
* Others

### Business Rules

* Only active categories are available to sellers.
* Used categories cannot be deleted.
* Historical transactions retain category references.
* All changes are audit logged.

---

## Reconciliation Management

### Features

* View Seller Reconciliation
* Adjust Transactions
* Correct Inventory Records
* Correct Customer Balances

### Business Rules

* Any adjustment impacting customer credit balances must notify the customer via SMS and/or Email.

---

## Reporting

### Features

* View Reports
* Filter Reports
* Export to PDF
* Export to Excel

### Reports

#### Sales Reports

* Daily Sales Report
* Seller Sales Report
* Customer Sales Report
* Area-wise Sales Report

#### Collection Reports

* Credit Collection Report
* Tray Collection Report

#### Financial Reports

* Customer Ledger
* Outstanding Credit Report
* Expense Report
* Seller Reconciliation Report

#### Inventory Reports

* Egg Inventory Report
* Tray Inventory Report
* Damaged Eggs Report
* Damaged Tray Report

---

# Notifications

## Sales Notifications

Sent to:

* Customer
* Egg Center Owner

Contents:

* Bill Amount
* Amount Paid
* Outstanding Credit
* Tray Information

## Collection Notifications

Sent to:

* Customer
* Egg Center Owner

Contents:

* Amount Collected
* Tray Collection Details
* Remaining Balance

## Reconciliation Notifications

Sent when an admin updates transactions that impact customer balances.

---

# Business Rules

## Seller Rules

1. Seller cannot start the day without stock allocation.
2. Seller cannot sell beyond available stock.
3. Seller can record expenses at any time.
4. Seller can request stock top-ups at any time.
5. Seller cannot reopen a closed day.
6. Seller can create customers only during an active day.
7. Successful reconciliation is required for day closure.
8. Seller must receive closure confirmation before ending the day.

## Admin Rules

1. Customer-impacting adjustments must notify customers.
2. Price changes must be audit logged.
3. Expense category changes must be audit logged.

---

# Non-Functional Requirements

## Platform

* Responsive Web Application
* Mobile-Friendly Interface

## Future Scope

* Android Application
* iOS Application

## Language Support

* English
* Tamil
* Tanglish

## Offline Support

* Offline transaction recording
* Automatic synchronization when internet becomes available
* Conflict resolution during synchronization

## Integrations

### SMS Gateway

Support notifications for:

* Sales Transactions
* Collections
* Balance Updates
* Reconciliation Adjustments

## Security

* User Authentication
* Role-Based Access Control
* Audit Logging
* Secure Data Storage

## Performance

* Support multiple concurrent sellers.
* Near real-time transaction processing.
* Fast report generation.

---

# Future Enhancements

* Online Customer Ordering
* Payment Gateway Integration
* Accounting Software Integration
* Customer Mobile Application
* GPS-based Seller Tracking
* WhatsApp Notifications
* Customer Statements and Account Summaries

---

# Assumptions

* Egg prices are maintained centrally by the administrator.
* Customer mobile number is mandatory for SMS communication.
* Sellers may operate in areas with intermittent internet connectivity.
* SMS gateway provider will be finalized during implementation.
