# EAP: Architecture Specification and Prototype

## A7: Web Resources Specification

This artifact outlines the web application's architecture, detailing the resource catalog, their properties, and JSON response formats, following the OpenAPI standard in YAML. It includes TurboBid documentation, covering CRUD operations for resources implemented in the vertical prototype.

### 1. Overview

| Modules                         | Description                                                                                     |
|-------------|-------------------------------------------------------------------------------------------------|
| M01: Authentication and Individual Profile       | Web resources for user authentication, such as login, logout, registration, and password reset, along with the management of the individual profile     |
| M02: User Management                      | Web resources for viewing and managing user profiles, including profile updates, and interactions.  |
| M03: Administration                       | Administrative functions, such as enforcing terms of service, managing user access, and moderating content. |
| M04: Notifications                        | Web resources for notification management, allowing users to view, update, or delete notifications. |
| M05: Auction Management                     | Web resources for managing auctions, including creating, updating, and deleting auctions.         |
| M06: Search                               | Web resources for performing text searches on auctions and reviews based on indexed content.       | 

### 2. Permissions

This section describes the various permissions used across the platform to manage and control access to resources.

| Identifier | Name         | Description                                            |
|------------|--------------|--------------------------------------------------------|
| VST        | Visitor      | An unauthenticated user.                               |
| RUSR       | User         | An registered user.                                    |
| OWN        | Owner        | The owner of an Auction.                               |
| BID        | Bidder       | The bidder in a Auction.                               |
| ADM        | Administrator| Platform administrator.                                |

### 3. OpenAPI Specification

URL: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/docs/a7_open.yaml?ref_type=heads


