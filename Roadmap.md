# Roadmap for the project

### Version 0.1.

- [ ] basic service with possibilities to:
  
    - [ ] create users and employees

    - [ ] create teams

    - [ ] create departments

    - [ ] set users info (like skills, bio, etc, grades)

    - [ ] set users goals

    - [ ] basic permissions according to user role (manager, user, etc)

    - [ ] basic authorisation

    - [ ] mechanism of data exporting as additional application _(application 1)_

    - [ ] internal REST API to operate from different separated modules (end points to get users, some statistics and so on)

    - [ ] basic statistics and end points
 
         - [ ] count of users

         - [ ] count of teams and crews

         - [ ] count of departments

         - [ ] selections by grade, skills, etc
- [ ] UI Kit 

- [ ] UI templates (a few common pages)

- [ ] React.js UI (TBD, might be like another project)


### Version 0.2

- [ ] set user goals for different periods

- [ ] self review 

- [ ] manager review

- [ ] basic analysis of reviews

- [ ] end points to get these extended statistics


### Version 0.3

- [ ] reviews by employees

- [ ] extended statistics

     - [ ] get reviews statistic by employees in different views

      - [ ] get statistics for teams, departments 


### Version 0.4

 - [ ] extended statistics

      - [ ] get statistics for any grade
    
      - [ ] get statistics for skills 

      - [ ] get statistics for skills and grades 

      - [ ] get statistics for skills and grades  in teams / departments





***
## **APPLICATIONS**

### Application 1. Extension to export statistics in different views.

There will be a web service (PRTool generally) where there is a link/button to Export tool. Export tool might be as external application (e.g. like office online when we open it from micorosoft web site). That means it can have either its own back-end on the another port and front-end. 

It can be implemented using different tools, platforms, languages. PRTool is a micro service based application with strict SLAs. Just follow the SLA and it will work.  

The requirement:

Create an application with user friendly interface (which will have a PRTool UIKit look) with next possibilities: 

- authorise a user and his role

- show permitted operations of exporting according to this role

- export into CSV, PDF reports of statistics (user counts, team crews, different stuff like reviews statistics and so on. TBD)



