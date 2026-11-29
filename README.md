# MyGVP – Campus Management Application

## 1. Executive Summary

MyGVP is an Android-based campus management application developed for **Gayatri Vidya Parishad College for Degree and PG Courses (A)** to provide students with a centralized digital platform for accessing academic information and campus-related services.

Before the development of MyGVP, students did not have a unified platform to access these services in one place. Addressing this gap, the application was developed as a single point of access for essential student requirements, reducing the need to rely on separate channels for different academic and campus-related activities.

MyGVP provides dedicated login access for **Students, Faculty and Administrators**, with role-specific interfaces and functionalities. Its primary focus is to simplify the student experience by bringing important academic and campus services together, including:

- **Academic Results:** Access to examination results and academic performance.
- **Attendance:** View student attendance information.
- **Fee Details:** Access relevant fee information and payment details.
- **Syllabus:** View academic syllabus information.
- **Personalized Dashboard:** A dedicated student dashboard for accessing relevant services.
- **Chatbot:** An interactive interface for handling student queries.
- **Lost & Found:** A dedicated section for reporting and viewing lost and found items.
- **Campus Information:** Access college-related details and information.
- **Achievements:** A platform for showcasing and submitting student achievements.
- **Events & Updates:** Access information about college events and important updates.

The application is developed using **Java and XML in Android Studio**, with **Firebase** supporting authentication and backend data management.

MyGVP was developed as a collaborative initiative to address the absence of a centralized digital campus platform at the college and make essential academic and campus information more accessible to its students.

## 2. Problem Statement

Prior to the development of MyGVP, students at Gayatri Vidya Parishad College for Degree and PG Courses (A) did not have a single, centralized digital platform to access their academic information and essential campus-related services.

Information such as examination results, attendance records, fee details and syllabus was not available through one unified mobile application. Students also lacked a common digital platform to access campus information, stay informed about college events and updates, submit achievements, or report lost and found items.

This created a need for a solution that could bring these services together and make relevant information more accessible to students.

**MyGVP was developed to address this gap** by providing a centralized Android application with dedicated access for students, faculty members and administrators.

The application aims to:

- Provide students with a centralized platform to access examination results and academic information.
- Make attendance, fee details and syllabus easily accessible.
- Offer personalized dashboards based on user roles.
- Provide a chatbot interface to assist students with their queries.
- Establish a common platform for campus information, achievements and event updates.
- Simplify the process of reporting and viewing lost and found items.

Through these capabilities, MyGVP aims to reduce dependency on disconnected information channels and establish a more organized digital campus experience for the GVP community.

## 3. Development Methodology

MyGVP was designed and developed as a role-based Android application, following a modular approach that brings different campus activities under a unified mobile platform. The application is built using Java and XML in Android Studio, with Firebase integrated to support authentication and backend data management.

### Application Architecture

The application is structured around three user roles: Student, Faculty and Administrator. Each role has a dedicated login interface and dashboard, providing access to functionalities relevant to its responsibilities.

The **Student Module** forms the central part of the application. It brings together academic and campus-related services through a personalized dashboard, allowing students to access examination results, attendance records, fee details and syllabus information. It also provides dedicated interfaces for achievements, sports, campus information, events, Lost & Found activities and student queries through the chatbot.

The **Faculty Module** supports academic and student-related activities. Faculty members can work with attendance records, examination results, student achievements, fee information and Lost & Found reports through their dedicated interface.

The **Administrator Module** provides the administrative interface for managing student and faculty information and handling relevant administrative activities within the application.


### Authentication and Backend Integration


MyGVP incorporates a role-based authentication mechanism for Students, Faculty members and Administrators. In addition to the primary login process, an email-based OTP verification mechanism is implemented as an additional security layer.

A one-time password (OTP) is sent through a separate email account configured for the verification process, allowing users to complete an additional verification step before gaining access.

Firebase Authentication supports the user authentication workflow, while Firebase Realtime Database manages the application's academic and campus-related data.

Firebase serves as the backend foundation of MyGVP. Firebase Authentication is integrated into the login workflow, while Firebase Realtime Database is used to store and retrieve application data.

