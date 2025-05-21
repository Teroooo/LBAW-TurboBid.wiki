# EBD: Database Specification Component

## A4: Conceptual Data Model

This section outlines the key entities and relationships defining the TurboBid project’s database specification

### 1. Class diagram

![TurboBid_Conceptual_Model.drawio](uploads/89e44a5af34ca55777acfd61db4d1f50/TurboBid_Conceptual_Model.drawio.png)

### 2. Additional Business Rules

These business rules provide additional constraints that are not fully captured in the UML diagram but are essential for the functioning of the TurboBid platform:


| **ID**  | **Business Rule**                                                                                      |
|--------|--------------------------------------------------------------------------------------------------------|
| BR01    | **Administrator cancel auctions**: Only administrators can cancel auctions, other than the user that creates the corresponding auction. |
| BR02    | **Time limit to make the payment**: After winning an auction, the winning user has to pay the auction owner within 48 hours. |
| BR03    | **Verified users**: Only registered users can be able to create auctions or place bids in auction. |
| BR04    | **Log In**: Only users that are logged in, and therefore are verified can participate in Auctions. |
| BR05    | **Participating in Auctions**: Users cannot participate in the Auctions they create. |



Table 10: TurboBid Business Rules 

***


## A5: Relational Schema, validation and schema refinement
This section presents the relational schema derived from the conceptual data model through detailed analysis. It outlines each relation schema, including its attributes, domains, primary keys, foreign keys, and essential integrity constraints such as UNIQUE, DEFAULT, NOT NULL, and CHECK. These rules ensure data consistency and integrity across the database.

### 1. Relational Schema




| **Relation Reference** | **Relation Compact Notation** |
|------------------------|-------------------------------|
| **R01** | **notification**(<ins>idNotification</ins> **PK** AUTOINCREMENT, **viewed** BOOLEAN **NOT NULL** DF **FALSE**, **date** TIMESTAMP **NOT NULL** **CK**(date <= now())) |
| **R02** | **new_bid_notification**(<ins>idNotification</ins> **PK**, idAuction **NOT NULL FK** → Auction(idAuction), idBidder **NOT NULL FK** → User(idUser)) |
| **R03**| **auction_ending_soon_notification**(<ins>idNotification</ins> **PK**, idAuction **NOT NULL FK** → Auction(idAuction)) |
| **R04**| **auction_ended_notification**(<ins>idNotification</ins> **PK**, idAuction **NOT NULL FK** → Auction(idAuction), idWinner **NOT NULL FK** → User(idUser)) |
| **R05** | **cancelled_auction_notification**(<ins>idNotification</ins> **PK**, idAuction **NOT NULL FK** → Auction(idAuction), idSeller **NOT NULL FK** → User(idUser)) |
| **R06** | **auction_winner_notification**(<ins>idNotification</ins> **PK**, idAuction **NOT NULL FK** → Auction(idAuction), idWinner **NOT NULL FK** → User(idUser)) |
| **R07** | **user**(<ins>idUser</ins> **PK** AUTOINCREMENT, **email** UNIQUE **NOT NULL**, **username** UNIQUE **NOT NULL**, **password** **NOT NULL**, **credit** REAL DF 0.0 **CK**(credit >= 0), **phoneNumber** UNIQUE **NOT NULL**, **profilePicture** **NOT NULL**, **address** UNIQUE **NOT NULL**) |
| **R08** | **blocked_user**(<ins>idUser</ins> **PK FK** → User(idUser)) |
| **R09** | **admin_user**(<ins>idUser</ins> **PK FK** → User(idUser)) |
| **R10** | **car_category**(<ins>idCategory</ins> **PK** AUTOINCREMENT, **categoryType** **category_type** UNIQUE **NOT NULL**, **categoryDescription** **NOT NULL**) |
| **R11**| **car**(<ins>idCar</ins> **PK** AUTOINCREMENT, **brand** **NOT NULL**, **model** **NOT NULL**, **yearManufactured** VARCHAR(4) **NOT NULL** **CK**(yearManufactured >= '1885'), **mileage** INTEGER **NOT NULL**, **color** **NOT NULL**, **chassis_number** UNIQUE **NOT NULL**, **condition** **NOT NULL**, **transmissionType** **transmission_type** **NOT NULL**, **fuelType** **fuel_type** **NOT NULL**, **photos** **NOT NULL**, **idCategory** **NOT NULL FK** → CarCategory(idCategory)) |
| **R12**| **auction**(<ins>idAuction</ins> **PK** AUTOINCREMENT, **title** **NOT NULL**, **idCar** **NOT NULL FK** → Car(idCar), **description** **NOT NULL**, **vehicleCategory** **NOT NULL**, **idSeller** **NOT NULL FK** → User(idUser), **startingPrice** REAL **NOT NULL CK**(startingPrice > 0), **currentBid** REAL **NOT NULL CK**(currentBid >= startingPrice), **status** **auction_status** **NOT NULL**, **startDate** TIMESTAMP **NOT NULL CK**(startDate <= now()), **endDate** TIMESTAMP **NOT NULL CK**(endDate > now())) |
| **R13**| **bid**(<ins>idBid</ins> **PK** AUTOINCREMENT, **idAuction** **NOT NULL FK** → Auction(idAuction), **idBidder** **NOT NULL FK** → User(idUser), **bidAmount** REAL **NOT NULL CK**(bidAmount > 0), **date** TIMESTAMP **NOT NULL CK**(date <= now())) |
| **R14** | **payment**(<ins>PaymentidPayment</ins> **PK** AUTOINCREMENT, **idBidder** **NOT NULL FK** → User(idUser), **idAuction** **NOT NULL FK** → Auction(idAuction), **amount** REAL **NOT NULL CK**(amount > 0), **paymentMethod** **NOT NULL**, **date** TIMESTAMP **NOT NULL CK**(date <= now()), **paymentStatus** **NOT NULL**) |
| **R15** | **review**(<ins>idReview</ins> **PK** AUTOINCREMENT, **idReviewer** **NOT NULL FK** → User(idUser), **idReviewedUser** **NOT NULL FK** → User(idUser), **rating** INTEGER **CK**(rating >= 0 AND rating <= 5), **comment** **NOT NULL**, **date** TIMESTAMP **NOT NULL CK**(date <= now())) |
| **R16**| **question**(<ins>idQuestion</ins> **PK** AUTOINCREMENT, **idUser** **NOT NULL FK** → User(idUser), **idAuction** **NOT NULL FK** → Auction(idAuction), **question** **NOT NULL**, **date** TIMESTAMP **NOT NULL CK**(date <= now())) |
| **R17** | **answer**(<ins>idAnswer</ins> **PK** AUTOINCREMENT, **idUser** **NOT NULL FK** → User(idUser), **answer** **NOT NULL**, **date** TIMESTAMP **NOT NULL CK**(date <= now())) |
| **R18** | **comment**(<ins>idComment</ins> **PK** AUTOINCREMENT, **idUser** **NOT NULL FK** → User(idUser), **idAuction** **NOT NULL FK** → Auction(idAuction), **comment** **NOT NULL**, **date** TIMESTAMP **NOT NULL CK**(date <= now())) |


Table 11: TurboBid Relational Schema 

 Legend:
 * **PK** = PRIMARY KEY;
 * **DF** = DEFAULT
 * **CK** = CHECK.



### 2. Domains

Specifications of additional domains defined:

| Domain Name | Domain Specification |
|-------------|----------------------|
| Today | DATE DEFAULT CURRENT_DATE |
| Auction status | ENUM ('active', 'completed', 'cancelled')|
| Car Categories types| ENUM ('Coupe', 'Van', 'Truck', 'SUV', 'Sedan', 'HatchBack', 'Convertible', 'Wagon' ) |
| Fuel types| ENUM ('Eletric', 'Hybrid', 'Diesel', 'Gasoline' ) |
| Transmission types| ENUM ('Automatic', 'Manual' ) |


Table 12: Extra domains TurboBid


### 3. Schema validation



| **TABLE R01** | `Notifications`                                                                          |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD0501        | idNotification → { viewed, date }                                                        |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 13: Notification Class Functional Dependencies

---

| **TABLE R02** | `NewBidNotification`                                                                     |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD0601        | idNotification → { idAuction, idBidder }                                                 |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 14: NewbidNotification Class Functional Dependencies

---

| **TABLE R03** | `AuctionEndingSoonNotification`                                                          |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD0701        | idNotification → { idAuction }                                                           |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 15: AuctionEndingSoonNotification Class Functional Dependencies

---

