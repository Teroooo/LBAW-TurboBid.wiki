# ER: Requirements Specification Component

TurboBid aims to become the go-to online auction platform for car enthusiasts, buyers, and sellers by delivering a seamless, transparent, and dynamic bidding experience. Our platform will empower users to explore, bid on, and purchase vehicles with confidence and ease, fostering a community that values trust, variety, and convenience.

## A1: TurboBid

### Goals, business context and environment

TurboBid is an online auction platform designed to facilitate the buying and selling of cars through competitive bidding. The primary goal of TurboBid is to offer a transparent, user-friendly, and feature-rich environment that simplifies car trading for all participants. It caters to individuals looking to buy or sell vehicles by enabling sellers to list their cars for auction and allowing buyers to place bids in a secure, intuitive manner.

There are some administrators who manage and oversee the platform, ensuring the smooth operation of auctions. They are responsible for canceling auctions that violate rules, managing auction reports, and organizing auction categories. This helps maintain a fair and trustworthy marketplace.

The platform provides essential features for all users, such as viewing active auctions, accessing user profiles, browsing auctions by category, and searching for specific listings. Once registered and logged in, users can create, follow, and bid on auctions. Additionally, authenticated users can manage their own auctions, follow other auctions, track their bidding history, and add credit to their accounts. Active bidders can also rate sellers after completing a transaction.

TurboBid users are can be administrators, as stated above, registered and non registered users, also stated above, the registered ones can be auction owners or bidders.

A robust notification system keeps users informed about key events, such as new bids, auction deadlines, auction cancellations, and the outcome of both owned and participated auctions.  

### Motivation

To make life easier for car enthusiasts through an online auction platform that offers relevant and personalized information. Users will be able to easily connect with other enthusiasts and sellers making the experience of buying and selling vehicles more targeted and efficient.


### Main features

 **User**
- View Active Car Auctions
- View Seller Profiles
- Browse Auctions by Vehicle Category (Coupe, Convertible, Hatchback, Sedan, SUV/Crossover, Truck, Van/Minivan, Wagon)
- Login/Logout
- Use filters in search (price range, car type, mileage, etc.)
- Registrer an account
- Dynamic auction comment section 
- Public auction Q&A 

**Registered User**
- Create a Car Auction
- Follow Auctions
- View Followed Auctions
- View my car auctions
- Manage credit account (add, remove funds)
- Receive notifications about Auctions
- Edit Personal Auctions
- View Auction Bidding History
- View profile 
- Edit profile 
- Support profile picture 
- Recover Password 
- Delete account 

**Bidder**
- Rate sellers after a transaction
- Place bid on car auction
- Follow auction status
- Receive Outbid Notification
- Receive notifications on bids and auction status (e.g., auction ending soon)

**Auction Owner**
- Edit car auction details (description, photos, reserve price)
- Manage auction status (active, paused, canceled)
- Cancel auction (if no bids have been placed)
- Receive notifications on bids and auction status (e.g., auction ending soon)

**Notifications**
- New Bid Notification
- Auction Ending Soon Notification
- Auction Ended Notification
- Canceled Auction Notification
- Auction Winner Notification

**Search** 
- Exact match search
- Full text search
- Search over multiple atributes
- Search filter
- Ordering results

**Administrator**
- Manage auctions (pause, cancel, delete or flag inappropriate auctions)
- Handle auction and seller reports
- Manage vehicle categories (add/remove categories)
- Block/Unblock or suspend user accounts
- Delete inappropriate content (e.g., false listings, spam, users)
- View the entire bidding history
- Administer user accounts (search, view, edit) 

**Help**
- Placeholders for inputs 
- Contextual error message 
- Contextual Help 
- Help Page
- About US Page 
- Main features Page
- Contacts Page 

---


## A2: Actors and User stories

Actors and user stories provide details about the individuals who will use TurboBid and how they will interact with it. This serves as a straightforward and efficient form of documentation for the project's requirements, outlining the roles of different users and their specific interactions with the platform.


### 1. Actors

![D.drawio](uploads/bba349aec58c815f34ca432125830439/D.drawio.png)

