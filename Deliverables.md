# Deliverable 1: Project definition and Software Requirements Specification

1. Introduction

1.1. Product Perspective
Soufflé is a standalone web application designed to improve the sales process for pastry courses. The application will replace the current manual system, which relies on communication via WhatsApp, by providing a centralized and automated platform to manage course information, schedules, and purchases.

The system includes:

a) System Interfaces

Web interface with multiple windows for different offered courses.

Optional integration with WhatsApp for additional support.

b) User Interfaces

Web pages accessible from desktops or mobile devices.

c) Hardware Interfaces

Devices with a standard web browser.

d) Software Interfaces

Backend developed in Django, with optional use of MongoDB for user and course data.

e) Communication Interfaces

Optional direct link to WhatsApp.

f) Memory

Database storage (e.g., MongoDB) for storing data.

g) Operations

24/7 online access with minimal manual intervention.

h) Site Adaptation

Standard responsive design practices.

1.2. Product Functions
The platform will allow users to:

View available pastry courses and their details.

Register and log in.

Select and book course schedules.

Make online purchases.

Contact the owner via WhatsApp.

1.3. User Characteristics
The target users are pastry enthusiasts of all ages. They are expected to have basic digital skills. The interface will be intuitive and accessible from both mobile devices and desktops. No specific technical expertise is required.

1.4. Limitations
a) Regulatory policies: Compliance with data privacy laws.

b) Hardware limitations: Internet connection required.

c) Interfaces to other applications: Optional integration with WhatsApp and email.

d) Parallel operation: Must handle multiple users booking simultaneously.

e) Audit/control functions: Record of course selections and purchases.

f) Safety/security considerations: Email confirmation and possible password protection.

g) Criticality: Medium (important for revenue but not critical for safety).

h) Physical/mental considerations: Adapted for mobile devices; no advanced accessibility features planned initially.

2. References
The information was mainly obtained through meetings with the owner of Soufflé. During these conversations, she explained that the current WhatsApp-based system causes constant delays in responses, making some customers lose interest before completing a purchase. She also mentioned that many inquiries are repetitive, requiring time and money for a process that could be automated. In her experience, having a website that clearly displays courses, dates, and prices, and allows online payments, would reduce costs and improve the customer experience.

ISO/IEC/IEEE 29148:2011 Standard

Example projects: NAX, TalentSwap, FridgeToFeast

Django Documentation: https://docs.djangoproject.com/

MongoDB Documentation: https://www.mongodb.com/docs/