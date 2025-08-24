# Name of application: FacultySync
# Version: 0.7

Parent Interface Class - Concrete Child Class

CourseDAOInt - CoursesDAO  (Used in CoursesController)

OfficeHoursDAOInt - OfficeHoursDAO (Used in OfficeHoursController)

ScheduleDAOInt - ScheduleDAO (Used in SearchScheduleController)

TimeSlotsDAOInt - TimeSlotsDAO (Used in TimeSlotsController)


Objective 
This document outlines the functional description of a single user desktop application, named FacultySync, which is designed to help faculty members schedule and manage and track their hours efficiently.

Software Overview 

Problem Statement 
Managing faculty hours is often inefficient due unstructured scheduling, leading to overlapping appointments, long wait times, and miscommunication. Traditional methods like manual sign-ups and email-based scheduling contribute to disorganization. Therefore, “FacultySync” can be a valuable tool for faculty members.

Scope 
The user of this software is targeted for faculty members with minimal knowledge of using computers.


Functional Requirements
2.3.1 Data Definition
User shall define new semester office hours by selecting the semester (dropdown list), year (text field, integer), and days (check boxes), semester and year input boxes signified in red to show it is a required field
User shall define semester time slots by toggling time picker
User shall define courses taught by entering in course code (text field, string), course name (text field, string), and section number (text field, string)
Information saved for use on other pages and duplicate entries for courses will be prevented

2.3.2 Data Entry
User shall create new office hour scheduling by entering in student name (text field, string), schedule date (date-picker), time slot (dropdown list, same as 2.), course (dropdown list, from courses defined by user), reason (text field, optional), and comment (text field, optional)
Information saved for use on other pages, no duplicate check

2.3.3 Data Manipulation
User granted ability to edit information in section 2.3.1
User can search for student office hours by typing in student name (text field, string), schedule data shown in tabular format, user can edit schedule details and delete after search is completed

2.3.4 Reports
User is given notification regarding schedule for the day upon launching app and shall receive a report on all schedules based on course selection (dropdown list)

2.4 	Nonfunctional Requirements
The application must be a desktop application
The application shall not have a login page and be single user
The application shall be able to run Windows, Mac, and Linux 
Users with minimal technology knowledge shall be able to use the application
All data files must be in flat files or the SQLite database. Cloud databases shall also be used such as AWS. NO OTHER DATABASES ARE ALLOWED 
Select an eye catching name for the application.
The software shall not allow users to leave required fields empty or enter wrong sequence of input.


