
<h1 align="center"> System Definition Document /Business Requirements Specification (BRS) </h1> 
<p align="center">
By Luke Hepokoski & Jose Suarez
</p>
<p align="center">
Version 1.0
</p>
 

## Employee Time Management System (ETMS) 

### **Revision History**  

| Date | Version | Description | Author |  
| :---: | :---: | :---: | :---: | 
| 2/28/2023  | 1.0 | Initial document write-up | Luke Hepokoski & Jose Suarez | 


## Table of Contents 

-	List of Figures
-	Definitions
-	References
-	Acronyms and abbreviations

1. Introduction 

        1.1 Business purpose 

        1.2 Business scope 

        1.3 Business overview 

        1.4 Definitions 

        1.5 Major stakeholders 

2. References 
ISO/IEC/IEEE 29148:2018(E): ISO/IEC/IEEE International Standard - Systems and Software Engineering -- Life Cycle Processes -- Requirements Engineering. IEEE, 2018. Print. 
  
  P. Bourque and R.E. Fairley, eds., Guide to the Software Engineering Body of Knowledge, Version 3.0, IEEE Computer Society, 2014; www.swebok.org 
  
  Wiegers Karl Eugene and Joy Beatty. Software Requirements. Third ed. Microsoft Press 2013. 

3. Business management requirements 

        3.1 Business environment 

        3.2 Mission, goals, and objectives 

        3.3 Business model 

        3.4 Information environment  

4. Business operational requirements 

        4.1 Business processes 

        4.2 Business operational policies and rules 

        4.3 Business operational constraints 

        4.4 Business operational modes 

        4.5 Business operational quality 

        4.6 Business structure 

5. Preliminary operational concept of proposed system 

        5.1 Preliminary operational concept  

        5.2 Preliminary operational scenarios 

6. Other preliminary life-cycle concepts 

        6.1 Preliminary acquisition concept 

        6.2 Preliminary deployment concept 

        6.3 Preliminary support concept 

        6.4 Preliminary retirement concept 

7. Project Constraints 

8. Appendix 

        8.1 Acronyms and abbreviations

    
    
        
##        List of Figures
<p align="center">
  <img width="460" height="300" src="https://i.imgur.com/pxnfDxj.png">
</p>
<h3 align="center"> Figure 1.1 </h3> 
<p align="center">
  <img width="460" height="300" src="https://i.imgur.com/ASv16PF.png">
</p>
<h3 align="center"> Figure 1.2 </h3> 
<p align="center">
  <img width="460" height="300" src="https://i.imgur.com/Vs9wBQP.png">
</p>
<h3 align="center"> Figure 1.3 </h3> 
<p align="center">
  <img width="460" height="300" src="https://i.imgur.com/VEnzfML.png">
</p>
<h3 align="center"> Figure 1.4 </h3>


##        Definitions
Employee is defined as a person employed for wages or salary.

Information is defined as unique identification such as employee ID, name, pay rate, birth date, address, occupation, etc
##        References
ISO/IEC/IEEE 29148:2018(E): ISO/IEC/IEEE International Standard - Systems and Software Engineering -- Life Cycle Processes -- Requirements Engineering. IEEE, 2018. Print. 
  
  P. Bourque and R.E. Fairley, eds., Guide to the Software Engineering Body of Knowledge, Version 3.0, IEEE Computer Society, 2014; www.swebok.org 
  
  Wiegers Karl Eugene and Joy Beatty. Software Requirements. Third ed. Microsoft Press 2013. 
##        Acronyms and abbreviations
ETMS - Employee Time Management System 

ITS - Information Technology Services 

PHP - Hypertext: PreProcessor 

MySQL - an Oracle-backed open-source relational database management system (RDBMS) based on Structured Query Language (SQL). 

SQL - Structured Query Language 

RDBMS - relational database management system 


# 1. Introduction 



  ## 1. Business purpose 

The utilities company has identified the need for a more efficient approach to managing employee schedules and work hours. The current manual process of scheduling and tracking work hours can be time consuming and cause many errors, which can lead to employee frustration and can decrease the productivity. 

 

  ## 2. Business scope 

a) The business domain under consideration is the utilities industry, specifically a utilities company that provides services such as electricity, gas, and water to customers. 

b) The range of business activities included in the business domain concerned can be divided into several areas, including: 

 

- Customer service: manages customer inquiries, complaints, and requests for service. 

 

- Day-today, Operations manages the production, delivery, and maintenance of the services the utilities company has to offer. 

 

- Finance: manages billing, payments, and any type of financial reporting. 

 

