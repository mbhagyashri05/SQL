# 🐾 Pet Spa Management System – `PetSpa`

A MySQL-based relational database designed for managing operations at a **Pet Spa**. This system handles client and pet records, staff details, pet types, and appointment tracking for grooming, bathing, and other spa services.

---

## 🧼 Overview

The `PetSpa` schema is designed to support a typical pet spa or grooming salon. It includes:

- **Owner management**: Customer contact info
- **Pet records**: Names, types, and ages of pets
- **Pet types**: Species classification (e.g., dog, cat)
- **Staff**: Groomers, vets, and other specialists
- **Visits**: Appointment details and services provided


---

## 🗃️ Schema Overview

### 1. `Owner`
Stores customer information.

| Column     | Type         | Description            |
|------------|--------------|------------------------|
| owner_id   | INT (PK)     | Unique ID              |
| name       | VARCHAR(100) | Full name              |
| phone      | VARCHAR(15)  | Contact number         |
| address    | VARCHAR(255) | Home address           |

---

### 2. `PetType`
Defines types/species of pets.

| Column     | Type         | Description              |
|------------|--------------|--------------------------|
| type_id    | INT (PK)     | Unique ID                |
| type_name  | VARCHAR(50)  | E.g., Dog, Cat, Rabbit   |

---

### 3. `Pet`
Information about pets registered at the spa.

| Column        | Type         | Description                           |
|---------------|--------------|---------------------------------------|
| pet_id        | INT (PK)     | Unique ID                             |
| name          | VARCHAR(100) | Pet's name                            |
| date_of_birth | DATE         | Date of birth                         |
| type_id       | INT (FK)     | References `PetType(type_id)`         |
| owner_id      | INT (FK)     | References `Owner(owner_id)`          |

**Constraints:**
- `type_id`: ON UPDATE CASCADE, ON DELETE RESTRICT  
- `owner_id`: ON UPDATE CASCADE, ON DELETE CASCADE

---

### 4. `Vet` *(or Staff)*
Pet spa employees such as groomers, therapists, or vets.

| Column          | Type         | Description                       |
|-----------------|--------------|-----------------------------------|
| vet_id          | INT (PK)     | Unique staff ID                   |
| name            | VARCHAR(100) | Staff name                        |
| specialization  | VARCHAR(100) | E.g., Grooming, Vet, Massage      |

---

### 5. `Visit`
Tracks appointments or visits to the pet spa.

| Column      | Type     | Description                          |
|-------------|----------|--------------------------------------|
| visit_id    | INT (PK) | Unique visit ID                      |
| pet_id      | INT (FK) | References `Pet(pet_id)`             |
| vet_id      | INT (FK) | References `Vet(vet_id)`             |
| visit_date  | DATE     | Date of appointment                  |
| description | TEXT     | Notes about the visit or services    |

**Constraints:**
- `pet_id`: ON UPDATE CASCADE, ON DELETE CASCADE  
- `vet_id`: ON UPDATE CASCADE, ON DELETE SET NULL

---

## 🔧 Setup Instructions

### Requirements

- MySQL Server
- MySQL Workbench or CLI
