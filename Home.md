Welcome to the 1100 wiki!
### Bidding System Implementation Guide Manual

#### Overview

The Bidding System is an auction platform designed to allow multiple users to register and place bids on items until a highest bid is determined. The system is modular, incorporating separate classes for managing items, users, and the bidding process. The implementation utilizes Java collections for basic data management, with the potential for future integration with a database for persistent storage.

---

### Table of Contents
1. **Architecture Overview**
2. **Class Descriptions**
    - Item (Abstract Class)
    - BidItem (Concrete Class)
    - Person (Abstract Class)
    - Users (Concrete Class)
    - Driver (Main Class)
3. **Workflow**
    - User Registration
    - Item Registration
    - Bidding Process
    - Winner Announcement
    - Subsequent Sessions
4. **Expected Outputs**
5. **Future Enhancements**
6. **Testing Strategy**
7. **Code Execution Flow Diagram**

---

### 1. Architecture Overview

The Bidding System consists of several interrelated classes, each responsible for a specific part of the auction process. The system's design promotes modularity and maintainability, making future enhancements and debugging more manageable. The main components are:

- **Item (Abstract Class)**: An abstract representation of an auction item.
- **BidItem (Concrete Class)**: A specific implementation of an Item.
- **Person (Abstract Class)**: An abstract representation of a user participating in the auction.
- **Users (Concrete Class)**: A specific implementation of a Person, handling user details and registration.
- **Driver (Main Class)**: Manages the main execution flow, including registration and bidding.

---

### 2. Class Descriptions

#### Item (Abstract Class)
- **Purpose:** Defines the structure and basic behavior for auction items.
- **Key Methods:**
  - `registerItem()`: Handles the registration of a new item for bidding.
  - `getInitialAmount()`: Returns the initial bid amount for the item.

#### BidItem (Concrete Class)
- **Inherits From:** Item
- **Features:**
  - **Properties:** `itemName` (Name of the item), `initialAmount` (Starting bid amount).
  - **Methods:**
    - `registerItem()`: Captures the item’s name and initial amount.
    - `getInitialAmount()`: Retrieves the initial amount for the item.
    - `toString()`: Provides a string representation of the item.
  - **List of Registered Items:** Maintains a static list of all items available for bidding.

#### Person (Abstract Class)
- **Purpose:** Establishes a blueprint for user-related functionality.
- **Key Methods:**
  - `registerUsers(int n)`: Registers the specified number of users.
  - `getUserId()`, `getFirstname()`, `getLastname()`, `getAmount()`, `setAmount(double amount)`: Access and modify user details.

#### Users (Concrete Class)
- **Inherits From:** Person
- **Features:**
  - **Properties:** `userid`, `firstname`, `lastname`, `amount`.
  - **Methods:**
    - `registerUsers(int n)`: Captures and stores user details.
    - `getUserList()`: Retrieves the list of all registered users.
    - `toString()`: Provides a string representation of a user.
  - **List of Registered Users:** Maintains a static list of all registered users.

#### Driver (Main Class)
- **Purpose:** Manages the main execution flow and user interaction.
- **Key Methods:**
  - `main(String[] args)`: Starting point of the application.
  - Manages user registration, item registration, and bidding processes.

---

### 3. Workflow

#### User Registration
1. Prompt the user to enter the number of participants.
2. For each user:
   - Capture `userid`, `firstname`, `lastname`, and starting `amount`.
   - Store these details in the static list of users.

#### Item Registration
1. Prompt the user to enter details for each item.
   - Capture `itemName` and `initialAmount`.
   - Store these details in the static list of items.

#### Bidding Process
1. Initiate the bidding process:
   - Prompt a user to select their user ID and enter the bid amount.
   - Validate the bid (ensure it's higher than previous bids and the user has sufficient funds).
   - Update the current highest bid and user balance as appropriate.
   
2. Repeat the bidding steps until the bidding is stopped by user input.

#### Winner Announcement
1. Determine the highest bid once the bidding stops.
2. Announce the winner, displaying the user's details and their remaining balance.

#### Subsequent Sessions
1. Prompt if the users want to start a new session.
   
---

### 4. Expected Outputs

**User Registration:**
```
Enter number of users to bid:
2
Enter userid: 
1
Enter firstname: 
John
Enter lastname: 
Doe
Enter amount: 
500

Enter userid: 
2
Enter firstname: 
Jane
Enter lastname: 
Smith
Enter amount: 
800

------------------------------------------------------------
1 John Doe 500.0
2 Jane Smith 800.0
------------------------------------------------------------
```

**Item Registration:**
```
Enter item name: 
Antique Vase
Enter initial amount: 
200
```

**Bidding Process:**
```
Lets start the bidding

Select a user to bid: 
1

Enter amount: 
300

Stop bid 1- yes 0-no 
0

Select a user to bid: 
2

Enter amount: 
350

Stop bid 1- yes 0-no 
1

The winner is Jane Smith 450.0
```

**Subsequent Sessions:**
```
Play Again?
1-yes 0-no 
```

---

### 5. Future Enhancements

- **Database Integration:** Implement a `DatabaseConnector` class for persistent data storage, allowing user and item data to persist beyond the application session.
- **Bid History:** Add functionality to display the history of all bids placed on an item.
- **Notifications:** Implement notifications for users when they are outbid or win an auction.
- **Advanced Filtering:** Enable filtering of items based on categories or user preferences.
  
---

### 6. Testing Strategy

- **Unit Testing:** Create a `BidItemTest` class using TestNG or JUnit to validate core functionalities such as item and user creation, bid processing, and winner determination.
- **Integration Testing:** Test the interaction between different components, ensuring the smooth flow of registration, bidding, and winner announcement.
- **Manual Testing:** Conduct manual tests to simulate user interaction and ensure error handling and edge cases are managed appropriately.

---

### 7. Code Execution Flow Diagram

Below is a textual representation of the class relationships and methods.

```
+-----------------------+         +-------------------------+
|      <<abstract>>     |         |        <<abstract>>     |
|        Item           |         |         Person          |
|-----------------------|         |-------------------------|
| + registerItem()      |         | + registerUsers(int n)  |
| + getInitialAmount()  |         | + getUserId()           |
|                       |<>-------| + getFirstname()        |
|                       |         | + getLastname()         |
+-----------------------+         | + getAmount()           |
                                   | + setAmount(double)     |
                                   +-------------------------+
                                     ^
                                     |
                        +------------+-----------+
                        |                        |
                +------------+           +------------+
                |   BidItem  |           |  Users     |
                +------------+           +------------+
                | - itemName |           | - userid   |
                | - initAmt  |           | - firstname|
                +------------+           | - lastname |
                | + registerItem()       | - amount   |
                | + getInitialAmount()   +------------+
                | + toString()           | + registerUsers(int n)    |
                                           | + getUserList()          |
                                           +-------------------------+
                                                |
                                                |
                                                |
                                           +---------------------+
                                           |       Driver        |
                                           +---------------------+
                                           | - main(String[] args|
                                           | + getUserId(List, int|
                                           +---------------------+
```