- Human resources: manages employee recruitment, training, and development. 

 

- Information technology: manages the systems that support the business. 

 

External entities that relate directly to the business activities include regulatory bodies, suppliers, and other utilities companies that may provide complementary services. 

   

  ## 3. Overview 

The major internal divisions of the business domain can be described as Operations, Customer Service, Finance, and Information Technology.  

The Operations division is responsible for managing the production, delivery, and maintenance of utilities services, and works closely with the Information Technology division to ensure that the systems that support these activities function properly. 

The Customer Service division is responsible for managing customer feedback and requests for service and can works closely with the Operations division to ensure that customer satisfaction is achieved throughout service. 

The Finance division is responsible for managing billing, payments, and any type financial reporting, and works closely with all other divisions to ensure that the finances that are collected are accurate and up to date. 

The Information Technology division is responsible for managing the systems that support the business and works closely with all other divisions to ensure that technology is being used effectively or working as expected to support the business flow. 

 

 

  ## 4. Definitions 

 

  ## 5. Major stakeholders 

Employees: The employees of the company will be the primary users of the time management system, and what they need/expect will be a key factor in the systems development and operation. The system will have an impact on their work schedules, and attendance tracking. 

 

Managers: The managers of the company are responsible for implementing and monitoring the use of the ETMS. They will use the system to create employee schedules, track punch accuracy, and manage any changes that are needed to support the business on a day-to-day. 

 

IT Department: The Information Technology department of the company will be responsible for maintaining and supporting the time management system. They will ensure that the system is reliable, secure, and can work integrated with other business systems. 

 

Customers: Although they are not direct users of the TMS, customers of the utilities company will benefit from the improved efficiency and accuracy of employee scheduling and attendance tracking, as it may lead to better service delivery and billing accuracy. 

 

# 2. References 

  ISO/IEC/IEEE 29148:2018(E): ISO/IEC/IEEE International Standard - Systems and Software Engineering -- Life Cycle Processes -- Requirements Engineering. IEEE, 2018. Print. 

  

  P. Bourque and R.E. Fairley, eds., Guide to the Software Engineering Body of Knowledge, Version 3.0, IEEE Computer Society, 2014; www.swebok.org 

  

  Wiegers Karl Eugene and Joy Beatty. Software Requirements. Third ed. Microsoft Press 2013. 

 

 

# 3. Business management requirements 

  ## 1. Business environment 

The company should consider the technology base that will be used to develop and operate the time management system, including the software and hardware systems, as well as any potential integration with other business needs. 

 

The company should consider legal and regulatory requirements related to employee work hours and attendance, such as labor laws and regulations, in the design and implementation of the time management system. 

 

The company should consider its competitive landscape, including the strengths and weaknesses of its competitors, and how the time management system may provide a competitive advantage. Don’t know yet. 

 

  ## 2. Mission, goals, and objectives  

The system will enable employees to easily view their schedules and punch in/out times, reducing the time and effort required to manage work schedules or punches. This will allow employees and managers to focus on their tasks and responsibilities instead of having to allocate time to ensuring the data that is collected is accurate, resulting in more productivity and efficiency. The system will provide employees with hands on visibility of their work schedules, allowing them to better plan their personal lives and achieve a better work-life balance. This can cause the work environment to have greater satisfaction and reduce employee turnover. The system will track employee work hours and attendance, which ensures that when the system is built it follows the labor laws and regulations related to employee scheduling and attendance. 

 

  ## 3. Business model 

The time management system will be a software product that provides employees with the ability to view their schedules and punch in/out times. The system will be designed to be user-friendly and easy to use, ensuring that employees can quickly and easily access the information they need. The time management system will be developed and implemented using the company's existing financial resources. The system isn’t being made to make profit for the company directly, but with the increase in efficiency it can save the company money overtime as employees and managers are able to focus more on their tasks and get more work done.  

 

  ## 4. Information environment 

a) Project Portfolio: 

The organization should adopt a project portfolio management strategy to ensure that multiple system projects running or planned to pursue the same business goal are managed effectively. This strategy should prioritize the projects based on their alignment with the business objectives, cost-benefit analysis, and risk analysis. The relative positioning of the projects should be based on their criticality and their dependencies on other projects. The portfolio management strategy should also identify any constraints, such as resource availability, budget, and timeline. 

 

b) Long Term System Plan: 

The organization should have a long-term system plan that outlines the common system infrastructure or architecture that has been decided or planned. This plan should identify the constraints on possible design decisions to ensure that the systems developed are consistent with the overall architecture. The plan should also consider the scalability, maintainability, and interoperability of the systems. The long-term system plan should be reviewed periodically to ensure that it remains relevant and aligned with the organization's business objectives. 

 

