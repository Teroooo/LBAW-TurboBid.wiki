# PA: Product and Presentation

TurboBid aims to revolutionize the online auction experience by creating a secure, user-friendly, and efficient platform for buying and selling products. We envision a dynamic marketplace where users can seamlessly connect, compete, and transact in real-time, fostering trust and transparency.

By leveraging the power of PostgreSQL, Laravel, CSS, and JavaScript, TurboBid will deliver robust performance and scalability. Our goal is to empower individuals and businesses with a reliable platform that makes auctions accessible to everyone, ensuring a modern, engaging, and hassle-free experience on both desktop and mobile devices.

## A9: Product

The TurboBid platform is the culmination of the information system developed during the earlier stages (A1 to A7), leveraging PHP and the Laravel Framework for dynamic pages, AJAX to enhance interactivity, and PostgreSQL as the underlying database system.

TurboBid's primary objective is to create a web-based auctioning solution that simplifies the process of buying and selling items or services through competitive bidding. Designed for both individuals and organizations, the platform offers tools to create and participate in auctions securely and efficiently. After completing the registration process, users can start hosting auctions, placing bids, and managing their activities, promoting transparency and accessibility in the auction process.

### 1. Installation

```bash
docker run -d --name lbaw24152 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24152
```

Final Code Release: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/tags/PA

### 2. Usage

#### 2.1. Administration Credentials

| User Type    | Email                                | Password  |
|--------------|--------------------------------------|-----------|
| ADMIN        | diogovieiralbaw24152@gmail.com       | 12345678  |

#### 2.2. User Credentials

| User Type    | Email                                | Password  |
|--------------|--------------------------------------|-----------|
| NORMAL USER  | joaotorreslbaw24152@gmail.com        | 13243546  |


### 3. Application Help

Features related to help have been implemented in many ways. Placeholders, contextual help, pages like Help, About Us and Contact Us and also in actions messages. There is also a Q&A page where people can ask questions to everyone.


On the Help page users can see what they are able to do in the website.

![Screenshot_from_2024-12-19_16-10-38](uploads/5eb0280447316f8406e0cd66c7bc6524/Screenshot_from_2024-12-19_16-10-38.png)

On the Contact Us page users can see the contacts of the owners/maintainers of TurboBid.

![Screenshot_from_2024-12-19_16-11-21](uploads/5d65d5e83b0e88717803800c46b8ded1/Screenshot_from_2024-12-19_16-11-21.png)

On the About Us page users can learn more about the TurboBid project and it's developers including main features implemented.

![Screenshot_from_2024-12-19_16-12-24](uploads/32af41bf6db3b6fe419bce7eb016ae88/Screenshot_from_2024-12-19_16-12-24.png)

In the header, registered users can navigate to the Q&A page where they can ask questions to everyone.

![Screenshot_from_2024-12-19_16-19-31](uploads/105742d7266f132f7c789ed943dd70e2/Screenshot_from_2024-12-19_16-19-31.png)

An example of contextual help in the Add Balance forms:

![Screenshot_from_2024-12-19_16-20-15](uploads/ef19f22bd2f981fe1c38e8b699c836ea/Screenshot_from_2024-12-19_16-20-15.png)

Examples of action messages and placeholders:

![Screenshot_from_2024-12-19_16-21-11](uploads/73a40c5e6e3e7f46d526d0f6ba68c503/Screenshot_from_2024-12-19_16-21-11.png)

![Screenshot_from_2024-12-19_16-22-17](uploads/b48c05815bb824333d5fbd2044f502d8/Screenshot_from_2024-12-19_16-22-17.png)


### 4. Input Validation

In our project, user input was validated using various methods, both on client side and on server side. An example of input validation on client side is the use of JavaScript to prevent users from accidentally searching.

![Captura_de_ecrã_2024-12-20__às_19.01.25](uploads/4797badc7334944426ec3bda764a8c1c/Captura_de_ecrã_2024-12-20__às_19.01.25.png){width=974 height=109}

