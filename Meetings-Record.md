4/21/2022 - Special meeting, 1hr, John and Skone
* Meeting w/ John: we will stick w/ class:
* Account.java : account#,account type,balance
* Customer.java: saving account#,checking account#,card#,pin#,lname,fname,address

* Change to inquiry:
  *From desktop:
    * ("Bank1-desktop","inquiry","","account#,card#,pin#")
  *return to desktop:
    * first message:
      *("Bank1-desktop","inquiry","success",Customer.toString();)
    * second message:
      * ("Bank1-desktop","inquiry","success",Account.toString();)

*Saving/Updating customer info:
  * first message to server:
    * ("Bank1-desktop","update","",Account.toString();)
  * second message to server:
    * ("Bank1-desktop","update","",Customer.toString();)

* From ATM:
  * ("Bank1-ATM","login","","card#,pin#")
* return to ATM:
  * ("Bank1-ATM","login","success",Account.toString();)

* When no further transaction:
  * from ATM:
    * ("Bank1-ATM","logout","",Account.toString();)
  * return from server:
    * ("Bank1-ATM","logout","success","Have a good day")

4/19/2022 - Group meeting, 30min, all member present
* Server coder brief clients coder on what to send and what to receive
* Determine String and int type variables
* From Desktop:
  * login: ("Bank1-desktop","login","","username,password")
  * replied from server if success: ("Bank1-desktop","login","success","username,password")
  * inquiry: ("Bank1-desktop","inquiry","",Customer.toString())
  * replied from server if found: ("Bank1-desktop","inquiry","found",Customer.toString())
  * update: ("Bank1-desktop","update","",Customer.toString())
  * replied from server after saving: ("Bank1-desktop","update","success","saved")
  * logout: ("Bank1-desktop","logout","","")
  * replied from server: ("Bank1-desktop","logout","success","")
  * authorization: ("Bank1-desktop","authorization","","username,password")
  * replied from server if success: ("Bank1-desktop","authorization","success","(0/1/2)")

* From ATM:
  * login: ("Bank1-ATM","login","","card#,pin")
  * replied from server if success ("Bank1-ATM","login","success",Customer.toString())
* When customer doesn't need any further transaction
  * logout: ("Bank1-ATM","logout","",Customer.toString())
  * replied from server: ("Bank1-ATM","login","success","")

4/13/2022 - Group meeting, 1hr 5min, all members present
* Think around customer has multiple account type
  * Pin associated w/ card
    * card is associated w/ account
      * multiple card associated to one account
* Account associated w/ customer
  * more than one account to a customer
* Customer.txt -> account#,lName,fName,address
* Account.txt -> card#,pin#,balance
  * String balance
* Card# and pin# gets customer info
* Customer class: lname,fname,address,account#,card#,pin#,balance

4/5/2022 - Group meeting, 1hr, all members present
Update design document and finalized presentation slides.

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