c) Database Configuration: 

The organization should have a database configuration plan that specifies the configuration of the organization-level database and the possible constraints on the availability and accessibility of organization global data. The plan should define the data governance policies, data quality standards, and data security measures. The plan should also address the backup and recovery procedures and disaster recovery plans. The database configuration plan should be reviewed periodically to ensure that it remains aligned with the organization's business objectives and regulatory requirements. 

 

 

 

 

 

# 4. Business operational requirements 

  ## 1. Business processes 

One process involves the creation of employee schedules based on their availability, workload, and strengths. The system with the employee information should retrieve their information and generate a schedule that is communicated to the employee through their individual account on the system. The system should retrieve employee information from the database, determine employee availability and workload, generate schedule based on availability and workload, and communicate schedule to employee through the system.  

Another process involves the tracking of employee punches (clock-ins and clock-outs) to ensure that employees are following to their schedules accurately. The system interfaces with the employee database to retrieve the required information and records the punch data in the system. The system should retrieve employee information from the database, record clock-in and clock-out times in the system, and calculate hours worked based on the recorded data. Lastly, another involves the modification of employee schedules based on changes in their availability, or business needs. The system interfaces with the employee database to retrieve the required information and updates the schedule accordingly. The system should retrieve employee information from the database, include a notification that their schedule as changed within 2 hours of the change, update the schedule, and communicate the updated schedule to the employee through the system. 

 

## 2. Business operational policies and rules 

For employees to access their schedules and punches they must be logged in to the system using their unique employee ID and password. 

For a scheduling process is that the schedule is generated and posted for employees to view at least one week in advance of the work week. 

The time clock process must be that the time punches always accurately record the start and end times of an employee's shift and cannot be altered without proper authorization. 

Rules must be applied to determine which employees are assigned to specific shifts based on factors such as their availability, skills, and seniority. 

 

## 3. Business operational constraints 

 

One condition that may be imposed on the business process is a performance constraint that requires the time management system to be able to handle a certain volume of employees, shifts, and time punches without experiencing system slowdowns or crashes. 

Another condition that may be imposed is an accuracy constraint that requires the time management system to accurately record and calculate employee hours worked, including overtime and other wage-related calculations. 

A security constraint may be imposed to ensure that employee data and schedules are kept confidential and protected from unauthorized access or use. 

An accessibility constraint may be imposed to ensure that employees with disabilities or limited technology access are able to use the time management system without any struggles. 

 

By imposing these conditions, the time management system can be designed and implemented to ensure that it is able to handle the needs of the company and its employees, while also meeting important performance, accuracy, security, and accessibility requirements. 

 

  ## 4. Business operational modes 

In the case where the system is not available, manual backup procedures should be put in place to ensure the business can operate as expected. This may include moving back to a paper-based systems or alternative methods of recording data. Employees should be trained on how to operate in an unsteady state and be aware of the emergency response plan and manual backup procedures. The organization should have an emergency response plan in place that outlines procedures for handling unexpected situations like accidents or natural disasters. The plan should include guidelines for communication, evacuation, backup power supply, and contingency measures. 

 

  ## 5. Business operational quality 

 

Data accuracy: if the system relies on accurate data to perform its functions, then the level of quality required for the data should be high. 

Availability: if the system needs to be available 24/7, then the level of quality required for its availability should be high. 

Performance: if the system needs to process a large amount of data or handle a high volume of users, then the level of quality required for its performance should be high. 

Security: if the system handles sensitive data, then the level of quality required for its security should be high. 

 

In addition to determining the level of quality required, it is also important to establish metrics for measuring the system's performance against those requirements. This ensures that the system is meeting the business needs and goals and can be adjusted or improved as necessary. 

 

## 6. Business structure 

 

Organizational structure: This includes the various departments and teams within the company, such as the customer service department, field operations department, and administrative department. The time management system should be designed to accurately track employee time and attendance based on the department they belong to. 

Role and responsibility structures: This includes the specific roles and responsibilities of employees within the company. For example, some employees may be responsible for field work while others may work in administrative roles. The time management system should be designed to accurately capture the time and attendance of employees based on their specific roles and responsibilities. 

Geographic structures: This includes the different locations and regions where the company operates. The time management system should be designed to accommodate for different time zones, regional holidays, and work schedules. 

Resource sharing structures: This includes how resources, such as vehicles or equipment, are shared and allocated within the company. The time management system should be designed to accurately track the use of shared resources, as well as any associated costs or billing information. 