Diagram 1: Diagram identifying actors and their relationships


| Identifier          | Description                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------|
| Guest User          | Unauthenticated users who can browse public auctions, view item details, and explore categories. |
| Registered User      | Authenticated users who can view auctions, follow items, add credit, and update their profile.   |
| Bidder              | Registered users who can place bids on auctions, view bidding history, and rate sellers.          |
| Auction Owner       | Users who create, manage, edit, and cancel their own auctions.                                   |
| Administrator       | Administrators can manage auctions, cancel inappropriate listings, block/unblock users, and manage auction reports. |

Table 1 : TurboBid actors description

### 2. User Stories

#### 2.1 Guest User

| Identifier | Name                      | Priority | Description                                                                                                                                          | Responsible |
|------------|---------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| US001      | View Public Auctions       | High     | As a guest user, I want to view active auctions so I can explore available items without logging in.                                                  | Antero      |
| US002      | View Auction Details       | High     | As a guest user, I want to view detailed information about a specific auction so I can learn more about the item being sold.                          | Diogo       |
| US003      | Search Auctions            | High     | As a guest user, I want to search auctions by keywords so I can find items relevant to my needs.                                                      | David       |
| US004      | Register for an Account    | High     | As a guest user, I want to sign up for a TurboBid account so I can participate in auctions.                                                           | João        |
| US005      | Login into the Account     | High     | As a guest user, I want to log in to my TurboBid account so I can participate in auctions.                                                            | Antero      |
| US006      | Perform Exact Match Search    | High     | As a guest user, I want to be able to perform exact match searches in order to find specific items being auctioned so I can structure better my search.                                                           | João  |
| US007      | Perform Full-Text Search    | High     | As a guest user, I want to be able to perform full-text searches to be able to find the desired items only by text so I can structure better my search.                                                           | David |
| US008      | Visualize User Profiles    | High   | As a guest user, I want to be able to visualize user profiles and see their active auctions so I can structure better my search.                                                          | David       |
| US009      | Browse Auctions by Category| Medium   | As a guest user, I want to browse auctions by category so I can explore items that interest me.                                                       | Diogo       |
| US010      | Search over Multiple Attributes    | Medium   | As a guest user, I want to be able to search through all the items being auctioned by selecting specific attributes so I can structure better my search.                                                          | Diogo     |
| US011      | Search Filters    | Medium   | As a guest user, I want to be able to search through all the items using filters in order to reduce the possible selection of items.                                                          | Antero    |
| US012      | Placeholders in Form Inputs   | Medium   | As a guest user, I want to have placeholders in the form inputs in order to select the desired designation.                                                     | David |
| US013      | Contextual Error Messages   | Medium   | As a guest user, I want to be able to receive error messages in order to understand if i am doing anything wrong and utilize in a effective way the system                                                        | Diogo    |
| US014      | Contextual Help    | Medium   | As a guest user, I want to be able to receive contextual help in order to utilize the system well and in a effective manner.                                                      | João    |
| US015      | About Us Page    | Medium   | As a guest user, I want to be able to visit the About us page to get a better understanding about the platform.                                                      | Antero   |
| US016      | Main Features    | Medium   | As a guest user, I want to be able to know all of the main features the system has, in order to use it to it´s full potential.                                                      | David     |
| US017      | Contacts Page    | Medium   | As a guest user, I want to be able to visit the contacts page in order to contact the administrators in case i have any problem using the system.                                                      | Diogo     |
| US018      | Help Page    | Low   | As a guest user, I want to be able to visit the help page to get information on how to use the website.                                                     | João     |
| US019      | Ordering Results    | Low   | As a guest user, I want to be able to order all the results i get in order to display all the results in a user-friendly and personalized way.                                                         | João    |


Table 2: List of user stories for Guest Users

#### 2.2 Registered User

