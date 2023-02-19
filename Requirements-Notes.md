# General Requirement Statement Notes
Requirements need to be well-documented and unambiguous so they cause no confusion and are simplistic and easy to read, as well as verifiable, feasible and complete. They can be implemented on a process, product, system, function, or even as a nonfunctional requirement depending on what you need it for. This helps the development of the product so everyone is on the same page and the final product is developed to meet the user's needs and everyone is satisfied.
## Product and Process Requirements
A product requirement is a requirement which defines the constraints and needs on the software that is going to be developed. A process requirement is a requirement which defines a constraint on how to develop the software.
## Functional and Nonfunctional Requirements
Functional requirements define the functionality of which the software is capable of executing such as formatting text, which are often known as "features" or "capabilities." Nonfunctional requirements, also known as constraints or quality requirements, are requirements that constrain the system by defining system attributes such as security, reliability, performance, maintainability, scalability, and usability. They can be further classified into other sub-classes of requirements such as performance or reliability requirements.
## Requirements Construct
A well-formed specified requirement is met by a system to solve a problem, meet a stakeholder's need, or achieve a goal. It can also be measured, bounded, verified, and its performance can be defined. A requirement is a statement that expresses a need along with the constraints and conditions associated with it. Requirements have specific keywords such as "shall" that signal its presence such as using an active voice and positive statements. All terms specific to requirements engineering need to be formally defined and are in the format of [Condition] [Subject] [Action] [Object] [Constraint of Action]. Conditions are measurable qualitative or quantitative attributes for a requirement. Constraints restrict the design solution or implementation and may be specified in relation to a requirement or set of requirements or even as its own stand-alone requirement. Requirements may be ranked according to their priority, timing, or importance and in scenarios are formed from a user's perspective.

<a/>
(Summarized from 29148-2018 5.2.4)

## Characteristics of Individual Requirements
Each stakeholder, system, and system element will have the following characteristics: 
* Necessary - The requirement defines an essential capability, characteristic, constraint and/or quality factor.
* Appropriate - The specific intent and amount of detail of the requirement is appropriate to the level of the entity to which it refers. 
* Unambiguous - The requirement is stated in such a way so that it can be interpreted in only one way.
* Complete - The requirement sufficiently describes the necessary capability, characteristic, constraint or quality factor to meet the entity need without needing other information to understand the requirement.
* Singular - The requirement states a single capability, characteristic, constraint or quality factor.
* Feasible - The requirement can be realized within system constraints (e.g., cost, schedule, technical) with acceptable risk.
* Verifiable - The requirement is structured and worded such that its realization can be proven (verified) to the customer’s satisfaction at the level the requirements exists.
* Correct - The requirement is an accurate representation of the entity need from which it was transformed.
* Conforming - The individual items conform to an approved standard template and style for writing requirements, when applicable.

<a/>
(Summarized from 29148-2018 5.2.5)

## Requirements language criteria
Requirements should state 'what' is needed, not 'how'. Vague and general terms shall be avoided. All assumptions made regarding a requirement shall be documented and validated in one of the requirement's attributes (e.g., rationale) associated with a requirement or in an accompanying document. Include definitions as declarative statements, not requirements. Avoid using ambiguous terms such as:
* Superlatives - 'best', 'most'
* Subjective language - 'user friendly', 'easy to use', 'cost-effective'
* Vague pronouns - 'it', 'this', 'that'
* Adverbs and adjectives - 'almost always', 'significant', 'minimal'
* Ambiguous logical statements - 'or', 'and/or'
* Open-ended non-verifiable terms - 'provide support', 'but not limited to', 'as a minimum'
* Comparative phrases - 'better than', 'higher quality'
* Loopholes - 'if possible', 'as appropriate', 'as applicable'
* Terms that imply totality - 'all', 'always', 'never', 'every'
* Incomplete references - not specifying references throughout the document with dates, version numbers, etc.

<a/>

(Summarized from 29148-2018 5.2.7)

## Requirements Attributes
Well-formed requirements should be descriptive with definitions to assist in identifying requirements that are relevant and to help understand and manage them. Important examples of requirements attributes:
* Identification - Each requirement should be uniquely identified (i.e., number, name tag, mnemonic). Identification can reflect linkages and relationships, if needed, or they can be separate from identification. 
* Version Number - This is to make sure that the correct version of the requirement is being implemented as well as to provide an indication of the volatility of the requirement.
* Owner - The person or element of the organization that maintains the requirement, who has the right to say something about this requirement, approves changes to the requirement, and reports the status of the requirement.
* Stakeholder Priority - The priority of each requirement should be identified. This may be established through a consensus process among potential stakeholders. As appropriate, a scale such as 1-5 or a simple scheme such as High, Medium or Low, could be used for identifying the priority of each requirement. 
* Risk - A risk value assigned to each requirement based on risk factors. 
* Rationale - The rationale provides the reason that the requirement is needed and points to any supporting analysis, trade study, modelling, simulation or other substantive objective evidence.
* Difficulty - The assumed difficulty for each requirement should be noted (e.g., Easy/Nominal/ Difficult) to help with cost modeling and identifying affordability and breadth.
* Type - Requirements vary in intent and in the kinds of properties they represent. Use of a type attribute aids in identifying relevant requirements and categorizing requirements into groups for analysis and allocation. 

<a/>