The application uses these services to connect its different user modules with a common backend, supporting access to relevant information across the platform. This integration forms the data layer connecting the Android application with its academic and campus-related functionalities.
<!-- <img width="335" height="298" alt="image" src="https://github.com/user-attachments/assets/24e4dbf5-111d-441e-8d6e-59d1b18d0970" /> -->
<p align="center">
  <img src="screenshots/database.png" width="250" alt="MyGVP Login">
</p>
<!-- ![MyGVP Login](screenshots/database.png) -->


### Application Development

The Android application was developed in Android Studio, with Java used for application logic and XML for interface design. Development involved building the role-specific dashboards, implementing individual modules and integrating the backend services into a unified application.

The overall approach was to keep the application modular, maintain distinct user experiences for each role and bring essential campus services together within a single mobile interface.

## 4. Skills and Technologies

| Area | Technology |
|---|---|
| Programming | Java |
| UI Development | XML |
| IDE | Android Studio |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| Cloud Services | Firebase Storage, Firebase Analytics |
| Image Loading | Glide |
| Media Integration | Cloudinary |
| Build Automation | Gradle |

## 5. Future Enhancements

- **Push Notifications:** Integrate notifications to communicate academic updates, announcements and important campus information.
- Further improvements to academic reporting and campus services.
- Additional enhancements to application usability and performance.


## 8. Application Modules & Role-Based Functionality

MyGVP is structured around three user roles: Student, Faculty, and Administrator. Each role has a dedicated login interface and access to a separate dashboard based on its responsibilities. This role-based architecture organizes academic information and administrative operations within a single Android application. Users are authenticated before accessing their respective modules, with email-based OTP verification providing an additional layer of login security.

### 8.1 Student Module

The Student Module provides a personalized interface for accessing academic information and campus services. It brings together student-related resources, including academic records, fee information, learning materials, achievements, and institutional updates. Students can also explore faculty information, browse the campus gallery, and interact with ChatGVP for academic and campus-related queries. The achievement portal includes certificate uploads with text recognition through Google ML Kit OCR, helping students maintain a digital record of their accomplishments.

**Key Features:**
- Attendance and examination-related information
- Fee details
- Syllabus and academic calendar
- Achievement management with OCR-based text recognition
- Faculty and student directories
- Campus gallery
- ChatGVP – AI-powered assistant

### 8.2 Faculty Module

The Faculty Module provides a dedicated access point for faculty members through the application's role-based authentication system. It separates faculty access from student and administrator access, ensuring that users enter the interface intended for their role. Faculty members can use the institutional resources and application services made available through their dashboard. The module forms an important part of MyGVP's centralized structure by connecting faculty access with the wider campus information system.

**Key Features:**
- Dedicated faculty login and dashboard
- Faculty profile and departmental information
- Access to available institutional resources
- ChatGVP assistance for academic and campus-related queries

### 8.3 Administrator Module

The Administrator Module acts as the management interface of MyGVP, providing tools to maintain student and faculty records. Administrators can manage user information, update faculty profiles, and import student data through Excel spreadsheets. The dashboard also provides access to fee management and notice broadcasting functionalities. With Firebase Realtime Database integration, administrative changes can be synchronized with the application, helping maintain consistent information across the platform.

**Key Features:**
- Student record management
- Faculty profile management
- Add, edit, and delete user records
- Bulk student data import using Excel files
- Fee management
- Broadcast notices
- Administrative dashboard and system overview

## 7. Project Overview & Team Details

MyGVP is an academic software development project undertaken at Gayatri Vidya Parishad College for Degree and PG Courses (A). The application was developed to provide a centralized digital platform for students, faculty, and administrators to access essential academic information and campus services. The project involved collaborative development, covering application design, backend integration, and implementation of role-based functionalities.

### Project Details

- **Project Name:** MyGVP – Campus Management Application
- **Institution:** Gayatri Vidya Parishad College for Degree and PG Courses (A)
- **Platform:** Android
- **Project Type:** Academic Team Project
- **Development Approach:** Collaborative Software Development
- **Technology Stack:** Java, XML, Firebase Authentication, Firebase Realtime Database

### Team Leadership

**Role: Team Lead**

As the Team Lead, I coordinated the development team and contributed to planning, implementation, and integration of the application's modules. I also helped ensure consistency across the application and supported the team throughout the development process, from initial design to final implementation.