```yaml
openapi: 3.0.0

info:
  version: "2.0"
  title: "TurboBid Web API"
  description: "Web Resources Specification for TurboBid"

servers:
  - url: https://localhost:8000/
    description: Production server

externalDocs:
  description: Find more info here.
  url: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/wikis/EAP


tags:
  - name: "M01: Authentication and Individual Profile"
  - name: "M02: User Management"
  - name: "M03: Administration"
  - name: "M04: Notifications"
  - name: "M05: Auction Management"
  - name: "M06: Search"

paths:
  # Module M01: Authentication and Individual Profile
  /login:
    get:
      summary: R101 Display Login Form
      operationId: R101 getLoginForm
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: VST'
      responses:
        "200":
          description: Login form displayed successfully.
          content:
            text/html:
              schema:
                type: object
                properties:
                  email:
                    type: string
                  password:
                    type: string
              
        "500":
          description: Internal server error.

    post:
      summary: R102 Perform Login Action
      operationId: R102 postLogin
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: VST'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                    - email  # Mandatory field
                    - password  # Mandatory field
      responses:
        "200":
          description: Login successful redirect to / .
        "401":
          description: Unauthorized. Invalid credentials redirect to /login.
        "400":
          description: Bad request. Missing or invalid data redirect to /login.
        "500":
          description: Internal server error redirect to /login.

  /logout:
    post:
      summary: R103 Perform Logout Action
      operationId: R103 postLogout
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: RUSR, ADM'
      responses:
        "200":
          description: Logout successful redirect to /.
        "401":
          description: Unauthorized. User not logged in redirect to /profile.
        "500":
          description: Internal server error redirect to /profile.

  /register:
    get:
      summary: R104 Display Registration Form
      operationId: R104 getRegisterForm
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: VST'
      responses:
        "200":
          description: Registration form displayed successfully.
          content:
            text/html:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  email:
                    type: string
                  password:
                    type: string
                  address:
                    type: string
                  phone number:
                    type: string
        "500":
          description: Internal server error.

    post:
      summary: R105 Perform Registration Action
      operationId: R105 postRegister
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: VST'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                password:
                  type: string
                address:
                  type: string
                phone number:
                  type: string
              required: 
              - name  # Mandatory field
              - email  # Mandatory field
              - password  # Mandatory field
              - address  # Mandatory field
              - phone number  # Mandatory field
      responses:
        "201":
          description: User registered successfully redirect to / .
        "400":
          description: Bad request. Missing or invalid data redirect to /register.
        "409":
          description: Conflict. Email already exists redirect to /register.
        "500":
          description: Internal server error redirect to /register.

  /profile:
    get:
      summary: R106 View Profile
      operationId: R106 getProfile
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: RUSR, OWN'
      responses:
        "200":
          description: Profile data retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  email:
                    type: string
                  address:
                    type: string
                  phone number:
                    type: string
                  photo:
                    type: string
        "401":
          description: Unauthorized. User not logged in.
        "404":
          description: Profile not found.
        "500":
          description: Internal server error.

  /profile/edit:
    get:
      summary: R107 Display Profile Edit Form
      operationId: R107 getEditProfileForm
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: RUSR, OWN'
      responses:
        "200":
          description: Profile edit form displayed successfully.
          content:
            text/html:
              schema:
                type: string
                properties:
                  name:
                    type: string
                  email:
                    type: string
                  address:
                    type: string
                  phone number:
                    type: string
        "401":
          description: Unauthorized. User not logged in.
        "500":
          description: Internal server error.

    post:
      summary: R108 Perform Profile Edit Action
      operationId: R108 postEditProfile
      tags: ["M01: Authentication and Individual Profile"]
      description: 'Access: RUSR, OWN'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                address:
                  type: string
                phone number:
                  type: string
              
      responses:
        "200":
          description: Profile updated successfully redirect to /profile.
        "400":
          description: Bad request. Missing or invalid data redirect to /profile/edit.
        "401":
          description: Unauthorized. User not logged in redirect to /profile/edit.
        "500":
          description: Internal server error redirect to /profile/edit.

  # Module M02: User Management
  /user/{id}:
    get:
      summary: R201 View User Profile
      operationId: R201 getUserProfile
      tags: ["M02: User Management"]
      description: 'Access: RUSR, ADM, VST'
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: User profile retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
        "404":
          description: User not found.
        "500":
          description: Internal server error.

  /user/add-balance:
    post:
      summary: R202 Add Balance to User Account
      operationId: R202 postAddBalance
      tags: ["M02: User Management"]
      description: 'Access: RUSR, BID'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                amount:
                  type: number
      responses:
        "200":
          description: Balance added successfully redirect to /profile.
        "400":
          description: Bad request. Invalid amount redirect to /profile.
        "500":
          description: Internal server error redirect to /profile.

  # Module M03: Administration
  /admin:
    get:
      summary: R302 View All Users
      operationId: R302 viewAllUsersAdmin
      description: 'Access: ADM'
      tags:
        - "M03: Administration"
      responses:
        '200':
          description: List of all users retrieved successfully.
        '403':
          description: Forbidden. Only admins can access this resource.
        '500':
          description: Internal server error.


  /admin/view-all-users:
    get:
      summary: R302 View All Users
      operationId: R302 viewAllUsers
      description: 'Access: ADM'
      tags:
        - "M03: Administration"
      responses:
        '200':
          description: List of all users retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                      example: 1
                    name:
                      type: string
                      example: "John Doe"
                    email:
                      type: string
                      example: "john.doe@example.com"
                    role:
                      type: string
                      example: "user"
        '403':
          description: Forbidden. Only admins can access this resource.
        '500':
          description: Internal server error.

  /admin/update/{id}:
    put:
      summary: R305 Edit User Action
      operationId: R305 putEditUser
      description: 'Access: ADM'
      tags:
        - "M03: Administration"
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: "Updated name of the user"
                email:
                  type: string
                  description: "Updated email of the user"
                  format: email
                phone number:
                  type: string
                  description: "Updated role of the user (e.g., 'admin', 'user')"
                address:
                  type: string
                  description: "Updated address of the user"
                
      responses:
        '200':
          description: User updated successfully redirect to /admin/view-all-users.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: "User updated successfully."
        '400':
          description: Bad request. Validation failed for the provided data redirect to /admin/update/{id}.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "Invalid email format."
        '403':
          description: Forbidden. User not authorized to perform this action redirect to /admin/update/{id.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "Permission denied."
        '404':
          description: User not found redirect to /admin/update/{id.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "User with the given ID does not exist."
        '500':
          description: Internal server error redirect to /admin/update/{id.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "An unexpected error occurred."

  /admin/edit/{id}:
    get:
      summary: R304 Edit User Form
      operationId: R304 editUserForm
      description: 'Access: ADM'  
      tags:
        - "M03: Administration"
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: User edit form retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                    example: 1
                  name:
                    type: string
                    example: "John Doe"
                  email:
                    type: string
                    example: "john.doe@example.com"
                  role:
                    type: string
                    example: "user"
        '403':
          description: Forbidden. Admin permissions are required.
        '404':
          description: User not found.
        '500':
          description: Internal server error.

  /block-user/{id}:
    post:
      summary: R303 Block User Action
      operationId: R303 blockUser
      description: 'Access: ADM'
      tags:
        - "M03: Administration"
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: User blocked successfully redirect to /admin/view-all-users.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: "User has been blocked."
        '403':
          description: Forbidden. Admin permissions are required redirect to /admin/view-all-users.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "Access denied."
        '404':
          description: User not found redirect to /admin/view-all-users.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    example: "User with the given ID does not exist."
        '500':
          description: Internal server error.

    # Module M05: Auction Management
  /auction/{id}:
    get:
      summary: R501 View Auction
      operationId: R501 getAuction
      tags: ["M05: Auction Management"]
      description: 'Access: VST'
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
            properties:
              id:
                type: integer
                example: 1
              title:
                type: string
                example: "2020 Toyota Corolla"
              idCar:
                type: integer
                example: 1
              description:
                type: string
                example: "Excellent condition, low mileage, one owner."
              vehicleCategory:
                type: string
                example: "Sedan"
              idSeller:
                type: integer
                example: 1
              startingPrice:
                type: number
                example: 15000.0
              currentBid:
                type: number
                example: 16000.0
              status:
                type: string
                example: "active"
              startDate:
                type: string
                example: "2022-01-01T12:00:00Z"
              endDate:
                type: string
                example: "2022-01-15T12:00:00Z"
              
      responses:
        "200":
          description: Auction details retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
        "404":
          description: Auction not found.
        "500":
          description: Internal server error.

  /auction/create:
    get:
      summary: R502 Display Create Auction Form
      operationId: R502 getCreateAuctionForm
      tags: ["M05: Auction Management"]
      description: 'Access: RUSR'
      responses:
        "200":
          description: Create auction form displayed successfully.
          content:
            text/html:
              schema:
                type: string
        "403":
          description: Forbidden. User not authorized.
        "500":
          description: Internal server error.

    post:
      summary: Create Auction Action
      operationId: postCreateAuction
      tags: ["M05: Auction Management"]
      description: 'Access: RUSR'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
                startingPrice:
                  type: number
                endDate:
                  type: string
                  format: date-time
                sellerId:
                  type: integer
                photo:
                  type: string
              required:
                - title
                - description
                - startingPrice
                - endDate
                - sellerId
      responses:
        "201":
          description: Auction created successfully redirect to /.
        "400":
          description: Bad request. Missing or invalid data redirect to /auction/create.
        "403":
          description: Forbidden. User not authorized redirect to /auction/create.
        "500":
          description: Internal server error redirect to /auction/create.

  /auctions:
    get:
      summary: View All Auctions
      operationId: getAllAuctions
      tags: ["M05: Auction Management"]
      description: 'Access: VST'
      responses:
        "200":
          description: List of auctions retrieved successfully.
          content:
            application/x-www-form-urlencoded:
              schema:
                type: array
                items:
                  type: object
        "500":
          description: Internal server error.

  /auctions/manage/{id}:
    get:
      summary: R505 Display Edit Auction Form
      operationId: R505 getEditAuctionForm
      tags: ["M05: Auction Management"]
      description: 'Access: OWN, ADM'
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
            properties:
              id:
                type: integer
                example: 1
              title:
                type: string
                example: "2020 Toyota Corolla"
              idCar:
                type: integer
                example: 1
              description:
                type: string
                example: "Excellent condition, low mileage, one owner."
              vehicleCategory:
                type: string
                example: "Sedan"
              idSeller:
                type: integer
                example: 1
              startingPrice:
                type: number
                example: 15000.0
              currentBid:
                type: number
                example: 16000.0
              status:
                type: string
                example: "active"
              startDate:
                type: string
                example: "2022-01-01T12:00:00Z"
              endDate:
                type: string
                example: "2022-01-15T12:00:00Z"
      responses:
        "200":
          description: Edit auction form displayed successfully.
          content:
            text/html:
              schema:
                type: string
        "403":
          description: Forbidden. User not authorized.
        "404":
          description: Auction not found.
        "500":
          description: Internal server error.

    put:
      summary: R506 Edit Auction Action
      operationId: R506 putEditAuction
      tags: ["M05: Auction Management"]
      description: 'Access: OWN, ADM'
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: object
            properties:
              id:
                type: integer
                example: 1
              title:
                type: string
                example: "2020 Toyota Corolla"
              idCar:
                type: integer
                example: 1
              description:
                type: string
                example: "Excellent condition, low mileage, one owner."
              vehicleCategory:
                type: string
                example: "Sedan"
              idSeller:
                type: integer
                example: 1
              startingPrice:
                type: number
                example: 15000.0
              currentBid:
                type: number
                example: 16000.0
              status:
                type: string
                example: "active"
              startDate:
                type: string
                example: "2022-01-01T12:00:00Z"
              endDate:
                type: string
                example: "2022-01-15T12:00:00Z"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                description:
                  type: string
                startingPrice:
                  type: number
                endDate:
                  type: string
                  format: date-time
      responses:
        "200":
          description: Auction updated successfully redirect to /profile.
        "400":
          description: Bad request. Missing or invalid data redirect to /auction/manage/{id}.
        "403":
          description: Forbidden. User not authorized redirect to /auction/manage/{id}.
        "404":
          description: Auction not found redirect to /auction/manage/{id}.
        "500":
          description: Internal server error redirect to /auction/manage/{id}.

  # Module M06: Search

  /auctions/search:
    get:
      summary: R601 Search Auctions
      operationId: R601_getSearchAuctions
      tags: ["M06: Search"]
      description: "Access: VST"
      parameters:
        - name: query
          in: query
          required: true
          schema:
            type: string
        - name: category
          in: query
          required: false
          schema:
            type: string
        - name: minPrice
          in: query
          required: false
          schema:
            type: number
            format: float
        - name: maxPrice
          in: query
          required: false
          schema:
            type: number
            format: float
        - name: sort
          in: query
          required: false
          schema:
            type: string
            enum: [asc, desc]
      responses:
        "200":
          description: "Search results retrieved successfully."
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                      description: "Unique identifier for the auction."
                    title:
                      type: string
                      description: "Title of the auction."
                    category:
                      type: string
                      description: "Category of the auction."
                    price:
                      type: number
                      format: float
                      description: "Current price of the auction item."
                    description:
                      type: string
                      description: "Short description of the auction."
                    createdAt:
                      type: string
                      format: date-time
                      description: "Auction creation timestamp."
        "400":
          description: "Bad request. Invalid search parameters."
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    description: "Description of the validation error."
        "500":
          description: "Internal server error."
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
                    description: "Details about the server error."



components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-KEY
  schemas:
    Auction:
      type: object
      properties:
        idAuction:
          type: integer
          description: "Unique identifier for the auction (PK, AUTOINCREMENT)."
        title:
          type: string
          description: "Title of the auction."
        idCar:
          type: integer
          description: "Foreign key to the car associated with this auction."
        description:
          type: string
          description: "Detailed description of the auction."
        vehicleCategory:
          type: string
          description: "Category of the vehicle (e.g., SUV, sedan)."
        idSeller:
          type: integer
          description: "Foreign key to the seller (User) initiating the auction."
        startingPrice:
          type: number
          format: float
          description: "Initial price for the auction, must be greater than 0."
        currentBid:
          type: number
          format: float
          description: "Current highest bid, must be at least the starting price."
        status:
          type: string
          enum: [active, closed, cancelled]
          description: "Status of the auction (active, closed, or cancelled)."
        startDate:
          type: string
          format: date-time
          description: "Start date and time of the auction."
        endDate:
          type: string
          format: date-time
          description: "End date and time of the auction."
      required:
        - title
        - idCar
        - description
        - vehicleCategory
        - idSeller
        - startingPrice
        - currentBid
        - status
        - startDate
        - endDate
      example:
        idAuction: 1
        title: "2020 Toyota Corolla"
        idCar: 1
        description: "Excellent condition, low mileage, one owner."
        vehicleCategory: "Sedan"
        idSeller: 1
        startingPrice: 15000.0
        currentBid: 16000.0
        status: "active"
        startDate: "2022-01-01T12:00:00Z"
        endDate: "2022-01-15T12:00:00Z"


security:
  - ApiKeyAuth: []



```
---