Important examples of requirement types:
* Functional/Performance - Functional requirements describe the system or system element functions or tasks to be performed by the system.
* Interface -  Interface requirements are the definition of how the system is required to interact with external systems (external interface), or how system elements within the system, including human elements, interact with each other (internal interface).
* Process - stakeholder, usually acquirer or user, requirements imposed through the contract or statement of work. Process requirements include: compliance with national, state or local laws, including environmental laws, administrative requirements, acquirer/supplier relationship requirements and specific work directives.
* Quality - Include a number of the 'ilities' in requirements to include, for example, transportability, survivability, flexibility, portability, reusability, reliability, maintainability and security. 
* Usability/Quality-in-Use - Provide the basis for the design and evaluation of systems to meet the user needs.
* Human Factors -  State required characteristics for the outcomes of interaction with human users (and other stakeholders affected by use) in terms of safety, performance, effectiveness, efficiency, reliability, maintainability, health, well-being and satisfaction.

<a/>
(Summarized from 29148-2018 5.2.8)

# Sample Requirement Statement
The Employee Time Management System (ETMS), shall display an employee's time punches in ascending order from which they first punched in to their final punch out of the day with lunch breaks included in between. 
## Characteristics of this Individual Requirement
* Necessary - The requirement defines the essential capability of the system which is to display the employees punches in order of which they punched in and punched out. It clearly states in what order if should be displayed and what the employee should be seeing from the system. This requirement clearly states the essential capabilities of what is needed from the project/system.
* Appropriate -  This requirement doesn't state any system constraints such as what architecture or programming language in which this should be written in. It specifies what is needed from the system without stating any specification of how the system needs to be made or what it needs to be compatible with. These type of specifications create additional constraints for the requirement/project. Not including these additional constraints help prevent overlooking or eliminating design solutions.
* Unambiguous - The requirement is stated as it reads, one of the capabilities of the system is it shall display when an employee first punches in and it shows the punches in ascending order from the first punch in to the final punches out. Lunch breaks are included within those punches which is why it explicitly states in order from the initial punch in of the day to the final punch out of the day.
* Complete - This requirement shows that the necessary capabilities the system shall have by stating exactly what punches should be included for the day (including breaks) and how/in what order (ascending order) the punches shall be displayed to the employee.
* Singular - The requirement only states a single capability in which it should display the punches inputted into the system by an employee. The requirement also has one value stating it should display the punches in ascending order starting from the first punch of the day to the final punch of the day.
* Feasible - This requirement can be determined when it can be completed or implemented within the projects schedule. It can be clearly planned out where/when it will be constructed in the schedule and how much the cost would be if there is one. This makes it feasible as the requirements can be realized within entity constraints (cost, schedule) with acceptable risk.  
* Verifiable - The requirement is worded in a way where it can verified to meet customer's satisfaction at the level the requirement exists because the requirement can always be revisited and ensure that it meets the subject, action, and value. If it meets that criteria and it was made according to the requirement then the system shall meet the satisfaction of showing the punches in the ascending order that is stated. Therefore, the requirement can be measured as successful if it meets the criteria listed and the customer can be satisfied with what is displayed from the requirement.
* Correct - The problem statement states that employees don't have the ability to sign into an application or website to view the times they have clocked in and clocked out, but instead they continue to use a paper system to track and show punches. This requirement accurately  describes/represents what is needed for the business to measure success of the project.
* Conforming - This requirement uses a syntax templates from 29148-2018 5.2.4 Figure 1 — Examples of functional requirements syntax.  
## Requirements Language Criteria
The requirement doesn't contain any superlatives stating the system shall have the "best" or the "most" of anything. It also doesn't contain any subjective language stating it should be "easy to use" or "user friendly" as that can become difficult to reach that standard at this phase. There are no loopholes or open-ended terms that insinuate that the system will "provide support" or "as applicable" for any type of attribute stated in the requirement. it clearly states what is to be expected from the requirement and what is needed making it verifiable when revisited. There aren't any totality terms stated as the requirement doesn't provide any guarantees that it will "always" do something or it will "never" do another. There isn't any references stated in the requirement such as version numbers or dates, ensuring that the requirement doesn't contain any incomplete references. No comparisons are made within the requirement to another system, avoiding any comparative phrases being used within the sentence. The requirement doesn't refer to anything as "it" and "that" clearly showing there isn't any vague pronouns used to describe functionalities or attributes in the system. It also doesn't contain nay adverbs or adjectives to describe what is needed as there isn't any words like "almost always" or "minimal" stated to complete the requirement. This shows the language that is consisted in the requirement states "what" is needed and not "how".
## Requirements Attributes
* Identification - The unique identifier so that it can be subject to software configuration management over the entire life cycle of this feature and of the software is: _**Punches-1**_.

* Stakeholder Priority - This requirement is a _**1 - High Priority**_. <br> 
This is one of the most important requirements needed to be achieved for the system as the sole purpose of the ETMS project is to display punches for employees on an website or application.

* Type - This requirement is a functional requirement as this requirement describes what tasks are needed to be performed by the system. The specific task the system is needed to be perform for it to qualify as a functional requirement is it must display the employees time punches in ascending order from which they first clocked in and clocked out which is clearly stated in the requirement, making this a functional requirement. The requirement listed is a product requirement as the requirement isn't stating any mandatory constraints on how to develop the software such as mandating a particular design method or abiding by certain national or local laws. Instead, the requirement states what the software is needed to do and what feature is required to develop the software in order to meet client needs.