Furthermore, we have functions to validate inputs in search fields.

![Captura_de_ecrã_2024-12-20__às_19.13.32](uploads/e6df7eaa97ed6766466d4faefed215b7/Captura_de_ecrã_2024-12-20__às_19.13.32.png){width=960 height=211}


A clear example of serverside validation is the use of the library "lluminate\Http\Request", to validate every field of every user input.

![servervalidation1](uploads/39bad0ee451c1ff25b7eee596eb4f300/servervalidation1.png){width=530 height=645}

Apart from the validations mentioned above, a warning appears to notify and confirm if the user truly wants to block or delete another user.

![warning](uploads/311c3acf374019d90353680de94d82f5/warning.jpg)

### 5. Check Accessibility and Usability

**Accessibility:** https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/docs/accessibilityChecklist.pdf?ref_type=heads

![Screenshot_from_2024-12-19_17-53-30](uploads/8971eb15a6acee4166c3d86bc63c8fe1/Screenshot_from_2024-12-19_17-53-30.png)

A perfect score!

**Usability:** https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/docs/usabilityChecklist.pdf?ref_type=heads

![Screenshot_from_2024-12-21_13-19-20](uploads/366be86d556c437552380e1a88daf050/Screenshot_from_2024-12-21_13-19-20.png)

Lacking in "Every static files have been compressed", "Exists enough padding on the pagination links" and "Exist a style sheet specific for impression".

### 6. HTML & CSS Validation

HTML: 
https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/docs/Showing%20results%20for%20contents%20of%20text-input%20area%20-%20Nu%20Html%20Checker.pdf?ref_type=heads

CSS: 
https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/docs/Resultados%20da%20valida%C3%A7%C3%A3o%20CSS%20do%20W3C.pdf?ref_type=heads

### 7. Revisions to the Project

Revisions of the **ER**:

Changes made to the first submission:
1. wiki created, A1 started and finished, A2 started: **24/09/2024 by everyone**
2. A2 finished, A3 started: **01/10/2024 by everyone**
3. A3 finished: **03/10/2024 by everyone**
4. revision history with revision added and sitemap edited: **05/10/2024 by Antero Morgado**
5. Changed priorities of US009  US012 US019  and US107. 
Deleted US301 as it was overlapped. Added some admin requirements: admin delete user account, view followed auctions and rate seller. **26/10/2024 by João Torres**
6. Revisioned work done by João in previous revision, ordered US since they became unordered, A1 revisioned according to Feedback. **29/10/2024 by Antero Morgado**

Revisions of the **EBD**:

Changes made to the first submission:
1. Finished for first submission: **4/10/2024 by everyone**
2. Updated populate.sql : **21/11/2024 by Diogo Vieira**

Revisions of the **EAP**:

Changes made to the first submission:
1. Finished for first submission: **21/11/2024 by everyone**

### 8. Implementation Details

#### 8.1. Libraries Used

| **Technology** | **Type**          | **Where Used**              |
|----------------|-------------------|-----------------------------|
| **Mailtrap**   | Service / Library | Used in the recovery of user passwords |
| **Pusher**     | Service / Library | Used for a real-time notification system |
| **PDF**        | Library           | Used to create Receipts of the auctions |

#### 8.2 User Stories

