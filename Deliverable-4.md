**MVP + Documentation**
## 1. Project Requirements


| Requirement Identifier | Requirement Description | Developed | Sprint |
|------------------------|--------------------------|------------|---------|
| FR01 | The Inmofinder system shall allow users to search for properties without registration | Yes | 1 - 2 |
| FR02 | The Inmofinder system shall display property details including gallery of images, videos, full description, price, contact button, and location on a map; contact details will only be shown to registered users. | Yes | 1 - 2 |
| FR03 | The Inmofinder system shall allow registered agents to publish properties with images, description, amenities, geolocation, and contact data. | Yes | 3 |
| FR04 | The Inmofinder system shall import property listings from authorized external websites using web scraping processes, apply normalization rules, and deduplicate existing listings | Yes | 2 - 3 |
| FR05 | The Inmofinder system shall allow users to register using the required information. | Yes | 2 |
| FR06 | The Inmofinder system shall provide role-based access control (RBAC) for actions (buyer, owner, agent, admin) | Yes | 3 |
| FR07 | The Inmofinder system shall allow filtering search results by price, location, property type, number of rooms, area (m²), availability date, and additional features (e.g., garage, pets). | Yes | 2 |
| FR08 | The Inmofinder system shall have a responsive UI that adapts to desktop and mobile and supports different screens. | Yes | 2 - 4 |
| FR09 | The InmoFinder system shall send a confirmation mail for registered users. | Yes | 4 |
| FR10 | The Inmofinder system shall provide a “Contact Owner/Agent” button for registered users, which sends the user’s contact information and message to the property owner/agent. | Yes | 3 - 4 |
| FR11 | The Inmofinder system shall notify the property owner/agent via email when a registered user sends a contact request. | Yes | 4 |
| FR12 | The Inmofinder system shall restrict the display of property owner/agent contact information to registered users only | Yes | 3 |
| FR13 | The Inmofinder system shall maintain an audit trail for critical operations (create/edit/delete listing, user verification). | Yes | 3 - 4 |
| FR14 | The Inmofinder system shall allow uploading up to 10 images per property and generate resized thumbnails and optimized web formats. | Yes | 4 |
| FR15 | The Inmofinder system shall allow owners to notify any update or changes in their properties. | Yes | 4 |
| FR16 | The InmoFinder system shall allow users to sign up using Google, Facebook, or email/password | No | N/A |
| FR17 | The Inmofinder system shall allow administrators to manage (approve/reject/edit/delete) property listings and users, and to see audit logs of actions. | Yes | 3 |
| FR18 | The Inmofinder system shall provide property recommendations to users based on their search and browsing history or using an AI-based recommendation engine. | No | N/A |
| FR19 | The Inmofinder system shall allow users to report suspicious listings and flag them for moderation. | No | N/A |
| FR20 | The Inmofinder system shall implement rate-limiting and anti-scraping protections on its own public endpoints to prevent abuse. | No | N/A |
| FR21 | The Inmofinder system should integrate Google Maps API (or any maps API) to geolocate and show property positions. | Yes | 4 |
| FR22 | The Inmofinder system shall allow advanced search combining multiple filters or full-text search on descriptions | Yes | 3 |
| FR23 | The Inmofinder system shall store all contact requests in the database, including user ID, property ID, message content, and timestamp | Yes | 4 |
| FR24 | The Inmofinder system shall allow users to mark properties as favorites and view them in a personal list. | Yes | 3 |


## 2. System Desing

### 1.1 Deployment View

<img width="600" height="500" alt="Deploy" src="https://github.com/user-attachments/assets/5f2cc5d1-9002-493f-b293-2791155dceec" />


### 1.2 Implementation View

<img width="586" height="671" alt="image" src="https://github.com/user-attachments/assets/dc3b48b1-233d-40a9-b0c4-a2c805dd801d" />




### 1.3 Data Model


<img width="500" height="400" alt="Data Model" src="https://github.com/user-attachments/assets/5d08e444-ba55-4f71-aeb5-ccaf512ecdd9" />


# 3. Usabilty Analysis

| Action | Comment/Observation | Possible improvement | Improvement implementation |
|--------|----------------------|----------------------|-----------------------------|
| Buscar una propiedad y aplicar algún filtro | La navegación es fácil, los filtros funcionan bien y es fácil buscar en la barra de búsqueda y luego entrar a cada propiedad a leer | La forma en la que presentamos la información de la propiedad es muy simple y muy compacta | Yes |
| Agrega y elimina una propiedad de tu lista de favoritos | Es fácil navegar entre propiedades y agregarla a favoritos con el ícono desde el home page y quitarla desde la página de favoritos | La opción de agregar a favoritos también debería estar disponible dentro de la propiedad | Yes |
| Agregar o editar la información de perfil | Me gustó mucho, siento que la información es la requerida para ser contactada | Usar más los colores de la marca en las pantallas de perfil, mejorar interfaz | Some |
| Enviar un mensaje de contacto a una propiedad | Es fácil de encontrar el botón, no te pierdes, es breve | Poder elegir el medio de contacto, puede estar más arriba o disponerse en diferentes lugares, la opción de que te contacten y no solo tú contactar | No |


## 4. Repository
This is the [link](https://github.com/Alejoarteaga17/InmoFinder) to our repository

## 5. Video 

Here it is the [Video link.](https://youtu.be/-0mTY8erbX8?si=9-5x4pP65MdMDxsz)
This is the [demo](https://youtube.com/shorts/6ISFwSOdYCU?si=LnkJtaGfMi4o90xR) from a phone 

## 6. Project management

### 6.1 BackLog
- Here's our [BackLog](https://github.com/Alejoarteaga17/InmoFinder/projects?query=is%3Aopen) table 

### 6.2 Weeklies
- These are the [weeklies](https://github.com/Alejoarteaga17/InmoFinder/wiki/Weeklies) 

### 6.3 Retrospective
- The [retrospective](https://github.com/Alejoarteaga17/InmoFinder/wiki/Retrospective-reports) report.
