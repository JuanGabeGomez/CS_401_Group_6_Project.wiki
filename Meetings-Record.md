4/4/2022 - Client meeting, 5 min all member present
* Went over with client the flow where:
  * Customer goes to the employee or the ATM
  * The ATM and Employee is communicating with the Server for information
  * Server load employee text file to confirm employee login
  * Server load Customer text file to provide employee and ATM with customer's information
* Server Send/Receive data confirmation
* Per client
  * no need to implement security
  * Req -> Design -> implementation comes from design'

3/16/2022 - Client meeting, 15 min, Daniel not present
* Client indicated to look at the requirements and use the requirements to come up with class and what the classes do.
  * Sever client communication
    * Importance of communication
    * Message class
    * How can we have message interface?
    * Login/Logout message
    * What do classes possess? and What are their relationships?
* Per client if we can encapsulate command design pattern, go for it, but don't stress over it.

3/15/2022 - 25 min, all members present
Design Phase (Top Down)

* External/ATM: Juan
* Internal/Employees: Daniel
* Server: Davinder, Skone
* Client: John

We assume no specific design - whatever the individual is more comfortable with.
Question to ask: Do we have to have one specific design for all parts or can there be multiple designs?

3/11/2022 - 15 min, all members present

We will be looking at designing top down
Main categories:
* Client (1 person) -
* Server (2 person) -
* Internal/Employees (1 person) -
* External/ATM (1 person) -

These main categories/class is to give general idea so that individuals can deep dive and determine which class they will be responsible for.  We will think of what additional classes and values are needed, how we can break up the class and added classes so that it can be reuse by other class, things like money class, check class, cash class, and so on.
Forgot mention; during next meeting on Tuesday, we should be able to assign individuals to the categories/classes

2/28/2021 - 30 minutes, all members present
* Client says/wants:
  * Interest calculation is not required
  * Account have a unique account number
  * Account is not limited to one person
    * Can be multiple customers
* Add money class that store things like dollar value and type of currency
* Money class is inherited by:
  * Cash class
  * Check class
  * Possibility of BitCoins and etc.
* Modify Account class - class is a general class
  * Checking class and saving class inherits from account class

2/25/2021 - 15 minutes, all members present
* Assigned sections of the presentation\
**Presentation will be:**
  * Intro: Juan
  * Section 1(Bulk): John & Skone
  * Section 2 + Schedule: Juan
  * Section 3: Davinder
  * Section 4 + Meeting min: Daniel
* A google slide has been started by Juan and invitation sent. Juan will be managing the slides during presentation.
* Each person will be presenting their slide for about 1 minute, which should end up falling within 5-8 minutes.

2/21/2021 - 55 minutes, all members present
* Confirmed that the document is still changing, any changes later down the line will be a revision of the document.  We are all still rookies
* User must be able to posses multiple account
* Account information; generic info
* Assumption (USD), only except USD
* Digits requirement 0.00x, but display two 

2/15/22 - 21 minutes, all members present
* Divide portions of SRS Documents to individuals to work on
  * Section 1: John and Skone
  * Section 2: Juan
  * Section 3: Davinder
  * Section 4: Daniel

2/9/22 - 5 minutes with client, all member present
* Do we need server - yes
* Application over network - yes
* tcp - yes
* Accounts - credit line; credit / saving and checking; debit
* Currency exchange - no

2/8/22 - 10 minutes, all member present
* Review and share what we know/understand about the project
* Plan out next course of action once everyone had a chance to review Assignment 2
* Formulate some questions to be asked during client meeting

1/26/22 - 5 minutes with client, all member present
* Client present team with project