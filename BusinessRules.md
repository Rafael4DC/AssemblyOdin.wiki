# Introduction: 
This document serves as an authoritative guide to the domain model of our educational system. Its primary purpose is to delineate the structure and relationships of various entities that collectively represent the functional and data-driven aspects of our application. It is intended for use by developers, project managers, and stakeholders to gain a comprehensive understanding of how the application's backend is organized, the roles of different user types, and how the academic process is managed and tracked within the system.

# Domain Model Overview: 
<p align="center">
  <img src="https://github.com/Rafael4DC/AssemblyOdin/assets/80893506/05c0c470-fea7-464a-8521-4732800664c8" alt="a"/>
</p>
The domain model for our application is designed to facilitate the management and tracking of educational activities within Assembly. It consists of several interrelated entities that reflect the organization of the institution, its users, and the educational processes.

## Entities Overview:

* Users: Represents individuals who interact with the system, each associated with a unique role determining their access levels and capabilities within the application.

* Student: This entity is dedicated to storing the academic credits for individuals enrolled in Voc's.

* Teacher: Another subset of users, these are the educators responsible for delivering courses and assessing students' progress.

* Role: Defines the various roles that users can have, each role encapsulating a set of permissions and responsibilities.

* Tech: Represents a theory class that students enroll in, with details on the schedule, summary of the class and associated curricular units.

* Tech Students: This junction table is utilized to record the attendance of students in theory classes.

* Curricular Unit: Encapsulates the academic content covered in courses, outlining the subject matter and its objectives.

* Voc: This entity represents the practical classes that students can independently schedule.


## Relationships Overview:

* Users are linked to Roles, indicating the type of user within the system (e.g., student, teacher, admin).

* Teachers are associated with Techs, indicating which teacher is responsible for which theory class.

* //Students are linked to Techs through the Tech_Students entity, allowing for the association of a student with one or more technical courses.

* Techs are associated with Curricular Units, specifying the academic content that will be taught in each course.

* VOCs are tied to both Curricular Units and Students, reflecting the pratical classes students have attended.

# Detailed Entity Descriptions: 
Break down each entity, describing its purpose, attributes, and relationships with other entities.

# Business Rules: 
For each entity or process, detail the business rules that apply. Group them by type (validation, operational, etc.) for clarity.

# Examples and Use Cases: 
Provide examples or use cases that illustrate how the business rules apply in real-world scenarios.
