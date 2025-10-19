**MVP**

## 1. Architecture & Data

### 1.1 Deployment Diagram
<img width="600" height="500" alt="Deploy" src="https://github.com/user-attachments/assets/5f2cc5d1-9002-493f-b293-2791155dceec" />

- We added the new tables from the models.py files and change de scrapping API to the openAI API

### 1.2 Component Diagram
<img width="586" height="671" alt="Componentes" src="https://github.com/user-attachments/assets/99b55e83-13c0-449f-95bc-4484240a06cb" />

- The system is divided into two main modules: Properties and Accounts, which interact to manage property listings, user authentication, and access control. 
The Properties module handles property creation, media management, and map integration. It connects with the Properties DB.The Accounts module manages user authentication, roles, notifications, favorites, and owner contact. It interacts with the Users DB to validate user data and permissions.Both modules are linked: Properties requires user authentication from Accounts for CRUD operations, ensuring that only admins or owners can manage listings.
The Role Control component enforces restrictions defined in the functional requirements (FR-03, FR-17), maintaining security and proper data access, other connections are made in the same component or are the exact FR.

### 1.3 Data Model


<img width="500" height="400" alt="Data Model" src="https://github.com/user-attachments/assets/5d08e444-ba55-4f71-aeb5-ccaf512ecdd9" />

- The data model was updated to include the entities ContactMessage and Favorite, establishing explicit relationships between User and Property for contact requests and saved properties.
Additional foreign key relations were defined between Property and MediaProperty, and between User and Property (as owner).
These changes ensure full alignment with the system’s functional requirements (FN-10, FN-11, FN-17, FN-23, FN-24). We also changed the main structure because we had to make some big changes in the models after the properties information extraction.

# 2. Brand Manual

### 2.1 Logo
<img width="300" height="300" alt="InmoFinder Logo" src="https://github.com/user-attachments/assets/933e73fc-b702-4276-81af-02dddefd3a59" />

### 2.2 Slogan
“Todo el mercado inmobiliario, en un solo clic.”

### 2.3 Color Pallete
<img width="1221" height="117" alt="Color Pallete" src="https://github.com/user-attachments/assets/abc55901-784e-4421-a160-acba9f925538" />

## 3. Repository
This is the [link](https://github.com/Alejoarteaga17/InmoFinder) to our repository

## 4. Video 

Here it is the [Video link.](https://youtu.be/SLhm112f2_k)

## 5. Project management

Our project management can be seen in the [weeklies](https://github.com/Alejoarteaga17/InmoFinder/wiki/Weeklies) reports and here the [retrospective](https://github.com/Alejoarteaga17/InmoFinder/wiki/Retrospective-reports) report.