| **TABLE R04** | `AuctionEndedNotification`                                                               |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD0801        | idNotification → { idAuction, idWinner }                                                 |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 16: AuctionEndedNotification Class Functional Dependencies

---

| **TABLE R05** | `CanceledAuctionNotification`                                                            |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD0901        | idNotification → { idAuction, idSeller }                                                 |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 17: CancelledAuctionNotification Class Functional Dependencies

---

| **TABLE R6** | `AuctionWinnerNotification`                                                              |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idNotification }                                                                       |
| **Functional Dependencies** |                                                                            |
| FD1001        | idNotification → { idAuction, idWinner }                                                 |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idNotification` is the primary key and determines all other attributes, satisfying BCNF.|

Table 18: AuctionWinnerNotification Class Functional Dependencies

---

| **TABLE R7** | `User`                                                                                   |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idUser }                                                                               |
| **Functional Dependencies** |                                                                            |
| FD1101        | idUser → { email, username, password, credit, phoneNumber, profilePicture, address }     |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idUser` is the primary key and determines all other attributes, satisfying BCNF.    |

Table 19: User Class Functional Dependencies

---

| **TABLE R8** | `BlockedUser`                                                                            |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idUser }                                                                               |
| **Functional Dependencies** |                                                                            |
| FD1201        | idUser → { blockedStatus }                                                               |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idUser` is the primary key and determines all other attributes, satisfying BCNF.    |

Table 20: BlockedUser Class Functional Dependencies

---

| **TABLE R9** | `AdminUser`                                                                              |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idUser }                                                                               |
| **Functional Dependencies** |                                                                            |
| FD1301        | idUser → { adminStatus }                                                                 |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idUser` is the primary key and determines all other attributes, satisfying BCNF.    |

Table 21: AdminUser Class Functional Dependencies

---

| **TABLE R10** | `CarCategory`                                                                            |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idCategory }                                                                           |
| **Functional Dependencies** |                                                                            |
| FD1401        | idCategory → { categoryType, categoryDescription }                                       |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idCategory` is the primary key and determines all other attributes, satisfying BCNF.|

Table 22: CarCategory Class Functional Dependencies

---

| **TABLE R11** | `Car`                                                                                    |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idCar }                                                                                |
| **Functional Dependencies** |                                                                            |
| FD1501        | idCar → { brand, model, yearManufactured, mileage, color, chassis_number, condition, transmissionType, fuelType, photos, idCategory } |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idCar` is the primary key and determines all other attributes, satisfying BCNF.     |

Table 23: Car Class Functional Dependencies

---

| **TABLE R12** | `Auction`                                                                                |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idAuction }                                                                            |
| **Functional Dependencies** |                                                                            |
| FD1601        | idAuction → { title, idCar, description, vehicleCategory, idSeller, startingPrice, currentBid, status, startDate, endDate } |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idAuction` is the primary key and determines all other attributes, satisfying BCNF. |

Table 24: Auction Class Functional Dependencies

---

| **TABLE R13** | `Bid`                                                                                    |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idBid }                                                                                |
| **Functional Dependencies** |                                                                            |
| FD1701        | idBid → { idAuction, idBidder, bidAmount, date }                                         |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idBid` is the primary key and determines all other attributes, satisfying BCNF.     |

Table 25: Bid Class Functional Dependencies

---

| **TABLE R14** | `Payment`                                                                                |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { PaymentidPayment }                                                                     |
| **Functional Dependencies** |                                                                            |
| FD1801        | PaymentidPayment → { idBidder, idAuction, amount, paymentMethod, date, paymentStatus }   |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `PaymentidPayment` is the primary key and determines all other attributes, satisfying BCNF.|

Table 26: Payment Class Functional Dependencies

---

| **TABLE R15** | `Review`                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idReview }                                                                             |
| **Functional Dependencies** |                                                                            |
| FD1901        | idReview → { idReviewer, idReviewedUser, rating, comment, date }                         |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idReview` is the primary key and determines all other attributes, satisfying BCNF.  |

Table 27: Review Class Functional Dependencies

---

| **TABLE R16** | `Question`                                                                               |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idQuestion }                                                                           |
| **Functional Dependencies** |                                                                            |
| FD2001        | idQuestion → { idUser, idAuction, question, date }                                       |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idQuestion` is the primary key and determines all other attributes, satisfying BCNF.|

Table 28: Question Class Functional Dependencies

---

| **TABLE R17** | `Answer`                                                                                 |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idAnswer }                                                                             |
| **Functional Dependencies** |                                                                            |
| FD2101        | idAnswer → { idUser, answer, date }                                                      |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idAnswer` is the primary key and determines all other attributes, satisfying BCNF.  |

Table 29: Answer Class Functional Dependencies

---

| **TABLE R18** | `Comment`                                                                                |
|---------------|------------------------------------------------------------------------------------------|
| **Keys**      | { idComment }                                                                            |
| **Functional Dependencies** |                                                                            |
| FD2201        | idComment → { idUser, idAuction, comment, date }                                         |
| **Normal Form** | BCNF                                                                                   |
| **Justification** | `idComment` is the primary key and determines all other attributes, satisfying BCNF. |

Table 30: Comment Class Functional Dependencies


---



## A6: Indexes, triggers, transactions and database population

The goal of Artifact A6 is to establish a comprehensive approach for optimizing database performance, ensuring data consistency, and supporting efficient data handling. This artifact is critical in defining strategies for indexing, managing automatic data updates with triggers, handling database transactions, and populating the database with initial data.

### 1. Database Workload

The table provides an estimate of the current size and projected growth of each database relation, helping to understand the expected workload and plan for future scalability based on the number of tuples and access frequency.

| **Relation reference** | **Relation Name**              | **Order of magnitude** | **Estimated growth** |
|------------------------|--------------------------------|------------------------|----------------------|
| R01                    | Notifications                  | 100k                   | 10k weekly           |
| R02                    | NewBidNotification             | 50k                    | 5k weekly            |
| R03                    | AuctionEndingSoonNotification  | 10k                    | 1k weekly            |
| R04                    | AuctionEndedNotification       | 10k                    | 1k weekly            |
| R05                    | CanceledAuctionNotification    | 5k                     | 500 weekly           |
| R06                    | AuctionWinnerNotification      | 10k                    | 1k weekly            |
| R07                    | User                           | 10k                    | 1k annually          |
| R08                    | BlockedUser                    | 1k                     | 50 monthly           |
| R09                    | AdminUser                      | 100                    | 5 monthly            |
| R10                    | CarCategory                    | 10                     | 1                    |
| R11                    | Car                            | 1k                     | 100 monthly          |
| R12                    | Auction                        | 10k                    | 1k monthly           |
| R13                    | Bid                            | 100k                   | 10k monthly          |
| R14                    | Payment                        | 10k                    | 500 monthly          |
| R15                    | Review                         | 10k                    | 1k monthly           |
| R16                    | Question                       | 50k                    | 5k monthly           |
| R17                    | Answer                         | 50k                    | 5k monthly           |
| R18                    | Comment                        | 50k                    | 5k monthly           |

Table 31: TurboBid workload


### 2. Proposed Indices

#### 2.1. Performance Indices

Indices proposed to improve performance of the identified queries.

| **Index** | IDX01_User_Email |
|-----------|------------------|
| **Relation** | `User` |
| **Attribute** | `email` |
| **Type** | Hash |
| **Cardinality** | High (since emails are unique) |
| **Clustering** | No |
| **Justification** | A **hash** index is appropriate because we are dealing with exact matches when querying by email (e.g., logging in). It is more efficient than B-tree for equality checks. |
| `SQL code` | `CREATE INDEX idx_user_email_hash ON User USING HASH(email);` |

Table 32: User_Email Index

| **Index** | IDX02_Bid_Auction |
|-----------|------------------|
| **Relation** | `Bid` |
| **Attribute** | `idAuction` |
| **Type** | B-tree |
| **Cardinality** | High |
| **Clustering** | Yes |
| **Justification** | A **clustered** B-tree index is useful here because queries retrieving bids for a specific auction will likely retrieve multiple rows at once, per example on the action bidding history. Clustering allows the rows to be stored close to each other on disk, improving read performance. |
| `SQL code` | `CREATE INDEX idx_bid_auction ON Bid(idAuction); CLUSTER Bid USING idx_bid_auction;` |

Table 33: Bid_Auction Index

| **Index** | IDX03_Auction_Seller |
|-----------|---------------------|
| **Relation** | `Auction` |
| **Attribute** | `idSeller` |
| **Type** | Hash |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | A **hash** index is efficient for fast equality lookups on `idSeller`, which is typically used to query auctions by the seller's ID. |
| `SQL code` | `CREATE INDEX idx_auction_seller_hash ON Auction USING HASH(idSeller);` |

Table 34: Auction_Seller Index

| **Index** | IDX04_Payment_Bidder |
|-----------|---------------------|
| **Relation** | `Payment` |
| **Attribute** | `idBidder` |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | Yes |
| **Justification** | A **clustered** index is ideal here if multiple payments from the same bidder are frequently queried together. Clustering will ensure related records are stored contiguously, reducing disk seeks. |
| `SQL code` | `CREATE INDEX idx_payment_bidder ON Payment(idBidder); CLUSTER Payment USING idx_payment_bidder;` |

Table 35: Payment_Bidder Index

#### 2.2. Full-text Search Indices

| **Index** | IDX01_Auction_Description |
|-----------|--------------------------|
| **Relation** | `Auction` |
| **Attribute** | `description` |
| **Type** | GIN (Generalized Inverted Index) |
| **Clustering** | No |
| **Justification** | Full-text search on auction descriptions, allowing fast searches on keywords across many auctions. |
| `SQL code` | |
```sql
-- Add tsvector column to Auction
ALTER TABLE Auction
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update tsvector in Auction
CREATE FUNCTION auction_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.description);
    ELSIF TG_OP = 'UPDATE' THEN
        IF NEW.description <> OLD.description THEN
            NEW.tsvectors = to_tsvector('english', NEW.description);
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger on Auction to update tsvector before insert or update
CREATE TRIGGER auction_search_update
BEFORE INSERT OR UPDATE ON Auction
FOR EACH ROW
EXECUTE FUNCTION auction_search_update();

