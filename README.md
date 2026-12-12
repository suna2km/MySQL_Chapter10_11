# MySQL_Chapter10 & 11: Design & Create Database

# <b>Table of Content</b>
- [Summary](#summary)
- [New Concepts Used](#list-of-new-concepts-used)
- [Database Tables](#database-tables)
- [Database Design Requirements](#database-design-requirements)
- [EER Diagram and Forward Engineering Evidence](#eer-diagram-and-forward-engineering-evidence)
- [Author](#author)
  
## Summary
This project creates an Entity Relationship (EER) diagram for a sales
database based on the Chapter 8 assignment. The database is designed to
manage sales operations, including stores, employees, customers, items,
and sales transactions.

The design includes lookup tables for country, category, gender, color,
and size. The `transaction` table records each sale and connects it to
the store, salesperson, cashier, and customer. The `transaction_item`
table records the individual items included in each transaction, along
with their price, quantity, and discount.

The EER diagram was created in MySQL Workbench and forward engineered to
generate the database. 

## List of New Concepts Used 
-   **EER Diagrams:** Visually modeling tables, columns, keys, and
    relationships.
-   **Primary Keys and Auto Increment:** Creating unique identifiers
    that are generated automatically.
-   **Foreign Keys:** Connecting related tables and maintaining
    referential integrity.
-   **Referential Actions:** Using `ON UPDATE CASCADE` and
    `ON DELETE RESTRICT` to control what happens when referenced records
    are updated or deleted.
-   **Data Types and Constraints:** Choosing suitable data types and
    applying rules such as `NOT NULL`, `UNIQUE`, and default values.
-   **Audit Fields:** Tracking who last updated a record and when the
    update occurred.
-   **Indexes:** Supporting efficient searches, filters, and joins on
    commonly used columns.
-   **Table Relationships:** Connecting sales transactions to customers,
    employees, stores, and transaction items.
-   **Forward Engineering:** Generating a database from an EER model in
    MySQL Workbench.

## Database Tables

The design includes 11 tables:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `country`                           Stores country information.

  `store`                             Stores business location and
                                      contact information.

  `employee`                          Stores employee names, contact
                                      details, and employment dates.

  `category`                          Stores item categories.

  `gender`                            Stores gender descriptions used to
                                      classify items.

  `color`                             Stores item color descriptions.

  `size`                              Stores size descriptions and
                                      associated country information.

  `item`                              Stores item code, description,
                                      color, category, size, gender, and
                                      price.

  `customer`                          Stores customer names and contact
                                      information.

  `transaction`                       Stores sales information, including
                                      store, salesperson, cashier,
                                      customer, register, and transaction
                                      date/time.

  `transaction_item`                  Stores the items in each
                                      transaction, including price,
                                      quantity, and discount.
                                      
  -----------------------------------------------------------------------

## Database Design Requirements

The EER diagram was designed to meet the assignment requirements:

-   Every table has a primary key with auto-increment enabled.
-   Columns use appropriate data types, constraints, and default values.
-   Every table includes audit fields:
    -   `update_userid` identifies the user who last updated the record.
    -   `update_timestamp` records when the record was last updated and
        defaults to `CURRENT_TIMESTAMP`.
-   Child tables use foreign keys to connect to parent or lookup tables.
-   Foreign key constraints use `ON UPDATE CASCADE` and
    `ON DELETE RESTRICT`.
-   Indexes are included on columns commonly used for filtering,
    searching, or joining, such as date and foreign key columns.
-   The EER diagram is arranged to make tables, indexes, and
    relationships easy to view while limiting overlapping relationship
    lines.
-   The model was forward engineered in MySQL Workbench to create the
    database.
    
## EER Diagram and Forward Engineering Evidence
### Completed EER Diagram

![Completed sales database EER diagram](Assets/sales_EER_ss.png)

### Forward Engineering Evidence

![MySQL Workbench forward engineering
proof](Assets/forward_eng_ss.png)

[Back to top](#table-of-content)

## Author
**Suna Aregay**  
GitHub: [@suna2km](https://github.com/suna2km)