| Identifier | Name                    | Priority | Description                                                                                                                                           | Responsible  |
|------------|-------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|
| US101      | Create Auction           | High     | As a registered user, I want to create a new auction so I can sell my car.                                                                              | Antero       |
| US102      | Manage My Auctions       | High   | As a registered user, I want to manage and update my created auctions so I can keep my listings current and accurate.                                   | Diogo        |
| US103      | View and Edit Profile    | High   | As a registered user, I want to be able to view and edit my own profile.                                                                              | David        |
| US104      | Edit Auction             | High   | As a registered user, I want to be able to edit the details of my auction to keep the item updated and edit mistakes that I could have made.            | João         |
| US105      | Follow Auctions          | Medium   | As a registered user, I want to follow specific auctions so I can get notified of updates and bid activity.                                             | Antero       |
| US106      | View Bidding History     | Medium   | As a registered user, I want to view my bidding history so I can track my past participation in auctions.                                               | Diogo        |
| US107      | Receive Notifications     | Medium   | As a registered user, I want to receive notifications about auctions I am following or participating in so I can stay updated on key events.            | João         |
| US108      | View Bidding History     | Medium   | As a registered user, I want to be able to check previews of bids I have placed on specific items.                                                      | Antero       |
| US109      | Recover Password     | Medium   | As a registered user, I want to be able to recover my password in case i forget it, making me able to always log in into my account.                                                      | Diogo  |
| US110      | Delete Account     | Medium   | As a registered user, I want to be able delete my account in order to be able to stop using the platform.                                                     | David  |
| US111      | Support Profile Picture     | Medium   | As a registered user, I want to be able to display my profile picture so the other users can see the person they are doing business with. | João |
| US112      | Add Credit               | Low   | As a registered user, I want to add credit to my account so I can place bids on auctions.                                                              | David        |
| US113      | Dynamic auction comment section  | Low   | As a registered user, I want to have a comment section with every bidder so I can talk with other bidders and auction owner.                                                              | David        |
| US114      | Public auction Q&A  | Low   | As a registered user, I want to have a public Q&A section for each auction so I can ask questions to the auction owner.                                                              | David        |´



Table 3: List of user stories for Authorized Users

#### 2.3 Bidder

| Identifier | Name                          | Priority | Description                                                                                                                                           | Responsible |
|------------|-------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| US201      | Place Bid                     | High     | As a bidder, I want to place a bid on an auction so I can compete to win the item.                                                                     | Antero      |
| US202      | Receive Outbid Notification     | Medium   | As a bidder, I want to be notified when I’ve been outbid so I can place a higher bid if necessary.                                                     | David       |
| US203      | View Won Auctions              | Medium   | As a bidder, I want to see which auctions I’ve won so I can follow up with the seller and complete the transaction.                                     | João        |
| US204      | Receive Notifications           | Medium   | As a bidder, I want to receive notifications when new bids are placed on the auction I am participating in, when it is ending, and when it has ended, so I am up to date with the current status of the auction. | Antero      |


Table 4: List of user stories for Bidders

#### 2.4 Auction Owner

| Identifier | Name                         | Priority | Description                                                                                                                                           | Responsible |
|------------|------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| US301      | Edit Auction                 | High     | As an auction owner, I want to edit my auction details so I can update the information as needed before bidding starts.                                 | Diogo       |
| US302      | Cancel Auction               | High     | As an auction owner, I want to cancel my auction if necessary so I can stop the bidding process.                                                       | David       |
| US303      | Manage Auction Status        | Medium   | As an auction owner, I want to pause or resume my auction so I can control when bids are allowed.                                                      | Antero      |
| US304      | Receive Notifications        | Medium   | As an auction owner, I want to receive notifications when new bids are placed or when my auction is ending so I can stay informed.                     | Diogo       |


Table 5: List of user stories for Auction Owner



#### 2.5 Administrator