-- Create a GIN index on the tsvectors column in Auction
CREATE INDEX auction_search_idx ON Auction USING GIN (tsvectors);

``` 

Table 36: Auction Description Full-Text Search Index

| **Index** | IDX02_Review_Comment |
|-----------|---------------------|
| **Relation** | `Review` |
| **Attribute** | `comment` |
| **Type** | GIN |
| **Clustering** | No |
| **Justification** | Full-text search on review comments, which will enable efficient keyword search for user reviews. |
| `SQL code` | |
```sql
-- Add tsvector column to Review
ALTER TABLE Review
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update tsvector in Review
CREATE FUNCTION review_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.comment);
    ELSIF TG_OP = 'UPDATE' THEN
        IF NEW.comment <> OLD.comment THEN
            NEW.tsvectors = to_tsvector('english', NEW.comment);
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger on Review to update tsvector before insert or update
CREATE TRIGGER review_search_update
BEFORE INSERT OR UPDATE ON Review
FOR EACH ROW
EXECUTE FUNCTION review_search_update();

-- Create a GIN index on the tsvectors column in Review
CREATE INDEX review_search_idx ON Review USING GIN (tsvectors);
``` 

Table 37: Review Comment Full-Text Search Index

### 3. Triggers

User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.


| Trigger  | TRIGGER01 |  
|----------|-----------|  
| **Description** | Prevents an auction from being deleted if it has associated bids. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION prevent_auction_delete() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bids WHERE Bids.idAuction = OLD.idAuction) THEN
        RAISE EXCEPTION 'Cannot delete auction with bids.';
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_auction_delete
BEFORE DELETE ON Auctions
FOR EACH ROW
EXECUTE PROCEDURE prevent_auction_delete();
```
Table 38: Prevent Auction Delete Trigger

| Trigger  | TRIGGER02 |  
|----------|-----------|  
| **Description** | Automatically updates the current bid when a new bid is placed. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION update_current_bid() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE Auctions
    SET currentBid = NEW.bidAmount
    WHERE idAuction = NEW.idAuction;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER update_current_bid
AFTER INSERT ON Bids
FOR EACH ROW
EXECUTE PROCEDURE update_current_bid();
```

Table 39: Update Current Bid Trigger

| Trigger  | TRIGGER03 |  
|----------|-----------|  
| **Description** | Prevents bids lower than the starting price or current bid. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION prevent_low_bid() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.bidAmount <= (SELECT COALESCE(MAX(bidAmount), startingPrice) FROM Bids WHERE idAuction = NEW.idAuction) THEN
        RAISE EXCEPTION 'Bid must be higher than the current bid or starting price.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_low_bid
BEFORE INSERT ON Bids
FOR EACH ROW
EXECUTE PROCEDURE prevent_low_bid();
```

Table 40: Prevent Low Bid Trigger

| Trigger  | TRIGGER04 |  
|----------|-----------|  
| **Description** | Updates auction status to 'completed' when the end date is reached. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION complete_auction() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF OLD.endDate <= CURRENT_DATE THEN
        UPDATE Auctions
        SET status = 'completed'
        WHERE idAuction = OLD.idAuction;
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER complete_auction
AFTER UPDATE ON Auctions
FOR EACH ROW
EXECUTE PROCEDURE complete_auction();
```

Table 41: Complete Auction Trigger

| Trigger  | TRIGGER05 |  
|----------|-----------|  
| **Description** | Ensures that a user cannot place multiple bids on the same auction. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION prevent_multiple_bids() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bids WHERE idAuction = NEW.idAuction AND idBidder = NEW.idBidder) THEN
        RAISE EXCEPTION 'User has already placed a bid on this auction.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_multiple_bids
BEFORE INSERT ON Bids
FOR EACH ROW
EXECUTE PROCEDURE prevent_multiple_bids();
```

Table 42: Prevent Multiple Bids Trigger

| Trigger  | TRIGGER06 |  
|----------|-----------|  
| **Description** | Ensures that a user cannot place bids without following the minimum increment. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_minimum_bid_increment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.bidAmount <= (SELECT currentBid FROM Auction WHERE idAuction = NEW.idAuction) + 100 THEN
        RAISE EXCEPTION 'Bid must exceed the current highest bid by at least 100 euros.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_minimum_bid_increment
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_minimum_bid_increment();
```
Table 43: Check Minimum Bid Increment Trigger

| Trigger  | TRIGGER07 |  
|----------|-----------|  
| **Description** | Ensures that a auctions can only be canceled by the owner and administrator if no bids have been placed. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_auction_cancellation() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bid WHERE idAuction = OLD.idAuction) THEN
        RAISE EXCEPTION 'Auction can only be canceled if no bids have been placed.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_cancellation
BEFORE UPDATE ON Auction
FOR EACH ROW
WHEN (NEW.status = 'cancelled')
EXECUTE FUNCTION check_auction_cancellation();
```
Table 44: Check Auction Cancellation Trigger

| Trigger  | TRIGGER08 |  
|----------|-----------|  
| **Description** | Ensures that a user cannot place bids on his own auction. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_restricted_user_bidding() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idBidder = (SELECT idSeller FROM Auction WHERE idAuction = NEW.idAuction) THEN
        RAISE EXCEPTION 'Users cannot place bids on their own auctions.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_restricted_user_bidding
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_restricted_user_bidding();
```

Table 45: Check Restricted User Bidding Trigger

| Trigger  | TRIGGER09 |  
|----------|-----------|  
| **Description** | Ensures that a bidder cannot place bids without sufficient funds. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_account_balance() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (SELECT credit FROM User WHERE idUser = NEW.idBidder) < NEW.bidAmount THEN
        RAISE EXCEPTION 'Insufficient funds in account to place the bid.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_account_balance
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_account_balance();
```

Table 46: Check Account Balance Trigger

| Trigger  | TRIGGER10 |  
|----------|-----------|  
| **Description** | Ensures that a auction time is extended by 30 minutes if a bid is placed in the last 15 minutes. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_auction_extension() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (SELECT endDate FROM Auction WHERE idAuction = NEW.idAuction) - CURRENT_TIMESTAMP <= INTERVAL '15 minutes' THEN
        UPDATE Auction SET endDate = endDate + INTERVAL '30 minutes' WHERE idAuction = NEW.idAuction;
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_extension
AFTER INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_auction_extension();
```

Table 47: Check Auction Extension Trigger

| Trigger  | TRIGGER11 |  
|----------|-----------|  
| **Description** | Ensures that a administrator can't participate in auctions as buyer or seller. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_admin_privileges() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Check if the bidder is an administrator
    IF (SELECT COUNT(*) FROM AdminUser WHERE idUser = NEW.idBidder) > 0 THEN
        RAISE EXCEPTION 'Administrators cannot participate in auctions as buyers or sellers.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_admin_privileges
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_admin_privileges();

CREATE TRIGGER trg_check_admin_privileges_auction
BEFORE INSERT ON Auction
FOR EACH ROW
EXECUTE FUNCTION check_admin_privileges();
```