## A8: Vertical prototype

The Vertical Prototype implements high-priority features marked as necessary in the requirements, aiming to validate the architecture and familiarize the team with project technologies. Built using the LBAW Framework, it covers all architecture layers: user interface, business logic, and data access. The prototype includes pages for viewing, adding, editing, and deleting data, access control, and error/success message handling.

### 1. Implemented Features

#### 1.1. Implemented User Stories


| User Story reference | Name      | Priority    | Description        | Responsible                                           |
| -------------------- | --------- | ----------- | ------------------ | ----------------------------------------------------- |
| US001      | View Public Auctions       | High     | As a guest user, I want to view active auctions so I can explore available items without logging in.                                                  | Diogo      |
| US002      | View Auction Details       | High     | As a guest user, I want to view detailed information about a specific auction so I can learn more about the item being sold.                          | Diogo       |
| US003      | Search Auctions            | High     | As a guest user, I want to search auctions by keywords so I can find items relevant to my needs.                                                      | David       |
| US004      | Register for an Account    | High     | As a guest user, I want to sign up for a TurboBid account so I can participate in auctions.                                                           | João        |
| US005      | Login into the Account     | High     | As a guest user, I want to log in to my TurboBid account so I can participate in auctions.                                                            | Antero      |
| US006      | Perform Exact Match Search    | High     | As a guest user, I want to be able to perform exact match searches in order to find specific items being auctioned so I can structure better my search.                                                           | João  |
| US007      | Perform Full-Text Search    | High     | As a guest user, I want to be able to perform full-text searches to be able to find the desired items only by text so I can structure better my search.                                                           | David |
| US008      | Visualize User Profiles    | High   | As a guest user, I want to be able to visualize user profiles and see their active auctions so I can structure better my search.                                                          | David       |
| US101      | Create Auction           | High     | As a registered user, I want to create a new auction so I can sell my car.                                                                              | Antero       |
| US102      | Manage My Auctions       | High   | As a registered user, I want to manage and update my created auctions so I can keep my listings current and accurate.                                   | Diogo        |
| US103      | View and Edit Profile    | High   | As a registered user, I want to be able to view and edit my own profile.                                                                              | David        |
| US104      | Edit Auction             | High   | As a registered user, I want to be able to edit the details of my auction to keep the item updated and edit mistakes that I could have made.            | João         |
| US201      | Place Bid                     | High     | As a bidder, I want to place a bid on an auction so I can compete to win the item.                                                                     | Antero      |
| US301      | Edit Auction                 | High     | As an auction owner, I want to edit my auction details so I can update the information as needed before bidding starts.                                 | Diogo       |
| US302      | Cancel Auction               | High     | As an auction owner, I want to cancel my auction if necessary so I can stop the bidding process.                                                       | David       |
| US401      | Manage User Accounts        | High     | As an administrator, I want to manage all the accounts and perform searches, view the accounts and edit them in order to manage all the system.       | João        |
| US402      | Delete User Account         | High   | As an administrator, I want to delete user accounts when necessary to comply with legal requirements or platform policies.                            | David        |



