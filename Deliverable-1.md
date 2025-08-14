Project Definition & Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Product Perspective
Inmofinder is a web application that allows users to search, publish, and manage properties for sale or rent. It acts as a hub between:  
(a) demand side (buyers/tenants),  
(b) supply side (owners/agents), and  
(c) external sources (real estate portals, public APIs) from which, with authorization, data will be extracted using AI techniques (web scraping + processing).  

**a) System Interfaces:**  
- Integration with Google Maps API for geolocation and map rendering.  
- Integration with authorized web sources via scraping modules.  

**b) User Interfaces:**  
- Web-based responsive UI accessible from desktop and mobile devices.  

**c) Hardware Interfaces:**  
- No specialized hardware required. Operates on any device with a modern web browser.  
- Optional camera use for property image capture by agents.  

**d) Software Interfaces:**  
- Django framework backend.  
- SQLite database in development (PostgreSQL in production).  
- Compatible with modern browsers (Chrome, Firefox, Edge).  

**e) Communications Interfaces:**  
- All communications over HTTPS/TLS 1.2+.  

**f) Memory:**  
- Database stores property and user information.  
- Images stored in the server's file system or an object storage service.  

**g) Operations:**  
- Continuous operation with target availability ≥ 99.5%.  
- Admin panel for property moderation and user management.  

**h) Site Adaptation Requirements:**  
- Multi-language support (Spanish/English).  
- Regional settings for currency, measurement units, and date formats.  
- Customizable search filters depending on local market needs.  

---

### 1.2 Product Functions
- **Property search and filtering** – Allow users to search properties using filters such as location, price range, property type, number of rooms.  
- **Advanced search capabilities** – Support combining multiple filters simultaneously and ordering results by price or relevance.  
- **Property publication** – Enable registered agents and owners to create property listings by uploading images, descriptions, geolocation, and additional details.  
- **User account management** – Support registration, login, profile editing, and password recovery for all users.  
- **Favorites list** – Allow users to save properties of interest for quick access in the future.  
- **AI-based recommendations** – Suggest properties based on a user’s previous searches, viewed properties, and saved listings.  
- **External data integration** – Use authorized web scraping and API integrations to import property listings from other platforms.  
- **Map visualization** – Show property locations on interactive maps with street view and neighborhood data.  

---

### 1.3 User Characteristics
**End users:**  
- **Buyers/Tenants:** interested in purchasing or renting properties. Basic to intermediate digital skills. Access via PC or mobile.  
- **Real Estate Agents:** intermediate/advanced skills in managing listings, requiring bulk management features.  
- **Independent Owners:** basic digital skills, requiring a simple and guided interface.  
- **System Administrators:** advanced technical knowledge for system maintenance and data control.  

**Usability factors:**  
- Variable internet quality (especially in rural areas).  
- Cultural and language differences.  
- Accessibility for visually impaired users (screen reader support).  
- Lack of real estate knowledge for some users, requiring additional guidance or explanations.  

---

### 1.4 Limitations
**a) Regulatory Policies**  
- Must comply with national and international data protection regulations (e.g., GDPR, Ley de Habeas Data in Colombia).  
- User data collection, including personal and contact information, must be done with explicit consent.  

**b) Hardware Limitations**  
- Designed for devices with internet access and modern browsers; older devices may experience reduced performance.  
- Image uploads require a minimum resolution of 720p for proper display.  
- Geolocation functions require GPS or location services enabled.  

**c) Interfaces with Other Applications**  
- Must be compatible with external APIs such as Google Maps and authorized real estate data sources.  

**d) Parallel Operation**  
- Background tasks (scraping, property loads) must not degrade the user experience.  

**e) Audit Functions**  
- Must log all significant actions (create/edit/delete property listings, user account changes).  
- Logs must be stored securely and accessible only to authorized administrators.  

**f) Signal Link Protocols**  
- Communication between services must use encrypted protocols (HTTPS/TLS).  

**g) Quality Requirements**  
- Achieve at least 99.5% uptime.  
- Search and property detail pages must load in less than 3 seconds for 95% of requests.  

**h) Application Criticality**  
- Inmofinder is critical for facilitating property transactions; must maintain data integrity and availability.  

**i) Security and Protection Considerations**  
- Only registered and verified users may publish property listings.  
- Strong passwords required.  

**j) Physical/Mental Considerations**  
- Intuitive interface avoiding unnecessary information overload.  
- Usable under variable network speeds, including mobile connections.  

---