Table 48: Check Admin Privileges Trigger

| Trigger  | TRIGGER12 |  
|----------|-----------|  
| **Description** | Ensures that a user cannot place a bid if his bid is the current highest. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_bid_spam() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idBidder = (SELECT idBidder FROM Bid WHERE idAuction = NEW.idAuction ORDER BY date DESC LIMIT 1) THEN
        RAISE EXCEPTION 'A user cannot place a bid if it is the current highest bid.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_bid_spam
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_bid_spam();
```

Table 49: Check Bid Spam Trigger

| Trigger  | TRIGGER13 |  
|----------|-----------|  
| **Description** | Ensures that the ending date of an auction is greater than it's start date. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_auction_dates() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.endDate <= NEW.startDate THEN
        RAISE EXCEPTION 'The ending date of an auction must be greater than its starting date.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_dates
BEFORE INSERT OR UPDATE ON Auction
FOR EACH ROW
EXECUTE FUNCTION check_auction_dates();
```
Table 50: Check Auction Dates Trigger

| Trigger  | TRIGGER14 |  
|----------|-----------|  
| **Description** | Ensures that when an user is deleted, their auction data remains accessible to users who participated in those auctions. However, all personal information and the profile picture of the deleted user are permanently removed. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION delete_user_content() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- This assumes that you will handle personal information and profile picture in the application logic
    DELETE FROM User WHERE idUser = OLD.idUser;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_delete_user_content
BEFORE DELETE ON User
FOR EACH ROW
EXECUTE FUNCTION delete_user_content();
```

Table 51: Delete User Content Trigger

| Trigger  | TRIGGER15 |  
|----------|-----------|  
| **Description** | Ensures that users that are participating in an auction or users that own an active auction can't be eliminated. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_active_user_deletion() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Auction WHERE idSeller = OLD.idUser AND status IN ('active', 'completed')) THEN
        RAISE EXCEPTION 'Active users participating in auctions cannot be deleted.';
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_active_user_deletion
BEFORE DELETE ON User
FOR EACH ROW
EXECUTE FUNCTION check_active_user_deletion();
```
Table 52: Check Active User Deletion Trigger

| Trigger  | TRIGGER16 |  
|----------|-----------|  
| **Description** | Ensures that a user cannot review it's own profile or auction. |  
| **SQL Code:** | |

```sql
CREATE FUNCTION check_review_paradox() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idReviewer = NEW.idReviewedUser THEN
        RAISE EXCEPTION 'Users cannot review their own auctions or profiles.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_review_paradox
BEFORE INSERT ON Review
FOR EACH ROW
EXECUTE FUNCTION check_review_paradox();
```

Table 53: Check Review Paradox Trigger

### 4. Transactions

Transactions needed to assure the integrity of the data.

| SQL Reference | TRAN01 |
|---------------|--------|
| Justification | This transaction creates a notification when a new bid is placed. It is crucial to maintain user awareness of auction activities, ensuring that users receive timely updates about their bids. This enhances user engagement and keeps them informed. |
| Isolation level | READ COMMITED |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Insert into Notifications
INSERT INTO Notifications (date, viewed)
VALUES (CURRENT_TIMESTAMP, FALSE);

-- Insert into NewBidNotification
INSERT INTO NewBidNotification (idNotification, idAuction, idBidder)
VALUES (currval('notifications_idnotification_seq'), NEW.idAuction, NEW.idBidder);

COMMIT;
``` 

Table 54: Creating Notification when bid is created Transaction

| SQL Reference | TRAN02 |
|---------------|--------|
| Justification | This transaction triggers a notification when an auction is nearing its end, specifically within one day. It serves to alert bidders, encouraging last-minute participation and increasing the likelihood of competitive bidding. This helps maintain the auction's activity and can lead to higher final prices. |
| Isolation level | READ COMMITED |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the auction is active and ending soon
IF (SELECT status FROM Auction WHERE idAuction = NEW.idAuction) = 'active'
   AND (SELECT endDate FROM Auction WHERE idAuction = NEW.idAuction) = (CURRENT_DATE + INTERVAL '1 day') THEN

    -- Insert into Notifications
    INSERT INTO Notifications (date, viewed)
    VALUES (CURRENT_TIMESTAMP, FALSE);

    -- Insert into AuctionEndingSoonNotification
    INSERT INTO AuctionEndingSoonNotification (idNotification, idAuction)
    VALUES (currval('notifications_idnotification_seq'), NEW.idAuction);

END IF;

COMMIT;
``` 

Table 55: Creating Notification when auction is ending Transaction

| SQL Reference | TRAN03 |
|---------------|--------|
| Justification | When an auction concludes, it is essential to notify users about the outcome, particularly the highest bidder. This transaction ensures that users are informed of the results, enhancing transparency and trust in the auction process. It also serves as a prompt for users to check their auction status and engage in future auctions. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the auction has ended and determine the highest bidder
IF (SELECT status FROM Auction WHERE idAuction = NEW.idAuction) = 'completed' THEN
    DECLARE winner_id INTEGER;

    -- Determine the highest bidder
    SELECT idBidder INTO winner_id
    FROM Bid
    WHERE idAuction = NEW.idAuction
    ORDER BY bidAmount DESC
    LIMIT 1;

    -- Insert into Notifications
    INSERT INTO Notifications (date, viewed)
    VALUES (CURRENT_TIMESTAMP, FALSE);

    -- Insert into AuctionEndedNotification
    INSERT INTO AuctionEndedNotification (idNotification, idAuction, idWinner)
    VALUES (currval('notifications_idnotification_seq'), NEW.idAuction, winner_id);
END IF;

COMMIT;
``` 

Table 56: Creating Notification when auction has ended Transaction

| SQL Reference | TRAN04 |
|---------------|--------|
| Justification | This transaction generates a notification if an auction is canceled. Users need to be informed when an auction they are interested in is no longer active. This promotes trust and communication between the auction platform and its users, ensuring that participants are updated on auction statuses. |
| Isolation level | READ COMMITED |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the auction has been canceled
IF (SELECT status FROM Auction WHERE idAuction = NEW.idAuction) = 'cancelled' THEN
    -- Insert into Notifications
    INSERT INTO Notifications (date, viewed)
    VALUES (CURRENT_TIMESTAMP, FALSE);

    -- Insert into CanceledAuctionNotification
    INSERT INTO CanceledAuctionNotification (idNotification, idAuction, idSeller)
    VALUES (currval('notifications_idnotification_seq'), NEW.idAuction, NEW.idSeller);
END IF;

COMMIT;
``` 

Table 57: Creating Notification when auction is cancelled Transaction


| SQL Reference | TRAN05 |
|---------------|--------|
| Justification | This transaction allows users to place bids on auctions. It checks the user's account balance and ensures that the bid exceeds the current highest bid, maintaining auction integrity. This transaction is fundamental to the bidding process, directly influencing user participation and engagement. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the user has sufficient funds
IF (SELECT credit FROM User WHERE idUser = NEW.idBidder) < NEW.bidAmount THEN
    ROLLBACK;
    RAISE EXCEPTION 'Insufficient funds.';
END IF;

-- Check minimum bid increment
IF NEW.bidAmount <= (SELECT currentBid FROM Auction WHERE idAuction = NEW.idAuction) + 100 THEN
    ROLLBACK;
    RAISE EXCEPTION 'Bid must exceed the current highest bid by at least 100 euros.';
END IF;

-- Update the current highest bid in Auction
UPDATE Auction
SET currentBid = NEW.bidAmount
WHERE idAuction = NEW.idAuction;

-- Insert the new bid
INSERT INTO Bid (idAuction, idBidder, bidAmount)
VALUES (NEW.idAuction, NEW.idBidder, NEW.bidAmount);

COMMIT;
``` 

Table 58: Bid Placing Transaction


| SQL Reference | TRAN06 |
|---------------|--------|
| Justification | This transaction enables the auction owner or administrator to cancel an auction, but only if no bids have been placed. It prevents potential exploitation and preserves the integrity of the auction system. This transaction supports user control over their auctions while enforcing business rules. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the auction can be canceled
IF EXISTS (SELECT 1 FROM Bid WHERE idAuction = NEW.idAuction) THEN
    ROLLBACK;
    RAISE EXCEPTION 'Auction cannot be canceled as bids have already been placed.';
END IF;

-- Update the auction status to canceled
UPDATE Auction
SET status = 'cancelled'
WHERE idAuction = NEW.idAuction;

COMMIT;
``` 

Table 59: Cancell Auction if no bids have been placed Transaction


