# 🚗 Comic-Con Event Parking System ERD

![alt text](diagram-export-09-04-2026-22_44_57.png)

## 📌 Overview

This project models a **multi-zone parking management system** for a large event venue. It tracks vehicle entry/exit, parking allocation, reserved categories, sessions, and payments.

---

## 🧩 Core Entities

* **Vehicle & Categories**

  * `VEHICLE`, `VEHICLE_CATEGORY`, `ACCESS_CATEGORY`

* **Parking Structure**

  * `PARKING_ZONE`, `PARKING_LEVEL`, `PARKING_SPOT`, `SPOT_CATEGORY`

* **Parking Flow**

  * `PARKING_TICKET`, `PARKING_SESSION`

* **Payments & Pricing**

  * `PAYMENT`, `PARKING_RATE_RULE`

---

## 🔗 Key Relationships

* One vehicle category → many vehicles
* One vehicle → many parking sessions
* One parking zone → many levels → many spots
* One spot → many sessions (over time)
* One session → one ticket and one payment

---

## ⚙️ Key Features

* Supports multiple vehicle types (Bike, Car, SUV, EV)
* Handles special access (VIP, Staff, Exhibitors, Cosplayers)
* Tracks entry and exit timestamps via parking sessions
* Allocates parking spots based on category and availability
* Supports reserved and EV-enabled parking spots
* Calculates parking fees using rate rules
* Tracks real-time parking availability

---

## 🧠 Design Highlights

* **Normalized structure** with separate entities for zones, levels, and spots
* **Parking sessions** store complete lifecycle (entry → exit)
* **Reusable parking spots** across multiple sessions
* **Flexible pricing model** using rate rules

---

## ✅ Use Cases Covered

* Track vehicles entering/exiting the venue
* Assign and manage parking spots
* Identify currently parked vehicles
* Handle reserved parking categories
* Calculate and record parking payments

---

## 📊 Relationship Summary

```
VEHICLE_CATEGORY (1) → (M) VEHICLE  
VEHICLE (1) → (M) PARKING_SESSION  
PARKING_ZONE (1) → (M) PARKING_LEVEL → (M) PARKING_SPOT  
PARKING_SPOT (1) → (M) PARKING_SESSION  
PARKING_SESSION (1) → (1) PAYMENT  
```
