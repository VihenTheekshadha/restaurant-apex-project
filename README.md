# 🍽️ Restaurant Prototype 1

A full-featured restaurant management system built entirely with Oracle APEX, designed to handle real-time restaurant operations across multiple devices.

This project demonstrates how far you can push APEX alone, delivering a seamless, multi-role, production-style workflow without external frameworks or APIs.

---

## 🚀 Overview

**Restaurant Prototype 1** is a standalone restaurant system that connects customers, kitchen staff, and servers through a unified application.

It supports real-time order processing, table management, kitchen coordination, and billing — all powered by a single Oracle database backend.

---

## ✨ Key Features

### 🧾 Customer Ordering Interface
- Interactive UI for customers to:
  - Browse menu
  - Customize orders
  - Select assigned table
- Designed with custom HTML, CSS, and JavaScript for enhanced UX

---

### 🍳 Kitchen Management Screen
- Real-time view of incoming orders
- Track order status:
  - Pending → Preparing → Served
- Instant updates across devices

---

### 🧑‍🍳 Waiter / Cashier Flow
- Manage active tables
- Monitor order progress
- Close orders and generate bills

---

### 🪑 Smart Table Allocation
- Handles multiple tables simultaneously
- Assigns and tracks table usage efficiently

---

### 📊 Management Dashboard
- Sales insights including:
  - Sales per day
  - Sales per category
  - Item performance
- Centralized control panel for menu management

---

### 🔐 Role-Based Access Control
Built using native authentication in Oracle APEX:
- Admin
- Cashier
- Waiter
- Kitchen staff

Each role has tailored access and responsibilities within the system.

---

## 🏗️ Architecture

- **Platform:** Oracle APEX (v24+)
- **Database:** Oracle Database (Oracle Cloud tested)
- **Backend Logic:** PL/SQL procedures & processes
- **Frontend Enhancements:**
  - Dynamic Actions
  - Custom JavaScript
  - HTML & CSS styling

No external frameworks or REST APIs everything is built natively within APEX.

---

## 🔄 Order Flow

```text
Customer → Place Order → Select Table → Kitchen → Served → Payment → Closed
```
## Screenshots
<img width="1897" height="916" alt="image" src="https://github.com/user-attachments/assets/a530babb-1bad-4f6c-8cf5-b3cd800c3a8c" />
<img width="1894" height="871" alt="image" src="https://github.com/user-attachments/assets/b58853fe-a4eb-4d53-b2a3-51ee2c48350d" />