| SQL Reference | TRAN07 |
|---------------|--------|
| Justification | This transaction marks the auction as completed and identifies the winning bidder. It ensures the proper closure of the auction process, facilitating the finalization of transactions and the transition of ownership. This is crucial for operational efficiency and user satisfaction. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Ensure auction status is 'completed'
UPDATE Auction
SET status = 'completed'
WHERE idAuction = NEW.idAuction;

-- Determine the winner
DECLARE winner_id INTEGER;
SELECT idBidder INTO winner_id
FROM Bid
WHERE idAuction = NEW.idAuction
ORDER BY bidAmount DESC
LIMIT 1;

-- Insert winner notification
INSERT INTO Notifications (date, viewed)
VALUES (CURRENT_TIMESTAMP, FALSE);

INSERT INTO AuctionEndedNotification (idNotification, idAuction, idWinner)
VALUES (currval('notifications_idnotification_seq'), NEW.idAuction, winner_id);

COMMIT;
``` 

Table 60: Identifying the Auction Winner Transaction


| SQL Reference | TRAN08 |
|---------------|--------|
| Justification | This transaction allows users to rate auctions they have participated in. It fosters a feedback loop between users and auctioneers, enhancing the overall quality of the auction experience. It encourages accountability and helps maintain a high standard of service on the platform. |
| Isolation level | READ COMMITED |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the user is trying to rate their own auction
IF NEW.idRater = (SELECT idBidder FROM Bid WHERE idAuction = NEW.idAuction AND idBidder = NEW.idRater) THEN
    ROLLBACK;
    RAISE EXCEPTION 'Users cannot rate their own auctions.';
END IF;

-- Insert the rating
INSERT INTO Ratings (idAuction, idRater, rating)
VALUES (NEW.idAuction, NEW.idRater, NEW.rating);

COMMIT;
``` 

Table 61: Allowing users to rate the Auctions Transaction


| SQL Reference | TRAN09 |
|---------------|--------|
| Justification | This transaction permits users to report auctions that may violate platform rules or guidelines. It plays a vital role in maintaining community standards and ensuring fair play within the auction environment. By limiting reports to one per auction, it prevents abuse of the reporting system. |
| Isolation level | READ COMMITED |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the user has already reported this auction
IF EXISTS (SELECT 1 FROM Reports WHERE idAuction = NEW.idAuction AND idReporter = NEW.idReporter) THEN
    ROLLBACK;
    RAISE EXCEPTION 'User has already reported this auction.';
END IF;

-- Insert the report
INSERT INTO Reports (idAuction, idReporter, reason)
VALUES (NEW.idAuction, NEW.idReporter, NEW.reason);

COMMIT;
``` 

Table 62: Allowing users to report auction Transaction


| SQL Reference | TRAN10 |
|---------------|--------|
| Justification | This transaction allows for the deletion of user accounts while protecting the integrity of ongoing auctions. It ensures that auction data remains accessible, fostering transparency even after a user’s departure. This is critical for maintaining the historical integrity of the auction platform. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Check if the user is active in any auctions
IF EXISTS (SELECT 1 FROM Auction WHERE idSeller = OLD.idUser AND status = 'active') THEN
    ROLLBACK;
    RAISE EXCEPTION 'User cannot be deleted while owning active auctions.';
END IF;

-- Optionally, remove personal information from other tables
-- For example, remove personal data from the User table, but keep their auction data
DELETE FROM User
WHERE idUser = OLD.idUser;

COMMIT;
``` 

Table 63: Deletion of user accounts Transaction


| SQL Reference | TRAN11 |
|---------------|--------|
| Justification | This transaction enables the modification of auction details, ensuring that changes are logged and properly executed. It is essential for maintaining accurate auction information, which is crucial for users participating in the auction process. This supports the dynamic nature of auctions and allows for responsive adjustments to auction conditions. |
| Isolation level | REPEATABLE READ |
**SQL Code:**
```sql
BEGIN TRANSACTION;

-- Log the auction change
INSERT INTO AuditLog (action, userId, auctionId, timestamp)
VALUES ('Updated Auction', NEW.idUser, NEW.idAuction, CURRENT_TIMESTAMP);

-- Proceed with the auction update
UPDATE Auction
SET status = NEW.status
WHERE idAuction = NEW.idAuction;

COMMIT;
``` 

Table 64: Auction details editing Transaction


## Annex A. SQL Code
### A.1. Database schema

TurboBid Database Schema is available in [here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/database/database.sql?ref_type=heads).