Reporting structures: This includes how information is shared and communicated within the company. The time management system should be designed to provide accurate and timely information to managers and supervisors for decision-making purposes. 

 

By considering these structures, the time management system can be designed to align with the specific needs of the business and support effective time and attendance tracking for employees. 

 

 

# 5. Preliminary operational concept of proposed system 

 

## 5.1 Preliminary operational concept 

### a) operational policies and constraints 

The system is available to be accessed only by employees and management of the company in a terminal window from one dedicated computer in the workplace. Only one person can use the terminal to punch in/out at a time and they can view their hours and request time off in the computer terminal. Management will be allowed to access the terminal data with their own login and manipulate employee's punches.  

 

### b) description of the proposed system 

The concept is to create an electronic employee time management system (ETMS) for employees of companies that still track their hours physically.  

 

### c) modes of system operation 

Backup mode for emergencies such as when servers or power outages occur and Operating mode for standard operations during regular hours. 

### d) user classes and other involved personnel 

Management, Employee, Corporate, ITS. 

 

### e) support environment. 

Support agency would be ITS, equipment to support it would be servers and generators as well as other computers, software used would be PHP and MySQL to perform code maintenance, can be distributed globally and doesn't need maintenance cycles except replacement in the event the system breaks. 

 

## 5.2 Preliminary operational scenarios 

Scenarios in which these operations would be useful are for when management needs to change or insert an employee's punches, ITS needs to remote into the system and perform code maintenance, corporate needs to look at overall hours at a particular store or amount of employee hours and regulate them, and employees need to punch in to record their hours and review them versus their paycheck they received or request time-off. 

 

# 6. Other preliminary life-cycle concepts 

 

## 6.1 Preliminary acquisition concept 

Before time, money, and effort goes into creating the solution we need for the system, there needs to be a benchmark that is made of what the design of the system solution looks like. A stakeholder meeting must be held to discuss the feasibility of the project and how the allocation of resources will be handled accordingly. Observations must be made around the employees to validate the system will be implemented for the employees still tracking their hours physically. A computer and network must be designed or acquired to securely support the ETMS within the company. In the design and production phase the system solution must acquire a system that differentiates access of what is on the system depending on the login that is entered. These types of features and how it is acquired needs to be discussed in the meeting with stakeholders and developers to see how it can be implemented with the resources that are provided.  

 

## 6.2 Preliminary deployment concept 

The electronic employee time management system (ETMS) will be first introduced by an informative email to all employees about what the systems purpose is, how it works, and the benefits to moving into the electronic system. There will be short and brief pictures of the way the system looks and how it may work. Afterwards, the company will release a beta of the system solution to see if there are any additional bugs or backend issues with the system which will help validate all the functions of the system solution. There will be an open feedback form to submit any issues that may be found or what can be improved about it. From there, there will be active communication (email or in person) about the official launch date and what computers/devices it will be available on to be used.  

 

 

 

## 6.3 Preliminary support concept 

The ITS department as well as the developers will be the groups of people that are relied on to support the system after it is deployed. After it is deployed, any network related issues or operational support will go to the ITS department to be handled and escalated accordingly. The ITS department will also oversee training and demonstrating how the system works to the management group. The management group will put together a demonstration to show all employees on how the new electronic system works. For additional bug fixes or patches to the system the ITS department will fix any feedback that is given upon those issues and release new patches for any reoccurring maintenance requests that are submitted to the system. 

 

## 6.4 Preliminary retirement concept 

If the electronic employee time management system (ETMS) were to ever be removed from operation the company and employees would be let known through email a month prior that the company is moving in a different direction with a new system. The ETMS would have an alert every time it is logged into (unless it is ignored by user) that warns them that the system will no longer be available by a certain date. The warning show also give them the specific date and instructions moving from that date of where to access or use the new system. The ETMS if it were to be retired should have an option where all data is deleted and the system itself is then removed off any company devices.  

 

# 7. Project Constraints 

Constraints to performing the project would involve the need of a server to host our database, two groups that can work together, one with PHP and the other with MySQL to integrate the system, and we need approval from corporate to start the project. 

 

# 8. Appendix 

 

## 8.1 Acronyms and abbreviations 

ETMS - Employee Time Management System 

ITS - Information Technology Services 

PHP - Hypertext: PreProcessor 

MySQL - an Oracle-backed open-source relational database management system (RDBMS) based on Structured Query Language (SQL). 

SQL - Structured Query Language 

RDBMS - relational database management system 

  