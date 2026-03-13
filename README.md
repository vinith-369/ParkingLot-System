# Parking Lot System (Low Level Design)

## Overview

This project implements a **Parking Lot Management System** using object-oriented design principles.
It supports **vehicle parking, ticket generation, unparking, and fee calculation** across multiple floors and spot types.

The system is designed to be **modular and extensible**, making it easy to add new vehicle types, parking spot types, or pricing strategies.

---

## Features

* Multi-floor parking lot support
* Multiple parking spot types (Car, Bike, Truck)
* Automatic parking ticket generation
* Vehicle unparking with fee calculation
* Nearest available spot allocation
* Extensible architecture for new vehicle types or fee strategies

---

## Core Components

### ParkingLot

Manages the entire parking lot including floors and tickets.

### ParkingFloor

Represents a parking floor and manages available parking spots.

### ParkingSpot

Represents an individual parking spot with its type and occupancy status.

### Ticket

Generated when a vehicle is parked and used during unparking.

### VehicleType

Enum representing supported vehicle types such as **Car, Bike, and Truck**.

### Fee Strategy

Handles parking fee calculation based on duration and vehicle type.

---

## UML Class Diagram

<img width="2029" height="1735" alt="parkinglot-class-diagram" src="https://github.com/user-attachments/assets/0228c73e-9c7b-41a4-ab47-6df32a50f881" />

---

## Design Patterns Used

* **Strategy Pattern** – for parking fee calculation
* **Factory Pattern** – for creating vehicles or parking spots
* **Singleton Pattern** – for managing the ParkingLot instance

---

## Example Usage

```java
ParkingLot lot = new ParkingLot();

lot.addFloor(new ParkingFloor());

Ticket ticket = lot.parkVehicle(new Car("KA-01-1234"));

lot.unparkVehicle(ticket.getId());
```

---

## Project Structure

```
ParkingLot-System
│
├── parkinglot/
├── parkingfloor/
├── parkingspot/
├── vehicletype/
├── fee/
└── ParkingLotDemo.java
```

---

## How to Extend

* Add new vehicle types in **vehicletype/**
* Add new pricing strategies in **fee/**
* Extend parking spot or floor classes for new functionality

---

## Purpose

This project was built to **practice Low Level Design (LLD)** concepts including object modeling, extensibility, and design patterns.