| US Identifier | Name                          | Priority | Module | Team Members    | State |
|---------------|-------------------------------|----------|--------|-----------------|-------|
| US001         | View Public Auctions          | High     | M02     | **Antero**       | 100%  |
| US002         | View Auction Details          | High     | M02     | **Diogo**        | 100%  |
| US003         | Search Auctions               | High     | M06     | **David**        | 100%  |
| US004         | Register for an Account       | High     | M01     | **João**         | 100%  |
| US005         | Login into the Account        | High     | M01     | **Antero**       | 100%  |
| US006         | Perform Exact Match Search    | High     | M06     | **João**         | 100%  |
| US007         | Perform Full-Text Search      | High     | M06     | **David**        | 100%  |
| US008         | Visualize User Profiles       | High     | M02     | **David**        | 100%  |
| US101         | Create Auction                | High     | M05     | **Antero**       | 100%  |
| US102         | Manage My Auctions            | High     | M05     | **Diogo**        | 100%  |
| US103         | View and Edit Profile         | High     | M02     | **David**        | 100%  |
| US201         | Place Bid                     | High     | M05     | **Antero**       | 100%  |
| US301         | Edit Auction as a Auction Owner | High   | M05     | **Diogo**        | 100%  |
| US302         | Cancel Auction                | High     | M05     | **David**        | 100%  |
| US401         | Manage User Accounts          | High     | M03     | **João**         | 100%  |
| US402         | Delete User Account           | High     | M03     | **João**         | 100%  |
| US009         | Browse Auctions by Category   | Medium   | M06     | **Diogo**        | 100%  |
| US010         | Search over Multiple Attributes | Medium | M06     | **Diogo**        | 100%  |
| US011         | Search Filters                | Medium   | M06     | **Antero**       | 100%  |
| US013         | Contextual Error Messages     | Medium   | M04     | **Diogo**        | 100%  |
| US014         | Contextual Help               | Medium   | M02     | **João**         | 100%  |
| US015         | About Us Page                 | Medium   | M02     | **Antero**       | 100%  |
| US016         | Main Features                 | Medium   | M02     | **David**        | 100%  |
| US017         | Contacts Page                 | Medium   | M02     | **Diogo**        | 100%  |
| US105         | Follow Auctions               | Medium   | M04     | **Antero**       | 100%  |
| US106         | View Bidding History          | Medium   | M05     | **Diogo**        | 100%  |
| US107         | Receive Notifications         | Medium   | M04     | **João**         | 100%  |
| US108         | View Bidding History          | Medium   | M05     | **Antero**       | 100%  |
| US109         | Recover Password              | Medium   | M01     | **Diogo**        | 100%  |
| US110         | Delete Account                | Medium   | M01     | **David**        | 100%  |
| US111         | Support Profile Picture       | Medium   | M01     | **João**         | 100%  |
| US202         | Receive Outbid Notification   | Medium   | M04     | **David**        | 100%  |
| US203         | View Won Auctions             | Medium   | M05     | **João**         | 100%  |
| US204         | Receive Notifications         | Medium   | M04     | **Antero**       | 100%  |
| US303         | Manage Auction Status         | Medium   | M05     | **Antero**       | 100%  |
| US304         | Receive Notifications         | Medium   | M04     | **Diogo**        | 100%  |
| US403         | Manage Auctions               | Medium   | M05     | **João**         | 100%  |
| US404         | Cancel Auctions               | Medium   | M05     | **Diogo**        | 100%  |
| US405         | View Auction Bidding History  | Medium   | M05     | **David**        | 100%  |

---

## A10: Presentation

### 1. Product presentation

TurboBid is the ultimate car auction platform, designed for speed, simplicity, and trust. Featuring a clean and responsive UI built with HTML, CSS, and JavaScript, TurboBid makes it easy to buy and sell cars. Users can browse active auctions, search by vehicle categories (like Coupe, SUV, or Sedan), and refine searches with filters for price, mileage, and more. With features like dynamic comment sections, public auction Q&A, and detailed seller profiles, TurboBid ensures a seamless and interactive experience for all users.


### 2. Video presentation

![Screenshot_from_2024-12-22_15-51-43](uploads/ce8494f69f2ffcbb38158fbfb39d3ab6/Screenshot_from_2024-12-22_15-51-43.png)

https://www.youtube.com/watch?v=j9fwHAx0zFU&ab_channel=DKKonjiki



---

## Revision history

Changes made to the first submission:

1. Finished for submission: **20/12/2024 by everyone**

---

GROUP24152, 30/11/2024

* Antero Morgado, up202204971@fe.up.pt
* David Gustavo, up202208654@fe.up.pt
* Diogo Vieira, up202208723@fe.up.pt
* João Torres, up202205576@fe.up.pt (Editor)