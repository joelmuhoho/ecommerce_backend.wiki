# System Actors and User Roles

This section defines the different types of users (actors) who will interact with the e-commerce backend and outlines their specific roles and permissions.

### 1. Administrator (Admin)

- **Description**: The **Administrator** is a superuser with full control over the system's data. This role is intended for internal staff responsible for managing the product catalog and overall system health. In Django, this user will have the `is_staff` flag set to `True`.
- **Interactions & Permissions**:
  - **Product Management**: Can **Create, Read, Update, and Delete (CRUD)** any product in the system.
  - **Category Management**: Can **CRUD** any product category.
  - **User Oversight**: Can view a list of all users.

### 2. Authenticated User (Shopper)

- **Description**: An **Authenticated User** is anyone who has successfully registered and logged into the system. They are the primary consumers of the e-commerce platform.
- **Interactions & Permissions**:
  - **Product Discovery**: Can **view** (Read) lists of products and individual product details.
  - **Filtering & Sorting**: Can use all available **filtering** (by category) and **sorting** (by price, name, date) functionalities.
  - **Search**: Can **search** for products by name.
  - **Profile Management**: Can **view and update** their own user profile information (e.g., change their password, update their email).
  - **Authentication**: Can **log in** to gain access to their account and **log out** to end their session.

### 3. Unauthenticated User (Guest)

- **Description**: An **Unauthenticated User** is any visitor who has not logged into the system. Their access is limited to browsing the public-facing product catalog.
- **Interactions & Permissions**:
  - **Product Discovery**: Can **view** (Read) lists of products and individual product details.
  - **Filtering & Sorting**: Can use all available **filtering** and **sorting** functionalities.
  - **Search**: Can **search** for products by name.
  - **Restricted Access**: **Cannot** access any authenticated routes, such as a user profile page. They must register or log in to proceed with actions like making a purchase.