| Identifier | Name                        | Priority | Description                                                                                                                                           | Responsible |
|------------|-----------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| US401      | Manage User Accounts        | High     | As an administrator, I want to manage all the accounts and perform searches, view the accounts and edit them in order to manage all the system.       | João        |
| US402      | Delete User Account         | High   | As an administrator, I want to delete user accounts when necessary to comply with legal requirements or platform policies.                            | João        |
| US403      | Manage Auctions             | Medium   | As an administrator, I want to manage all auctions on the platform so I can ensure compliance with platform policies.                                 | Antero      |
| US404      | Cancel Auctions             | Medium   | As an administrator, I want to cancel auctions that violate platform rules so I can maintain a fair marketplace.                                      | Diogo       |
| US405      | View Auction Bidding History | Medium  | As an administrator, I want to access the bidding histories of auctions so I can resolve disputes or issues.                                          | David       |
| US406      | Block/Unblock Users         | Low      | As an administrator, I want to block or unblock users who violate terms of service so I can ensure safe platform usage for all participants.          | João        |
| US407      | Manage Auction Reports      | Low      | As an administrator, I want to review and resolve auction reports submitted by users so I can address issues like fraud or rule violations.           | Antero      |
| US408      | Manage Categories           | Low      | As an administrator, I want to create and manage auction categories so I can ensure items are organized correctly and easy to navigate for users.     | Diogo       |
| US409      | View Followed Auctions      | Low      | As an administrator, I want to view the auctions followed by users so I can gather insights on popular items or monitor specific activity.            | David       |
| US410      | Rate Seller                 | Low      | As an administrator, I want to rate sellers based on user feedback and compliance with platform rules to maintain trustworthiness in the marketplace. | Antero      |

Table 6: List of user stories for Administrators



### 3. Supplementary Requirements


#### 3.1. Business rules

| Identifier | Name                     | Description                                                                                  |
|------------|--------------------------|----------------------------------------------------------------------------------------------|
| BR01     | Minimum Bid Increment     | Users must place bids that exceed the current highest bid by at least a value of 100 euros.|
| BR02     | Auction Cancellation      | Auctions can only be canceled by the owner and administrator if no bids have been placed.                      |
| BR03     | Restricted User Bidding   | Users cannot place bids on their own auctions.                                               |
| BR04     | Bid Retraction            | Bids cannot be retracted once placed, ensuring auction integrity.                            |
| BR05     | Account Balance Check     | Users must have sufficient funds in their account before placing a bid.                      |
| BR06     | Auction Extension         | If a bid is placed within the last 15 minutes of an auction, the auction time extends by 30 minutes.|
| BR07     | Auction Categories        | Auctions must be placed in one of the predefined car categories (e.g., Sedan, SUV, etc.).    |
| BR08     | Rating System             | Buyers and sellers can only rate each other after a successful auction transaction.           |
| BR09     | Report Limitation         | Users can only report an auction or seller once per transaction to prevent spamming.         |
| BR10     | Administrator Privileges  | Administrators are restricted from participating in auctions as buyers or sellers.           |
| BR11     | Bid Spam   | A user cannot place a bid if his bid is the current highest.                                               |
| BR12     | Dates      | The ending date of an auction must be greater than it's starting date.   |
| BR13     | Deleted User content      | When a user account is deleted, their auction data remains accessible to users who participated in those auctions. However, all personal information and the profile picture of the deleted user are permanently removed.   |
| BR14     | Delete Active Users    | Users that are participating in an auction or users that own an active auction can't be eliminated.   |
| BR15     | Review Paradox      | A user cannot review their own auction or their own profile.   |

Table 7: table of Business Rules

#### 3.2. Technical requirements

| Identifier | Name                         | Description                                                                                          |
|------------|------------------------------|------------------------------------------------------------------------------------------------------|
| TR01     | High Availability             | Ensure 99.9% uptime with load balancing and failover mechanisms to handle traffic and avoid downtime.  |
| **TR02** *    | **Scalability**                  | Platform should scale dynamically with user and auction growth using cloud infrastructure.             |
| TR03     | User Data Protection          | Encrypt user data both in transit and at rest; comply with GDPR, CCPA, and relevant data regulations.  |
| TR04     | Responsive Design             | Provide a fully responsive platform across all devices (desktop, tablet, mobile).                      |
| TR05     | Intuitive Navigation          | Ensure a user-friendly interface with clear flows for browsing, bidding, and auction management.       |
| **TR06** *     | **Web Application**          | The system should be implemented as a web application with dynamic pages(HTML, JavaScript, CSS and PHP).       |
| **TR07** *| **Database** | The database should use PostgreSQL |
| TR08        | Mobile Access           | The platform must be accessible on both desktop and mobile devices.          |
| TR09        | Robustness           | The system must be prepared to handle runtime errors.          |
| TR10        | Accessibility           | The platform must ensure(e.g. visually impared people) every user can access and use the pages.          |

