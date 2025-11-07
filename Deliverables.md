# Deliverable 1: Project definition and Software Requirements Specification

## 1. Introduction

### 1.1 Product Perspective
Soufflé is a standalone web application designed to improve the sales process for pastry courses. The application will replace the current manual system, which relies on communication via WhatsApp, by providing a centralized and automated platform to manage course information, schedules, and purchases.  

The system includes:  

**a) System Interfaces**
- Web interface with multiple windows for different offered courses.  
- Optional integration with WhatsApp for additional support.  

**b) User Interfaces**
- Web pages accessible from desktops or mobile devices.  

**c) Hardware Interfaces**
- Devices with a standard web browser.  

**d) Software Interfaces**
- Backend developed in Django, with optional use of MongoDB for user and course data.  

**e) Communication Interfaces**
- Optional direct link to WhatsApp.  

**f) Memory**
- Database storage (e.g., MongoDB) for storing data.  

**g) Operations**
- 24/7 online access with minimal manual intervention.  

**h) Site Adaptation**
- Standard responsive design practices.  

---

### 1.2 Product Functions
The platform will allow users to:
- View available pastry courses and their details.
- Register and log in.
- Select and book course schedules.
- Make online purchases.
- Contact the owner via WhatsApp.

---

### 1.3 User Characteristics
The target users are pastry enthusiasts of all ages. They are expected to have basic digital skills. The interface will be intuitive and accessible from both mobile devices and desktops. No specific technical expertise is required.

---

### 1.4 Limitations
- **a) Regulatory policies:** Compliance with data privacy laws.  
- **b) Hardware limitations:** Internet connection required.  
- **c) Interfaces to other applications:** Optional integration with WhatsApp and email.  
- **d) Parallel operation:** Must handle multiple users booking simultaneously.  
- **e) Audit/control functions:** Record of course selections and purchases.  
- **f) Safety/security considerations:** Email confirmation and possible password protection.  
- **g) Criticality:** Medium (important for revenue but not critical for safety).  
- **h) Physical/mental considerations:** Adapted for mobile devices; no advanced accessibility features planned initially.  

---

## 2. References
The information was mainly obtained through meetings with Soufflé's owner. During these conversations, she explained that the current WhatsApp-based system causes constant delays in responses, making some customers lose interest before completing a purchase. She also mentioned that many inquiries are repetitive, requiring time and money for a process that could be automated. In her experience, having a website that clearly displays courses, dates, and prices, and allows online payments, would reduce costs and improve the customer experience.

1. Souffle's Instagram

- https://www.instagram.com/souffle.co/

- https://www.instagram.com/susisouffle/

2. WhatsApp where people buy and request information about courses

- https://api.whatsapp.com/send?phone=573054882667&text=Hola!%20Estoy%20interesado%20en%20un%20producto%20%F0%9F%98%81

3. Souffle's owner (Susana Gómez) phone number

- +57 314 7607756