```sql
DROP SCHEMA IF EXISTS lbaw24152;

CREATE SCHEMA lbaw24152;

SET search_path TO lbaw24152;


DROP TABLE IF EXISTS Users;
DROP TABLE IF EXISTS BlockedUser;
DROP TABLE IF EXISTS AdminUser;
DROP TABLE IF EXISTS Car;
DROP TABLE IF EXISTS CarCategory;
DROP TABLE IF EXISTS Auction;
DROP TABLE IF EXISTS Bid;
DROP TABLE IF EXISTS Payment;
DROP TABLE IF EXISTS Review;
DROP TABLE IF EXISTS Notifications;
DROP TABLE IF EXISTS NewBidNotification;
DROP TABLE IF EXISTS AuctionEndingSoonNotification;
DROP TABLE IF EXISTS AuctionEndedNotification;
DROP TABLE IF EXISTS CanceledAuctionNotification;
DROP TABLE IF EXISTS AuctionWinnerNotification;
DROP TABLE IF EXISTS Question;
DROP TABLE IF EXISTS Answer;
DROP TABLE IF EXISTS Comment;


DROP TYPE IF EXISTS category_type;
DROP TYPE IF EXISTS auction_status;
DROP TYPE IF EXISTS fuel_type;


CREATE TYPE category_type AS ENUM ('coupe', 'van', 'truck','SUV','sedan','hatchBack','convertible','wagon');
CREATE TYPE auction_status AS ENUM ('active', 'completed', 'cancelled');
CREATE TYPE fuel_type AS ENUM ('diesel', 'petrol', 'electric', 'hybrid');
CREATE TYPE transmition_type AS ENUM ('automatic', 'manual');

CREATE TABLE Users (
    idUser SERIAL PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,
    username TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL,
    credit REAL DEFAULT 0.0 CHECK (credit >= 0),
    phoneNumber TEXT UNIQUE NOT NULL,
    profilePicture TEXT NOT NULL,
    address TEXT UNIQUE NOT NULL
);

CREATE TABLE CarCategory (
    idCategory SERIAL PRIMARY KEY,
    categoryType category_type UNIQUE NOT NULL,
    categoryDescription TEXT NOT NULL
);


CREATE TABLE Car (
    idCar SERIAL PRIMARY KEY,
    brand TEXT NOT NULL,
    model TEXT NOT NULL,
    yearManufactured VARCHAR(4) NOT NULL CHECK (yearManufactured >= '1885'),
    mileage INTEGER NOT NULL,
    color TEXT NOT NULL,
    chassis_number TEXT UNIQUE NOT NULL,
    condition TEXT NOT NULL,
    transmissionType TEXT NOT NULL,
    fuelType fuel_type NOT NULL,
    photos TEXT NOT NULL,
    idCategory INTEGER NOT NULL,
    FOREIGN KEY (idCategory) REFERENCES CarCategory(idCategory)
);

CREATE TABLE Auction (
    idAuction SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    idCar INTEGER NOT NULL,
    description TEXT NOT NULL,
    vehicleCategory TEXT NOT NULL,
    idSeller INTEGER NOT NULL,
    startingPrice REAL NOT NULL CHECK (startingPrice > 0),
    currentBid REAL NOT NULL CHECK (currentBid >= startingPrice),
    status auction_status NOT NULL,
    startDate TIMESTAMP NOT NULL CHECK (startDate <= now()),
    endDate TIMESTAMP NOT NULL CHECK (endDate > startDate),
    FOREIGN KEY (idCar) REFERENCES Car(idCar),
    FOREIGN KEY (idSeller) REFERENCES Users(idUser)
);


CREATE TABLE Notifications (
    idNotification SERIAL PRIMARY KEY ,
    viewed BOOLEAN NOT NULL DEFAULT FALSE,
    date TIMESTAMP NOT NULL CHECK (date <= now())
);

CREATE TABLE NewBidNotification (
    idNotification SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    idBidder INTEGER NOT NULL,
    FOREIGN KEY (idNotification) REFERENCES Notifications(idNotification),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction),
    FOREIGN KEY (idBidder) REFERENCES Users(idUser)
);

CREATE TABLE AuctionEndingSoonNotification (
    idNotification SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    FOREIGN KEY (idNotification) REFERENCES Notifications(idNotification),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction)
);

CREATE TABLE AuctionEndedNotification (
    idNotification SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    idWinner INTEGER,  -- Nullable if no winner
    FOREIGN KEY (idNotification) REFERENCES Notifications(idNotification),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction),
    FOREIGN KEY (idWinner) REFERENCES Users(idUser)
);

CREATE TABLE CanceledAuctionNotification (
    idNotification SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    idSeller INTEGER NOT NULL,
    FOREIGN KEY (idNotification) REFERENCES Notifications(idNotification),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction),
    FOREIGN KEY (idSeller) REFERENCES Users(idUser)
);

CREATE TABLE AuctionWinnerNotification (
    idNotification SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    idWinner INTEGER NOT NULL,
    FOREIGN KEY (idNotification) REFERENCES Notifications(idNotification),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction),
    FOREIGN KEY (idWinner) REFERENCES Users(idUser)
);

CREATE TABLE BlockedUser (
    idUser SERIAL PRIMARY KEY REFERENCES Users(idUser)
);

CREATE TABLE AdminUser (
    idUser SERIAL PRIMARY KEY REFERENCES Users(idUser)
);


CREATE TABLE Bid (
    idBid SERIAL PRIMARY KEY,
    idAuction INTEGER NOT NULL,
    idBidder INTEGER NOT NULL,
    bidAmount REAL NOT NULL CHECK (bidAmount > 0),
    date TIMESTAMP NOT NULL CHECK (date <= now()),  
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction),
    FOREIGN KEY (idBidder) REFERENCES Users(idUser)
);

CREATE TABLE Payment (
    idPayment SERIAL PRIMARY KEY,
    idBidder INTEGER NOT NULL,
    idAuction INTEGER NOT NULL,
    amount REAL NOT NULL CHECK (amount > 0),
    paymentMethod TEXT NOT NULL,
    date TIMESTAMP NOT NULL CHECK (date <= now()),
    paymentStatus TEXT NOT NULL,
    FOREIGN KEY (idBidder) REFERENCES Users(idUser),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction)
);

CREATE TABLE Review (
    idReview SERIAL PRIMARY KEY,
    idReviewer INTEGER NOT NULL,
    idReviewedUser INTEGER NOT NULL,
    rating INTEGER CHECK (rating >= 0 AND rating <= 5),
    comment TEXT NOT NULL,
    date TIMESTAMP NOT NULL CHECK (date <= now()),
    FOREIGN KEY (idReviewer) REFERENCES Users(idUser),
    FOREIGN KEY (idReviewedUser) REFERENCES Users(idUser)
);

CREATE TABLE Question (
    idQuestion SERIAL PRIMARY KEY,
    idUser INTEGER NOT NULL,
    idAuction INTEGER NOT NULL,
    question TEXT NOT NULL,
    date TIMESTAMP NOT NULL CHECK (date <= now()),
    FOREIGN KEY (idUser) REFERENCES Users(idUser),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction)
);

CREATE TABLE Answer (
    idAnswer SERIAL PRIMARY KEY,
    idUser INTEGER NOT NULL,
    idQuestion INTEGER NOT NULL,
    answer TEXT NOT NULL,
    date TIMESTAMP NOT NULL CHECK (date <= now()),
    FOREIGN KEY (idUser) REFERENCES Users(idUser),
    FOREIGN KEY (idQuestion) REFERENCES Question(idQuestion)
);

CREATE TABLE Comment (
    idComment SERIAL PRIMARY KEY,
    idUser INTEGER NOT NULL,
    idAuction INTEGER NOT NULL,
    comment TEXT NOT NULL,
    date TIMESTAMP NOT NULL CHECK (date <= now()),
    FOREIGN KEY (idUser) REFERENCES Users(idUser),
    FOREIGN KEY (idAuction) REFERENCES Auction(idAuction)
);



-- INDEXES



CREATE INDEX idx_user_email_hash ON Users USING HASH(email);

CREATE INDEX idx_bid_auction ON Bid(idAuction); CLUSTER Bid USING idx_bid_auction;

CREATE INDEX idx_auction_seller_hash ON Auction USING HASH(idSeller);

CREATE INDEX idx_payment_bidder ON Payment(idBidder); CLUSTER Payment USING idx_payment_bidder;



-- FULL TEXT SEARCH INDEXES



-- Add tsvector column to Auction
ALTER TABLE Auction
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update tsvector in Auction
CREATE FUNCTION auction_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.description);
    ELSIF TG_OP = 'UPDATE' THEN
        IF NEW.description <> OLD.description THEN
            NEW.tsvectors = to_tsvector('english', NEW.description);
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger on Auction to update tsvector before insert or update
CREATE TRIGGER auction_search_update
BEFORE INSERT OR UPDATE ON Auction
FOR EACH ROW
EXECUTE FUNCTION auction_search_update();

-- Create a GIN index on the tsvectors column in Auction
CREATE INDEX auction_search_idx ON Auction USING GIN (tsvectors);


-- Add tsvector column to Review
ALTER TABLE Review
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to update tsvector in Review
CREATE FUNCTION review_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.comment);
    ELSIF TG_OP = 'UPDATE' THEN
        IF NEW.comment <> OLD.comment THEN
            NEW.tsvectors = to_tsvector('english', NEW.comment);
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Create a trigger on Review to update tsvector before insert or update
CREATE TRIGGER review_search_update
BEFORE INSERT OR UPDATE ON Review
FOR EACH ROW
EXECUTE FUNCTION review_search_update();

-- Create a GIN index on the tsvectors column in Review
CREATE INDEX review_search_idx ON Review USING GIN (tsvectors);



CREATE FUNCTION prevent_auction_delete() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bid WHERE Bid.idAuction = OLD.idAuction) THEN
        RAISE EXCEPTION 'Cannot delete auction with bids.';
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_auction_delete
BEFORE DELETE ON Auction
FOR EACH ROW
EXECUTE PROCEDURE prevent_auction_delete();


CREATE FUNCTION update_current_bid() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE Auction
    SET currentBid = NEW.bidAmount
    WHERE idAuction = NEW.idAuction;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER update_current_bid
AFTER INSERT ON Bid
FOR EACH ROW
EXECUTE PROCEDURE update_current_bid();


CREATE FUNCTION prevent_low_bid() RETURNS TRIGGER AS
$BODY$
DECLARE
    current_max_bid REAL;
    starting_price REAL;
BEGIN
    -- Get the current maximum bid for the auction
    SELECT COALESCE(MAX(bidAmount), 0) INTO current_max_bid 
    FROM Bid 
    WHERE idAuction = NEW.idAuction;

    -- Get the starting price for the auction
    SELECT startingPrice INTO starting_price 
    FROM Auction 
    WHERE idAuction = NEW.idAuction;

    -- Check if the new bid amount is less than or equal to the greater of the current max bid or starting price
    IF NEW.bidAmount <= GREATEST(current_max_bid, starting_price) THEN
        RAISE EXCEPTION 'Bid must be higher than the current bid or starting price.';
    END IF;

    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;


CREATE TRIGGER prevent_low_bid
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE PROCEDURE prevent_low_bid();


CREATE FUNCTION complete_auction() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF OLD.endDate <= CURRENT_DATE THEN
        UPDATE Auction
        SET status = 'completed'
        WHERE idAuction = OLD.idAuction;
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER complete_auction
AFTER UPDATE ON Auction
FOR EACH ROW
EXECUTE PROCEDURE complete_auction();

CREATE FUNCTION prevent_multiple_bids() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bid WHERE idAuction = NEW.idAuction AND idBidder = NEW.idBidder) THEN
        RAISE EXCEPTION 'User has already placed a bid on this auction.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_multiple_bids
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE PROCEDURE prevent_multiple_bids();


CREATE FUNCTION check_minimum_bid_increment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.bidAmount <= (SELECT currentBid FROM Auction WHERE idAuction = NEW.idAuction) + 100 THEN
        RAISE EXCEPTION 'Bid must exceed the current highest bid by at least 100 euros.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_minimum_bid_increment
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_minimum_bid_increment();


CREATE FUNCTION check_auction_cancellation() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Bid WHERE idAuction = OLD.idAuction) THEN
        RAISE EXCEPTION 'Auction can only be canceled if no bids have been placed.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_cancellation
BEFORE UPDATE ON Auction
FOR EACH ROW
WHEN (NEW.status = 'cancelled')
EXECUTE FUNCTION check_auction_cancellation();


CREATE FUNCTION check_restricted_user_bidding() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idBidder = (SELECT idSeller FROM Auction WHERE idAuction = NEW.idAuction) THEN
        RAISE EXCEPTION 'Users cannot place bids on their own auctions.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_restricted_user_bidding
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_restricted_user_bidding();


CREATE FUNCTION check_account_balance() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (SELECT credit FROM Users WHERE idUser = NEW.idBidder) < NEW.bidAmount THEN
        RAISE EXCEPTION 'Insufficient funds in account to place the bid.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_account_balance
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_account_balance();



CREATE FUNCTION check_auction_extension() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF (SELECT endDate FROM Auction WHERE idAuction = NEW.idAuction) - CURRENT_TIMESTAMP <= INTERVAL '15 minutes' THEN
        UPDATE Auction SET endDate = endDate + INTERVAL '30 minutes' WHERE idAuction = NEW.idAuction;
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_extension
AFTER INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_auction_extension();

DROP FUNCTION IF EXISTS check_admin_privileges();

CREATE FUNCTION check_admin_privileges() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- Check if the bidder is an administrator
    IF (SELECT COUNT(*) FROM AdminUser WHERE idUser = NEW.idBidder) > 0 THEN
        RAISE EXCEPTION 'Administrators cannot participate in auctions as buyers or sellers.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;



CREATE FUNCTION check_bid_spam() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idBidder = (SELECT idBidder FROM Bid WHERE idAuction = NEW.idAuction ORDER BY date DESC LIMIT 1) THEN
        RAISE EXCEPTION 'A user cannot place a bid if it is the current highest bid.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_bid_spam
BEFORE INSERT ON Bid
FOR EACH ROW
EXECUTE FUNCTION check_bid_spam();



CREATE FUNCTION check_auction_dates() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.endDate <= NEW.startDate THEN
        RAISE EXCEPTION 'The ending date of an auction must be greater than its starting date.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_auction_dates
BEFORE INSERT OR UPDATE ON Auction
FOR EACH ROW
EXECUTE FUNCTION check_auction_dates();

-- BR 13 - DELETE USER CONTENT
CREATE FUNCTION delete_user_content() RETURNS TRIGGER AS
$BODY$
BEGIN
    -- This assumes that you will handle personal information and profile picture in the application logic
    DELETE FROM Users WHERE idUser = OLD.idUser;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_delete_user_content
BEFORE DELETE ON Users
FOR EACH ROW
EXECUTE FUNCTION delete_user_content();


CREATE FUNCTION check_active_user_deletion() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT 1 FROM Auction WHERE idSeller = OLD.idUser AND status IN ('active', 'completed')) THEN
        RAISE EXCEPTION 'Active users participating in auctions cannot be deleted.';
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_active_user_deletion
BEFORE DELETE ON Users
FOR EACH ROW
EXECUTE FUNCTION check_active_user_deletion();

-- BR 15 - REVIEW PARADOX
CREATE FUNCTION check_review_paradox() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.idReviewer = NEW.idReviewedUser THEN
        RAISE EXCEPTION 'Users cannot review their own auctions or profiles.';
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trg_check_review_paradox
BEFORE INSERT ON Review
FOR EACH ROW
EXECUTE FUNCTION check_review_paradox();



-- TRANSACTIONS 


-- This transaction creates a notification when a new bid is placed. It is crucial to maintain user awareness of auction activities, ensuring that users receive timely updates about their bids. This enhances user engagement and keeps them informed.


DO $$
BEGIN 
    -- Insert into Notifications
    INSERT INTO Notifications (date, viewed)
    VALUES (CURRENT_TIMESTAMP, FALSE);

    -- Insert into NewBidNotification using the last inserted notification ID
    INSERT INTO NewBidNotification (idNotification, idAuction, idBidder)
    VALUES (currval('notifications_idnotification_seq'), <idAuction>, <idBidder>);
END $$;



-- This transaction triggers a notification when an auction is nearing its end, specifically within one day. It serves to alert bidders, encouraging last-minute participation and increasing the likelihood of competitive bidding. This helps maintain the auction's activity and can lead to higher final prices.
DO $$
BEGIN 
    IF EXISTS (
        SELECT 1 
        FROM Auction 
        WHERE status = 'active' 
        AND endDate = (CURRENT_DATE + INTERVAL '1 day')
    ) THEN
        INSERT INTO Notifications (date, viewed)
        VALUES (CURRENT_TIMESTAMP, FALSE);

        INSERT INTO AuctionEndingSoonNotification (idNotification, idAuction)
        VALUES (currval('notifications_idnotification_seq'), <idAuction>); -- Replace <idAuction> with the actual auction ID when available
    END IF;
END $$;






-- When an auction concludes, it is essential to notify users about the outcome, particularly the highest bidder. This transaction ensures that users are informed of the results, enhancing transparency and trust in the auction process. It also serves as a prompt for users to check their auction status and engage in future auctio
DO $$
DECLARE
    winner_id INTEGER;
BEGIN 
    IF EXISTS (SELECT 1 FROM Auction WHERE status = 'completed') THEN
        SELECT idBidder INTO winner_id
        FROM Bid
        WHERE idAuction = <idAuction> -- Replace <idAuction> with the actual auction ID when available
        ORDER BY bidAmount DESC
        LIMIT 1;

        INSERT INTO Notifications (date, viewed)
        VALUES (CURRENT_TIMESTAMP, FALSE);

        INSERT INTO AuctionEndedNotification (idNotification, idAuction, idWinner)
        VALUES (currval('notifications_idnotification_seq'), <idAuction>, winner_id); -- Replace <idAuction> with the actual auction ID when available
    END IF;
END $$;





-- This transaction generates a notification if an auction is canceled. Users need to be informed when an auction they are interested in is no longer active. This promotes trust and communication between the auction platform and its users, ensuring that participants are updated on auction statuses.
DO $$
BEGIN 
    IF EXISTS (SELECT 1 FROM Auction WHERE status = 'cancelled') THEN
        INSERT INTO Notifications (date, viewed)
        VALUES (CURRENT_TIMESTAMP, FALSE);

        INSERT INTO CanceledAuctionNotification (idNotification, idAuction, idSeller)
        VALUES (currval('notifications_idnotification_seq'), <idAuction>, <idSeller>); -- Replace with actual values when available
    END IF;
END $$;




-- This transaction allows users to place bids on auctions. It checks the user's account balance and ensures that the bid exceeds the current highest bid, maintaining auction integrity. This transaction is fundamental to the bidding process, directly influencing user participation and engagement.
DO $$
BEGIN 
    IF (SELECT credit FROM Users WHERE idUser = <idBidder>) < <bidAmount> THEN
        RAISE EXCEPTION 'Insufficient funds.';
    END IF;

    IF <bidAmount> <= (SELECT currentBid FROM Auction WHERE idAuction = <idAuction>) + 100 THEN
        RAISE EXCEPTION 'Bid must exceed the current highest bid by at least 100 euros.';
    END IF;

    UPDATE Auction
    SET currentBid = <bidAmount>
    WHERE idAuction = <idAuction>;

    INSERT INTO Bid (idAuction, idBidder, bidAmount)
    VALUES (<idAuction>, <idBidder>, <bidAmount>); -- Replace with actual values when available
END $$;




 
-- This transaction enables the auction owner or administrator to cancel an auction, but only if no bids have been placed. It prevents potential exploitation and preserves the integrity of the auction system. This transaction supports user control over their auctions while enforcing business rules.
DO $$
BEGIN 
    IF EXISTS (SELECT 1 FROM Bid WHERE idAuction = <idAuction>) THEN
        RAISE EXCEPTION 'Auction cannot be canceled as bids have already been placed.';
    END IF;

    UPDATE Auction
    SET status = 'cancelled'
    WHERE idAuction = <idAuction>;
END $$;




-- This transaction marks the auction as completed and identifies the winning bidder. It ensures the proper closure of the auction process, facilitating the finalization of transactions and the transition of ownership. This is crucial for operational efficiency and user satisfaction.
DO $$
DECLARE
    winner_id INTEGER;
BEGIN 
    UPDATE Auction
    SET status = 'completed'
    WHERE idAuction = <idAuction>;

    SELECT idBidder INTO winner_id
    FROM Bid
    WHERE idAuction = <idAuction>
    ORDER BY bidAmount DESC
    LIMIT 1;

    INSERT INTO Notifications (date, viewed)
    VALUES (CURRENT_TIMESTAMP, FALSE);

    INSERT INTO AuctionEndedNotification (idNotification, idAuction, idWinner)
    VALUES (currval('notifications_idnotification_seq'), <idAuction>, winner_id);
END $$;



-- This transaction allows users to rate auctions they have participated in. It fosters a feedback loop between users and auctioneers, enhancing the overall quality of the auction experience. It encourages accountability and helps maintain a high standard of service on the platform.
DO $$
BEGIN 
    IF <idRater> = (SELECT idBidder FROM Bid WHERE idAuction = <idAuction> AND idBidder = <idRater>) THEN
        RAISE EXCEPTION 'Users cannot rate their own auctions.';
    END IF;

    INSERT INTO Ratings (idAuction, idRater, rating)
    VALUES (<idAuction>, <idRater>, <rating>); -- Replace with actual values when available
END $$;




-- This transaction permits users to report auctions that may violate platform rules or guidelines. It plays a vital role in maintaining community standards and ensuring fair play within the auction environment. By limiting reports to one per auction, it prevents abuse of the reporting system.
DO $$
BEGIN 
    IF EXISTS (SELECT 1 FROM Reports WHERE idAuction = <idAuction> AND idReporter = <idReporter>) THEN
        RAISE EXCEPTION 'User has already reported this auction.';
    END IF;

    INSERT INTO Reports (idAuction, idReporter, reason)
    VALUES (<idAuction>, <idReporter>, <reason>); -- Replace with actual values when available
END $$;





-- This transaction allows for the deletion of user accounts while protecting the integrity of ongoing auctions. It ensures that auction data remains accessible, fostering transparency even after a user’s departure. This is critical for maintaining the historical integrity of the auction platform.
DO $$
BEGIN 
    IF EXISTS (SELECT 1 FROM Auction WHERE idSeller = <idUser> AND status = 'active') THEN
        RAISE EXCEPTION 'User cannot be deleted while owning active auctions.';
    END IF;

    DELETE FROM Users
    WHERE idUser = <idUser>;
END $$;




-- 11 
-- This transaction enables the modification of auction details, ensuring that changes are logged and properly executed. It is essential for maintaining accurate auction information, which is crucial for users participating in the auction process. This supports the dynamic nature of auctions and allows for responsive adjustments to auction conditions.
DO $$
BEGIN 
    INSERT INTO AuditLog (action, userId, auctionId, timestamp)
    VALUES ('Updated Auction', <idUser>, <idAuction>, CURRENT_TIMESTAMP);

    UPDATE Auction
    SET status = <status> -- Use actual value
    WHERE idAuction = <idAuction>;
END $$;


```