Table 8: table of Technical Requirements

* Cloud-based scalability ensures the platform can handle growing numbers of users and auctions, maintaining performance and preventing downtime as demand increases. requirements are marked with `*`.

**Database** *- PostgreSQL is reliable, scalable, and handles complex queries, making it essential for managing large volumes of auction and user data with efficiency and integrity.

**Web Application** *- A dynamic web application (HTML, JavaScript, CSS, PHP) ensures real-time updates and user interaction, providing a smooth and accessible experience for auction management.

**Scalability** *- Cloud-based scalability ensures the platform can handle growing numbers of users and auctions, maintaining performance and preventing downtime as demand increases.


#### 3.3. Restrictions


| Identifier | Name                   | Description                                                                 |
|------------|------------------------|-----------------------------------------------------------------------------|
| C01        | Deadline         | The system should be ready to be used at the beginning of christmas holidays.            |

Table 9: table of Restrictions

---


## A3: Information Architecture

The Information Architecture artifact provides a clear overview of the system’s structure, helping to identify and define user requirements while also uncovering new ones. It allows for testing the product's user interface and supports rapid iterations to refine the design for better usability.


### 1. Sitemap

The diagram below illustrates the various pages of the TurboBid website and outlines how they can be accessed or interacted with. It provides a simple overview of the user flow and functionality within the site.

![sitemap.drawio](uploads/c29a3a5c05d5581b4e0ee8e011ae13bb/sitemap.drawio.png)

Diagram 2: TurboBid SiteMap

### 2. Wireframes

The wireframes provided outline the design template and highlight the placement of key interactive components. The homepage, being the most critical page in the system, is illustrated below. In addition, the product page is also represented through wireframes to ensure enhanced user experience.

#### UI01: Homepage
![Component_3](uploads/df6c66eb4679f5a4bd752f32d8c2e72c/Component_3.png)
Figure 1 : TurboBid Homepage

 * **1.** Buttons to reach auctions, sell a car and learn more about TurboBid
 * **2.** Bar to search cars and button to sign up
 * **3.** Zone to open featured car
 * **4.** Dropdown menus with various options
 * **5.** Buttons to filter and order cars
 * **6.** Zone to open multiple cars


#### UI16: Auction Catalog
![Component_4](uploads/da2272696c77d478441e7520febc36f8/Component_4.png)
Figure 2 : TurboBid Auction Catalog

 * **1.** Buttons to reach auctions, sell a car and learn more about TurboBid
 * **2.** Bar to search cars and button to sign up
 * **7.** Button to add item to watch list
 * **8.** Button to open photos of the car
 * **9.** Button to place bid
 * **10.** Button to open more details about the car

---

## Revision history

Changes made to the first submission:
1. wiki created, A1 started and finished, A2 started: **24/09/2024 by everyone**
2. A2 finished, A3 started: **01/10/2024 by everyone**
3. A3 finished: **03/10/2024 by everyone**
4. revision history with revision added and sitemap edited: **05/10/2024 by Antero Morgado**
5. Changed priorities of US009  US012 US019  and US107. 
Deleted US301 as it was overlapped. Added some admin requirements: admin delete user account, view followed auctions and rate seller. **26/10/2024 by João Torres**
6. Revisioned work done by João in previous revision, ordered US since they became unordered, A1 revisioned according to Feedback. **29/10/2024 by Antero Morgado**



***
GROUP24152, 24/09/2024

* Antero Morgado,  up202204971@fe.up.pt (Editor)
* David Gustavo, up202208654@fe.up.pt
* Diogo Vieira, up202208723@fe.up.pt
* João Torres, up202205576@fe.up.pt