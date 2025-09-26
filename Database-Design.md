# Database Design

### Entities and Relationships

Primary entities: **User**, **Category**, and **Product**.

- **User**: Represents an individual interacting with the system. Django's built-in `User` model is a perfect fit, providing fields for username, email, password, and roles/permissions (`is_staff` for admins).
- **Category**: Represents a classification for products (e.g., "Electronics," "Books").
- **Product**: Represents an item available for sale.

The key relationship is between `Product` and `Category`:

- A **Category** can have many **Products**.
- A **Product** belongs to exactly **one Category**.
- This defines a **one-to-many** relationship.

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    "USER" {
        int id PK
        varchar username UK
        varchar email UK
        varchar password_hash
        bool is_staff "Admin role"
        datetime date_joined
    }

    "CATEGORY" {
        int id PK
        varchar name UK "Unique category name"
        text description
        datetime created_at
        datetime updated_at
    }

    "PRODUCT" {
        int id PK
        varchar name
        text description
        decimal price
        int stock_quantity
        int category_id FK "Links to CATEGORY"
        datetime created_at
        datetime updated_at
    }

    "CATEGORY" ||--o{ "PRODUCT" : "has"
````

### Database Schema (3NF)

The following SQL `CREATE TABLE` statements represent the proposed database schema. This design is in **Third Normal Form (3NF)** because:

1.  It meets 1NF (all values are atomic) and 2NF (no partial dependencies on a composite key).
2.  It meets 3NF by eliminating transitive dependencies. For example, a product's category name is not stored in the `products` table; instead, we store a `category_id` foreign key, ensuring that non-key attributes depend only on the primary key.

```sql
-- Represents users, leveraging Django's built-in auth model.
-- This is a simplified representation.
CREATE TABLE user (
    id SERIAL PRIMARY KEY,
    username VARCHAR(150) NOT NULL UNIQUE,
    email VARCHAR(254) NOT NULL UNIQUE,
    password VARCHAR(128) NOT NULL,
    is_staff BOOLEAN NOT NULL DEFAULT FALSE, -- Determines admin status
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    date_joined TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Represents product categories
CREATE TABLE category (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Represents products
CREATE TABLE product (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT NOT NULL DEFAULT 0,
    category_id INT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT fk_category
        FOREIGN KEY(category_id)
        REFERENCES categories(id)
        ON DELETE RESTRICT -- Prevents deleting a category if products are linked to it
);
```

### Performance & Indexing Considerations

To ensure fast query performance for filtering, sorting, and searching, the following indexes will be created:

  - **`product.category_id`**: An index will be created on this foreign key. This is critical for speeding up filtering products by category. Django automatically creates this index for `ForeignKey` fields.
  - **`product.price`**: An index on this column is essential for efficient sorting by price. One will be created
  - **`product.name`**: To support the "search by name" feature, an index on the `name` column will significantly improve the performance of `LIKE` or full-text search queries. One will be created.
  - **`category.name`**: The `UNIQUE` constraint on this column will automatically create an index, ensuring fast lookups by category name.