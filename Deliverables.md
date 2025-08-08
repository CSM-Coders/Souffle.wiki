### Deliverable 1: Project definition and Software Requirements Specification

# Deliverable 1: Project Definition and Software Requirements Specification

## 1. Introduction

### 1.1 Product Perspective  
Soufflé is a web application designed for users interested in baking courses. It allows them to search, get detailed information, schedule, and purchase courses online. The system replaces the current manual process that relies on WhatsApp messages and a human operator. It eliminates wait times, reduces operational costs, and improves customer satisfaction by automating course management.

### 1.2 Product Functions  
The platform displays a welcome message, lists all available courses by category, allows user registration and login, shows detailed course information, enables schedule selection, and supports online payments. It also sends email confirmations, displays WhatsApp contact links, and manages course availability dynamically.

### 1.3 User Characteristics  
The main users are individuals interested in baking, regardless of age or experience. They are expected to have basic knowledge of web navigation and access to devices such as phones, tablets, or computers.

### 1.4 Limitations  
The platform must operate on common web browsers and mobile devices. It is subject to email service availability for confirmations, payment gateway integration, and data privacy regulations. Internet access is required.

## 2. References

- ISO/IEC/IEEE 29148:2011 Requirements Specification  
- Towards a New Template for the Specification of Requirements in Semi-Structured Natural Language  
- Vision Board: Soufflé (see attached image)  
- Course material and professor guidelines from Universidad EAFIT  

## 3. Specific Requirements

### 3.1 Functional Requirements  
Each requirement is identified by a unique code and defined clearly following the standard.

- **FR01:** If the user opens the Soufflé web application, the system shall display a welcome message within 3 seconds. (S)  
- **FR02:** If the user opens the Soufflé web application, the system shall display the catalog with all the courses including their names and categories within 3 seconds. (M)  
- **FR03:** If the user opens the Soufflé web application, the system shall display an “About us” section with information about the owner and contact options within 3 seconds. (S)  
- **FR04:** If the user opens the Soufflé web application, the system shall display a registration button at the top within 3 seconds. (C)  
- **FR05:** If the user opens the Soufflé web application, the system shall display a login button at the top within 3 seconds. (C)  
- **FR06:** If the user clicks the registration button, the system shall redirect to a registration window within 3 seconds. (C)  
- **FR07:** In the registration window, the system shall display an email address input field within 3 seconds. (C)  
- **FR08:** In the registration window, the system shall display a password input field within 3 seconds. (C)  
- **FR09:** In the registration window, the system shall display a confirmation button within 3 seconds. (C)  
- **FR10:** After the user clicks the confirmation button, the system shall store the user’s account data for future access within 3 seconds. (C)  
- **FR11:** If the user clicks the login button, the system shall redirect to a login window within 3 seconds. (C)  
- **FR12:** In the login window, the system shall display an email input field within 3 seconds. (C)  
- **FR13:** In the login window, the system shall display a password input field within 3 seconds. (C)  
- **FR14:** In the login window, the system shall display a continuation button within 3 seconds. (C)  
- **FR15:** After the user clicks the continuation button, the system shall verify whether the account exists within 3 seconds. (C)  
- **FR16:** If the account is verified, the system shall redirect the user to the home page within 4 seconds. (C)  
- **FR17:** If the user clicks on a course button, the system shall open a course details window within 4 seconds. (M)  
- **FR18:** In the course details window, the system shall display images related to the course and its products within 3 seconds. (S)  
- **FR19:** In the course details window, the system shall display a WhatsApp icon within 3 seconds. (S)  
- **FR20:** If the user clicks the WhatsApp icon, the system shall redirect to the owner’s WhatsApp within 5 seconds. (S)  
- **FR21:** In the course details window, the system shall display detailed course information within 3 seconds. (M)  
- **FR22:** In the course details window, the system shall display the course price within 3 seconds. (M)  
- **FR23:** In the course details window, the system shall display the course duration within 3 seconds. (M)  
- **FR24:** In the course details window, the system shall display a summary of course content within 3 seconds. (M)  
- **FR25:** In the course details window, the system shall display buttons for schedule and purchase within 3 seconds. (M)  
- **FR26:** If the user clicks the schedule button, the system shall display available dates and quotas within 2 seconds. (M)  
- **FR27:** The system shall allow the user to select a date and time for the course. (M)  
- **FR28:** After the user selects a schedule, the system shall save the selected option within 2 seconds. (M)  
- **FR29:** If the user has selected a schedule and provided an email, the system shall allow the user to proceed with the course purchase within 2 seconds. (M)  
- **FR30:** After the user confirms the purchase, the system shall decrease the available quota for that course. (M)  
- **FR31:** After a successful purchase, the system shall send a confirmation email with course details within 30 seconds. (S)  

### 3.2 Usability Requirements

- **UR01:** The system shall be usable on both desktop and mobile devices without loss of functionality.  
- **UR02:** The system shall display all critical content (e.g., course name, schedule, and purchase button) without requiring horizontal scrolling on mobile devices.  
- **UR03:** The system shall display error messages in case of incorrect login or registration information.  
- **UR04:** The system shall provide visual confirmation (e.g., a success message) after a successful registration or purchase.  
- **UR05:** The system shall allow the user to complete any action (registration, login, purchase) in no more than five steps.  

### 3.3 Logical Database Requirements

- **DBR01:** The system shall store user data including email, password (encrypted), and registration date.  
- **DBR02:** The system shall store course data including name, description, images, category, schedule, and price.  
- **DBR03:** The system shall track course reservations, including user ID, course ID, selected schedule, and payment status.  
- **DBR04:** The system shall maintain course quotas for each schedule and update them upon purchase.  
- **DBR05:** The system shall store all user purchases and generate email confirmation data.  

### 3.4 Constraints

- **CR01:** The system shall comply with data protection laws such as GDPR or Colombian equivalent (Habeas Data).  
- **CR02:** The system shall be accessible via the most recent versions of Chrome, Firefox, Safari, and Edge.  
- **CR03:** The system shall integrate with a third-party email service for sending confirmation emails.  
- **CR04:** The system shall integrate with WhatsApp for redirection to a predefined contact.  
- **CR05:** The system shall operate reliably with a maximum downtime of 1% monthly.  


### Deliverable 2: Solution design and Functionality preview
### Deliverable 3: MVP
### Deliverable 4: MVP + Documentation
