# CivicFix – Smart Public Issue Reporting and Resolution Platform

## 1. Problem Statement

Citizens frequently face public infrastructure problems such as potholes, damaged roads, garbage accumulation, water leakage, drainage problems and broken streetlights. However, reporting these issues and tracking their resolution can be difficult due to a lack of transparency, delayed responses and inefficient communication between citizens and government authorities.

CivicFix aims to provide a centralized digital platform where citizens can easily report civic issues using text, images or voice input in supported Indian languages. The system uses AI-powered road damage detection and smart duplicate complaint detection to support efficient complaint management. It also enables authorities to track and resolve complaints, allows citizens to verify completed work through before-and-after images, and encourages community participation through a rewards and leaderboard system.

The goal is to make civic issue reporting more accessible, transparent and efficient.

## 2. Actors and Their Responsibilities

### 2.1 Citizen

- Register and log in.
- Select a preferred language.
- Report civic issues using text, images or voice in supported Indian languages.
- Track complaint status.
- Verify completed work using before-and-after images.
- Earn reward points and badges.
- View location-based leaderboards.

### 2.2 Department Officer

- Log in using an account created or approved by an admin.
- View complaints assigned by the admin.
- Update complaint progress.
- Upload after-repair images.
- Submit complaints for citizen verification.

### 2.3 Admin

- Log in using an authorized admin account.
- Manage citizens and department officers.
- Manage departments and service areas.
- Review and assign complaints based on location.
- Review potential duplicate complaints.
- Monitor complaint resolution.
- Manage reward rules and platform activities.

## 3. Project Scope

CivicFix is designed as an India-wide civic issue reporting and resolution platform. It aims to connect citizens with the appropriate local authorities across different states, districts, cities and towns.

### 3.1 Key Scope

1. **Geographical Coverage:** Support multiple states, districts, cities, towns and localities across India.
2. **Multilingual Support:** Allow citizens to interact with the platform in multiple Indian languages, starting with Kannada, Hindi and English.
3. **Location-Based Complaint Assignment:** Identify the appropriate local authority based on the complaint location and issue category.
4. **Civic Issue Management:** Support reporting of potholes, damaged roads, garbage accumulation, water leakage, drainage problems and broken streetlights.
5. **AI-Powered Detection:** Identify possible road damage from uploaded images.
6. **Duplicate Complaint Detection:** Identify potentially duplicate reports using location and complaint information.
7. **Resolution Verification:** Allow citizens to verify completed work using before-and-after images.
8. **Citizen Engagement:** Encourage participation through points, badges, certificates and leaderboards at locality, city, district and state levels.

### 3.2 Initial Implementation

The platform will initially be developed and tested using selected locations in Karnataka, while keeping the architecture scalable for expansion across India.

### 3.3 Project Goal

To create a transparent, accessible and intelligent platform that improves communication between citizens and local authorities and helps build cleaner and safer communities.

## 4. Functional Requirements

### 4.1 User Authentication and Roles

- FR-01: The system shall allow citizens to register and log in.
- FR-02: Department officer and admin accounts shall be created or approved through an authorized admin process.
- FR-03: The system shall provide role-based access to different features.
- FR-04: Users shall be able to manage their profiles and preferred language.

### 4.2 Complaint Reporting

- FR-05: Citizens shall be able to report issues by selecting a category and entering a description.
- FR-06: Citizens shall be able to upload images or report issues using voice input in supported Indian languages.
- FR-07: The system shall capture the complaint location using GPS or allow citizens to select it manually.
- FR-08: The system shall generate a unique complaint ID for every submitted complaint.

### 4.3 AI-Powered Road Damage Detection

- FR-09: The system shall analyze uploaded road images to identify possible road damage.
- FR-10: The system shall display the AI prediction and confidence score for review.
- FR-11: The system shall allow authorized users to review AI predictions.

### 4.4 Duplicate Complaint Detection

- FR-12: The system shall identify potentially duplicate complaints using location, category and description.
- FR-13: The system shall flag possible duplicates for admin review instead of automatically rejecting them.

### 4.5 Complaint Assignment and Tracking

- FR-14: The system shall identify the appropriate department based on complaint category and location.
- FR-15: Admins shall be able to assign or reassign complaints to department officers.
- FR-16: Officers shall be able to view their assigned complaints and update their status.
- FR-17: Citizens shall be able to track complaint progress.

### 4.6 Resolution Verification

- FR-18: Officers shall be able to upload after-repair images.
- FR-19: Citizens shall be able to confirm whether the reported issue has been resolved.
- FR-20: Citizens shall be able to dispute an incomplete resolution with a reason.

### 4.7 Rewards and Leaderboard

- FR-21: The system shall award points for validated citizen contributions.
- FR-22: The system shall provide badges based on citizen achievements.
- FR-23: Citizens shall be able to view leaderboards based on their locality, city, district or state.

### 4.8 Admin Management

- FR-24: Admins shall be able to manage users, departments and service areas.
- FR-25: Admins shall be able to review complaints and potential duplicates.
- FR-26: Admins shall be able to monitor complaint progress and manage reward rules.

### 4.9 Notifications and Maps

- FR-27: The system shall notify users about complaint submissions, assignments and status updates.
- FR-28: The system shall display complaints on a map with filters for category, location and status.

## 5. Non-Functional Requirements

### 5.1 Security

- NFR-01: User passwords shall be securely hashed before storing them.
- NFR-02: The system shall provide role-based access control for citizens, officers and admins.
- NFR-03: The system shall validate user inputs and protect against unauthorized access.
- NFR-04: Uploaded images and user data shall be protected from unauthorized access.

### 5.2 Performance

- NFR-05: The system shall respond to normal user requests within a reasonable time.
- NFR-06: The system shall use pagination and database indexing to handle large numbers of complaints efficiently.

### 5.3 Scalability

- NFR-07: The system shall support expansion across multiple states, districts, cities and local authorities in India.
- NFR-08: The system shall support increasing numbers of users and complaints without requiring major architectural changes.

### 5.4 Usability

- NFR-09: The interface shall be simple and easy to use for citizens with different levels of technical knowledge.
- NFR-10: The platform shall support multiple Indian languages.
- NFR-11: The system shall provide a responsive interface for mobile phones, tablets and desktops.
- NFR-12: Voice reporting shall be optional, with manual text entry available as an alternative.

### 5.5 Reliability

- NFR-13: The system shall protect complaint data from accidental loss.
- NFR-14: If AI or speech recognition services are unavailable, citizens shall still be able to submit complaints manually.
- NFR-15: The system shall maintain accurate complaint status and activity records.

### 5.6 Maintainability

- NFR-16: The application shall follow a modular architecture.
- NFR-17: The source code shall be organized and documented for easier maintenance and future updates.

### 5.7 Privacy

- NFR-18: The system shall collect only the information required for complaint management.
- NFR-19: Citizens' personal information and location details shall only be accessible to authorized users for legitimate purposes.

### 5.8 Accuracy and Fairness

- NFR-20: AI predictions and duplicate detection results shall be treated as suggestions that require human review where appropriate.
- NFR-21: The system shall allow citizens to correct speech-to-text transcription errors before submitting complaints.