1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#introduction)

     1.1 [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Purpose)

     1.2 [Scope](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Scope)

     1.3 [Overview Of The Software Architecture](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Overview-Of-The-Software-Architecture)




2. [Architectural Design](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Architectural-Design)

     2.1 [System Architecture](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#System-Architecture)

     2.2 [Component Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Component-Diagram)

     2.3 [Data Flow Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Data-Flow-Diagram)

     2.4 [Database Design](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Database-Design)

3. [Detailed Design](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Detailed-Design) (EMİRHAN TARAFINDAN DÜZENLENECEK)

EMİRHAN EKLEDİĞİN BAŞLIKLAR FARKLILIK GÖSTEREBİLİR DİYE BUNUN ALT BAŞLIKLARINI EKLEMİYORUM SEN EKLEDİKLERİNİ BURAYA YAZI ŞEKİLDE EKLE BEN TEKRAR DÜZENLERİM 

4. [User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#User-Interface-Design)

     4.1 [Wireframes](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Wireframes)

     4.2 [User Interaction](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#User-Interaction)

5. [Data Management](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Data-Management)

     5.1 [Data Storage](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Data-Storage)

     5.2 [Data Security](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Data-Security)

6. [System Integration](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#System-Integration)

     6.1 [Integration Plan](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Integration-Plan)

     6.2 [Testing Strategy](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Testing-Strategy)

7. [Maintenance and Support](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Maintenance-and-Support)

     7.1 [Maintenance Plan](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Maintenance-Plan)

     7.2 [Support Procedures](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Support-Procedures)

8. [Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Design-Document(SDD)#Conclusion)


***

# Software Design Document
## Introduction
### Purpose

The purpose of this Software Design Document is providing the details of project titled as “Binel” .
The main purpose of the Binel application is to enable individuals to help those in need and fulfill their social responsibilities by providing an innovative platform that facilitates social assistance and cooperation. This application allows its users to donate through accounts, institutions and organizations of their choice. Additionally, all institutions and organizations within Binel are divided into different categories with verification marks in various colors, which allows users to easily navigate the areas they want to help.
The distinguishing feature of Binel is that, in addition to referencing previous aid organizations such as the Ahbap Association, it aims to bring together those who want to give aid and those who want to receive help. In this context, the application prioritizes trust through the control mechanisms to be developed and provides assurance to users about directing their donations to those in real need. In this way, Binel aims to create a reliable cooperation ecosystem among users and strengthen solidarity within the society.

Among the complexities that the Binel project may face are the limited availability of sample systems in this field and the lack of sufficient users or resources. In order to overcome such problems, promoting the project and advertising on social media platforms with investor support is an important strategy. Additionally, support from institutions such as Cankaya University can play a critical role in increasing the user base.The Binel project covers many important issues that require expertise in computer science and its subfields. These topics include information security, database management, front-end and back-end services, API integration, payment methods and compliance with personal data protection laws. In this context, the aim of the Binel application is to successfully implement a complex social assistance platform and provide its users with a safe, transparent and interactive experience.


### Scope

The scope of the BİNEL project draws the general framework of a platform designed to support social assistance and cooperation. In this context, the main goal of the project is to provide an interactive help platform for users, institutions and organizations. This platform will include a broad set of functional features to enable users to securely manage their donations to their preferred accounts, institutions and categories.By registering with Binel, users can create an account, manage their personal profiles and update their contact information. Profile management gives users the flexibility to edit their personal information, they can also personalize their identity on the platform by adding their profile picture. Binel offers an infrastructure that supports charitable individuals and institutions to create and manage charity campaigns. Users can create campaigns and manage their campaigns throughout their duration by specifying important information such as title, description, target donation amount and campaign duration. This allows users to start their own charity projects and contribute to outreach by spreading the word to the community. Users can participate in other fundraising campaigns on the platform, add support messages and interact with campaign owners. Additionally, Binel's categorization feature gives users the chance to filter by area of interest, making it easier for them to make specific and personal donation decisions. The platform stores user information securely and attaches great importance to the protection of personal data. This increases reliability on the platform by allowing users to interact in a safe environment. It allows users and campaign owners to track the performance of their fundraising campaigns by providing statistical information and reporting tools. This feature offers campaign owners the opportunity to manage and improve their campaigns more effectively. With these features, Binel stands out as a platform that supports the culture of social cooperation and aims to create a positive impact in society.



### Overview Of The Software Architecture

BİNEL's software architecture includes basic modules such as user accounts management, donation transactions, database management, security measures, and user interface. User accounts management allows users to register, log in and manage their profiles on the platform. Donation processes manage the process by which users donate and create fundraisers. Database management ensures that data in the system is stored safely and effectively. Security measures ensure the protection of user information, secure connections and data integrity. The user interface enables users to use the platform in an interactive way. BİNEL's software architecture aims to provide users with a reliable, user-friendly and interactive help platform by working in harmony with these basic components.

## Architectural Design
### System Architecture
### Component Diagram
### Data Flow Diagram
### Database Design
## Detailed Design
## User Interface Design
### Wireframes
Wireframes serve as visual blueprints, illustrating the essence of Binel's user interface:
#### Home Page Wireframe:
The Home Page wireframe emphasizes the presence of organization posts, displaying updates, community initiatives, and projects. User engagement is facilitated through likes and the ability to explore organization profiles.
 
#### Organization Profile Wireframe:
The Organization Profile wireframe showcases key details about the organization, including its mission, recent projects, and the impact of donations. Users can engage by liking posts and exploring donation histories.
 
#### Donation Interface Wireframe:
The Donation Interface wireframe provides a user-friendly experience, allowing individuals to select donation amounts, choose a recipient organization, and include a personalized message during the donation process.
 
### User Interaction
 
User interactions on Binel are carefully crafted to align with the platform's unique characteristics:
 
#### Home Page Interaction:
Users can explore the Home Page featuring organization posts. Interaction is limited to liking posts and exploring organization profiles for a focused and purposeful experience.
 
#### Organization Profile Exploration:
Users can delve into organization profiles, gaining insights into their activities and impact. Interaction includes liking posts and exploring donation histories for transparency and connection.
 
#### Donation Process with Messaging:
During the donation process, users have the option to include a personalized message. This feature allows individuals to express their support, share thoughts, or convey specific intentions related to their donation.
 
#### User Profile Engagement:
Users' profiles primarily showcase their engagement with organization posts and donations. While limited in functionality, the interface encourages users to participate in the community through likes and support.
 
#### Applying Color Filters:
Users have the capability to engage with color filters directly on the Home Page, enabling them to select specific colors to filter posts according to distinct aid categories. Each color serves as a visual indicator, representing a unique aid category and offering users an immediate visual cue about the nature of the assistance associated with each post. This empowering feature allows users to concentrate on the types of assistance that resonate with their interests, providing a customized and visually intuitive browsing experience.
 
These wireframes and user interaction details emphasize Binel's commitment to creating a purposeful platform, where organization profiles take center stage, and users can express their support through both financial contributions and meaningful messages.

### Mockups or sketches of the user interface
#### Homepage
![Homepage](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/blob/main/home.png)
#### Register Page
![Register Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/blob/main/register.png)
#### Sign Page 
![Sign Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/blob/main/sign.png)
#### Payment Page 
![Payment Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/blob/main/payment.png)
 
## Data Management

Effective data management lies at the core of Binel's functionality, ensuring secure storage and seamless information processing. This section outlines the strategies employed for data storage and management.

### Data Storage

Binel adopts a comprehensive approach to data storage, ensuring the accessibility and reliability of stored information. Key aspects include:

User Profiles and Engagement Data:

Stored in a relational database, facilitating efficient retrieval and management. Includes user profiles, engagement metrics, and donation histories.

Organization Information:
Maintained in a dedicated database, encompassing details about organizations, missions, and project impacts.Supports the creation of detailed organization profiles visible to users.

Campaign and Post Data:
Centralized storage for streamlined content sharing. Enables efficient retrieval for users to interact with posts, campaigns, and donation processes.

### Data Security

Security measures implemented by Binel are designed to safeguard user and organizational data, ensuring a trustworthy platform:

Secure Data Transmission:

Utilizes the HTTPS protocol for secure data transmission, safeguarding user information during interactions.

Access Controls:

Implements strict access controls to restrict sensitive data access to authorized personnel only.

Data Encryption:

Incorporates robust encryption algorithms to secure stored data, providing an additional layer of protection against unauthorized access.

Regular Security Audits:

Conducts periodic security audits to proactively identify and address potential vulnerabilities.

User Authentication:

Implements robust user authentication mechanisms to verify and protect user identities.

Incident Response Plan:

Maintains a comprehensive incident response plan to promptly address and mitigate any security breaches.

Third-Party API Security:

Ensures the security of integrated third-party APIs through continuous monitoring. Through these meticulous data storage and security measures, Binel aims to instill confidence in users, fostering a secure and reliable environment for social cooperation and assistance.


## System Integration
### Integration Plan

Integration Overview The "Binel" project encompasses three primary user types: Admin, Donor, and Organization. In addition to these, the project includes the integration of the "Post Module" and the "Latest Posts Page." 

**Integration Sequence Basic Module Integration:**

* User Registration and Login: Integration of registration and login processes using email and phone numbers. 
* Two-Factor Authentication: Integration of a two-factor authentication module for secure user login.
 
**Donor Module Integration: **

* Donation Process: Integration to enable donors to make contributions. 
* Security Code Verification: Integration of a module to verify security codes during login and registration.

** Organization Module Integration: **

* Organization Profiles and Information: Integration to allow organizations to create and update their profiles. 
* Donation Requests: Integration to enable organizations to create donation requests. 

**Post Module Integration: **

* Organization Posts: Integration to allow organizations to share posts on the platform. 
* User Comments: Integration to enable users to comment on posts. 

**Latest Posts Page Integration: **

* User News Feed: Integration of a news feed where users can view the latest posts. 
* User Interactions: Integration to allow users to interact with posts and comments. 

**Rollback Plan Backup:**

* Regular system backups before each integration stage. 
* Rollback Procedure: Creation of a rollback procedure to revert the system to the last successful integration point in case of issues.

** Integration Milestones;**

* Post Module Integration 
* Latest Posts Page Integration 
* Full System Integration 



### Testing Strategy

Testing Approach 

* The testing approach for the integrated "Binel" system will adopt a comprehensive strategy that covers various aspects of functionality, security, and user experience. The testing process will be iterative, focusing on both individual module testing and end-to-end system testing.
 
* Testing Levels Unit Testing:

 Individual modules, including User Authentication, Donation Process, Organization Operations, Post Module, and Latest Posts Page, will undergo thorough unit testing. Mock data and isolated environments will be used to test each module's functionality independently. 
Integration Testing: Verify the seamless integration of modules by testing their interactions. Ensure data consistency and proper communication among modules. Conduct end-to-end tests for critical user journeys. 

* System Testing: Evaluate the entire system's functionality and behavior under various scenarios. Perform regression testing to ensure that new features do not negatively impact existing functionality. Assess system performance, responsiveness, and scalability. 

* User Acceptance Testing (UAT): Engage actual users to validate that the system meets their expectations. Collect feedback on usability, accessibility, and overall user satisfaction.

Testing Types Functional Testing: 
Validate that all features, including user registration, donation processes, organization operations, post creation, and the latest posts page, function as expected. Conduct positive and negative testing to ensure error handling is robust. 

* Security Testing: Perform penetration testing to identify and address potential security vulnerabilities. Validate the effectiveness of two-factor authentication and security code verification. 

* Usability Testing: Evaluate the user interface (UI) and user experience (UX) aspects of the platform. Ensure that navigation is intuitive, and users can easily perform required actions. 

* Performance Testing: Assess the system's response time and overall performance under various load conditions. Identify and address bottlenecks to ensure optimal system performance. 

Automation Unit and Integration Tests:
*  Implement automated testing for unit and integration tests to streamline the testing process. Use testing frameworks to automate repetitive and critical test cases. 
* Regression Testing: Employ automated regression testing to quickly validate existing functionality after each update.

Testing Environments Development Environment:
 Initial testing will occur in development environments to catch early-stage issues. 

* Staging Environment: Intermediate testing will be conducted in a staging environment to simulate the production environment closely. 

* Production Environment: Final testing will be performed in the production environment to validate the system's readiness for deployment.

Testing Documentation Test Cases: 
Develop detailed test cases for each testing level to ensure comprehensive coverage. Include positive and negative test scenarios. 
* Test Results and Reports: Document test results and generate comprehensive reports for each testing phase. Include detailed information on issues found, their severity, and the corrective actions taken. 
* This testing strategy is designed to ensure the robustness, security, and user satisfaction of the integrated "Binel" system. It embraces a systematic approach to testing, incorporating various levels and types of testing to deliver a high-quality and reliable product.



## Maintenance and Support
### Maintenance Plan 

 #### Problem Detection and Error Correction:
Regular monitoring and testing processes are planned to quickly detect and correct errors and problems that arise in the operation of BİNEL. By using automatic error tracking systems, problems encountered by users are quickly identified and necessary corrections are made.

 #### Security Updates:
Security is a critical factor for BİNEL. Therefore, regular security updates will be made to close vulnerabilities and protect against new threats. These updates will be implemented at both the software and infrastructure level.
 ####  Performance Improvements:
In order to increase BİNEL's performance, performance evaluations will be made on the system regularly and improvements will be made when necessary. This aims to optimize user experience and speed up system responses.

 ####  Backup and Recovery:
BİNEL's databases and important system components will be backed up at regular intervals and these backups will be stored in a secure environment. In this way, a fast recovery process is ensured in case of possible data loss.

 ####  User Feedback:
Feedback provided by users will be evaluated regularly and necessary improvements will be made in the system based on this feedback. It is aimed to increase user satisfaction and constantly improve the user experience.



### Support Procedures

#### User Support Center:
BİNEL will create a user support center to provide help and support to users. This center will serve as a contact point for users to report problems they encounter, receive solution suggestions, and submit questions regarding general platform usage.

#### Online Help Resources:
BİNEL will provide online help resources so that users can solve their own problems. These resources will include user guides, frequently asked questions (FAQ), video tutorials and knowledge bases on the platform.

#### Live Support and Communication Channels:
In emergencies or more complex issues, users will have access to a support line or chat platform where they can communicate live with the BİNEL support team. This aims to provide users with quick solutions and interactive support.


#### Feedback Gathering and Improvement:
Feedback from users will be collected regularly and support procedures and the overall performance of the platform will be continuously improved based on this feedback. This feedback will be evaluated and necessary actions will be taken to increase user satisfaction and experience.

#### Training and Information Programs:
Regular training and information programs will be organized so that users can use the platform more effectively. These programs aim to enable users to learn new features, understand effective usage practices, and make the most of the platform.


## Conclusion


Conclusion The Software Design Document for the "Binel" project outlines a comprehensive approach to creating a social assistance platform. The key points of the document include: Purpose and Scope: Binel aims to create an innovative platform that facilitates social assistance and cooperation. It brings together individuals, donors, and organizations, emphasizing trust and transparency in directing donations to those in real need. 

* Software Architecture: Binel's architecture includes modules for user accounts, donation transactions, database management, security measures, and user interface. The design prioritizes reliability, user-friendliness, and interactivity. 
* Architectural Design: The system architecture is described, detailing major components, their relationships, and visual representations through component and data flow diagrams. The database design is also outlined. 
* Detailed Design: The document delves into the purpose, components, interfaces, and data structures of various modules, emphasizing their roles in achieving the platform's goals. 
* User Interface Design: Wireframes and interaction details highlight the purposeful and engaging design of Binel's interface, with a focus on organization profiles, donation processes, and user engagement. 
* Data Management: Binel's data management strategies ensure secure storage and seamless information processing. It covers data storage, security measures, and the integration of third-party APIs. 
* System Integration: The integration plan outlines the sequence of integrating modules like user registration, donation processes, organization operations, post creation, and the latest posts page. A testing strategy ensures the robustness and reliability of the integrated system. 
* Deployment: The document touches on hardware and software requirements, as well as the installation procedure for deploying the software. 
* Maintenance and Support: A maintenance plan covers problem detection, security updates, performance improvements, backup, and recovery. Support procedures include a user support center, online help resources, live support channels, feedback gathering, and training programs.
