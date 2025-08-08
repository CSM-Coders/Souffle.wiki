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
The information was mainly obtained through meetings with the owner of Soufflé. During these conversations, she explained that the current WhatsApp-based system causes constant delays in responses, making some customers lose interest before completing a purchase. She also mentioned that many inquiries are repetitive, requiring time and money for a process that could be automated. In her experience, having a website that clearly displays courses, dates, and prices, and allows online payments, would reduce costs and improve the customer experience.

1.Instagram of Souffle

- https://www.instagram.com/souffle.co/

- https://www.instagram.com/susisouffle/

2.WhatsApp where people buy and request information about courses

- https://api.whatsapp.com/send?phone=573054882667&text=Hola!%20Estoy%20interesado%20en%20un%20producto%20%F0%9F%98%81

3.number of the Souffle owner(Susana Gómez)

- +57 314 7607756

4.Documentation 
- ISO/IEC/IEEE 29148:2011 Standard  
- Example projects: NAX, TalentSwap, FridgeToFeast  
- [Django Documentation](https://docs.djangoproject.com/)  
- [MongoDB Documentation](https://www.mongodb.com/docs/)  

---

## 3. Specific Requirements

### 3.1 Functional Requirements (FR)
## Functional Requirements (FR)

- **FR01**: If the user opens the Souffle web application, the system should display a welcome message within 3 seconds. (S)  
- **FR02**: If the user opens the Souffle web application, the system shall display the catalog with all the courses with names and categories within 3 seconds. (M)  
- **FR03**: If the user opens the Souffle web application, the system should have at the bottom a section “About us” with the information of the owner and other ways to contact her within 3 seconds. (S)  
- **FR04**: If the user opens the Souffle web application, the system could display at the top a registration button within 3 seconds. (C)  
- **FR05**: If the user opens the Souffle web application, the system could display a login button at the top within 3 seconds. (C)  
- **FR06**: If the user clicks the registration button, the system could provide the user with the possibility to go to another window to complete the creation of the account within 3 seconds. (C)  
- **FR07**: While the user is in the registration window, the system could display one field for the email address within 3 seconds. (C)  
- **FR08**: While the user is in the registration window, the system could display one field for the password within 3 seconds. (C)  
- **FR09**: While the user is in the registration window, the system could display one confirmation button within 3 seconds. (C)  
- **FR10**: After the user clicks on the registration confirmation button, the system could store the user's account data for future access within 3 seconds. (C)  
- **FR11**: If the user clicks the login button, the system could provide the user with the possibility to go to another window to complete the login of the account within 3 seconds. (C)  
- **FR12**: While the user is in the login window, the system could display one field for the email within 3 seconds. (C)  
- **FR13**: While the user is in the login window, the system could display one field for the password within 3 seconds. (C)  
- **FR14**: While the user is in the login window, the system could display one continue button for the access within 3 seconds. (C)  
- **FR15**: After the user clicks the continuation button, the system could confirm if that account exists within 3 seconds. (C)  
- **FR16**: After the system confirms the account, the system could redirect the user to the home page within 4 seconds. (C)  
- **FR17**: If the user clicks on the button of any course, the system shall provide the user with the possibility to go to another window about that course within 4 seconds. (M)  
- **FR18**: While the user is on the selected course window, the Souffle web application should display images about the course and the products within 3 seconds. (S)  
- **FR19**: While the user is on the selected course window, the Souffle web application should display a WhatsApp icon within 3 seconds. (S)  
- **FR20**: If the user clicks on the WhatsApp icon, the system should redirect the user to the owner's WhatsApp within 5 seconds. (S)  
- **FR21**: While the user is on the selected course window, the Souffle web application shall display detailed information about the course within 3 seconds. (M)  
- **FR22**: While the user is on the selected course window, the Souffle web application shall display detailed information about the price of the course within 3 seconds. (M)  
- **FR23**: While the user is on the selected course window, the Souffle web application shall display detailed information about the duration of the course within 3 seconds. (M)  
- **FR24**: While the user is on the selected course window, the Souffle web application shall display detailed information about what the user will learn in the course within 3 seconds. (M)  
- **FR25**: While the user is on the selected course window, the Souffle web application shall display the buttons of schedule and purchase within 3 seconds. (M)  
- **FR26**: If the user clicks on the schedules button, the system shall display the available schedules with their quotas within 2 seconds. (M)  
- **FR27**: After the user clicks the button of schedules, the system shall provide the user with the possibility to select the dates and the hours available for the course. (M)  
- **FR28**: After the user selects the schedule, the system shall save the option within 2 seconds. (M)  
- **FR29**: If the user selected a schedule and the user entered his/her email address, the system should allow the user to purchase the course within 2 seconds. (M)  
- **FR30**: If the user selects the purchase button, the system should remove a quota for that course from the system. (M)  
- **FR31**: After the user purchases the course, the system should send an email with confirmation and all information about the course within 30 seconds. (S)  

---

### 3.2 Usability Requirements (UR)
- **UR01:** The website shall be responsive and intuitive.  
- **UR02:** All main actions (registration, login, purchase) shall require no more than 3 clicks.  
- **UR03:** The interface shall load in less than 3 seconds with an average internet connection.  
- **UR04:** A message shall be displayed upon success or error in registration or purchase.  
- **UR05:** The system shall use contrasting colors and readable fonts.  

---

### 3.3 Logical Database Requirements (LDR)
- **LDR01:** The system shall store emails and passwords (or emails only if no login).  
- **LDR02:** The system shall store course data (name, category, price, description, images).  
- **LDR03:** The system shall store available schedules and quotas per course.  
- **LDR04:** The system shall record purchases linked to the email and selected schedule.  

---

### 3.4 Constraints (C)
- **C01:** The application shall be built with Python and Django.  
- **C02:** MongoDB may be used for user and purchase data.  
- **C03:** Responsive design shall be implemented.  
- **C04:** If no login is implemented, the user’s email shall still be captured.  