#### 1.2. Implemented Web Resources

**Module M01: Authentication and Individual Profile**  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R101: Login Form        | GET /login                     |
| R102: Login Action      | POST /login                    |
| R103: Logout Action     | POST /logout                   |
| R104: Register Form     | GET /register                  |
| R105: Register Action   | POST /register                 |
| R106: View Profile      | GET /profile                   |
| R107: Edit Profile Form | GET /profile/edit              |
| R108: Edit Profile Action | POST /profile/edit           |



**Module M02: User Management**

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R201: View User | GET /user/{id} |
| R202: User Add Balace Action | POST /user/add-balance |



**Module M03: Administration** 

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R301: View Admin Panel | GET /profile                   |
| R302: View All Users   | GET /admin/view-all-users and /admin |
| R303: Block User Action | POST /block-user/{id}         |
| R304: Edit User Forms  | GET /admin/edit/{id}           |
| R305: Edit User Action | PUT /admin/update/{id} |



**Module M04: Notifications** 

Not Implemented Yet


**Module M05: Auction Management**  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R501: View Auction     | GET /auction/{id}              |
| R502: Create Auction Forms | GET /auction/create        |
| R503: Create Auction Action | POST /auction/            |
| R504: View All Auctions | GET /auctions |
| R505: Edit My Auction Forms | GET /auctions/manage/{id} |
| R506: Edit My Auction Action | PUT /auctions/update/{id} |



**Module M06: Search**  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R601: Search Auction | GET /auctions/search             |


### 2. Prototype

The prototype Docker image is available at GitLab's Registry Container and can be run with:
```bash
docker run -d --name lbaw24152 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24152
```

| User Type    | Email                                | Password  |
|--------------|--------------------------------------|-----------|
| ADMIN        | diogovieiralbaw24152@gmail.com       | 12345678  |
| NORMAL USER  | joaotorreslbaw24152@gmail.com        | 13243546  |

The submitted version of the code is available at https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152

---


## Revision history

Changes made to the first submission:
1. Finished for first submission: **21/11/2024 by everyone**

***
GROUP24152, 21/11/2024

* Antero Morgado, up202204971@fe.up.pt
* David Gustavo, up202208654@fe.up.pt (Editor)
* Diogo Vieira, up202208723@fe.up.pt 
* João Torres, up202205576@fe.up.pt