4. Documentation 
- ISO/IEC/IEEE 29148:2011 Standard  
- Example projects: NAX, TalentSwap, FridgeToFeast  
- [Django Documentation](https://docs.djangoproject.com/)  
- [MongoDB Documentation](https://www.mongodb.com/docs/)  

---

## 3. Specific Requirements

### 3.1 Functional Requirements (FR)
- **FR01**: While the user is on the home page, the system should display a welcome message. (S)

- **FR02**: The system shall display the course catalog. (M)

- **FR03**: If the user selects a course in the catalog, then the system shall display the course details including name, description, price, duration and what the user will learn. (M)

- **FR04**: The system shall provide the user with the ability to purchase the course and record the transaction, decreasing the available quota. (M)

- **FR05**: The system should provide the user with the ability to search courses by name from the catalog view. (S)

- **FR06**: The system should display an “about us” section with instructor information and contact options. (S)

- **FR07**: If the user selects the sign-up option, then the system could provide the user with the ability to register by submitting an email and a password. (C)

- **FR08**: If the user selects the login option, then the system could authenticate the user with email and password and start a session. (C)

- **FR09**: If an authenticated user requests to log out, then the system could end the session and return the user to the home page. (C)

- **FR10**: While on a course details page, the system could provide the user with the ability to mark or unmark the course as a favorite. (C)

- **FR11**: The system should provide the admin with the ability to update course data (name, description, category, price, duration, image). (S)

- **FR12**: The system should provide the admin with the ability to delete the course. (S)

- **FR13**: The system could provide the admin with the ability to view charts summarizing course enrollments or sales over time. (C)

- **FR14**: The system could be able to retrieve relevant courses using AI-based search from a natural-language query entered by the user. (C)

- **FR15**: The system should provide the user with the ability to leave reviews associated with the course. (S)

- **FR16**: While on a course details page, the system should display the list of reviews for that course. (S)

- **FR17**: The system should provide the admin and the reviewer with the ability to delete the selected review. (S)

- **FR18**: The system should provide the user with the ability to contact the owner via WhatsApp. (S)

---

### 3.2 Usability Requirements (UR)
- **UR01:** The system shall fit the Catalog and Course Detail pages on 360–414 px-wide screens without horizontal scrolling, and all tappable controls shall be ≥ 44×44 px.
- **UR02:** Users shall complete registration, login, and purchase in ≤ 3 clicks/taps after entering each flow (excluding typing) for ≥ 90% of tested paths.
- **UR03:** On a 10 Mbps connection, Catalog, and Course Detail shall load in ≤ 3.0 s at the 80th percentile.  
- **UR04:** After submitting registration, login, or purchase, the system shall show a success or error message within 1 s of the server response and move keyboard focus to it.
- **UR05:** Text and UI shall have contrasting colors (different font and background color) base font size ≥ 16 px, and a visible focus indicator on all interactive elements.


---

### 3.3 Logical Database Requirements (LDR)
- **LDR01:** The system shall store emails and passwords (or emails only if no login).  
- **LDR02:** The system shall store course data (name, category, price, description, images).  
- **LDR03:** The system shall store available schedules and quotas per course.  
- **LDR04:** The system shall record purchases linked to the email and selected schedule.  
- **LDR05**: The system shall prevent overselling by rejecting purchases when quota = 0.

---

### 3.4 Constraints (C)
- **C01:** The application shall be built with Python and Django.  
- **C02:** MongoDB may be used for user and purchase data.  
- **C03:** The user interface shall implement responsive web design.
- **C04:** The system shall integrate with an SMTP/email provider to send purchase confirmations.
- **C05**: The system shall support WhatsApp deep links for optional direct contact from course detail.

---

## 4. Video

Link: https://youtu.be/gb658mkOZIc

---

# Deliverable 2: Solution design + Functionality preview

## 1. Architecture & Data

### 1.1 Deployment Diagram

<img width="1838" height="400" alt="image" src="https://github.com/user-attachments/assets/1ba7b910-72f9-4478-af6e-298bc60ebfde" />

---

### 1.2 Component Diagram

<img width="808" height="413" alt="image" src="https://github.com/user-attachments/assets/2f7c54b0-5741-450c-b327-90e3252cda58" />

---

### 1.3 Data Model

<img width="448" height="552" alt="image" src="https://github.com/user-attachments/assets/815d9a25-dfe8-4968-8368-1ebe65b77ea5" />

---

## 2. Mockups
<img width="1898" height="906" alt="image" src="https://github.com/user-attachments/assets/0d556f1f-9347-4a65-99f1-b15c02ddee0e" />
<img width="1897" height="907" alt="image" src="https://github.com/user-attachments/assets/13696931-2c2b-4d37-8ba5-6c0e1b2dd8ff" />
<img width="1887" height="896" alt="image" src="https://github.com/user-attachments/assets/daadc03c-9594-4065-8ea6-9a289ab440c9" />
<img width="1891" height="897" alt="image" src="https://github.com/user-attachments/assets/8864a5e3-b41d-48f3-9c76-9c0241639b8f" />
<img width="1895" height="902" alt="image" src="https://github.com/user-attachments/assets/9ee12505-fa53-4b40-b250-9f3e8d361c54" />
<img width="1891" height="897" alt="image" src="https://github.com/user-attachments/assets/030f1ce5-7b2d-4c4c-abc6-a4b0469551bf" />
<img width="1885" height="895" alt="image" src="https://github.com/user-attachments/assets/d39ab7b7-7a9a-49ae-abc7-776178db5d32" />

---

## 3. Video
https://youtu.be/j-_7v7F9zxY


---

# Deliverable 3: MVP

## 1. Architecture & Data

### 1.1 Deployment Diagram

Old Diagram

<img width="1838" height="400" alt="image" src="https://github.com/user-attachments/assets/1ba7b910-72f9-4478-af6e-298bc60ebfde" />

Improved Diagram

<img width="1741" height="601" alt="Despliegue 2 drawio" src="https://github.com/user-attachments/assets/5337988f-eb05-4762-a6c9-169c14dcd70b" />


---

### 1.2 Component Diagram

Old Diagram

<img width="808" height="413" alt="image" src="https://github.com/user-attachments/assets/2f7c54b0-5741-450c-b327-90e3252cda58" />

Improved Diagram

<img width="611" height="395" alt="Componentes 2 drawio" src="https://github.com/user-attachments/assets/2516c011-ea94-4d7c-b7b5-9d13266e38d6" />


---

### 1.3 Data Model

Old Diagram

<img width="448" height="552" alt="image" src="https://github.com/user-attachments/assets/815d9a25-dfe8-4968-8368-1ebe65b77ea5" />

Improved Diagram

<img width="651" height="332" alt="Datos 2 drawio" src="https://github.com/user-attachments/assets/976fe3d1-e2ff-4e82-91d3-bd038b73fa65" />


---

## 2. Corporate Image
<img width="1536" height="1024" alt="logo_souffle_bg_ff97d9_text_c93384" src="https://github.com/user-attachments/assets/3d54c79d-e8b6-4834-b5a1-53a05d2d384b" />

![Imagen de WhatsApp 2025-10-15 a las 19 19 14_a01454d3](https://github.com/user-attachments/assets/52d9f888-d667-4c4d-8745-2a761e274c20)

![Imagen de WhatsApp 2025-10-15 a las 19 19 48_eb12dfb1](https://github.com/user-attachments/assets/40dc004b-f91f-4ddc-99dc-7e3a17241d5e)

---

## 3. Video
https://youtu.be/EOixQm92XGE


---

# Deliverable 4: MVP + Documentation

## 1. Project requirements

| Requirement Identifier | Requirement Description | Developed (Yes/No) | Sprint |
|------------------------|-------------------------|--------------------|--------|
| FR01 | While the user is on the home page, the system should display a welcome message. | Yes | 1 |
| FR02 | The system shall display the course catalog. | Yes | 1 |
| FR03 | If the user selects a course in the catalog, the system shall display course details. | Yes | 1 |
| FR04 | The system shall provide the user with the ability to purchase the course and record the transaction, decreasing the available quota. | Yes | 3 |
| FR05 | The system should provide the user with the ability to search courses by name. | Yes | 2 |
| FR06 | The system should display an “about us” section with instructor information and contact options. | Yes | 1 |
| FR07 | If the user selects the sign-up option, then the system could provide the user with the ability to register using email and password. | Yes | 2 |
| FR08 | If the user selects the login option, then the system could authenticate the user via email and password and start a session. | Yes | 2 |
| FR09 | If an authenticated user requests to log out, then the system could end the session and return the user to the home page. | Yes | 2 |
| FR10 | While on the home page, the system could provide the user with the ability to mark or unmark the course as favorite. | Yes | 3 |
| FR11 | The system should provide the admin with the ability to update course data. | Yes | 4 |
| FR12 | The system should provide the admin with the ability to delete the course. | Yes | 4 |
| FR13 | The system could provide the admin with the ability to view charts summarizing course enrollments or sales over time. | Yes | 3 |
| FR14 | The system could be able to retrieve relevant courses using AI-based search from a natural-language query entered by the user. | Yes | 3 |
| FR15 | The system should provide the user with the ability to leave reviews associated with the course. | Yes | 4 |
| FR16 | While on a course details page, the system should display the list of reviews for that course. | Yes | 4 |
| FR17 | The system should provide the admin and the reviewer with the ability to delete the selected review. | Yes | 4 |
| FR18 | The system should provide the user with the ability to contact the owner via WhatsApp. | Yes | 1 |


---

## 2. System design

### 2.1 Deployment View

<img width="1851" height="601" alt="Despliegue 2 drawio" src="https://github.com/user-attachments/assets/beeb16c6-1153-40ca-b61c-c74d2ca2ab38" />

---

### 2.2 Implementation View 

<img width="633" height="415" alt="Componentes 2 drawio" src="https://github.com/user-attachments/assets/bd489447-7e4f-4cc0-8a48-2839025b3b8b" />

---

### 2.3 Data Model

<img width="721" height="391" alt="Datos 2 drawio" src="https://github.com/user-attachments/assets/d1aa8f5a-b418-471f-9c6e-6c26396bdd90" />

---

## 3. Deployment

<img width="1919" height="966" alt="image" src="https://github.com/user-attachments/assets/0161a355-f290-4afd-9813-2c0b6f39b297" />

<img width="1893" height="953" alt="image" src="https://github.com/user-attachments/assets/596e701b-4169-4b8c-b7c2-2b709cd4ee60" />

---

## 4. Video