### A.2. Database population

TurboBid Database Population is available in [here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24152/-/blob/main/database/populate.sql?ref_type=heads).

```sql
SET search_path TO lbaw24152;


INSERT INTO Users (iduser, email, username, password, credit, phonenumber, profilepicture, address) VALUES 
(1, 'davidgustavo@gmail.com', 'davids', 'c239034c72c37d1c29a2384892b9780a73408',1000000, '918137000', 'profilePic1.png', 'Rua da Pedra Falar 155'),
(2, 'antonia5@gmail.com', 'antónia5', 'c239034c7as3v1c29a2384892b9780a73408',1000000, '923456789', 'profilePic2.png', 'Rua dos Combatentes 67'),
(3, 'antonia6@gmail.com', 'antóniaa5', 'c239034c7as3v1c29a2384892b9780a73408',1000000, '923456709', 'profilePic3.png', 'Rua dos Combatentes 68');
-- Ensure that users exist before referencing them in related tables
-- Insert into BlockedUser table
INSERT INTO BlockedUser (iduser, blocked_iduser) VALUES 
(3,1);

-- Insert into AdminUser table
INSERT INTO AdminUser (iduser) VALUES 
(1),
(2);


INSERT INTO CarCategory (idcategory, categorytype, categorydescription) VALUES 
(1, 'SUV', 'Sports Utility Vehicle'),
(2, 'sedan', 'Standard sedan'),
(3, 'coupe', 'Compact two-door car'),
(4, 'van', 'Vehicle for transporting goods or people'),
(5, 'truck', 'Heavy-duty vehicle for transporting goods'),
(6, 'hatchBack', 'Car with a rear door that swings upward'),
(7, 'convertible', 'Car with a retractable roof'),
(8, 'wagon', 'Car with an extended rear hatch and additional space');


-- Insert into Car table with valid references to CarCategory
INSERT INTO Car (idcar, brand, model, yearmanufactured, mileage, color, chassisnumber, condition, transmissiontype, fueltype, photos, idcategory) VALUES 
(1, 'Toyota', 'RAV4', '2019', 50000, 'Blue', 'XYZ1234567890', 'Used', 'automatic', 'petrol', 'photo1.jpg', 1),
(2, 'Honda', 'Civic', '2020', 30000, 'Black', 'ABC9876543210', 'New', 'manual', 'diesel', 'photo2.jpg', 2);


INSERT INTO Auction (idauction, title, idcar, description, vehiclecategory, idseller, startingPrice, currentbid, status, startdate, enddate) VALUES 
(1, 'Toyota RAV4 for sale', 1, 'A well-maintained SUV', 'SUV', 1, 15000, 15000, 'active', '2024-10-01 10:00:00', '2025-11-02 10:00:00'),
(2, 'Honda Civic up forcauction', 2, 'Low mileage and excellent condition', 'sedan', 2, 12000, 12000, 'active', '2024-10-05 10:00:00', '2025-11-05 10:00:00');

-- Insert into Auction table with valid references to Car and Users
-- Insert into Notifications table
INSERT INTO Notifications (idnotification, viewed, date) VALUES 
(1, FALSE, '2024-10-01 10:00:00'),
(2, TRUE, '2024-10-05 14:00:00');

-- Ensure Notification, Auction, and User references are valid before inserting related notifications
INSERT INTO NewBidNotification (idnotification, idauction, idbidder) VALUES 
(1, 1, 2),
(2, 2, 1);

INSERT INTO AuctionEndingSoonNotification (idnotification, idauction) VALUES 
(1, 1),
(2, 2);

INSERT INTO AuctionEndedNotification (idnotification, idauction, idwinner) VALUES 
(1, 1, 2),
(2, 2, 1);

INSERT INTO CanceledAuctionNotification (idnotification, idauction, idseller) VALUES 
(1, 1, 1),
(2, 2, 2);

INSERT INTO AuctionWinnerNotification (idnotification, idauction, idwinner) VALUES 
(1, 1, 2),
(2, 2, 1);

-- Insert into Bid table
INSERT INTO Bid (idbid, idauction, idbidder, bidamount, date) VALUES 
(1, 1, 2, 15500, '2024-10-02 11:00:00'),
(2, 2, 1, 12500, '2024-10-06 12:30:00');

-- Insert into Payment table with valid references
INSERT INTO Payment (idpayment, idbidder, idauction, amount, paymentmethod, date, paymentstatus) VALUES 
(1, 2, 1, 15500, 'credit card', '2024-10-03 15:00:00', 'completed'),
(2, 1, 2, 12500, 'paypal', '2024-10-07 16:00:00', 'pending');

-- Insert into Review table with valid references
INSERT INTO Review (idreview, idreviewer, idrevieweduser, rating, comment, date) VALUES 
(1, 1, 2, 5, 'Great experience!', '2024-10-04 10:30:00'),
(2, 2, 1, 4, 'Smooth transaction.', '2024-10-08 13:45:00');

-- Insert into Question table with valid references
INSERT INTO Question (idquestion, iduser, idauction, question, date) VALUES 
(1, 1, 1, 'What is the mileage on this car?', '2024-10-01 09:00:00'),
(2, 2, 2, 'Does it come with a warranty?', '2024-10-06 11:00:00');

-- Insert into Answer table with valid references
INSERT INTO Answer (idanswer, iduser, idquestion, answer, date) VALUES 
(1, 1, 1, 'It has 50,000 miles.', '2024-10-01 09:15:00'),
(2, 2, 2, 'Yes, a 1-year warranty is included.', '2024-10-06 11:15:00');

-- Insert into Comment table with valid references
INSERT INTO Comment (idcomment, iduser, idauction, comment, date) VALUES 
(1, 1, 1, 'Looks like a great deal!', '2024-10-01 10:30:00'),
(2, 2, 2, 'I am very interested.', '2024-10-06 12:00:00');


```

---

## Revision history

Changes made to the first submission:

1. Finished for first submission: **4/10/2024 by everyone**
2. Updated populate.sql : **21/11/2024 by Diogo Vieira**
---

GROUP24152, 24/09/2024

* Antero Morgado, up202204971@fe.up.pt 
* David Gustavo, up202208654@fe.up.pt
* Diogo Vieira, up202208723@fe.up.pt (Editor)
* João Torres, up202205576@fe.up.pt