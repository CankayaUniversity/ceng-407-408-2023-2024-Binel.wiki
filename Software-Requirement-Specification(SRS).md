1. [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#introduction)

     1.1 [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#purpose)

     1.2 [Scope](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#scope)

     1.3 [Document Conventions](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#document-conventions)

     1.4 [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#glossary)

     1.5 [Intended Audience](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#intended-audience)

2. [Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Overall-Description)

     2.1 [Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Product-Perspective)

     2.2 [Product Features](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Product-Features)

     2.3 [User Classes and Characteristics](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#user-classes-and-characteristics)

     2.4 [Operating Environments](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Operating-Environments)

     2.5 [Design and Implementation Constraints](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Design-and-Implementation-Constraints)

3. [Functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#functional-requirements)

     3.1 [Description](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#description)

     3.1.1 [Inputs](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#inputs)

     3.1.2 [Outputs](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#outputs)

     3.1.3 [Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#dependencies)

4. [Non-functional Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#non-functional-requirements)

     4.1 [Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Performance-Requirements)

     4.2 [Security Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Security-Requirements)

     4.3 [Reliability and Availability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)# Reliability and Availability-Requirements)

     4.4 [Usability Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Usability-Requirements)


5. [System Models](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#System-Models)

     5.1 [Use Case Diagrams](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Use-Case-Diagrams)

6. [Other Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Other-Requirements)

     6.1 [Documentation Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Documentation-Requirements)

     6.2 [Legal and Regulatory Requirements](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Legal-and-Regulatory-Requirements)

7. [Appendices](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/wiki/Software-Requirement-Specification(SRS)#Appendices)



# Software Requirement Specification
## Introduction
### Purpose
This Software Requirements Specification (SRS) document outlines the comprehensive set of requirements for the Binel Project, an integrated web platform and mobile application designed for both Android and iOS utilizing .NET Multi-platform App UI (MAUI). Binel is a sophisticated platform that seamlessly combines mutual aid and social interaction, drawing parallels to Twitter. The primary objective is to deliver a highly intuitive, feature-rich application that enables users to make and receive donations, explore user and organizational profiles, and engage in post and repost functionalities.

### Scope
The Binel Project spans a web platform and mobile applications on Android and iOS, leveraging .NET MAUI for cross-platform compatibility. The application boasts many features, including a dynamic Home page, streamlined donation capabilities, intricate user and organizational profile pages, and an interactive post and repost system. The project's scope is not only to mimic the familiarity of Twitter but also to enhance the user experience through innovative features and a visually appealing design.

### Document Conventions
The document will follow established naming conventions, utilize standard terminology, and adhere to formatting guidelines to maintain a clear and consistent presentation.
### Glossary
* **Binel Project:** An intricate web and mobile platform designed for mutual aid and social interaction.
* **.NET MAUI:** A powerful cross-platform framework facilitating the development of applications for Android, iOS, and other platforms.
* **Multiplatform Application:** A software application designed to work seamlessly across different computing platforms. In the context of the Binel Project, .NET Multi-platform App UI (MAUI) is utilized for cross-platform compatibility, enabling usage on Android, iOS, and other platforms.
* **Home Page:** The central hub of the Binel application, offering a personalized feed, relevant information, and a gateway to various functionalities.
* **Post/Repost:** Advanced content creation and sharing capabilities within the Binel platform, fostering dynamic user engagement.
* **Profile Pages:** Robust and detailed pages showcasing individual and organizational information, promoting transparency and user connection.
### Intended Audience
The Binel Project Software Requirements Specification (SRS) is primarily tailored for individuals and entities contributing to the development, funding, and utilization of the Binel platform. The key audience includes:

**Donors:** Individuals, organizations, and entities interested in contributing to the Binel platform, either through financial support or in-kind donations.

**General Public:**
Everyday citizens who may use the Binel platform for mutual aid, social interaction, and engagement with various functionalities.

**End Users:**
Individuals, both on an individual and organizational level, who will directly interact with the Binel platform through web and mobile applications.

**Community Organizations:**
Non-profits, community groups, and organizations involved in mutual aid and social initiatives, utilizing Binel as a platform for outreach and engagement.

**Project Supporters:**
Individuals who advocate for and support the Binel Project, contributing to its success through word-of-mouth promotion and awareness.

**Government Agencies:**
Entities interested in or collaborating with Binel to support community welfare and engagement initiatives.

## Overall Description
### Product Perspective

Binel operates as a sophisticated multiplatform application, leveraging the capabilities of .NET MAUI for consistent user experiences across Android and iOS devices. The application features an intelligently designed Home page, providing users with a personalized feed and easy access to features such as donation functionalities, user and organizational profile pages, and dynamic post and repost capabilities. The user interface draws inspiration from the familiarity of Twitter, combining it with innovative elements for an enriched user experience.

### Development Methodology

The development methodology for Binel aligns with an agile approach, emphasizing adaptability, collaboration, and efficiency. .NET MAUI is selected to ensure seamless integration across diverse platforms, allowing for a cohesive user experience. The iterative development process incorporates regular sprints, feedback loops, and continuous improvements based on stakeholder input. The agile methodology enables the Binel team to respond promptly to evolving requirements and deliver a cutting-edge application that surpasses user expectations. Regular stakeholder interactions are pivotal in shaping the application's features, ensuring that Binel remains a robust and user-centric platform.

### Product Features
#### Multiplatform Applications
The Binel platform is designed to offer a range of features that enhance user engagement, accessibility, and functionality. Among these features, the Multiplatform Applications component plays a pivotal role in ensuring a seamless user experience across different devices and operating systems.

##### Cross-Platform Compatibility:
Binel utilizes .NET Multi-platform App UI (MAUI) to create applications that run on various platforms, including Android and iOS.
The cross-platform compatibility ensures that users can access Binel seamlessly, regardless of their preferred device or operating system.

##### Consistent User Interface:
The use of .NET MAUI facilitates the development of a consistent user interface across different platforms.
Users will experience a unified design and navigation, fostering familiarity and ease of use.

##### Device-Specific Optimization:
The Binel application is optimized to leverage device-specific features, such as cameras for QR code scanning on mobile devices.
This optimization enhances the user experience by utilizing platform-specific capabilities.

##### Responsive Design:
Binel's user interface is designed to be responsive and adaptive, ensuring optimal viewing and interaction on a variety of screen sizes and resolutions.
Users will have a visually pleasing experience, whether they access Binel on a desktop, laptop, tablet, or mobile device.

##### Unified Functionality:
Regardless of the platform, users can access the full range of Binel functionalities, including donation capabilities, profile management, and post/repost interactions.

This unified functionality promotes a consistent user experience and ensures that users can engage with the platform seamlessly.

The Multiplatform Applications feature is integral to Binel's goal of providing a versatile and user-friendly platform that can be accessed by a broad audience. Through the use of .NET MAUI and thoughtful design considerations, Binel aims to deliver a cohesive and consistent experience across diverse devices and operating systems.

#### User Classes and Characteristics
In the Binel Project, various user classes exist, each with distinct characteristics and roles. Understanding these user classes is crucial for tailoring the platform to meet the diverse needs of its audience.

##### Individual Users:
**Characteristics:**
* Engage with the platform on a personal level.
* Utilize Binel for individual donations, social interaction, and content creation.
* Access personalized feeds, profiles, and donation histories.
##### Corporate Users:
**Characteristics:**
* Represent organizations, companies, or institutions on Binel.
* Engage in corporate donations, social interactions, and content sharing.
* Access organizational profiles, donation records, and engagement metrics.
##### Community Organizations:
**Characteristics:**
* Non-profits, community groups, and entities promoting mutual aid.
* Utilize Binel for fundraising, outreach, and community engagement.
* Access detailed profiles, donation histories, and user interactions.

Understanding the diverse user classes and their characteristics is fundamental for tailoring the Binel platform to meet the unique requirements and expectations of each group. This user-centric approach ensures that Binel effectively serves the needs of both individual and organizational users while providing a comprehensive and inclusive social interaction and donation platform.

#### Operating Environments

The operating environment for the Binel platform encompasses the hardware, software, and network components that collectively support its seamless functionality. Understanding and optimizing this environment is crucial for ensuring the reliability and performance of the Binel web platform and mobile applications.

##### Hardware Requirements:

**Web Platform:**
* Binel is designed to operate efficiently on standard desktops and laptops.
* Minimum requirements include a modern processor, sufficient RAM, and a stable internet connection.

**Mobile Applications (Android and iOS):**
* Compatible with a range of mobile devices, including smartphones and tablets.
* Utilizes device features such as cameras for QR code scanning and touch interfaces for intuitive navigation.

##### Software Requirements:

**Operating Systems:**
- Binel mobile applications are compatible with Android and iOS operating systems.
- The web platform supports major web browsers, including Chrome, Firefox, Safari, and Edge.

**Frameworks and Libraries:**
- Developed using .NET Multi-platform App UI (MAUI) for cross-platform compatibility.
- Integrates with third-party frameworks and libraries for enhanced functionality.


##### Database System:

Binel relies on a robust database system to securely store user profiles, donation records, and application data.

The database system must support efficient data retrieval and storage operations to ensure optimal platform performance.

##### Network Infrastructure:

Binel requires a stable and secure network connection for real-time interactions and updates. Implements secure communication protocols (HTTPS) to safeguard user data during transmission.

##### Development and Testing Tools:

Developers utilize integrated development environments (IDEs) for coding and testing.

Version control systems (e.g., Git) are employed to manage code changes and collaboration among the development team.

##### Third-Party Integrations:

Binel integrates with third-party APIs for additional features, such as payment processing and social media connectivity.

Seamless compatibility with external services is essential for uninterrupted operation.

The operating environment described above provides the foundation for Binel's cross-platform capabilities, security measures, and overall system performance. Adherence to these requirements ensures that users experience a reliable, secure, and feature-rich interaction with the Binel platform across different devices and operating systems.

#### Design and Implementation Constraints

The Binel platform operates within a set of constraints that shape its design and implementation. These constraints, while influencing various aspects of the project, are essential considerations for stakeholders.

##### Cross-Platform Development

Constraint: The development approach relies on .NET Multi-platform App UI (MAUI) for cross-platform compatibility.

Impact: The evolution of the .NET MAUI framework may influence development timelines and the integration of new features.

##### Third-Party API Dependencies

Constraint: Integration with third-party APIs for payment processing and social media connectivity.

Impact: Reliance on external services introduces potential dependencies and requires vigilant monitoring for changes in API functionality.

##### Security Considerations

Constraint: The platform's security measures, including HTTPS for data transmission and compliance with payment security standards.

Impact: While ensuring secure operations, security measures may introduce a slight performance overhead, necessitating continuous monitoring.

##### Database System

Constraint: Dependence on a specific database system for secure storage of user profiles, donation records, and application data.

Impact: Compatibility considerations with the chosen database system and potential scalability limitations must be addressed.

##### User Interface Design

Constraint: Balancing innovative design with familiarity, drawing inspiration from Twitter while introducing unique elements.

Impact: Iterative design processes and feedback loops are crucial to achieving a user interface that strikes the right balance and gains user acceptance.

##### Agile Development Methodology

Constraint: Binel follows an agile development methodology, emphasizing adaptability and continuous improvement.

Impact: Frequent iterations and adjustments based on stakeholder feedback may result in evolving requirements throughout the development process.

##### Resource Constraints

Constraint: Resource limitations, including the size of the development team, budget constraints, and time restrictions.

Impact: Balancing feature development, testing, and project timelines within resource constraints may influence the overall project scope.

##### Technological Accessibility

Constraint: Ensuring that the Binel platform is accessible to users with diverse technological capabilities and devices.

Impact: Incorporating design considerations and testing procedures to accommodate users with varying technological accessibilities.

##### Compatibility Across Various Platforms

Constraint: Binel must be compatible with various platforms, including web browsers, Android, and iOS devices.

Impact: Rigorous testing and optimization efforts to ensure consistent functionality and user experience across diverse platforms.

##### Adherence to Educational Standards and Regulations

Constraint: Compliance with educational standards and regulations relevant to the Binel platform's educational aspects.

Impact: Additional considerations and potential modifications to align with educational standards, ensuring a responsible and compliant platform.

##### Budget and Time Constraints

Constraint: The Binel Project operates within defined budgetary limits and time constraints.

Impact: Strategic allocation of resources and meticulous project management to optimize development progress within the specified budget and timeline.

##### Optimize for Diverse User Groups

Constraint: The platform must be optimized to cater to the diverse needs and preferences of various user groups.

Impact: User-centric design and feature prioritization to create an inclusive and engaging experience for a broad spectrum of users.
Understanding and navigating these constraints collectively contribute to the successful realization of the Binel platform, ensuring it meets user expectations, regulatory standards, and operational efficiency within the specified constraints.

## Functional Requirements
### Description
Functional requirements define the specific behaviors, features, and interactions of the Binel platform. These requirements focus on what the system must do to meet the needs of its users and stakeholders.

#### Inputs
##### User Registration Information:
**Input:**
User provides registration information, including username, password, email address, and additional profile details.

**Purpose:**
To create a user account and establish user identity within the Binel platform.

##### Donation Details:
**Input:**
Donor specifies donation details, such as donation amount, recipient (user or organization), and optional personalized message.

**Purpose:**
To facilitate the process of making donations on the platform.

##### Post and Repost Content:

**Input:**
Users input text, media files, or links when creating or reposting content.

**Purpose:**
To enable users to share information, updates, or stories with the Binel community.
##### Profile Information:

**Input:**
Users and organizations provide or update profile information, including descriptions, images, and links.

**Purpose:**
To showcase user and organizational details on profile pages for transparency and connection.

##### Administrative Commands:

**Input:**
Authorized administrators may input commands related to system management, content moderation, and user support.

**Purpose:**
To manage and maintain the Binel platform efficiently.

#### Outputs

##### User Registration Confirmation:

**Output:** Confirmation message and/or email sent to the user upon successful registration.

**Purpose:** To inform users that their registration was successful.

##### Donation Acknowledgment:

**Output:** Acknowledgment message sent to the donor and recipient upon successful donation.

**Purpose:** To confirm and express gratitude for the donation.

##### Posted and Reposted Content:

**Output:** Shared content appears on the user's profile and in the feeds of users who follow them.
**Purpose:** To distribute user-generated content and foster community engagement.

##### Updated Profile Information:

**Output:** Updated profile information is displayed on the user's or organization's profile page.

**Purpose:** To reflect changes in user or organizational details for transparency.

##### System Status and Notifications:

**Output:** System status messages and notifications for administrators regarding user activities, content reports, and platform health.

**Purpose:** To keep administrators informed and facilitate effective platform management.

#### Dependencies 

##### User Authentication Service:

**Dependency:** The system relies on a secure and reliable user authentication service to validate user credentials during registration and login processes.

##### Payment Processing API:

**Dependency:** The Binel platform integrates with a payment processing API to facilitate secure and efficient donation transactions.

##### External Content Hosting Services:

**Dependency:** For media content, the platform may utilize external hosting services to store and retrieve images, videos, or other media files.

##### Network Infrastructure:

**Dependency:** The platform's functionality depends on a stable and secure network infrastructure to ensure real-time interactions and updates.

##### Database Management System:

**Dependency:** The platform relies on a robust database management system to store and retrieve user profiles, donation records, and application data securely.

These inputs, outputs, and dependencies collectively define the functional aspects of the Binel platform, ensuring that it operates effectively and meets the expectations of its users and stakeholders.


## Non-functional Requirements
### Performance Requirements

#### Response Time:
The Binel platform shall prioritize quick response times, ensuring that user interactions receive a system response within a maximum of 2 seconds under normal load conditions. This commitment to rapid response aims to create a seamless and efficient user experience, minimizing any delays or interruptions during interactions with the platform.

#### Simultaneous User Capacity:
To accommodate a diverse user base, the system must support a minimum of 1000 concurrent users during peak usage hours. This high simultaneous user capacity ensures that the platform can handle significant user traffic without compromising performance, guaranteeing accessibility even during periods of heightened demand.

#### Loading Time:
The web and mobile applications of Binel should load swiftly, targeting a loading time of within 3 seconds on standard internet connections. Fast loading times are crucial for enhancing user satisfaction, reducing bounce rates, and fostering a positive user experience by minimizing wait times.


#### Frame Rate:
The mobile application's visual appeal will be maintained by ensuring a consistent frame rate of at least 30 frames per second (fps). This commitment to a smooth frame rate contributes to an engaging and visually appealing user interface, ensuring that animations and transitions are seamless and responsive.


#### Data Processing Time:
Efficient data processing is fundamental, and the backend of the Binel platform should process and retrieve user data within a maximum of 1 second. This swift data processing time is essential for providing real-time information to users, contributing to the overall responsiveness and effectiveness of the platform.


#### Cross-Platform Compatibility:
Binel shall exhibit cross-platform compatibility, supporting major web browsers (Chrome, Firefox, Safari) and mobile platforms (iOS, Android). This ensures a consistent and accessible user experience across various devices and browsers, expanding the platform's reach and accessibility to a wider audience.



#### Reliability and Uptime:
Aiming for a minimum of 99.99% uptime over a one-year period, including scheduled maintenance, demonstrates Binel's commitment to reliability. High reliability and uptime are critical for maintaining continuous availability, instilling trust in users and ensuring the platform is accessible whenever needed.
***



### Security Requirements
#### Data Encryption:
All sensitive user data, including personal information and financial transactions, must be encrypted using industry-standard encryption algorithms during transmission and storage.

#### User Authentication:
Secure authentication mechanisms, such as multi-factor authentication, shall be implemented to ensure that only authorized users have access to their accounts and sensitive functionalities.

#### Authorization Controls:
Role-based access controls (RBAC) shall be enforced to restrict access to administrative features, ensuring that only authorized personnel can perform system management tasks.

#### Secure APIs:
APIs for third-party integrations shall implement secure communication protocols (HTTPS) to protect against unauthorized access and data breaches.

#### Regular Security Audits:
Regular security audits and vulnerability assessments shall be conducted to identify and address potential security threats. Updates and patches will be quickly applied to reduce security risks.

### Usability Requirements
#### User Interface Consistency:
The user interface across the web and mobile applications shall maintain a consistent design, navigation, and interaction patterns, promoting a unified and intuitive user experience.

#### Accessibility:
The platform shall adhere to accessibility standards (e.g., WCAG) to ensure that users with disabilities can access and interact with the application. This includes providing alternative text for images, keyboard navigation, and other accessibility features.

#### Onboarding Process:
The onboarding process for new users shall be user-friendly and straightforward, guiding users through account creation, profile setup, and critical features of the platform.

#### Help and Support:
A comprehensive help and support system, including FAQs and in-app guidance, shall assist users in understanding platform features, making donations, and resolving issues.

### Reliability and Availability

#### System Uptime:
The Binel platform shall maintain a minimum uptime of 99.9%, ensuring continuous availability for users. Scheduled maintenance activities should be communicated to users in advance.

#### Disaster Recovery:
A robust disaster recovery plan shall be in place to minimize downtime during system failures or data loss. Regular backups and recovery procedures will be tested and documented.

#### Redundancy:
Critical components of the system, such as databases and servers, shall be configured with redundancy to ensure fault tolerance and minimize service disruptions in case of hardware failures.

#### Monitoring and Alerts:
Proactive monitoring tools shall be implemented to detect performance issues, security breaches, or potential system failures. Automated alerts will be configured to notify the technical team promptly.

These non-functional requirements are essential for ensuring the Binel platform's performance, security, usability, and reliability, contributing to a positive user experience and the project's overall success.



## System Models
### Use Case Diagrams

#### Login Requirement Description & Use Case
#### Use Case:

##### Actors:

* Primary Actor:User (Individual) , User (Organization) 
* Secondary Actor: System (for authentication)

##### Description:

Log in  use case encapsulates the intricate process through which a user gains access to the Binel system by providing valid credentials—specifically, an email or mobile phone and password combination. Successful authentication grants the user entry into their individualized dashboard, empowering them to engage in various activities within the Binel platform.There are two options for user log in: individual users  and organization users.

##### Preconditions:

* The Binel application is installed and running.
* The user has a registered account with a valid phone number or email address.

##### Main Flow:

* The user navigates to the Binel application's login page.
* The system prompts the user to enter their registered phone number or email address.
* The user provides the required information.
* The system requests the user's password.
* The user enters the password.
* The system verifies the provided credentials against the registered information.
* If the credentials are valid, the user is successfully logged in.
* The system grants access to the user's personalized dashboard and features.

##### Alternative Flow:

* Invalid Credentials:

  If the entered credentials are incorrect, the system notifies the user and provides an option to reset the password or try again.


##### Postconditions:

* The user gains access to the Binel platform upon successful login.
* The system remains secure, and the user is granted appropriate permissions.

##### Exceptions:

* Account Lockout:

After a certain number of unsuccessful login attempts, the system may temporarily lock the account for security reasons, and the user must follow a recovery process.


#### Diagram: 

![Ekran Görüntüsü (185)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/124286974/342f848e-a43d-4137-95dc-07fe693f155e)



####  Donate Requirement Description & Use Case
#### Use Case:

##### Actors:

* Registered user
* Payment System

##### Description:

In the payment use case section, the user wants to complete the payment process with the donation amount and motivation message user  has determined for the donation platform user  has chosen on the Binel platform.

##### Preconditions:

* The user is logged into the Binel platform.
* The user has selected a campaign or organization for donation.


##### Main Flow:

* The user selects the campaign or organization they want to donate to on the Binel platform.
* The user determines the donation amount.
* The user enters payment information (card information, certificate information).
* The user adds a motivational message.
* The user clicks on the "Donate" button.
* The payment system verifies the user's card information and processes the donation.
* The user is sent confirmation that the donation has been completed successfully.
* The user can see the details of his donation on the Binel platform.


##### Alternative Flow:

* User Enters Payment Information Incorrectly:

If the user enters the payment information incorrectly, the system informs the user about this and asks him to make corrections.


##### Postconditions:

* The user receives confirmation of a successful donation.
* The donation details are accessible to the user on the Binel platform.


##### Exceptions:

* The user can cancel the donation process at any stage.
* The payment system notifies the user if the donation amount cannot be withdrawn or if an error occurs.


#### Diagram: 
![Ekran Görüntüsü (187)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/124286974/1c0aef42-8ce7-42fd-aebe-0d0a94885a66)





























####  System Register Page Description & Use Case

#### Use Case:

##### Actors:

* User (Individual): An individual who wants to make a donation and perform personal transactions within the system. 
* User (Organization): A representative user for a foundation or organization that will receive donations.
* System (For Authentication): The system managing the user authentication process. 

System (Registration): The system responsible for managing the user registration process.

##### Description:

Register use case encapsulates the process through which a user becomes part of the Binel system by creating a valid account. This functionality is designed exclusively for users who intend to make a donation. Users accessing our application through mobile markets or our website will be directed to the registration page. The page is specifically designed for the creation of accounts for users who wish to contribute through donations. Accounts for foundations and organizations that will receive donations will be managed by administrator admins appointed by the system.

##### Preconditions:

* The Binel application is installed and actively running.
* The user has downloaded the application from mobile markets or accessed the website.
* The user possesses an active and valid mobile phone number or email address.


##### Main Flow:

* The user navigates to the registration page of the Binel application.
* The user completes the required personal information on the registration page, including Name, Surname, a valid email, a valid mobile phone number, a valid Citizenship ID, Birth Date, and Password.
* The system checks if the entered information matches any existing user accounts.
* Existing User: If there is a match, an error message is displayed, notifying the user that the registration cannot be completed. Additionally, a security notification is sent via email, and the user is directed to the login page.
* If no existing user is found, the system prompts the user to verify their identity through SMS or email.
* The user successfully completes the SMS or email verification process.
* Upon successful verification, the user is redirected to the login page.



##### Alternative Flow:

* Unsuccessful Verification: If the SMS or email verification fails, the system notifies the user and provides options to resend the verification or correct the information. 

If the user enters the payment information incorrectly, the system informs the user about this and asks him to make corrections.


##### Postconditions:

* The user has a registered account in the Binel system.
* Successfully verified users are redirected to the login page for further access.



##### Exceptions:

Account Lockout: 
* After three consecutive unsuccessful verification attempts, the user's account will be temporarily locked for 10 minutes. During this time, the user cannot attempt to create an account.
* Existing User during Registration: If the entered information matches an existing user account, an error message is displayed, notifying the user that the registration cannot be completed. Additionally, a security notification is sent via email, and the user is directed to the login page.



#### Diagram: 
![Start](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/147702095/451280cf-bb4b-49e7-9e61-381e09abbd53)






####  Donate Post Sharing & Use Case

#### Use Case:

##### Actors:

* User (Individual): Individual donor.
* User (Organization): Organization receiving donations.


##### Description:

The Donate Post Sharing page provides a space for users to share certificates and posts related to their donations, allowing interaction with other users. During certificate sharing, measures are taken against inappropriate content and misuse. If inappropriate content is detected, the user is warned, and correction is expected. Additionally, accounts displaying continuous inappropriate behavior are permanently banned. To make a share, users must have made a successful donation within the last 7 days.

##### Preconditions:

* Binel application is installed and operational. The user has created an account and logged in. The user has made a successful donation within the last 7 days. 



##### Main Flow:

* The user accesses the "Donate Post Sharing" page in the Binel application. To make a share, the user must have made a successful donation within the last 7 days.
*  Donation Condition: If the user has not made a successful donation within the last 7 days, permission to share is denied, and the user is informed. 
*  Individual donors can create certificates and posts related to the organization they donated to. The shared content is reviewed by a moderation algorithm. 
*  Inappropriate Content: If the moderation algorithm detects inappropriate content, the user is warned, and correction is expected. 
*  Misuse: Accounts displaying continuous inappropriate and misuse behavior are permanently banned. 
*  Organizations receiving donations can share details of received donations. Users and organizations can like and comment on shares. Users can share posts on other social media platforms. 
*  Users can filter shares by categories.



##### Alternative Flow:

*  Incomplete Information Entry: Description: If the user leaves donation certificate or details incomplete, Action: The system displays a warning and requests the addition of missing information. Inappropriate Content Detected: Description: If the moderation algorithm detects inappropriate content in the shared content, Action: The user is warned, and they are required to correct or change the content. Misuse Detected: Description: If continuous inappropriate and misuse behavior is detected in user accounts, Action: The user account is permanently banned.



##### Postconditions:

* If the user has made a successful donation and meets the donation conditions, the share is successfully completed. Users and organizations can like and comment on shares. Users can share posts on other social media platforms. Measures are taken in case of inappropriate content and misuse. Users can filter shares by categories.




##### Exceptions:

* Donation Condition Not Met: Description: If the user has not made a successful donation within the last 7 days, Action: Permission to share is denied, and the user is informed.




#### Diagram: 
![2 di](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/147702095/d1c9a1dc-5c7c-4d6a-8943-8a668252fb51)









#### Normal Post Sharing Description & Use Case
Use Case: 

Actors:
Primary Actor: User (Organization)
Secondary Actors: Binel System, External Social Media Platform

Description:
This use case outlines the process of an organization user creating a post on the Binel web application, incorporating text, images, and other media elements. Additionally, the user has the option to seamlessly integrate content from an external social media platform, such as a video from YouTube, into their Binel post.

Preconditions:
* The Binel web application is accessible and running.
* The organization user has valid credentials (email address and password) for Binel.
* The organization user is successfully logged into the Binel web application.

Main Flow:
* The organization user navigates to the Binel web application and logs in using their registered email address and password.
* Upon successful authentication, the system grants access to the organization user's personalized dashboard.
* Within their dashboard, the organization user selects the "Create Post" button.
* The system presents content fields for text, images, and other media, allowing the organization user to input relevant information.
* Simultaneously, the organization user has the option to integrate content from an external social media platform.
* The user selects the "Add External Content" option and pastes the link or content of a video from the external platform.
* The system validates the entered content, checking for correctness and compliance with community guidelines and platform policies.
* If the content passes validation, the system proceeds to save the post information to the database.
* If there are any errors in the input data, the system provides an error message indicating the issue, such as invalid format for text, images, etc.
* In the case of external content integration, the system checks the connection to the external social media platform.
* If the connection is unsuccessful, the system notifies the organization user with an error message related to external content interaction or link connectivity issues.
* If there are no errors, the system saves the post information to the database and shares it on the organization user's profile page.

Postconditions:
* The organization user's post, created with text, images, and potentially integrated external content, is successfully published on the Binel web platform.
* The post complies with community guidelines and platform policies for organization users.
* Other users on the Binel web platform, including individual and organization users, can view, engage with, and respond to the shared post.

Exceptions:
Invalid Content Format:
* If the organization user-provided content, such as text, images, etc., does not adhere to the required format, the system notifies the organization user with an error message.
* The organization user is prompted to correct the format issues before proceeding.

External Content Interaction Issue:
* If there is an issue with the organization user's interaction with external content or a problem with the link, the system notifies the organization user with an error message.
* The organization user is prompted to review the external content or connection and address any issues before proceeding.

Diagram:
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/91434618/76b4af19-ce75-4688-a263-fd4ff927aa7e)


#### Search Description & Use Case
Use Case:
Actors:
Primary Actor: Visitor
Secondary Actor: Binel Database

Description:
This use case outlines the process by which visitors, who are not logged in, can search and filter donation campaigns on the Binel web application based on keywords and color tags. The Binel Database plays a key role in retrieving and presenting the filtered campaign information for visitors.

Preconditions:
* The Binel web application is accessible and running.
* Donation campaigns with associated color tags have been created on the Binel platform.

Main Flow:
* The visitor accesses the Binel web application without the need for authentication.
* The visitor navigates to the campaign search and filtering section on the website.
* The system presents options for keyword search and color tag filtering.
* Keyword Search:
   - The visitor enters a specific term or keyword in the search bar.
   - The Binel Database is queried to filter and retrieve donation campaigns containing the entered keyword.
   - If no campaigns are found, the system displays a "Campaigns Not Found" error message.
* Color Tag Filtering:
   - The visitor selects a specific color tag associated with the type of assistance they are interested in (e.g., blue for animal-related campaigns).
   - The Binel Database is queried to filter and retrieve donation campaigns tagged with the selected color.
   - If no campaigns are found, the system displays a "Campaigns Not Found" error message.
* The visitor can combine both keyword search and color tag filtering to narrow down the campaign results.
* The Binel Database updates the campaign list based on the applied filters.

Alternative Flow:
Invalid Input:
* If the visitor enters an invalid keyword or selects an unsupported color tag, the system provides an error message.
* The visitor is prompted to correct the input before reapplying the filters.

Postconditions:
* The visitor views a filtered list of donation campaigns based on their specified keyword and color tag filters.
* The campaigns displayed comply with the applied filters.

Exceptions:
Campaigns Not Found:
* If no campaigns are found based on the applied filters, the system displays a "Campaigns Not Found" error message.
* The visitor is encouraged to modify their search criteria and try again.


Diagram:
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Binel/assets/91434618/46f1f220-2fc4-41c8-bb44-1464710c485d)


## Other Requirements
### Documentation Requirements

#### System Architecture Documentation:
System Architecture Documentation for the Binel project is imperative in providing a comprehensive understanding of the system's structure. This includes detailed architectural diagrams showcasing components, modules, and their interactions. Furthermore, it encompasses a description of the technologies, frameworks, and libraries integral to the system architecture. The documentation delves into the intricacies of data flow, elucidates user authentication mechanisms, and identifies integration points with external systems, ensuring a holistic view for stakeholders.

#### User Guides:
User Guides are pivotal in facilitating a seamless interaction with the Binel platform. End User Documentation, tailored for both web and mobile applications, offers clear and concise instructions on platform navigation, donation procedures, and feature interactions. Troubleshooting guides are included to address common user issues, enhancing the overall user experience.


#### Admin Documentation:
Admin Documentation is designed for those overseeing the Binel system, providing insights into user management, donation monitoring, and other administrative tasks. It includes security guidelines and best practices, empowering administrators to safeguard the system and its users effectively.


#### Technical Specifications:
Technical Specifications cater to developers, offering in-depth information on both front-end and back-end components. API documentation details endpoints, request-response formats, and authentication mechanisms. Simultaneously, database schema documentation visually represents the underlying database structure and relationships between entities, serving as a crucial resource for development teams.


#### Testing Documentation:
Testing Documentation ensures the robustness of the Binel system. Test plans outline the scope, approach, and required resources for various testing phases, including unit testing, integration testing, and user acceptance testing. Comprehensive test cases, complete with expected outcomes, guarantee thorough coverage of system functionalities. Performance testing documentation details various scenarios, associated metrics, and resultant performance results, contributing to the system's reliability and efficiency.


#### Project Management Documentation:
Project Management Documentation includes a project charter providing an overview of objectives, scope, and stakeholders. The project schedule, with milestones, deadlines, and resource allocation, ensures effective project planning. A risk management plan identifies potential risks and outlines mitigation strategies, enhancing the project's resilience.


#### Legal and Compliance Documentation:
Legal and Compliance Documentation ensures adherence to relevant data protection laws, payment regulations, and other legal requirements. Terms of Service and Privacy Policy documents are provided for end users, establishing transparency and compliance.



#### Change Management Documentation:
Change Management Documentation includes change logs documenting system modifications, encompassing feature additions, bug fixes, and updates. Version control documentation outlines the branching strategy and release management process, ensuring systematic evolution and enhancement of the Binel system.


### Legal and Regulatory Requirements

#### User Agreements:

##### Terms of Service (ToS): 
Binel acknowledges the importance of a robust Terms of Service agreement to establish the rules and guidelines for user engagement on the platform. This document outlines permissible behavior, rules of engagement, and limitations of liability, fostering a transparent and fair environment for all users.

##### End User License Agreement (EULA): 
In cases where software is downloadable or requires installation, Binel recognizes the necessity of an End User License Agreement (EULA). This agreement delineates the terms under which users can use the software, ensuring clarity and adherence to legal requirements.


#### Privacy Policies: 

##### Data Collection and Usage:
Binel's privacy policy is designed to be transparent, explicitly detailing the types of user data collected, the purposes of collection, and how this data will be utilized within the platform. This commitment to transparency empowers users to make informed decisions about their data.

##### Data Security Measures:
Binel prioritizes the security of user data, committing to robust security measures such as encryption, secure storage, and protective mechanisms against unauthorized access. This safeguards user information from potential threats and breaches.

##### Data Sharing and Third-Party Partnerships:
Binel is dedicated to transparent communication regarding the sharing of user data with third-party entities, clearly stating the purposes of such sharing. This ensures that users are aware of and consent to any external collaborations involving their data.


#### Regulatory Compliance:

##### KVKK (Kişisel Verilerin Korunması Kanunu): 
Binel is fully compliant with Turkey's Personal Data Protection Law (KVKK), upholding the lawful processing and protection of personal data. This commitment aligns with the platform's dedication to privacy and data security.

##### Accessibility Compliance: 
Accessibility Compliance is a pivotal aspect of Binel's commitment to creating an inclusive and user-friendly donation platform. The platform adheres to widely recognized accessibility standards, such as the Web Content Accessibility Guidelines (WCAG), to ensure that individuals with disabilities can seamlessly navigate, interact, and contribute to the Binel community.The implementation of WCAG guidelines involves various considerations, including providing alternative text for non-text content, ensuring keyboard accessibility, and creating a logical and intuitive navigation structure. Binel takes proactive measures to make its web and mobile applications perceivable, operable, and understandable for users with diverse abilities.This commitment to accessibility extends to features such as adaptable text sizes, sufficient color contrast, and the compatibility of assistive technologies. By following these standards, Binel aims to eliminate barriers and enhance the overall user experience for individuals with disabilities, fostering an environment where everyone can participate in the donation process without encountering undue challenges. Binel's dedication to Accessibility Compliance underscores its mission to make philanthropy accessible to all, regardless of individual abilities or disabilities.

##### Payment Regulations:
Binel complies with relevant payment regulations to ensure the secure and protected processing of financial transactions on the platform. This commitment is integral to fostering user trust in the donation process.


#### Data Retention Policies:

##### Defined Data Retention Policies: 
Binel has clearly defined policies on how long user data will be retained, emphasizing transparency in data management. Users are informed of these policies, and procedures for data deletion upon user request or account closure are in place.


##### Cookie Policies: 
Binel maintains a transparent cookie policy outlining the types of cookies used, their purposes, and mechanisms for user consent. This commitment to clear communication empowers users to manage their cookie preferences.

##### Children's Online Privacy Protection Act (COPPA) Compliance:
Binel ensures compliance with COPPA if the platform targets or knowingly collects information from children under 13. Parental consent is obtained before collecting any personal information from minors.

##### GDPR (General Data Protection Regulation) Compliance:
If catering to users in the European Union, Binel is committed to GDPR compliance, including user consent mechanisms and the right to be forgotten. This commitment aligns with Binel's dedication to global privacy standards.

#### Dispute Resolution Mechanisms:

##### Clear Dispute Resolution Mechanisms:
Binel provides clear mechanisms for dispute resolution, including contact information for dispute resolution entities and legal authorities. This commitment reinforces Binel's dedication to fair conflict resolution.

#### Updates and Amendments:

##### Notification of Updates:
Binel is committed to notifying users of any updates or amendments to legal agreements and policies, ensuring transparency and providing users with the opportunity to review and consent when required. This commitment fosters a relationship of trust between Binel and its users.


#### Ethical Considerations:

##### Incorporation of Ethical Considerations:
Binel incorporates ethical considerations into its operations, ensuring the responsible use of the platform in line with societal norms and values. This commitment reflects Binel's dedication to fostering a socially responsible donation platform.
















## Appendices

https://medium.com/atdijital/agile-%C3%A7evik-proje-y%C3%B6netimi-nedir-f07eaf0b172c

***
