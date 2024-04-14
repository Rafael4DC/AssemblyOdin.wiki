# Introduction: 
This document serves as an authoritative guide to the domain model of our educational system. Its primary purpose is to delineate the structure and relationships of various entities that collectively represent the functional and data-driven aspects of our application. It is intended for use by developers, project managers, and stakeholders to gain a comprehensive understanding of how the application's backend is organized, the roles of different user types, and how the academic process is managed and tracked within the system.

# Domain Model Overview: 
<p align="center">
  <img src="https://github.com/Rafael4DC/AssemblyOdin/assets/80893506/79bb8ed7-1636-4c6d-8b2d-c924f4cd87ee" alt="a"/>
</p>
The domain model for our application is designed to facilitate the management and tracking of educational activities within Assembly. It consists of several interrelated entities that reflect the organization of the institution, its users, and the educational processes.

## Entities Overview:

* Users: Represents individuals who interact with the system, each associated with a unique role determining their access levels and capabilities within the application.

* Student: This entity is dedicated to storing the academic credits for individuals enrolled in Voc's.

* Teacher: Another subset of users, these are the educators responsible for delivering courses and assessing students' progress.

* Role: Defines the various roles that users can have, each role encapsulating a set of permissions and responsibilities (e.g., student, teacher, admin).

* Tech: Represents a theory class that students enroll in, with details on the schedule, summary of the class and associated curricular units.

* Class Attendance: This junction table is utilized to record the attendance of students in theory classes.

* Curricular Unit: Encapsulates the academic content covered in courses, outlining the subject matter and its objectives.

* Voc: This entity represents the practical classes that students can independently schedule.


## Relationships Overview:

* Users are linked to Roles, indicating the type of user within the system.

* Teachers are associated with Techs, indicating which teacher is responsible for which theory class.

* //Students are linked to Techs through the ClassAttendance entity, allowing for the association of a student with one or more technical courses.

* Techs are associated with Curricular Units, specifying the academic content that will be taught in each course.

* VOCs are tied to both Curricular Units and Students, reflecting the pratical classes students have attended.

# Business Rules:

## Validation Rules

### Users

#### Username:

* Not Null: Validates that the username field is not left empty upon user creation or update.
* Format/Content: 

#### Email:

* Not Null: Ensures the email field is filled out, preventing blank entries.
* Email Format: Validates that the entered email conforms to a standard email format (e.g., user@example.com).


### Student

#### Credits

* Not Null: The value begins at the default 0, as it cannot be null.
* Range Validation: Points may be deducted, resulting in negative totals, if students play the game outside the designated time frame.

### Role

#### Name

* Unique: The name field is enforced to be unique across all Role entries in the database. This uniqueness constraint prevents duplicate roles from being created, ensuring that each role name represents a distinct set of permissions or access levels within the system.
* Not Null: Every role must have a name specified upon creation or updating.

### Tech

#### Date

* Validation Concerns: The date must not be earlier than today's date.

#### Summary

* Not Null:  This is critical for understanding the context and application of the technology within the educational framework.


### Class Attendance

#### Attended

Not Null: This field is critical for accurately tracking and analyzing student participation in classes.

### Curricular Unit

#### Name

* Not Null: This requirement guarantees that all curricular units are identifiable and can be referenced by their specific names.
* Uniqueness: Facilitate clearer identification and differentiation between units.

#### Description

* Not Null: This ensures that each curricular unit includes a description outlining its content, goals, or any other relevant details.

### Voc

#### Description

* Not Null: This rule ensures that all entries provide meaningful context about the activity.

#### Approved

* Not Null: The non-nullable constraint ensures that the approval status is explicitly recorded for every activity, clarifying its standing or acceptance within the pratical classes.

#### Date

* Validation Concerns: The date must not be earlier than today's date.

#### Length

* 


## Operational Rules

### Role Overview

In the application, access and permissions are determined based on roles to ensure that each user interacts with the system in a way that aligns with their responsibilities and needs. The system defines three primary roles: Student, Teacher, and Admin, each with distinct access levels and functionalities.

#### Student Role:

* Class Enrollment: Students can enroll in Theorical classes.
* Gaming Access: Points can be utilized for time on gaming computers.
* Practical Class Submission: Students have the ability to create and submit practical class that need approval.


#### Teacher Role:

* Class Management: Teachers are empowered to create theoretical classes.
* Attendance Tracking: They can mark attendance for students in theoretical classes.
* Summary Creation: Teachers can write summaries for the classes they conduct.
* Practical Class Approval: They have the authority to review and approve or reject students practical class submissions.

#### Admin Role:
* Full Application Access: Admins possess comprehensive access to all application functionalities. This includes, but is not limited to, user management (students and teachers), class management, system settings adjustments, and overview of all submissions and approvals.


### Voc Overview

Voc refers to the practical class sessions that students are required to do weekly at a time chosen by then. After a student has completed a class, it is then subject to a teacher's review for validation and approval.

#### Started and Ended:

* Each practical class is marked with a start and end date to track the duration of a student’s engagement. Upon completion of a VOC, students are awarded points, the quantity of which is determined by the time spent in that practical session.


## Domain Model Specification

Assembly Odin is an application designed to monitor the points students accumulate by attending and participating in classes. The system will be structured with three user roles: admin, students, and teachers. Students will exclusively access their class schedules, accumulated points, and create  practical sessions. Teachers will possess all student capabilities but can also schedule theoretical lessons, record attendance, and approve practical classes. Administrators will have unrestricted access to all functionalities of the system.

For each theoretical class, essential information such as the scheduled date and a summary of the lesson will be required. An attendance tracker for each student will ensure accurate recording of their presence. Practical Classes will specify starting and ending times to facilitate the accurate computation of points based on class attendance duration. Additionally, each class will include a detailed description and require a teacher's confirmation to validate that the practical session was conducted according to requirements.

Furthermore, both theoretical and practical classes will be linked to a specific curricular unit, outlining the fundamental topics addressed in the course throughout its duration.

