# **Mini Student Management System** (alias: MSMS, MSTwice)!
## **All roles:**  
1. Login  
2. Show function menu  
3. View profile info  
4. Change password  
5. Logout  
## **About Login & Password Mechanism:**  
This system will automatically generate an account based on Student ID and Date of birth of a person whose information is extracted from database!  
Moreover, MSMS is a hierarchical system which has 3-layers architecture (CLI on top, basic functionalities in the middle, and data manipulation at the bottom.)  
About the login part, we have different classes corresponding to each access levels of the system: _**Admin, Lecturer & Student.**_
### Admin Level (Academic Staff):  
Can use all functions which could interact with classes, courses, scoreboards and attendance list include importing, deleting, updating, viewing and exporting data into files.
### Lecturer Level:  
* View list of courses in the current semester.  
* View list of students of a course.  
* View attendance list of a course.    
* Edit an attendance.   
* Import scoreboard of a course (midterm, final, lab, bonus) from a *.csv file.  
* Edit grade of a student  
* View a scoreboard  
### Student Level:  
* Check-in.  
* View check-in result.  
* View schedules.  
* View his/her scores of a course. 
### Hash Mechanism used for password security:  
SHA-1 is used as the password hashing mechanism (first found at <http://www.zedwood.com/article/cpp-sha1-function>).
```
    ============
    SHA-1 in C++
    ============
 
    100% Public Domain.
 
    Original C Code
        -- Steve Reid <steve@edmweb.com>
    Small changes to fit into bglibs
        -- Bruce Guenter <bruce@untroubled.org>
    Translation to simpler C++ Code
        -- Volker Grabsch <vog@notjusthosting.com>
```  
## How we organize the data
```
/MSMS-G1/
|   Login.cpp
|   Login.h
|   main_Menu.cpp
|   Menu.cpp
|   Menu.h
|   _INCLUDES_.h
|
|---sha1
|      sha1.cpp
|      sha1.h
|   
+---data
|   +---Attendances
|   |       Class1_Course1_Day1.txt
|   |       
|   +---Info
|   |       Lecturer.txt
|   |       Student.txt
|   |       
|   +---Login
|   |       Admin.txt
|   |       Lecturer.txt
|   |       Student.txt
|   |       
|   +---Scores
|   |       Class1_Course1.txt
|   |       
|   \---Terms
|           Class1_Course1.txt
|           
+---import
|   +---courses
|   |       18CLC1 course.csv
|   |       18CLC2 course.csv
|   |       18CLC3 course.csv
|   |       18CLC4 course.csv
|   |       18CLC5 course.csv
|   |       18CLC6 course.csv
|   |       
|   \---student_info
|           18CLC1.csv
|           18CLC2.csv
|           18CLC3.csv
|           18CLC4.csv
|           18CLC5.csv
|           18CLC6.csv
|       
```