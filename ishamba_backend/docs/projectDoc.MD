# 🌱 iShamba Project – Developer Documentation

## 📖 Table of Contents

1. [Overview](#overview)
2. [Technology Stack](#technology-stack)
3. [System Architecture](#system-architecture)
4. [Setup Instructions](#setup-instructions)

   * [Backend (Django)](#backend-setup)
   * [Frontend (React.js)](#frontend-setup)
   * [Mobile App (Flutter)](#mobile-app-setup)
5. [API Documentation](#api-documentation)

   * [Authentication](#authentication)
   * [Farmers](#farmers)
   * [Vendors](#vendors)
   * [Payments](#payments)
   * [Reviews](#reviews)
6. [Features](#features-summary)
7. [Security](#security-considerations)
8. [Roadmap](#roadmap)
9. [Contributing](#contributing)
10. [License](#license)

---

## 🌍 Overview

**iShamba** is a digital marketplace connecting **smallholder farmers** and **vendors** to directly buy and sell agricultural produce.

This project aligns with **SDG2: Zero Hunger**, focusing on:

* Improved food accessibility
* Reduced post-harvest waste
* Digital inclusion for rural communities

---

## ⚙️ Technology Stack

* **Backend:** Django REST Framework
* **Database:** PostgreSQL
* **Frontend Web:** React.js
*
* **Payments:** M-Pesa API (extensible to Airtel Money & banks)
* **Offline Access:** SMS/USSD via Africa’s Talking
* **Deployment:** Docker containers on AWS/Heroku

---

## 🏗️ System Architecture

* **Backend** → Provides RESTful APIs for authentication, product listings, orders, payments, and reviews.
* **Frontend (Web & Mobile)** → Consumes APIs, delivering a responsive user interface.
* **Offline-first** → USSD/SMS fallback for areas with poor internet connectivity.
* **Payments** → Secure mobile money integrations with M-Pesa.

---


---

## 🧩 Core Pages & Components 

### Pages

* Home → Landing page with featured products
* Login/Register → User authentication
* Marketplace → Browse products with filters/search
* Orders → Manage placed/received orders
* Payments → Initiate & track payments
* Reviews → Submit & view feedback

### Components

* Navbar → Navigation with login/register buttons
* Footer → Contact info & links
* ProductCard → Displays product details
* ReviewCard → Shows ratings & comments

---

## ✅ Features Summary

* Role-based access control (farmer, vendor, admin)
* Product listings & marketplace browsing
* Secure M-Pesa payments
* SMS/USSD fallback for offline users
* Ratings & reviews system
* Analytics dashboard
* Responsive UI (mobile-first)
* Farmer/vendor dashboards with analytics
* Product listing & filtering
* Order placement & management
* Secure payment integration (M-Pesa API)
* Review system

---

## 🔒 Security Considerations

* JWT/OAuth2 authentication
* HTTPS enforced in production
* Encrypted data at rest & transit
* Regular backups & audit logs

---

## 🗺️ Roadmap

* Add **real-time chat & notifications**
* Expand payments (Airtel, bank integrations)
* Integrate **logistics & delivery tracking**
* Add **consumer marketplace**
* Localization (Swahili, local languages)
* Support progressive web app (PWA) for offline access