## 2. References
**Supporting Documentation and Technical Sources:**  
- [Google Maps Platform Documentation](https://developers.google.com/maps)  

**Academic and Research References:**  
- *Towards a new template for the specification of requirements in semi-structured natural language*, ResearchGate.  
- *Producing Standard Rules for Smart Real Estate Property Buying Decisions based on Web Scraping Technology and Machine Learning Techniques*, The Science and Information Organization.  
- *Web Scraping Methods Used in Predicting Real Estate Prices*, Springer Nature Link.  

**Standards and Normative References:**  
- ISO/IEC/IEEE 29148:2011 — Systems and software engineering — Life cycle processes — Requirements engineering.  
- [General Data Protection Regulation (GDPR)](https://gdpr-info.eu/)  
- Ley de Protección de Datos Personales en Colombia (Ley 1581 de 2012).  

---

## 3. Specific Requirements

### 3.1 Functional Requirements

- **FN-01** – The Inmofinder system shall allow users to search for properties without registration.
- **FN-02** – The Inmofinder system shall display property details including gallery of images, videos, full description, price, contact button, and location on a map, contact details will only be shown to registered users
- **FN-03** – The Inmofinder system shall allow registered agents to publish properties with images, description, amenities, geolocation, and contact data.
- **FN-04** – The Inmofinder system shall import property listings from authorized external websites using web scraping processes, apply normalization rules, and deduplicate existing listings.
- **FN-05**  – The InmoFinder system shall allow users to register to access full functionality and grants access to contact property owners/agents.
- **FN-06** – The Inmofinder system shall provide role-based access control (RBAC) for actions (buyer, owner, agent, admin).
- **FN-07** – The Inmofinder system shall allow filtering search results by price, location, property type, number of rooms, area (m²), availability date, and additional features (e.g., garage, pets).
- **FN-08** – The Inmofinder system shall have a responsive UI that adapts to desktop and mobile and supports different screens.
- **FN-09** – The InmoFinder system shall send a confirmation mail for registered users.
- **FN-10** – The Inmofinder system shall provide a “Contact Owner/Agent” button for registered users, which sends the user’s contact information and message to the property owner/agent.
- **FN-11** – The Inmofinder system shall notify the property owner/agent via email when a registered user sends a contact request.
- **FN-12** – The Inmofinder system shall restrict the display of property owner/agent contact information to registered users only.
- **FN-13** – The Inmofinder system shall maintain an audit trail for critical operations (create/edit/delete listing, user verification).
- **FN-14** – The Inmofinder system shall allow uploading up to 10 images per property and generate resized thumbnails and optimized web formats.
- **FN-15** – The Inmofinder system shall allow owners to notify any update or changes in their properties.
- **FN-16** – The InmoFinder system shall allow users to sign up using Google, Facebook, or email/password.
- **FN-17** – The Inmofinder system shall allow administrators to manage (approve/reject/edit/delete) property listings and users, and to see audit logs of actions.
- **FN-18** – The Inmofinder system shall provide property recommendations to users based on their search and browsing history or using an AI-based recommendation engine.
- **FN-19** – The Inmofinder system shall allow users to report suspicious listings and flag them for moderation.
- **FN-20** – The Inmofinder system shall implement rate-limiting and anti-scraping protections on its own public endpoints to prevent abuse.
- **FN-21** – The Inmofinder system should integrate Google Maps API (or any maps API) to geolocate and show property positions.
- **FN-22** – The Inmofinder system shall allow advanced search combining multiple filters or full-text search on descriptions.
- **FN-23** – The Inmofinder system shall store all contact requests in the database, including user ID, property ID, message content, and timestamp.
- **FN-24** – The Inmofinder system shall allow users to mark properties as favorites and view them in a personal list.

### 3.2 Usability Requirements
- **US-01** – The Inmofinder system must load the initial search results page in less than 3 seconds for 95% of requests in typical network conditions (4G / broadband).  
- **US-02** – The Inmofinder system must comply with WCAG 2.1 Level AA for core flows (search, view, contact).  
- **US-03** – The Inmofinder system must allow a user to reach a property detail page in no more than 5 clicks from the homepage for 100% of main flows.  
- **US-04** – The Inmofinder system shall allow registered users to view their list of favorite properties in their profile. 
- **US-05** – The Inmofinder system could provide inline help (tooltips) on forms and a short onboarding checklist for first-time agents.  

---

### 3.3 Logical Database Requirements
- **DB-01** – All user profiles in the database must have a unique identifier (email or ID) to ensure data integrity and avoid duplicate records. 
- **DB-02** – The database must be updated when creating, editing, or deleting property listings and user profiles.   
- **DB-03** – Inmofinder administrators shall have the ability to query stored property data in the database to generate reports and analyze market trends.  
- **DB-04** – The Agent entity shall be linked to the Authentication entity, allowing verification of the agent's identity before publishing or modifying property listings.  
- **DB-05** – Regular users could only be able to view their own saved properties and alerts, and modify their own account information.  

---

### 3.4 Constraints
- **CR-01** - The system must obtain explicit user consent before storing or processing any personal data.
- **CR-02** - The system must retrieve data only from pre-approved sources and in full compliance with each source’s robots.txt directives and Terms of Service. 
- **CR-03** - The system must store all sensitive data fields in encrypted form using an encryption algorithm with a key size of at least 256 bits, and shall transmit all data over secure channels using TLS version 1.2 or higher.
- **CR-04** - The system shall support horizontal scaling of both data processing components and API endpoints without service interruption under increased load.
- **CR-05** - The system shall retain soft-deleted records for a minimum of 90 days before permanent deletion.
- **CR-06** - The system shall automatically terminate a user session after 30 minutes of inactivity and shall support session renewal via refresh tokens with a configurable expiration period. 
- **CR-07** - The system shall maintain an uptime of at least 99.5% per calendar month, excluding scheduled maintenance, which shall occur only outside designated peak usage hours.

## 4. Video 

[Video link](https://youtu.be/fGc7Mol5eC0?si=mBMxZdlz1zX3fmHJ)

## 5. Project Management

Our project management can be seen in the [weekly](https://github.com/Alejoarteaga17/InmoFinder/wiki/Weeklies) reports and [retrospective](https://github.com/Alejoarteaga17/InmoFinder/wiki/Retrospective-reports) report
