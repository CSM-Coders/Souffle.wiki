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

-https://www.instagram.com/souffle.co/

-https://www.instagram.com/susisouffle/

2.WhatsApp where people buy and request information about courses

-https://api.whatsapp.com/send?phone=573054882667&text=Hola!%20Estoy%20interesado%20en%20un%20producto%20%F0%9F%98%81

3.number of the Souffle owner(Susana Gómez)

-+57 314 7607756

4.Documentation 
- ISO/IEC/IEEE 29148:2011 Standard  
- Example projects: NAX, TalentSwap, FridgeToFeast  
- [Django Documentation](https://docs.djangoproject.com/)  
- [MongoDB Documentation](https://www.mongodb.com/docs/)  

---

## 3. Specific Requirements

### 3.1 Functional Requirements (FR)
- **FR01:** The system shall display a welcome message within 3 seconds of launch.  
- **FR02:** The system shall display the course catalog with names and categories within 3 seconds.  
- **FR03:** The system shall include an “About Us” section at the bottom of the main page.  
- **FR04:** The system shall display a registration button at the top.  
- **FR05:** The system shall display a login button at the top.  
- **FR06:** When clicking "Register", the system shall redirect to the registration form.  
- **FR07:** The registration form shall include an email field.  
- **FR08:** The registration form shall include a password field.  
- **FR09:** The registration form shall include a confirmation button.  
- **FR10:** After registration, the system shall store user data.  
- **FR11:** When clicking "Login", the system shall redirect to the login form.  
- **FR12:** The login form shall include an email field.  
- **FR13:** The login form shall include a password field.  
- **FR14:** The login form shall include a continue button.  
- **FR15:** After submitting credentials, the system shall validate them.  
- **FR16:** After logging in, the system shall redirect to the home page.  
- **FR17:** When clicking on a course, the system shall display its details page.  
- **FR18:** The course details page shall display course/product images.  
- **FR19:** The course details page shall display a WhatsApp icon.  
- **FR20:** When clicking the WhatsApp icon, the system shall redirect to the owner’s chat.  
- **FR21:** The course details page shall display a course description.  
- **FR22:** The course details page shall display the course price.  
- **FR23:** The course details page shall display the course duration.  
- **FR24:** The course details page shall list learning outcomes.  
- **FR25:** The course details page shall have schedule and purchase buttons.  
- **FR26:** When clicking "Schedule", the system shall display availability and quotas.  
- **FR27:** The system shall allow the user to select a schedule.  
- **FR28:** The system shall save the selected schedule.  
- **FR29:** After selecting a schedule and entering an email, the system shall allow the purchase.  
- **FR30:** After purchase, the system shall reduce the course quota by one.  
- **FR31:** The system shall send a confirmation email with course details within 30 seconds.  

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
