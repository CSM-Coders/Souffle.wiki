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

- **FR01**: The system should display a welcome message on the home page. (S)  
- **FR02**: The system shall display the catalog with all courses, including names and categories. (M)  
- **FR03**: The system should display an “about us” section with owner information and contact options. (S)  
- **FR04**: The system could display a registration button at the top of the page. (C)  
- **FR05**: The system could display a login button at the top of the page. (C)  
- **FR06**: The system could navigate to the registration page when the user clicks the registration button. (C)  
- **FR07**: The system could display an email address input field on the registration page. (C)  
- **FR08**: The system could display a password input field on the registration page. (C)  
- **FR09**: The system could display a confirmation or submit button on the registration page. (C)  
- **FR10**: The system could store the user’s account data after the registration form is submitted. (C)  
- **FR11**: The system could navigate to the login page when the user clicks the login button. (C)  
- **FR12**: The system could display an email input field on the login page. (C)  
- **FR13**: The system could display a password input field on the login page. (C)  
- **FR14**: The system could display a continue or sign-in button on the login page. (C)  
- **FR15**: The system could verify whether the account exists and the credentials are valid after the user submits the login form. (C)  
- **FR16**: The system could redirect the user to the home page after successful authentication. (C)  
- **FR17**: The system shall open the course details page when the user selects a course in the catalog. (M)  
- **FR18**: The system should display images related to the course and its products on the course details page. (S)  
- **FR19**: The system should display a WhatsApp contact icon on the course details page. (S)  
- **FR20**: The system should redirect the user to the owner’s WhatsApp contact when the WhatsApp icon is clicked. (S)  
- **FR21**: The system shall display detailed information about the course on the course details page. (M)  
- **FR22**: The system shall display the course price on the course details page. (M)  
- **FR23**: The system shall display the course duration on the course details page. (M)  
- **FR24**: The system shall display what the user will learn in the course on the course details page. (M)  
- **FR25**: The system shall display the schedule and purchase buttons on the course details page. (M)  
- **FR26**: The system shall display the available schedules and their quotas when the user clicks the schedule button. (M)  
- **FR27**: The system shall provide the user with the ability to select available dates and hours for the course. (M)  
- **FR28**: The system shall save the selected schedule after the user makes a selection. (M)  
- **FR29**: The system shall provide the user with the ability to proceed with the course purchase if and only if a schedule is selected and an email address is provided. (M)  
- **FR30**: The system shall decrease the available quota for the course after the user confirms the purchase. (M)  
- **FR31**: The system should send a confirmation email with the course details after a successful purchase. (S)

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
- **LDR05**: The system shall prevent overselling by rejecting purchases when quota = 0.

---

### 3.4 Constraints (C)
- **C01:** The application shall be built with Python and Django.  
- **C02:** MongoDB may be used for user and purchase data.  
- **C03:** The user interface shall implement responsive web design.
- **C04:** The system shall integrate with an SMTP/email provider to send purchase confirmations.
- **C05**: The system shall support WhatsApp deep links for optional direct contact from course detail.
